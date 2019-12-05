&nbsp;&nbsp;&nbsp;&nbsp;  本文介绍telink SIG Mesh的灯端设备如何连接天猫精灵。  
### SIG Mesh灯端的操作
---  
**1. 代码修改**  
&nbsp;&nbsp;&nbsp;&nbsp; 选择 SIG Mesh SDK中8258 mesh例程，修改下面两处。  
* 在vendor/common/mesh_config.h文件中修改宏定义 **MESH_USER_DEFINE_MODE**，详细如下：  
```
#define MESH_USER_DEFINE_MODE 	MESH_SPIRIT_ENABLE
```  
* 在user_ali.c文件中，使能 **con_sec_data[]** 数组的初始化定义。  
```
#if 1 // need to open it to make the init three para enable
    u8 con_sec_data[16]={ 0x04,0x6e,0x68,0x11,0x27,0xed,0xe6,0x70,
			  0x94,0x44,0x18,0xdd,0xb1,0xb1,0x7b,0xdc};
    #else
u8 con_sec_data[16];
    #endif
```  
**2. 编译**  
&nbsp;&nbsp;&nbsp;&nbsp; 必须先clean工程，再build project编译得到bin文件  
  
**3. 固件烧写**  
&nbsp;&nbsp;&nbsp;&nbsp; 先擦除8258 dongle板的512K flash，以避免flash里面有之前程序的遗留信息导致后面失败。再烧写第2步编译的bin文件。

#### 天猫精灵端的操作
---  
1. 在手机上安装天猫精灵的app  
2. 使用天猫精灵app添加天猫精灵，并配置天猫精灵联网  
3. 语音控制天猫精灵添加智能设备。  

    + 语音：“天猫精灵，扫描智能设备”。等天猫精灵扫描到设备时，会有语音提示，是否连接。回答“连接”即可。  
    >注：天猫精灵扫描1分钟，可能会出现扫描不到的情况，再多试一次。  
  
    + 天猫精灵连接8258 mesh灯成功时，8258dongle板上的红色灯LED会闪烁3次。  
    + 语音控制 “开灯”，“关灯”，即可控制8258 dongle板上的绿色LED灯的亮灭。  

