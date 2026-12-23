# Smart Car Vision Platform

> **许可证变更 · MITNC-1.0**　从本版起，维护者在指定硬件与复盘文档中的原创文字由 Apache-2.0 调整为 MITNC-1.0。本次变更不含PCB、固件、代码片段、模型、队友成果、参考电路和厂商文件。 [许可全文](LICENSES/LicenseRef-MITNC-1.0.txt) · [范围清单](LICENSE_SCOPE.md)
>
> **Licence change · MITNC-1.0**  This release changes the licence from Apache-2.0 to MITNC-1.0 for the maintainer’s own text in the listed hardware and review documents. This change excludes PCB designs, firmware, code snippets, models, teammates’ work, reference circuits and vendor files. [Licence](LICENSES/LicenseRef-MITNC-1.0.txt) · [Scope](LICENSE_SCOPE.md)

Start with two boards from our competition car. I designed the RT1064 mainboard and dual DRV8701E motor driver using Seekfree reference circuits, selected components, soldered the boards and helped bring them up. My teammates handled firmware, vision and mechanics. We won **Second Prize at the regional round** of the 19th National Undergraduate Smart Car Competition, Vision Group.

[Original boards and the Astra A1 comparison](docs/pcb-review-2026-10.md) · [Control pseudocode](docs/system-architecture.md) · [OpenART protocol discrepancies](docs/openart-vision.md) · [中文说明](#中文说明)

![RT1064 mainboard v2 PCB layout](hardware/pcb/PCB_main-board-v2_2026-05-22.png)

*RT1064 mainboard v2, preserved PCB export. The exact revision fitted to the competition car remains unconfirmed.*

In October 2026, Astra generated a separate KiCad A1 design. The [review](docs/pcb-review-2026-10.md) compares component placement, hand-soldering access and assembly constraints. A1 remains unbuilt. The original EasyEDA Pro projects, imported copies and native KiCad designs were checked under different rules, so their violation counts cannot rank the boards’ electrical performance.

## Competition Task

The car starts from the designated area and uses the track as a ground-guidance map. It must find target boards placed beside the track or stacked around ring/cross-loop areas, identify their category, and move them to the corresponding placement zones.

The track camera and encoder/IMU feedback guide the four mecanum wheels. OpenART handles detection and classification. The RT1064 uses the recognition result to coordinate the storage box, servos and electromagnets for pickup and placement.

See [docs/competition-task.md](docs/competition-task.md) for the 19th Vision Group context and its mapping to this repository.

## System Overview

```mermaid
flowchart LR
  Track["Track camera"] --> RT["RT1064 main firmware"]
  OpenART["OpenART recognition"] --> RT
  Encoder["Wheel encoders"] --> RT
  IMU["IMU660RA"] --> RT
  RT --> Motion["Four-wheel motion"]
  RT --> Handling["Servos / electromagnets / storage box"]
  RT --> Debug["Wireless serial / image debug"]
  PCB["Custom power, interface and driver PCBs"] --> RT
```

## Repository Map

| Path | Contents |
|---|---|
| `firmware/rt1064/project/code/` | Main control modules for motion, tracking, mission state, encoders, motors, servos, IMU, UART, filtering, card/box logic, and debugging. |
| `firmware/openart/` | OpenART runtime and deployment scripts plus label files. The Python files target the vision modules. |
| `hardware/pcb/` | EasyEDA Pro projects and schematic/PCB exports for the competition-stage boards. |
| `hardware/imu/` | IMU660RA configuration and tuning notes. |
| `docs/bringup-log.md` | A chronology of PID tuning, path tracking, OpenART integration, ring logic, servo behavior, and board bring-up. |
| `docs/openart-vision.md` | Comparison of the recorded command map, scripts and UART payloads. The deployed pairing remains unconfirmed. |
| `docs/hardware.md` | Board interfaces and electrical notes. |
| `docs/system-architecture.md` | Track error, wheel targets and card handling, with links to the C functions. |
| `docs/contribution-scope.md` | Team roles and reuse notes. |

## Firmware and hardware notes

The archive contains RT1064 application modules. The [MDK project](firmware/rt1064/project/mdk/rt1064.uvprojx#L388-L411) references `user/src/main.c`, `user/src/isr.c` and `user/inc/isr.h` that are missing here. That leaves the main loop and interrupt schedule unconfirmed. A rebuild also needs matching board support, startup files, compiler settings and peripheral libraries.

The PCB files are design snapshots from the competition iteration. They are useful for reviewing power distribution, connectors, interfaces, and driver-board evolution, but they should receive a fresh electrical-rule, footprint, connector-label, and manufacturing review before another fabrication run.

![Driver board](hardware/pcb/PCB_driver-board_2026-05-22.png)

## Team

The vehicle and competition result were produced by the full team.

| Member | Main contribution |
|---|---|
| 戴哲维 | Main program and RT1064 vehicle-control firmware. |
| 葛洪飞 | Main program and RT1064 vehicle-control firmware. |
| 黄得时 | Mechanical structure and mechanism work. |
| 么林坤 | Vision system and OpenART recognition work. |
| 田秉卓 | PCB design, soldering, board iteration, and hardware bring-up support; maintains this repository. |

## Maintenance and contributions

This competition project is archived. The maintainer has limited time and may use AI tools to update the notes or refactor the maintainer’s own code. Corrections, protocol clarifications and hardware reviews are welcome as pull requests and will be reviewed as time permits. Distinguish unbuilt designs from tested boards and retain team and vendor credits. There is no fixed review or release schedule, and not every pull request can be merged.

## License And Reuse

This is a mixed-authorship team project. The root Apache-2.0 license applies only to material whose author has granted that license. Firmware, vision code, mechanical work, and PCB artifacts retain their respective authorship. See [LICENSE_SCOPE.md](LICENSE_SCOPE.md) and [NOTICE](NOTICE).

---

# 中文说明

先看车上的两块板。我参考逐飞电路，完成 RT1064 主板和双 DRV8701E 电机驱动板的选型、原理图与 PCB 设计、焊接，并参与板级调试。队友负责主程序、视觉与机械结构。我们在第十九届全国大学生智能汽车竞赛视觉组获**区域赛二等奖**。

[主板 v2](hardware/pcb/PCB_main-board-v2_2026-05-22.png) · [电机驱动板](hardware/pcb/PCB_driver-board_2026-05-22.png) · [控制流程伪代码](docs/system-architecture.md) · [OpenART 串口记录与脚本差异](docs/openart-vision.md)

2026 年 10 月，Astra 用 KiCad 画了另一套 A1 候选板。我把两套设计放在一起，[比较元件布局、手焊空间与贴片装配条件](docs/pcb-review-2026-10.md)。A1 尚未制板实测，现存的主板 v2 导出也未确认与比赛实装版本完全一致。嘉立创 EDA 专业版原工程、转换副本与 KiCad 原生设计使用的检查规则有差异，不能凭违规项数量判断谁的电气性能更好。

## 赛题任务

车辆从指定区域出发，以赛道作为地面引导，在赛道旁和圆环/十字区域寻找散落或堆叠的目标板，识别类别后搬运到对应放置区。

赛道摄像头、编码器与 IMU 为四麦轮底盘提供循迹和运动反馈。OpenART 负责目标检测与分类，RT1064 根据识别结果协调分类箱、舵机和电磁铁，完成取放。

详细背景见 [docs/competition-task.md](docs/competition-task.md)。

## 系统结构

```mermaid
flowchart LR
  Track["赛道摄像头"] --> RT["RT1064 主程序"]
  OpenART["OpenART 识别"] --> RT
  Encoder["轮速编码器"] --> RT
  IMU["IMU660RA"] --> RT
  RT --> Motion["四轮运动"]
  RT --> Handling["舵机 / 电磁铁 / 分类箱"]
  RT --> Debug["无线串口 / 图像调试"]
  PCB["自制电源、接口和驱动板"] --> RT
```

## 仓库结构

| 路径 | 内容 |
|---|---|
| `firmware/rt1064/project/code/` | 运动、循迹、任务状态、编码器、电机、舵机、IMU、串口、滤波、卡片/分类箱和调试模块。 |
| `firmware/openart/` | OpenART 运行与部署脚本、标签文件。这些 Python 文件面向视觉模块。 |
| `hardware/pcb/` | 竞赛阶段的嘉立创 EDA Pro 工程、原理图和 PCB 导出。 |
| `hardware/imu/` | IMU660RA 配置和调参记录。 |
| `docs/bringup-log.md` | PID、循迹、OpenART、圆环逻辑、舵机和板级调试时间线。 |
| `docs/openart-vision.md` | 原始命令表、脚本与串口载荷的差异。实车部署配对待核。 |
| `docs/hardware.md` | 板卡接口和电气说明。 |
| `docs/system-architecture.md` | 循迹偏差、轮速目标与卡片取放，附 C 函数定位。 |
| `docs/contribution-scope.md` | 团队分工与复用说明。 |

## 固件与 PCB 说明

仓库保留了 RT1064 应用模块。[MDK 工程](firmware/rt1064/project/mdk/rt1064.uvprojx#L388-L411)引用的 `user/src/main.c`、`user/src/isr.c` 和 `user/inc/isr.h` 均缺失，无法确认主循环与中断调度。重新编译还需要与原开发板匹配的板级支持包、启动文件、编译器配置和外设库。

PCB 文件记录了竞赛阶段的设计迭代。它们可以用于复盘配电、接口和驱动板演变，但再次打样前仍应重新执行电气规则、封装、连接器标注和可制造性检查。

## 团队分工

整车和竞赛成绩由团队共同完成。

| 成员 | 主要贡献 |
|---|---|
| 戴哲维 | 主程序与 RT1064 整车控制固件。 |
| 葛洪飞 | 主程序与 RT1064 整车控制固件。 |
| 黄得时 | 机械结构与机构相关工作。 |
| 么林坤 | 视觉系统与 OpenART 识别。 |
| 田秉卓 | PCB 设计、焊接、板级迭代和硬件联调支持；维护本仓库。 |

## 维护与贡献

这是竞赛项目存档。维护者个人时间有限，按需借助 AI 工具整理资料或重构自有代码。欢迎提交勘误、协议说明和硬件复核 PR，维护者会尽量审阅，酌情采纳。请区分未制板设计与实测硬件，保留队友及厂商署名。回复和发布没有固定时间，也无法保证每个 PR 都会合并。

## 许可与复用

这是多人署名的团队项目。根目录 Apache-2.0 只适用于作者确实授予该许可的材料；固件、视觉代码、机械工作和 PCB 文件分别保留对应作者的权利。详见 [LICENSE_SCOPE.md](LICENSE_SCOPE.md) 和 [NOTICE](NOTICE)。
