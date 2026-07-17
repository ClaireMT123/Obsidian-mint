## IB 的定义
IB = InfiniBand，一套**专为 AI 大模型分布式训练设计的独立高速无损网络协议**，和普通以太网不是一套体系。

普通网线 / 万兆以太网是通用业务网络；IB 是 GPU 之间专用 “高速专线”，靠 RDMA 绕过 CPU、微秒级低延迟，多卡同步梯度不丢包。

## IB网络

由 IB 专用硬件组成的完整通信网络，整套硬件包含：

- AI 服务器内置 IB HCA 网卡
- IB 专用交换机（Spine/Leaf 交换芯片）
- 高速 IB 光模块、有源光纤 AOC
- IB 子网管理 SM 服务
    
    整套硬件合起来，就叫**IB 网络**，属于智算 L2 算力硬件底座里的「网」部分。

## IB组网

**组网 = 搭建、部署这套 IB 网络的整体拓扑与施工方案**

简单说：把多台 AI 服务器、IB 交换机按标准架构连接起来的整套布局方式。

## 一、两层 Spine-Leaf（小规模千卡 IB 集群，最常用）

![](data:image/svg+xml,%3csvg%20xmlns=%27http://www.w3.org/2000/svg%27%20version=%271.1%27%20width=%27256%27%20height=%27192%27/%3e)![image](https://p3-flow-imagex-sign.byteimg.com/labis/image/9abfc4b4acc197eed9fa0b1f39e77b7c~tplv-be4g95zd3a-448x448.jpeg?lk3s=8e244e95&rcl=202607021520188BD635213D2645C23E0A&rrcfp=2033b573&x-expires=1783581618&x-signature=oFcKlgGzx0McA5ahNC4Zu0IyBcE%3D)

两层叶脊IB拓扑简图

### 结构说明

1. **Leaf（叶交换机，IB 交换机）**
    
    直接下联 AI GPU 服务器，服务器内置 IB HCA 网卡，光纤直连 Leaf；
2. **Spine（脊交换机，IB 核心交换机）**
    
    所有 Leaf 交换机**全互联**到每一台 Spine，Spine 之间不互相连线；
3. 数据转发路径：服务器 → Leaf → Spine → Leaf → 另一台服务器，仅 2 跳，超低时延；
4. 整套硬件（IB 网卡 + Leaf/Spine 交换机 + 光纤 + SM 管理）合称为**IB 网络**；这套连接拓扑部署方案就是**IB 组网**。

## 二、完整两层胖树 IB 集群示意图（DGX SuperPOD 标准 IB 组网）

![](data:image/svg+xml,%3csvg%20xmlns=%27http://www.w3.org/2000/svg%27%20version=%271.1%27%20width=%27256%27%20height=%27192%27/%3e)![image](https://p11-flow-imagex-sign.byteimg.com/labis/image/08df969027e14df08f2dbc07fbac6140~tplv-be4g95zd3a-448x448.jpeg?lk3s=8e244e95&rcl=202607021520188BD635213D2645C23E0A&rrcfp=2033b573&x-expires=1783581618&x-signature=6U1eM9YlMlwy95%2FE%2BSraV6nOrqk%3D)

两层Clos胖树IB集群架构

### 硬件组成（IB 网络完整构成）

- 终端：AI 服务器（带 IB HCA 网卡）
- 接入层：Leaf IB 交换机
- 核心层：Spine IB 交换机
- 传输介质：400G NDR / 200G HDR IB 有源光缆、单模光纤
- 管理组件：IB SM 子网管理器（管控全网路由）

## 三、三层 IB 胖树（万卡超大集群，512 台以上 GPU）

![](data:image/svg+xml,%3csvg%20xmlns=%27http://www.w3.org/2000/svg%27%20version=%271.1%27%20width=%27256%27%20height=%27192%27/%3e)![image](https://p26-flow-imagex-sign.byteimg.com/labis/image/67202069f01ed400f31b11ca815d2794~tplv-be4g95zd3a-448x448.jpeg?lk3s=8e244e95&rcl=202607021520188BD635213D2645C23E0A&rrcfp=2033b573&x-expires=1783581618&x-signature=NPM%2FQRyKS9vlXCGpidOI9nY8s%2Bc%3D)

三层IB胖树万卡集群架构

当 GPU 规模超过 256 台，两层架构端口不足，新增**Core 核心交换机层**：

服务器 → Leaf → Spine → Core → Spine → Leaf → 远端服务器，支撑万卡级智算集群。

## 四、多平面 IB 组网（高端大模型集群，8 独立 IB 平面）

![](data:image/svg+xml,%3csvg%20xmlns=%27http://www.w3.org/2000/svg%27%20version=%271.1%27%20width=%27256%27%20height=%27192%27/%3e)![image](https://p11-flow-imagex-sign.byteimg.com/isp-i18n-media/image/97300148691131515d0d75b8b0b745b7~tplv-be4g95zd3a-448x448.jpeg?lk3s=8e244e95&rcl=202607021520188BD635213D2645C23E0A&rrcfp=2033b573&x-expires=1783581618&x-signature=1K3cVAiFm00%2BUZk6D2lRvGITWWk%3D)

多平面IB四层400G组网

每块 GPU 对应独立 IB 网络平面，流量完全隔离，无拥塞，是万亿参数大模型训练顶配 IB 组网方案。

