# ShadowBroker 项目架构与技术实现分析

**ShadowBroker** 是一个实时、多域的开源情报 (OSINT) 仪表盘项目，它将全球数十个公共数据源（航班、船舶、卫星、冲突地区、CCTV 摄像头、GPS 干扰、地震等）聚合在一起，并在统一的地图界面上进行渲染。

本文档深入剖析了 ShadowBroker 的系统架构、技术栈选择以及关键的技术实现细节。

---

## 1. 系统整体架构

ShadowBroker 采用了经典的前后端分离架构，通过 REST API、WebSocket 和内部服务代理进行通信，以实现高并发、实时数据更新和良好的扩展性。

### 1.1 架构拓扑

```mermaid
graph TD;
    Client[浏览器 (Next.js 渲染渲染地图与UI)] -->|HTTP 3000| Frontend[Frontend (Next.js Node 服务)];
    Frontend -->|Server-side Proxy| Backend[Backend (FastAPI, Python)];
    Backend -->|WebSocket| AIS[AIS WebSocket (aisstream.io)];
    Backend -->|HTTP Polling| OpenSky[OpenSky (航班数据)];
    Backend -->|HTTP Polling| CelesTrak[CelesTrak (卫星数据)];
    Backend -->|HTTP Polling| APIs[其他 REST API 数据源 (地震, CCTV 等)];
    Backend -->|SQLite/Disk| LocalDB[(SQLite & Cache JSON)];
```

### 1.2 核心职责划分

- **前端 (Frontend)**：基于 **Next.js** 和 **React** 构建。利用 **MapLibre GL** 进行高性能的 WebGL 2D 地图渲染。负责处理数据轮询、GeoJSON 组装、地图样式渲染（WebGL shaders/layers）、交互（点击、过滤、弹窗）以及平滑的动画插值（位置预判计算）。
- **后端 (Backend)**：基于 **FastAPI (Python)** 构建。充当中央情报聚合器。使用定时任务 (APScheduler) 和后台线程处理大量异构数据的抓取、解析、转换和缓存。通过 ETag 和 Gzip 压缩对外提供高频数据的低延迟读取。
- **代理通信层**：前端与后端的通信主要发生在服务器端。浏览器端请求同源 API (`/api/...`)，Next.js 服务端将请求代理到内部的 `BACKEND_URL`（通常是 Docker 内部网络），有效避免了跨域和前端暴露后端真实端口的问题。

---

## 2. 后端技术实现 (FastAPI & Python)

后端的重点在于如何高效地从几十个源获取数据，并对客户端（前端）提供亚秒级的响应，同时不被源站限流。

### 2.1 数据获取调度 (APScheduler + ThreadPool)

后端数据更新并非在客户端请求时触发，而是通过后台持续轮询并缓存在内存中。这种设计实现了客户端读取与源站获取的解耦。

在 `backend/services/data_fetcher.py` 中，定义了分层的数据更新策略：
- **Fast Tier (每 60 秒)**：包含高频动态数据，如商用航班、军用航班、船舶位置和卫星轨道（SGP4 传播算法实时计算）。更新逻辑放入 `ThreadPoolExecutor` 并发执行。
- **Slow Tier (每 5-10 分钟)**：包含上下文数据，如新闻 (RSS)、地震、火灾、股市、天气、网络中断等。
- **Ultra Slow (每 15 分钟)**：包含 GDELT 全球冲突事件、Liveuamap 等抓取耗时的数据。

通过 `global latest_data` 和线程锁 (`_data_lock`) 共享最新数据状态。

### 2.2 实时 WebSocket 流 (Node.js 辅助 + Python 线程)

船舶数据使用 `aisstream.io` 的 WebSocket 实现真·实时更新。由于 Python 的原生 async WebSocket 在高吞吐、网络断开重连方面处理起来比较脆弱，开发者在 `backend/services/ais_stream.py` 中采用了一个巧妙的架构：
- 启动一个 **Node.js 子进程** (`backend/ais_proxy.js`) 作为底层的 WebSocket 客户端，Node.js 负责保持连接并流式输出 JSON。
- Python 后端通过后台线程监听该子进程的 `stdout`，实时解析 JSON 并更新全局船舶内存字典。
- 提供基于本地磁盘的缓存机制 (`ais_cache.json`)，保证服务重启后，旧的船舶位置可以立刻展示，避免重启导致的地图瞬时空白。

### 2.3 性能与流量优化

FastAPI 路由 (`backend/main.py`) 进行了深度的性能优化：
1. **ETag 缓存与 HTTP 304**：在 `/api/live-data/fast` 等接口中，使用 `_etag_response` 计算 JSON 负载的 MD5 hash。如果前端携带的 `If-None-Match` 与当前 hash 一致，直接返回 `304 Not Modified`。由于前端每 3 秒轮询一次，这省去了大量网络带宽和客户端 JSON 解析时间。
2. **GZip 中间件**：大负载开启压缩，将 11MB 的数据压缩到不到 1MB。
3. **视口裁剪 (Viewport Culling)**：前端会定期 POST 其地图的边界经纬度 (Bounding Box) 到后端。后端接口提供 `s, w, n, e` 查询参数，如果在请求中带了 bbox 参数，后端在组装响应数据前，会先过滤掉不在当前视口（带 20% 缓冲区）内的数据，极大减少了传输和渲染负担。
4. **内存中去重与精度降低**：存储的经纬度会被截断到 5 位小数（精度约1米），减小最终生成的 JSON 体积。

