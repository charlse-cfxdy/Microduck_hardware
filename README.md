# Microduck_hardware

本仓库收录了复刻 Microduck 双足机器人所用的 **29 个 STL 模型**、**两块电路板的嘉立创 EDA 工程**和 **IMU 与电源板原理图**。对照下方的整机图和零件图，可以按部位找到对应的模型文件。

[整机结构](#整机结构) · [3D 打印件](#3d-打印件) · [PCB 工程](#pcb-工程) · [主板与扩展板](#主板与扩展板) · [文件结构](#文件结构)

## 整机结构

<p align="center">
  <a href="./doc/image/assembly2.png"><img src="./doc/image/assembly2.png" width="23.5%" alt="Microduck 整机斜前视图，可见头壳、颈部、躯干和左右腿"></a>
  <a href="./doc/image/assembly1.png"><img src="./doc/image/assembly1.png" width="22%" alt="Microduck 走路版总装三视图，包含正视图、左视图和俯视图"></a>
</p>

左图展示整机外观，右图是走路版的三视图。正视图可以用来核对左右腿和脚掌的朝向，左视图能看清头部、颈部支架和躯干的相对位置，俯视图则展示了头壳宽度和两侧大腿的位置。点击任一图片可查看原图。

## 3D 打印件

[3D Print](./3D%20Print/) 里的模型按文件名平铺存放。下面的三组零件图由仓库中的 STL 直接渲染，每个零件都单独缩放，颜色只用于区分外形。图下的文件链接按图中从左到右、从上到下的顺序排列。

### 头部与颈部

头部最容易辨认的是带散热槽的上壳和带圆孔的面板。面板中央的圆孔对应黄色眼圈，下方的 U 形件是下颌。第二排展示了颈部连接片，以及与俯仰、偏航和横滚运动相关的零件。

<p align="center">
  <a href="./doc/image/stl_head_neck.png"><img src="./doc/image/stl_head_neck.png" width="50%" alt="头部与颈部的 10 个 STL 模型，第一排为头壳与面部，第二排为颈部连接与传动件"></a>
</p>

| 部位 | STL 文件 |
| --- | --- |
| 头部上壳、下壳 | [top_head_shell.stl](./3D%20Print/top_head_shell.stl) · [bottom_head_shell.stl](./3D%20Print/bottom_head_shell.stl) |
| 面板、下颌、眼圈 | [face_part.stl](./3D%20Print/face_part.stl) · [jaw.stl](./3D%20Print/jaw.stl) · [noenoeil.stl](./3D%20Print/noenoeil.stl) |
| 颈部连接片、俯仰支架 | [neck.stl](./3D%20Print/neck.stl) · [neck_pitch.stl](./3D%20Print/neck_pitch.stl) |
| 偏航与横滚机构 | [yaw2roll.stl](./3D%20Print/yaw2roll.stl) · [yaw_roll_motion.stl](./3D%20Print/yaw_roll_motion.stl) · [bearing_roll.stl](./3D%20Print/bearing_roll.stl) |

### 躯干与内部支架

左右外壳的顶部开口和安装孔不同，选件时可以对照第一排区分方向。第二排的电池托架呈 U 形，电源支架是一块带卡扣的竖板，电路板固定片两端各有一个安装孔。

<p align="center">
  <a href="./doc/image/stl_body.png"><img src="./doc/image/stl_body.png" width="50%" alt="躯干的 7 个 STL 模型，包括左右外壳、躯干底板、电机支架和三个内部固定件"></a>
</p>

| 部位 | STL 文件 |
| --- | --- |
| 左右外壳 | [left_shell.stl](./3D%20Print/left_shell.stl) · [right_shell.stl](./3D%20Print/right_shell.stl) |
| 躯干底板、电机支架 | [trunk_base.stl](./3D%20Print/trunk_base.stl) · [motor_support.stl](./3D%20Print/motor_support.stl) |
| 电池托架、电源支架 | [battery_cradle_25mm.stl](./3D%20Print/battery_cradle_25mm.stl) · [power_support.stl](./3D%20Print/power_support.stl) |
| 电路板固定片 | [banana_pcb_locker.stl](./3D%20Print/banana_pcb_locker.stl) |

### 髋部、腿部与脚掌

文件名中的 `left`、`_l` 表示左侧，`right`、`_r` 表示右侧。脚踝、脚掌和脚底垫各有左右两个模型。髋部连接件只收录了 `hip_l.stl`，目录中没有单独的 `hip_r.stl`。

<p align="center">
  <a href="./doc/image/stl_legs_feet.png"><img src="./doc/image/stl_legs_feet.png" width="50%" alt="腿足的 12 个 STL 模型，依次展示髋部和大腿、腿部连杆和脚踝、左右脚掌与脚底垫"></a>
</p>

| 部位 | STL 文件 |
| --- | --- |
| 左髋部连接件、左右大腿 | [hip_l.stl](./3D%20Print/hip_l.stl) · [left_upper_leg.stl](./3D%20Print/left_upper_leg.stl) · [right_upper_leg.stl](./3D%20Print/right_upper_leg.stl) |
| 大腿加强板、腿部连杆 | [upper_leg_rigidity_plate.stl](./3D%20Print/upper_leg_rigidity_plate.stl) · [leg.stl](./3D%20Print/leg.stl) |
| 左右脚踝、滚轮支架 | [ankle_l.stl](./3D%20Print/ankle_l.stl) · [ankle_r.stl](./3D%20Print/ankle_r.stl) · [roller_blade.stl](./3D%20Print/roller_blade.stl) |
| 左右脚掌 | [foot_left.stl](./3D%20Print/foot_left.stl) · [foot_right.stl](./3D%20Print/foot_right.stl) |
| 左右脚底垫 | [sole_left.stl](./3D%20Print/sole_left.stl) · [sole_right.stl](./3D%20Print/sole_right.stl) |

### 打印排版

下图把零件分为 9 盘。第 01 盘里最高的零件是头部上壳，第 04 盘是眼圈。走路版的脚掌和脚底垫分别在第 05、06 盘，轮滑版的滚轮支架在第 07 盘。第 08、09 盘标有“金属件打样”，选用加工方式时请留意这两组零件。

<p align="center">
  <a href="./doc/image/3D_Print.png"><img src="./doc/image/3D_Print.png" width="50%" alt="Microduck 零件分盘参考图，包含外壳、支架、眼圈、脚底垫和金属打样件"></a>
</p>

同一个模型可能需要制作多件，例如第 07 盘中的两个滚轮支架都对应 `roller_blade.stl`。切片前请按装配位置核对数量。仓库提供 STL 和排版截图，未包含切片工程或打印参数。

## PCB 工程

使用嘉立创 EDA 专业版打开 [Microduck Feetech 工程文件](./PCB_Project/ProPrj_Microduck_Feetech_2026-12-23.eprj2)。工程内的 `Assembly` 和 `Switch` 各有一份原理图和一份 PCB 布局。

| IMU 与电源板 · Assembly | 开关板 · Switch |
| :---: | :---: |
| <a href="./doc/image/IMU%26PWR.png"><img src="./doc/image/IMU%26PWR.png" width="50%" alt="IMU 与电源板，顶部为电源输入，左右两侧是三个舵机接口，底部为调试焊盘"></a> | <a href="./doc/image/Switch.png"><img src="./doc/image/Switch.png" width="50%" alt="细长的开关板，左侧为滑动开关 SW1，右侧可见 P1 焊盘"></a> |
| `Assembly_SCH` · `Assembly_PCB` | `Switch_SCH` · `Switch_PCB` |

### IMU 与电源板

这块板集成了 LSM6DSV16X 六轴惯性测量单元（IMU）、STM32G031 控制器、电源输入保护和飞特舵机 TTL 总线分配电路。按上图方向查看，**右上方的 J1 对应左腿，左侧的 J2 对应右腿**。辨认线束时请以接口丝印为准。

| 丝印 | 图中位置 | 原理图标注 |
| --- | --- | --- |
| `CN1` | 顶部中央 | 电池输入，焊盘旁标有正负极 |
| `J1` | 右上方 | 左腿 |
| `J2` | 左侧 | 右腿 |
| `J3` | 右下方 | 头颈 / Zero |
| `J4` | 底部中央 | SWD / UART 测试焊盘 |

点击下图打开 [IMU 与电源板原理图 PDF](./PCB_Project/IMU%26PWR_v1_1_SCH.pdf)。左侧为电源输入、IMU 和半双工收发电路，中间为逻辑供电与控制器，右侧为总线接口和测试焊盘。

<p align="center">
  <a href="./PCB_Project/IMU%26PWR_v1_1_SCH.pdf"><img src="./doc/image/imu_power_schematic.png" width="50%" alt="IMU 与电源板原理图全页预览"></a>
</p>

> **版本提示**　PDF 文件名标注为 `v1_1`，板上丝印为 `PWR_IMU_v1.1`，原理图标题栏标注为 `V1.0`。制板前请对照 EDA 工程核对版本。

### 开关板

开关板采用窄长布局。上图中带黑色拨杆的器件是滑动开关 `SW1`，旁边是标有正负极的 `P1` 焊盘。核对外壳开口和拨杆位置时可查看 `Switch_PCB`，查看电气连接时请打开 `Switch_SCH`。上面的 PDF 仅包含 IMU 与电源板原理图。

## 主板与扩展板

以下两张图可用于核对板卡外形和接口位置。这两块板的设计文件未包含在上面的 EDA 工程中。

| Radxa ZERO 3W | RPI Robot HAT |
| :---: | :---: |
| <a href="./doc/image/radxa_zero_3w.png"><img src="./doc/image/radxa_zero_3w.png" width="50%" alt="Radxa ZERO 3W 主板外形及规格，图中标注尺寸为 65 mm × 30 mm"></a> | <a href="./doc/image/elec_RPI_Robot_HAT.png"><img src="./doc/image/elec_RPI_Robot_HAT.png" width="50%" alt="RPI Robot HAT 扩展板，展示排针、插座和音频接线端子"></a> |
| 图中标注板卡尺寸为 65 mm × 30 mm，可对照排针和侧边接口预留安装空间。 | 图中可见 `Speak.` 和 `Mics.` 端子，以及多组带编号的插座，便于核对接口方向。 |

## 文件结构

```text
Microduck_hardware/
├── 3D Print/                                      # 29 个 STL 模型
├── PCB_Project/
│   ├── ProPrj_Microduck_Feetech_2026-12-23.eprj2  # 两块板的嘉立创 EDA 工程
│   └── IMU&PWR_v1_1_SCH.pdf                       # IMU 与电源板原理图
├── doc/
│   └── image/                                     # 装配图、零件图、排版图与电路板预览
└── README.md
```

[浏览全部模型](./3D%20Print/) · [打开 PCB 目录](./PCB_Project/) · [浏览全部图片](./doc/image/)
