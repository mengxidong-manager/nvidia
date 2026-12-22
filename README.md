# NVIDIA & 运维技术文档

> 运维技术文档合集 — 孟希東
>
> English index: [INDEX-EN.md](INDEX-EN.md)

## 文档列表

### AI 集群架构

- [GPU 集群通用参考架构（教学版）](docs/GPU集群通用参考架构.md)
- [800G/400G 光模块与 Leaf 交换机连接方式详解](docs/800G光模块与Leaf交换机连接方式详解.md)

### 硬件技术解析

| 文档 | 内容 |
|------|------|
| [B300/GB300 NVL72 技术全解](docs/B300_GB300_NVL72_技术全解.md) | Blackwell Ultra 架构 / B300 vs B200 / 散热 / 供电 / 内存 / 网络 |
| [Vera Rubin NVL72 技术全解](docs/Vera_Rubin_NVL72_技术全解.md) | 架构 / 六大芯片 / 45°C 液冷 / 供电 / 存储 / 网络 |
| [Gigabyte HGX B300 服务器运维手册](docs/Gigabyte_HGX_B300_服务器运维手册.md) | G894-ZD3-AAX7 硬件运维与维护流程 |
| [NVIDIA Spectrum SN5000 系列选型参考](docs/NVIDIA_Spectrum_SN5000系列选型参考.md) | SN5600/SN5400 规格速查 / Spectrum-4 ASIC / 软件生态 / 与 H3C 对标分析 |

### 运维与故障排查

| 文档 | 内容 |
|------|------|
| [GPU 集群常见问题与故障排查手册](docs/GPU集群常见问题与故障排查手册.md) | XID 错误速查 · ECC/PCIe/NVLink 诊断 · 训练故障 · 推理问题 · 散热供电 · 预防性维护 |
| [GPU 集群掉卡故障处理手册](docs/GPU集群掉卡故障处理手册.md) | 推理/训练双分支 SOP · 业务不中断手段 · Checkpoint 策略 · 可直接用的 YAML 片段 |
| [nvidia-smi 运维命令速查手册](docs/nvidia-smi运维命令速查手册.md) | GPU 监控 / 健康检查 / 性能调优 / NVLink 诊断 |
| [Dell RAID 故障恢复手册](docs/Dell_RAID故障恢复手册.md) | RAID 0/1/5/10 故障恢复 / perccli 命令 / 热插拔流程 |

### 数据中心基础设施

| 文档 | 内容 |
|------|------|
| [数据中心供电架构详解](docs/数据中心供电架构详解.md) | 双路市电 / 双柴发 / UPS+电池 / 240V HVDC 直流 / 800V 演进趋势 |
| [数据中心制冷技术详解](docs/数据中心制冷技术详解.md) | CRAC/CRAH 传统风冷 / 房间行级机柜级 / 冷板式浸没式喷淋式液冷 / 风液混合 |
| [AIDC 机房运维流程](docs/AIDC机房运维流程.md) | 六大运维域 / AIOps / 典型工作流 / 与传统 DC 对比 |
| [AIDC 故障全生命周期管理流程](docs/AIDC故障全生命周期管理流程.md) | 7 阶段 29 步故障管理 SOP / 分级定义 / 时效要求 |

---

## 架构图索引

- [GPU reference topology](docs/images/gpu-reference-architecture.svg)
- [GPU fault-handling flow](docs/images/gpu-fault-flow.svg)

---

关联仓库：[kubernetes](https://github.com/mengxidong-manager/kubernetes) · [network](https://github.com/mengxidong-manager/network)

[公开文档范围 / Publication scope](PUBLICATION.md)
