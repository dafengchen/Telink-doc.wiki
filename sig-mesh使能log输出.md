&nbsp;&nbsp;&nbsp;&nbsp;Telink SIG mesh支持的芯片有TLSR8258和TLSR8269，但这两个芯片各自只有1组UART外设可用，而这组UART在代码中预留给了HCI_ACCESS接口（默认使用USB，而非UART）。如客户在评估、调试代码时需要使用log输出，推荐使用gpio模拟uart tx输出的方式，在代码中已经实现了此种功能，需要用户自行打开宏定义。  
&nbsp;&nbsp;&nbsp;&nbsp;本文介绍如何使能gpio模拟uart tx进行log输出的方法。  
### 具体步骤如下：    
---

**1. 设置log输出等级**  
&nbsp;&nbsp;&nbsp;&nbsp; 在/proj_lib/sig_mesh/app_mesh.h文件中，设置 **TL_LOG_SEL_VAL**  宏定义，默认只打印用户级别的log信息，如果想打印所有log输出，则设置为0xFFFFFFFF，具体如下所示：  
```
#define TL_LOG_SEL_VAL	(0xFFFFFFFF)
```
  
**2. 设置GPIO管脚**  
&nbsp;&nbsp;&nbsp;&nbsp; 在app_config_8258.h文件中，宏 **HCI_LOG_FW_EN** 置1使能，宏 **DEBUG_INFO_TX_PIN** 选择使用GPIO，默认为PB2。详细设置如下：  
```
#define HCI_LOG_FW_EN                       1
#if HCI_LOG_FW_EN
#define DEBUG_INFO_TX_PIN                   GPIO_PB2
#define PRINT_DEBUG_INFO                    1
#endif
```  

**3. 设置UART tx波特率**  
&nbsp;&nbsp;&nbsp;&nbsp; 在vendor/common/myprintf.h文件中，宏 **BAUD_USE** 选择需要使用的波特率，建议使用1M的速率。  
```
#define BAUD_USE    SIMU_BAUD_115200
```  
  
**4. 添加log信息**  
&nbsp;&nbsp;&nbsp;&nbsp; 在需要添加log信息的地方，加入下面类似的log输出。  
```
LOG_MSG_INFO(TL_LOG_USER,par,par_len,"the log you want to print:%d", par_len);
```  
  
### log输出效果
---
&nbsp;&nbsp;&nbsp;&nbsp; 选择1款USB转串口工具（TTL电平），配合上位机的串口工具（例如友善串口调试助手），即可进行log打印。  
硬件连线方式如下：  
  
| 8258芯片 | USB转串口  |  
| :------: | :-------: |   
|  VCC     |  VCC      |
| PB2      | TX        |
| GND      | GND       |  

&nbsp;&nbsp;&nbsp;&nbsp; 实际输出效果如下图所示：  
  
![log output](https://github.com/dafengchen/Telink-doc/blob/master/pic/sig%20mesh%E4%BD%BF%E8%83%BDlog%E8%BE%93%E5%87%BA/log%20message.png)  





