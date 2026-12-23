# Microduck_hardware

本仓库收录了复刻 Microduck 双足机器人所需的 [3D 打印模型](./3D%20Print/)和 [PCB 设计工程](./PCB_Project/)，并提供整机装配图、打印排版图和电路板预览图，方便查找零件和核对装配位置。

<p align="center">
  <img src="./doc/image/assembly2.png" alt="Microduck 整机装配效果图" width="300">
</p>

## 文件结构

```text
Microduck_hardware/
├── 3D Print/                                      # 29 个 STL 模型
├── PCB_Project/
│   ├── ProPrj_Microduck_Feetech_2026-12-23.eprj2  # 嘉立创 EDA 工程
│   └── IMU&PWR_v1_1_SCH.pdf                       # IMU 与电源板原理图
├── doc/
│   └── image/                                     # 装配、打印排版及硬件参考图
└── README.md
```

## 3D 打印件

所有 STL 文件都放在 [3D Print](./3D%20Print/) 目录下。可先对照[整机三视图](./doc/image/assembly1.png)确认零件位置，再将对应模型导入切片软件，参考[打印排版图](./doc/image/3D_Print.png)摆放零件。

| 部位 | 模型文件示例 |
| --- | --- |
| 头部外壳与面部 | `top_head_shell.stl`、`bottom_head_shell.stl`、`face_part.stl`、`jaw.stl` |
| 颈部与躯干 | `neck.stl`、`neck_pitch.stl`、`trunk_base.stl` |
| 腿部与脚踝 | `left_upper_leg.stl`、`right_upper_leg.stl`、`ankle_l.stl`、`ankle_r.stl` |
| 脚掌与鞋底 | `foot_left.stl`、`foot_right.stl`、`sole_left.stl`、`sole_right.stl` |
| 电池与电机支架 | `battery_cradle_25mm.stl`、`motor_support.stl` |

文件名中的 `left` 或 `_l` 表示左侧，`right` 或 `_r` 表示右侧。打印前请按装配位置核对方向和数量。

## PCB 工程

使用嘉立创 EDA 专业版打开 [Microduck Feetech 工程](./PCB_Project/ProPrj_Microduck_Feetech_2026-12-23.eprj2)，可查看和编辑两块板的原理图与 PCB 布局。

| 电路板 | 工程内的原理图与 PCB | 用途 |
| --- | --- | --- |
| [IMU 与电源板](./doc/image/IMU%26PWR.png) | `Assembly_SCH`、`Assembly_PCB` | 集成六轴 IMU、电源输入保护和飞特舵机 TTL 总线分配电路 |
| [开关板](./doc/image/Switch.png) | `Switch_SCH`、`Switch_PCB` | 安装电源开关 |

如需快速查阅电路，可直接打开 [IMU 与电源板原理图（PDF）](./PCB_Project/IMU%26PWR_v1_1_SCH.pdf)。文件名标注为 `v1_1`，图纸标题栏标注为 `V1.0`，制板前请对照工程文件核对版本。

其他硬件参考图包括 [Radxa ZERO 3W](./doc/image/radxa_zero_3w.png) 和 [RPI Robot HAT](./doc/image/elec_RPI_Robot_HAT.png)。
