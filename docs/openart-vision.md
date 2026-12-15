# OpenART vision notes

Which board ran classification? The [original deployment note](../firmware/openart/README.zh-CN.txt) says “upper”, but the classification code lives in a file named `art_down.py`. The archived files alone cannot establish which scripts, models and controller build ran together on the car. The discrepancies below describe the files. They do not establish a fault on the competition vehicle.

么林坤 led the vision work. The Python scripts target OpenART hardware. The original files remain unchanged.

## Command map and deployment

| Task | Original note | Archived source |
|---|---|---|
| Standby | Send 0 before switching modes | [Main controller](../firmware/rt1064/project/code/box_logic_code.c#L223) writes the character `'0'`. The note does not specify the byte encoding. |
| Card, letter and number classification | Upper module, commands 1, 2 and 3 | [art_down.py](../firmware/openart/art_down.py#L165-L299) compares received bytes with `0x01`, `0x02` and `0x03`. [down/main.py](../firmware/openart/down/main.py) has identical contents. |
| Target detection | Lower module, command 4 | [art_up.py](../firmware/openart/art_up.py#L102-L131) checks for `0x04` and calls `tf.detect`. |
| Installation | Rename the chosen script to `main.py` on its SD card. The marked card holds the detection model. | The [down folder](../firmware/openart/down/) contains labels, a configuration file and a loader. Trained model files are absent. File names alone do not establish physical mounting positions. |

## What travels over UART?

- **Command bytes.** [box_logic_code.c](../firmware/rt1064/project/code/box_logic_code.c#L144) writes `'1'` (ASCII `0x31`) to `UART_INDEX_2`. [art_down.py](../firmware/openart/art_down.py#L133-L165) reads the available bytes and compares the whole result to a single byte, `0x01`. These values differ even when a read returns exactly one byte.
- **Classification reply.** [art_down.py](../firmware/openart/art_down.py#L126-L131) puts one result byte between `0x7A` and `0x77`. The [UART 2 parser](../firmware/rt1064/project/code/wir_usart.c#L148-L182) assigns the first payload byte to `op_reg_mode` and the second to `op_reg_num`. A one-byte payload would leave the latter unset for this frame.
- **Detection reply.** [art_up.py](../firmware/openart/art_up.py#L50-L61) sends two values, the absolute X and Y offsets, between the same delimiters. The [UART 4 parser](../firmware/rt1064/project/code/wir_usart.c#L74-L125) reads two coordinate fields. Matching field counts alone cannot confirm the wiring or interpretation.

A definitive mapping would require the RT1064 build, UART wiring, the two SD-card images and a byte trace from the same run. Until then, treat the original commands as historical notes.

---

# OpenART 视觉笔记

哪块板负责分类？[原始部署说明](../firmware/openart/README.zh-CN.txt)写的是上位板，实际分类逻辑却出现在名为 `art_down.py` 的文件里。仅凭存档无法确认比赛时同车使用的脚本、模型和主控版本，也无法据此断言实车发生过通信故障。

视觉部分主要由么林坤负责。Python 脚本面向 OpenART 硬件，仓库保留了原始文件。

## 命令与部署记录

| 任务 | 原始说明 | 存档源码 |
|---|---|---|
| 待机 | 切换功能前先发 0 | [主控](../firmware/rt1064/project/code/box_logic_code.c#L223)写入字符 `'0'`。说明未注明字节编码。 |
| 卡片、字母和数字分类 | 上位板，命令 1、2、3 | [art_down.py](../firmware/openart/art_down.py#L165-L299)分别比较 `0x01`、`0x02`、`0x03`。[down/main.py](../firmware/openart/down/main.py)与它逐字节相同。 |
| 目标检测 | 下位板，命令 4 | [art_up.py](../firmware/openart/art_up.py#L102-L131)判断 `0x04`，调用 `tf.detect`。 |
| 安装 | 脚本在对应 SD 卡上改名为 `main.py`，做了标记的卡用于目标检测 | [down 目录](../firmware/openart/down/)保留了标签、配置表和加载脚本。仓库缺少训练好的模型文件，文件名也不足以推断实际安装位置。 |

## 串口里传了什么？

- **命令字节。** [box_logic_code.c](../firmware/rt1064/project/code/box_logic_code.c#L144)向 `UART_INDEX_2` 写入字符 `'1'`，即 ASCII `0x31`。[art_down.py](../firmware/openart/art_down.py#L133-L165)读出当前可用字节，把整段结果与单字节 `0x01` 比较。即使这次只收到一个字节，这两个值也不同。
- **分类回帧。** [art_down.py](../firmware/openart/art_down.py#L126-L131)在 `0x7A` 与 `0x77` 之间放一个结果字节。[主控 UART 2 接收逻辑](../firmware/rt1064/project/code/wir_usart.c#L148-L182)把第一字节写入 `op_reg_mode`，第二字节写入 `op_reg_num`。若只收到一个载荷字节，这一帧就无法更新后者。
- **检测回帧。** [art_up.py](../firmware/openart/art_up.py#L50-L61)在相同的帧头和帧尾之间发送 X、Y 两个偏差的绝对值。[主控 UART 4 接收逻辑](../firmware/rt1064/project/code/wir_usart.c#L74-L125)读取两个坐标字段。字段数量相同仍不足以确认实车接线和数值含义。

要确定最终配对，还需要同一次运行的 RT1064 固件版本、UART 接线、两张 SD 卡内容和原始通信记录。当前保留原始命令表作历史参考。