---

## 3. 前端技术实现 (Next.js & MapLibre GL)

前端面临的最大挑战是如何在单个 DOM 中无卡顿地渲染几十万个点（飞机、船舶、火星、地震）。

### 3.1 基于 MapLibre GL 的 WebGL 渲染

地图渲染放弃了基于 DOM 的标记 (React Leaflet/Google Maps DOM Markers)，完全基于 **MapLibre GL** (Mapbox 的开源分支) 的 WebGL 渲染引擎。
所有的实体都被组织为 **GeoJSON** 格式 (`FeatureCollection`) 并通过 `<Source>` 和 `<Layer>` 绑定到地图上。

### 3.2 命令式数据更新绕过 React 生命周期

这是前端最重要的性能优化点。
如果把庞大的 GeoJSON 存储在 React state 中，每 3 秒更新一次会导致整个组件树的严重 reconciliation（调和）开销，导致严重掉帧。

在 `frontend/src/components/map/hooks/useImperativeSource.ts` 中，实现了**命令式更新**：
- 前端只在初次渲染时挂载空的 `<Source data={EMPTY_FC} />`。
- 当轮询拉取到新数据组装好 GeoJSON 后，不调用 `setState`，而是直接获取 MapLibre 实例的底层对象，调用 `source.setData(data)`。
- 这完全绕过了 React 的渲染周期，直接命令 WebGL 引擎更新缓冲区，实现了丝滑的 60 FPS。

### 3.3 动画插值 (Position Interpolation)

因为后台轮询间隔为 60 秒，如果只在获取新数据时更新位置，飞机和卫星会在地图上出现“跳跃”。
在 `frontend/src/components/map/hooks/useInterpolation.ts` 中，使用 `requestAnimationFrame` 实现了一个高频时钟 tick。它根据实体的速度 (`sog`)、航向 (`heading`或`cog`) 以及上次更新的时间差，通过球面几何学（虽然为了速度通常用简单的线性外推）实时计算出每一帧的虚拟位置。

### 3.4 聚类 (Clustering) 与 SVG 图标处理

- 对于船舶、CCTV、地震和数据中心，MapLibre 的原生 `cluster: true` 属性被启用。当地图缩小（Zoom out）时，密集的点会被自动聚合为一个包含数字的圆圈，只有放大时才会分散开，有效解决了过度绘制 (Overdraw) 问题。
- 所有的飞机、直升机、舰艇都有基于类别的细分 SVG 图标（例如：涡桨飞机、民航客机、公务机、无人机都有独立的 SVG）。这些图标在地图加载时预加载到 WebGL 纹理贴图集 (sprite sheet) 中。

---

## 4. 部署与环境架构 (Docker & Helm)

项目提供了非常友好的自托管能力，支持简单的单机部署和复杂的集群部署。

### 4.1 Docker Compose 部署

最常用的部署方式是依靠提供的 `docker-compose.yml` 或 `compose.sh` 脚本。
- **双容器架构**：启动 `backend`（暴露内部 8000）和 `frontend`（映射主机 3000）。
- **网络隔离**：外部只能访问 3000 端口，后端的 API 调用完全通过前端的 Next.js 服务端 SSR proxy 中转 (`BACKEND_URL=http://backend:8000`)。
- **持久化**：使用 Docker Volume 持久化 `backend_data`，其中包含了用户自定义的 RSS 订阅列表、缓存的载干线位置等。

### 4.2 Kubernetes (Helm Chart)

对于高级用户（如 HomeLab 或企业集群），项目在 `helm/chart/` 提供了 Helm 部署文件。
- 基于 `bjw-s-labs` 通用应用模板构建。
- 将前端和后端抽象为 `controllers` 下的独立 Deployment。
- 支持安全性强化（容器运行使用非特权用户 UID 1001）。
- 可以轻松集成 Ingress (Traefik/Nginx) 暴露到外网。

---

## 5. 总结

ShadowBroker 展现了极高的工程成熟度。它并不是一个简单的数据大屏，而是一个处理高并发、高频率、大体积时空数据的优秀范例。

1. **后端**采用并发爬取、子进程处理长链接、内存锁+ETag 缓存，有效屏蔽了上游不稳定的接口，为前端提供了极其稳定快速的统一 API。
2. **前端**大胆放弃了 React 的声明式状态驱动，转而在关键渲染路径上使用命令式的 `setData()` 配合原生的 `requestAnimationFrame` 位置插值，榨干了浏览器的 WebGL 渲染性能。
3. **架构**设计上前后端分离，后端无需暴露，由前端完成请求代理，使得部署安全且易于配置。