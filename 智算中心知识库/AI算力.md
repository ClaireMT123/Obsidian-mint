## 两条产业链链路拆解

![[Pasted image 20260715163200.png]]


### 上方链路：NVIDIA 体系（GPU 路线）

`GPU/CPU芯片 → OAM模组 → Compute Tray计算托盘 → NVL机柜 → NVIDIA Super POD集群`

1. GPU 裸芯片封装完成
2. 做成 OAM 开放加速模组
3. 搭载到计算背板（Compute Tray）
4. 组装成 NVLink 整机机柜 (NVL Rack)
5. 大量机柜互联组成 **Super POD 完整 AI 算力集群**

### 下方链路：Google 体系（TPU 路线）—光本位超算卡类似

`TPU芯片 → TPU计算板卡 → TPU机柜 → TPU Super POD集群`

谷歌自研 TPU AI 加速器，采用另一套硬件架构，同样最终汇聚成大规模 POD 超算集群。

## Node/Rack/SuperPOD/智算中心

> **节点 (Node) ≦ 机柜 (Rack) ≦ POD (SuperPOD)**

**名词层级拆解（对照 NVIDIA 架构）**

1. **节点 Node**
    
    最小独立服务器单元，一台 DGX 服务器 = **1 个 Node**（一台机器，内置 8 张 GPU）。
    
    👉 颗粒度：**单台服务器**
    
2. **机柜 Rack**
    
    多台服务器节点放进同一个机柜。
    
3. **POD / SuperPOD**
    
    **由几十～上百个 Node（服务器节点）+ 配套高速交换机、散热、供电，完整打包成一套独立巨型算力单元。**
    
    ✅ 关系：**一个 SuperPOD = 大量节点 (Node) 组成的大型集群**
    

通俗类比

- Node（节点）= 一间办公室
- POD（算力舱）= 一整栋互联互通的办公大楼
- 智算中心 = **整片大学校园**，校园里面可以建设很多栋教学楼（多个 POD）；教学楼之间打通道路 = **跨 POD 互联**。