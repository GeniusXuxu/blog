[\[防抖\]DebounceOutput8CH](https://mp.weixin.qq.com/s/ckGPOysSx1HRVX6D-trYpQ)
============================================================================

共 3896 字阅读需 8 分钟

在工业现场，你是否遇到过这些问题？

*   温度显示一直在 ±0.5℃ 跳动，HMI 曲线像“心电图”？
*   液位信号微小波动，导致水泵频繁启停

其实，一个简单却强大的功能块，就能轻松解决  `"DebounceOutput_8CH"`

✔️它是做什么的⬇️⬇️⬇️
--------------

`"DebounceOutput_8CH"`是一个**多通道信号“防抖”功能块**，核心逻辑非常简单：

**只有当输入信号的变化量 ≥ 设定的“最小阶跃值”时，才更新输出；否则，保持原值不变。**

举个例子：

*   设定最小阶跃值 `TC = 1.0`
*   当前输出 = 100.0
*   输入 = 100.2 → 变化仅 0.2 < 1.0 → **输出仍为 100.2**
*   输入 = 102.3 → 变化 2.3 ≥ 1.0 → **输出更新为 102.3**

✔️为什么需要⬇️⬇️⬇️
-------------

在工业环境中，传感器信号总会有噪声、干扰或物理波动。如果直接使用原始信号：

*   控制逻辑会误判
*   执行机构（如阀门、电机）频繁动作，寿命缩短
*   采集数据冗余，历史库爆炸式增长
*   报警系统误报频发

而`"DebounceOutput_8CH"`就像一个“守门员”，**过滤掉无意义的小波动，只放行显著变化**。

✔️功能亮点⬇️⬇️⬇️
------------

*   **8 路独立通道**
    
    ：支持同时处理 8 个模拟量信号（温度、压力、液位等）
    
*   **每路可设不同阈值**
    
    ：高温区用大阈值，精密区用小阈值，灵活适配
    
*   **上电自动初始化**
    
    ：首次扫描即对齐输入，避免启动跳变
    
*   **输出为原始值**
    
    ：不是量化值！变化达标后直接输出当前真实输入（如 23.7℃，不是 24℃）
    

### ✔️不适合的场景⬇️⬇️⬇️

*   **高速动态信号**（如振动监测、高速计数采集），它会引入滞后；
    --------------------------------
    
*   **闭环控制内环慎用**，建议仅用于监控、报警、设定值传递等非关键回路；
    ------------------------------------
    

****需要精确跟踪微小变化的场合；****

**`✔️代码如下(8通道)⬇️⬇️⬇️`**

![](https://mmbiz.qpic.cn/sz_mmbiz_png/kF0sq7QlMrYYahZDEpTJCvjSw9Md9uExyOMGlprU8Dd2GLdPTKwW2vzAIxLSdhBeyZicQ1NI77iclPM3PznrvsKg/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=0)

```
VAR
	FirstSan: BOOL := TRUE;
END_VAR
VAR_INPUT
	Value_In1: REAL;
	// Threshold_Change
	TC1: REAL;
	Value_In2: REAL;
	TC2: REAL;
	Value_In3: REAL;
	TC3: REAL;
	Value_In4: REAL;
	TC4: REAL;
	Value_In5: REAL;
	TC5: REAL;
	Value_In6: REAL;
	TC6: REAL;
	Value_In7: REAL;
	TC7: REAL;
	Value_In8: REAL;
	TC8: REAL;
END_VAR


VAR_OUTPUT
	Value_Out1: REAL;
	Value_Out2: REAL;
	Value_Out3: REAL;
	Value_Out4: REAL;
	Value_Out5: REAL;
	Value_Out6: REAL;
	Value_Out7: REAL;
	Value_Out8: REAL;
END_VAR
VAR
	Previous_Value1: REAL;
	Previous_Value2: REAL;
	Previous_Value3: REAL;
	Previous_Value4: REAL;
	Previous_Value5: REAL;
	Previous_Value6: REAL;
	Previous_Value7: REAL;
	Previous_Value8: REAL;
END_VAR




IF FirstSan THEN
    Previous_Value1 := Value_In1;
    Value_Out1 := Value_In1;
    Previous_Value2 := Value_In2;
    Value_Out2 := Value_In2;
    Previous_Value3 := Value_In3;
    Value_Out3 := Value_In3;
    Previous_Value4 := Value_In4;
    Value_Out4 := Value_In4;
    Previous_Value5 := Value_In5;
    Value_Out5 := Value_In5;
    Previous_Value6 := Value_In6;
    Value_Out6 := Value_In6;	
    Previous_Value7 := Value_In7;
    Value_Out7 := Value_In7;
    Previous_Value8 := Value_In8;
    Value_Out8 := Value_In8;
    FirstSan := FALSE;
ELSE
//1 
IF ABS(Value_In1 - Previous_Value1) < TC1
THEN
    Value_Out1 := Previous_Value1;
ELSE
    Value_Out1 := Value_In1;
    Previous_Value1 := Value_In1;
END_IF;
//2 
IF ABS(Value_In2 - Previous_Value2) < TC2
THEN
    Value_Out2 := Previous_Value2;
ELSE
    Value_Out2 := Value_In2;
    Previous_Value2 := Value_In2;
END_IF;


//3
IF ABS(Value_In3 - Previous_Value3) < TC3
THEN
    Value_Out3 := Previous_Value3;
ELSE
    Value_Out3 := Value_In3;
    Previous_Value3 := Value_In3;
END_IF;


//4 
IF ABS(Value_In4 - Previous_Value4) < TC4
THEN
    Value_Out4 := Previous_Value4;
ELSE
    Value_Out4 := Value_In4;
    Previous_Value4 := Value_In4;
END_IF;


//5
IF ABS(Value_In5 - Previous_Value5) < TC5
THEN
    Value_Out5 := Previous_Value5;
ELSE
    Value_Out5 := Value_In5;
    Previous_Value5 := Value_In5;
END_IF;


//6 
IF ABS(Value_In6 - Previous_Value6) < TC6
THEN
    Value_Out6 := Previous_Value6;
ELSE
    Value_Out6 := Value_In6;
    Previous_Value6 := Value_In6;
END_IF;


//7 
IF ABS(Value_In7 - Previous_Value7) < TC7
THEN
    Value_Out7 := Previous_Value7;
ELSE
    Value_Out7 := Value_In7;
    Previous_Value7 := Value_In7;
END_IF;


//8 
IF ABS(Value_In8 - Previous_Value8) < TC8
THEN
    Value_Out8 := Previous_Value8;
ELSE
    Value_Out8 := Value_In8;
    Previous_Value8 := Value_In8;
END_IF;
END_IF;
```

**`✔️代码如下(1通道)⬇️⬇️⬇️`**

```
VAR
	FirstSan: BOOL := TRUE;
END_VAR
VAR_INPUT
	Value_In1: REAL;
	// Threshold_Change
	TC1: REAL;
END_VAR
VAR_OUTPUT
	Value_Out1: REAL;
END_VAR
VAR
	Previous_Value1: REAL;
END_VAR


IF FirstSan THEN
    Previous_Value1 := Value_In1;
    Value_Out1 := Value_In1;
    FirstSan := FALSE;
ELSE
//1 
    IF ABS(Value_In1 - Previous_Value1) < TC1
    THEN
        Value_Out1 := Previous_Value1;
    ELSE
        Value_Out1 := Value_In1;
        Previous_Value1 := Value_In1;
    END_IF;
END_IF;
```

在追求“稳定可靠”的工业系统中，**少即是多。一个小小的防抖逻辑，往往比复杂的算法更能提升系统鲁棒性。**

\>由 \[Circle 阅读助手\](https://circlereader.com) 生成