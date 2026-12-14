# 反向代理网关项目概述

## 一、项目概述

本项目为统一反向代理网关，主要承担域名路由与 TLS 终结核心职责。网关监听标准 443 端口，可根据客户端请求的域名，将 HTTPS 流量精准分发至对应后端业务服务，实现多服务统一 HTTPS 标准端口接入。

## 二、项目背景与建设目的

目前现有三套独立部署的 AI 服务，三套服务各自独立运行、端口隔离。由于 HTTPS 标准 443 端口仅支持单一进程占用，无法由多个服务同时监听，导致多域名无法直接通过标准 HTTPS 协议（无端口号）访问。

现有业务服务域名及后端地址信息如下：

|服务名称|域名|后端地址|
|---|---|---|
|Litellm|aigateway\.cdut\.edu\.cn|litellm:4000|
|New\-API|mmaigateway\.cdut\.edu\.cn|new\-api:3000|
|GPUStack|aicluster\.cdut\.edu\.cn|gpustack\-server:80|

为解决上述端口占用冲突问题，本项目搭建独立网关层，统一接管服务器 443 标准端口，通过解析请求的 `server_name` 完成动态路由分发，实现三个域名均支持无端口号的标准 HTTPS 协议访问，统一入口、简化访问方式。

## 三、系统架构示意

```Plain Text
                    ┌─────────────────────────────────────┐
                    │          Nginx Gateway              │
                    │        (监听 443 端口)               │
                    └─────────────────────────────────────┘
                                      │
           ┌──────────────────────────┼──────────────────────────┐
           │                          │                          │
           ▼                          ▼                          ▼
 ┌───────────────────┐    ┌───────────────────┐    ┌───────────────────┐
 │     Litellm       │    │     New-API       │    │     GPUStack      │
 │  :4000            │    │  :3000            │    │  :8888            │
 └───────────────────┘    └───────────────────┘    └───────────────────┘
```

## 四、路由与转发要点

|域名|后端|转发特性|
|---|---|---|
|aigateway\.cdut\.edu\.cn|litellm:4000|支持 WebSocket；`x-request-id` 优先取上游 `x-litellm-call-id`，缺失时用 Nginx `$request_id`|
|mmaigateway\.cdut\.edu\.cn|new\-api:3000|支持 WebSocket；首页 `302` 跳转 `/cas`；`x-request-id` 优先取上游 `x-oneapi-request-id`，缺失时用 Nginx `$request_id`|
|aicluster\.cdut\.edu\.cn|gpustack\-server:80|支持 WebSocket（日志/指标流式输出，关闭响应缓冲）；请求体上限 `1024m` 以支持模型文件、数据集上传；读超时放宽到 `1800s` 以适应拉模型/装驱动等长任务；`x-request-id` 优先取上游 `x-request-id`，缺失时用 Nginx `$request_id`|

所有后端均通过 `resolver 127.0.0.11` 在运行时解析 Docker 服务名，后端容器变更后无需重启网关。

## 五、部署与网络要求

### 1. Docker 网络 `shared_net`

网关与全部后端必须位于同一个自定义 Docker 网络 `shared_net` 中，否则 Nginx 无法通过服务名解析后端：

```bash
docker network create shared_net
```

该网络在 [docker-compose.yml](docker-compose.yml) 中以 `external: true` 引用，必须先创建再启动网关：

```bash
docker compose up -d
```

后端容器（Litellm、New-API、GPUStack）接入该网络时，容器名/服务名必须与上文后端地址一致：`litellm`、`new-api`、`gpustack-server`；若改名需同步修改 [conf/nginx.conf](conf/nginx.conf) 中对应的 `set $*_backend`。

> 上游地址一律使用**容器网络内的服务名 + 容器内部端口**，不能写宿主机映射端口：GPUStack 宿主机映射为 `8888:80`，容器内实际监听 `80`，因此上游是 `gpustack-server:80` 而非 `gpustack-server:8888`。
> GPUStack 若使用独立 compose 部署，需自行把服务加入 `shared_net`，否则网关侧会报 `gpustack-server could not be resolved (Host not found)`。

> `resolver 127.0.0.11` 是 Docker 内置 DNS，仅在 bridge 类自定义网络中可用；不要给网关或后端使用 `network_mode: host`。
> 后端容器重建后 IP 变化，网关依靠 `valid=10s` 的 DNS 缓存自动跟随，无需 reload。

### 2. 网关容器

|项目|值|
|---|---|
|容器名|`ai_proxy`|
|镜像|`nginx:latest`|
|端口|`80:80`、`443:443`|
|挂载|`./conf/nginx.conf:/etc/nginx/nginx.conf:ro`、`./certs:/etc/nginx/certs:ro`、`./logs:/var/log/nginx`|
|重启策略|`unless-stopped`|

> `./logs` 挂载到容器内 `/var/log/nginx`，访问日志与错误日志因此持久化在宿主机，容器重建（`--force-recreate`）不会丢失历史日志。该目录已加入 `.gitignore`，不会进版本库。

### 3. 证书

证书放在 [certs](certs) 目录，命名为 `cdut.edu.cn.pem` 与 `cdut.edu.cn.key`。该证书需使用 SAN 同时覆盖三个域名（`aigateway`、`mmaigateway`、`aicluster`），否则新增域名会触发证书告警。

### 4. 变更后校验

```bash
docker compose exec nginx nginx -t
docker compose exec nginx nginx -s reload
```

