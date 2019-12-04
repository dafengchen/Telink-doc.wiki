&emsp;&emsp;在[Telink wiki](http://wiki.telink-semi.cn/)中提供了[Telink IDE](http://wiki.telink-semi.cn/dokuwiki/doku.php?id=menu:tools:ide_quick_start)和[Telink BDT](http://wiki.telink-semi.cn/dokuwiki/doku.php?id=menu:tools:telink_bdt)的下载，用户可以在Telink IDE中进行代码编辑、编译生成固件，而固件下载、调试则需使用BDT工具。有些用户会觉得这样操作比较麻烦，本文就介绍如何在Telink IDE中下载固件到目标板中。但代码调试仍需使用BDT工具。  
&emsp;&emsp;本文以[SIG Mesh](http://wiki.telink-semi.cn/telink_shenzhen/SIG_mesh/sig_mesh_sdk.7z)的SDK(SIG_MESH_Release_V3.0.1)进行演示，具体步骤如下：  
  
**1. 更改post-build的命令**  
&emsp;&emsp;右击工程名“SIG_MESH_Release_V3.0.1”，选择“Properties”打开属性页面，如下图所示：  
![modify post-build cmd](https://github.com/dafengchen/Telink-doc/blob/master/pic/%E5%9C%A8Telink%20IDE%E4%B8%AD%E7%9B%B4%E6%8E%A5%E4%B8%8B%E8%BD%BDbin%E6%96%87%E4%BB%B6%E8%87%B3%E7%9B%AE%E6%A0%87%E6%9D%BF/change%20post-build%20cmd.png)  
Pre-build Command:表示在编译固件之前需要执行的命令，即执行 **“getver.sh”** 脚本。第2步中需要修改这个脚本文件。
```
"${workspace_loc:/${ProjName}}/getver.sh"
```  
  
Post-build Command修改后如下（最后是两个ProjName）:表示在编译固件之后需要执行的命令，即执行 **“tl_check_fw.sh”** 脚本。
```
"${workspace_loc:/${ProjName}}/tl_check_fw.sh"   ${ProjName}   ${ProjName}
```  
  
  
**2. 添加activate目标板的指令**  
&emsp;&emsp;825x芯片在下载固件之前需要先进行activate，因此必须把activate指令加入到pre-build指令中。在SDK的目录中找到 **getver.sh** 文件，添加如下内容
```
echo "try to activate dut..."  
D:/work/Telink/tools/BDT/config/Cmd_download_tool.exe 1 8258 ac   
echo "**************** end of pre build ******************"  
```  
>注意:
> * Cmd_download_tool.exe是在BDT工具的目录内；
> * 使用绝对路径，目录分割符必须使用 “\/”
> * 8258是目标板的芯片型号，可更改为其他芯片型号  
  
&emsp;&emsp;点击“project” --> “build project” 进行代码编译。代码开始编译之前在Console窗口可以看到在getver.sh添加内容的log信息：  
![activate dut](https://github.com/dafengchen/Telink-doc/blob/master/pic/%E5%9C%A8Telink%20IDE%E4%B8%AD%E7%9B%B4%E6%8E%A5%E4%B8%8B%E8%BD%BDbin%E6%96%87%E4%BB%B6%E8%87%B3%E7%9B%AE%E6%A0%87%E6%9D%BF/console%20log.png)    
&emsp;&emsp;生成固件bin文件会有两个，是一模一样的，如下图所示：  
![bin](https://github.com/dafengchen/Telink-doc/blob/master/pic/%E5%9C%A8Telink%20IDE%E4%B8%AD%E7%9B%B4%E6%8E%A5%E4%B8%8B%E8%BD%BDbin%E6%96%87%E4%BB%B6%E8%87%B3%E7%9B%AE%E6%A0%87%E6%9D%BF/bin.png)  
  
**3. 固件烧写**  
&emsp;&emsp;方法一：右击SDK的工程名，选择 **“Telink Loader”** --> **“Download binary”** 进行固件下载。  
&emsp;&emsp;方法二：点击工具栏的⚡图标  
&emsp;&emsp;固件烧写到目标板的log信息如下图所示:  
![bin download log](https://github.com/dafengchen/Telink-doc/blob/master/pic/%E5%9C%A8Telink%20IDE%E4%B8%AD%E7%9B%B4%E6%8E%A5%E4%B8%8B%E8%BD%BDbin%E6%96%87%E4%BB%B6%E8%87%B3%E7%9B%AE%E6%A0%87%E6%9D%BF/bin%20download%20log.png)  

