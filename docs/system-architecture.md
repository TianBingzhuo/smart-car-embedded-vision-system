# Reading the RT1064 control code

[中文说明](#中文说明) · [Competition task](competition-task.md) · [Team roles](contribution-scope.md)

What happens during one call to `car_move_part()`? The [function body](../firmware/rt1064/project/code/car_move.c#L1094-L1175) has two active checks. The track-following calls in that function are commented out. The [MDK project](../firmware/rt1064/project/mdk/rt1064.uvprojx#L388-L411) names three missing files, `main.c`, `isr.c` and `isr.h`. That leaves the caller, timing and race-day build unknown. The pseudocode below traces individual functions by inspection.

## From a recognition result to a box slot

Read the two checks in order. If sorting changes its step from 4 to 5, placement can begin **in the same call**.

```text
car_move_part()
    if sorting step != 5    call card_sorting_cir_cro()
    if sorting step == 5    call put_card_in_cir_cro()

card_sorting_cir_cro()                         // check each step in sequence
    0   send '1' and advance to 1 on a nonzero label
    1   if sample index == 5, reset index to 0 and advance to 2
        write the current label at the resulting index
    2   sort the five entries and call findMostFrequent
        look up the returned label in six slots and advance to 3
    3   on a miss, store a mapped category in a new slot (starting at 5)
        increment the slot count and request put_in_box
        when the servo completion flag is set
            go to 4 if op_x_er == 300, otherwise go back to 1
    4   send '0', reset recognition fields and set sorting step to 5

put_card_in_cir_cro()                          // separate placement step
    0   send '2' and advance to 1 on a nonzero label
    1   save the label and advance to 2
    2   search slots 0–2 only, falling back to slot 0 on a miss
        while its count is nonzero, request put_out_box and decrement
        advance to 3
    3   send '0', reset placement step to 0 and set put_card_in_str_step to 4
```

Three details affect how to interpret this trace.

- **Samples.** The [UART reader](../firmware/rt1064/project/code/wir_usart.c#L155-L182) advances the index. [Sorting](../firmware/rt1064/project/code/box_logic_code.c#L284-L376) writes the array. [findMostFrequent](../firmware/rt1064/project/code/box_logic_code.c#L46-L72) stops at the first duplicate for each candidate, so a majority vote over five distinct frames cannot be assumed.
- **Slots.** A new slot starts at [index 5](../firmware/rt1064/project/code/box_logic_code.c#L21-L22). For example, label 7 maps to [category 2](../firmware/rt1064/project/code/box_logic_code.c#L120-L127). On an initially empty box, that stores 2 in slot 5, which the [placement search](../firmware/rt1064/project/code/box_logic_code.c#L426-L466) skips. The [servo flag](../firmware/rt1064/project/code/smotor.c#L114-L136) records a command sequence. Physical pickup and release remain unverified.
- **Shared state.** The dispatcher declares the sorting step as `uint8_t` and the sorting module defines it as `int`. The reset in step 4 clears five bytes of an [array of five integers](../firmware/rt1064/project/code/box_logic_code.c#L134-L136). Placement resets its own step and leaves the sorting step at 5. This function shows no transition back to tracking.

See the [OpenART comparison](openart-vision.md) for why the command bytes alone cannot identify the deployed script.

## Track error and wheel targets

[ImageProcess and GetDet](../firmware/rt1064/project/code/camera.c#L1968-L2097) compute an image error. [tr_straight_move and move_transfrom](../firmware/rt1064/project/code/tracking.c#L21-L55) show how a supplied error changes the wheel targets. The second routine takes an argument, so the two blocks can be read separately.

```text
ImageProcess()
    compress frame, reset row data, binarize, filter and trace edges
    if no roadblock flag, search borders again, else set OFFLineBoundary to 5
    handle track elements and filter the route
    choose row 29 for a ring, otherwise the configured lookahead row
    adjust for OFFLine and cap at 49
    weight nearby center positions, retaining the previous estimate on fallback
    vision_error = estimated center - MiddleLine

tr_straight_move(error)
    angle = radians(truncate(error / 38.0 × 90))
    forward = set_speed × cos(angle)
    lateral = set_speed × sin(-angle)
    mix(forward, 0.28 × lateral, 0.75 × lateral) into A, B, C, D
    target speeds 1, 2, 3, 4 = B, C, A, D
```

---

# 中文说明

[赛题背景](competition-task.md) · [团队分工](contribution-scope.md)

调用一次 `car_move_part()`，车会做什么？[函数体](../firmware/rt1064/project/code/car_move.c#L1094-L1175)里只剩两处判断生效，循迹调用都已注释。[MDK 工程](../firmware/rt1064/project/mdk/rt1064.uvprojx#L388-L411)引用的 `main.c`、`isr.c` 和 `isr.h` 缺失，调用位置、调度周期和比赛实装版本都无法确定。下面按现存函数逐段静态阅读。

## 从识别结果到箱位

两次判断顺序执行。若分类步骤从 4 变成 5，**同一次调用内**就可能开始放卡。

```text
car_move_part()
    若分类步骤 != 5    调用 card_sorting_cir_cro()
    若分类步骤 == 5    调用 put_card_in_cir_cro()

card_sorting_cir_cro()                         // 各步依次判断
    0   发送 '1'，识别编号非零时转到 1
    1   若采样下标等于 5，先将下标归零并转到 2
        把当前编号写入此时下标对应的位置
    2   对五个值排序，调用 findMostFrequent
        用返回的编号查找六个箱位，转到 3
    3   若未命中，将映射后的大类编号存入新箱位（从 5 开始）
        箱位计数加一，调用 put_in_box
        若舵机完成标志置位
            op_x_er == 300 时转到 4，否则回到 1
    4   发送 '0'，重置识别字段，将分类步骤置为 5

put_card_in_cir_cro()                          // 单独维护放卡步骤
    0   发送 '2'，识别编号非零时转到 1
    1   保存编号，转到 2
    2   只查箱位 0 至 2，若未命中则选箱位 0
        只要计数非零，就调用 put_out_box 并将计数减一
        转到 3
    3   发送 '0'，放卡步骤归零，另将 put_card_in_str_step 置为 4
```

读这段代码时，有三处细节会影响判断。

- **采样。** [串口接收函数](../firmware/rt1064/project/code/wir_usart.c#L155-L182)推进下标，[分类函数](../firmware/rt1064/project/code/box_logic_code.c#L284-L376)写数组。[findMostFrequent](../firmware/rt1064/project/code/box_logic_code.c#L46-L72)对每个候选只统计到首次重复，不能据此认定程序对五个独立画面做了多数投票。
- **箱位。** 新箱位从[下标 5](../firmware/rt1064/project/code/box_logic_code.c#L21-L22)开始。例如空箱首次收到编号 7，会把[大类 2](../firmware/rt1064/project/code/box_logic_code.c#L120-L127)写在箱位 5，而[放卡查找范围](../firmware/rt1064/project/code/box_logic_code.c#L426-L466)不含这个位置。[舵机完成标志](../firmware/rt1064/project/code/smotor.c#L114-L136)记录了指令序列的执行情况，实物取放结果仍待验证。
- **共享状态。** 调度函数把分类步骤声明为 `uint8_t`，分类模块将它定义为 `int`。步骤 4 对[五个整数的数组](../firmware/rt1064/project/code/box_logic_code.c#L134-L136)仅清零五个字节。放卡结束后，放卡步骤归零，分类步骤仍为 5。此处看不到恢复循迹的跳转。

仅凭这些命令字节还无法确认实车使用的视觉脚本，详见 [OpenART 对照](openart-vision.md)。

## 循迹偏差与四轮目标

[ImageProcess 和 GetDet](../firmware/rt1064/project/code/camera.c#L1968-L2097)计算图像偏差。[tr_straight_move 和 move_transfrom](../firmware/rt1064/project/code/tracking.c#L21-L55)展示输入偏差如何改变轮速目标。后一个模块通过参数接收偏差，两段可以分开读。

```text
ImageProcess()
    压缩图像，重置逐行数据，二值化、滤波、提取边线
    无路障标志时再次搜边，否则将 OFFLineBoundary 设为 5
    处理赛道元素并过滤路线
    遇圆环时选第 29 行，否则取设定的前瞻行
    按 OFFLine 修正前瞻行，上限为 49
    加权计算邻近行的中心位置，最后的回退分支沿用上次估计
    vision_error = 估计中心 - MiddleLine

tr_straight_move(偏差)
    角度 = 转弧度(向零取整(偏差 / 38.0 × 90))
    前向量 = set_speed × cos(角度)
    横向量 = set_speed × sin(-角度)
    将 (前向量, 0.28 × 横向量, 0.75 × 横向量) 混合为 A、B、C、D
    轮速目标 1、2、3、4 依次取 B、C、A、D
```
