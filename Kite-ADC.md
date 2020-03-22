
### FAQ  
---
#### 1. 在程序中ADC的参考电压设置为1.2V，但是需要采集3.3V的电压，此1.2V的设置是否正确？  
&nbsp;&nbsp;&nbsp;&nbsp; 答：在ADC设置中，参考电压为1.2V，scale为1/4，则理论上可测量范围可达到 0 - 4.8V(GND为Negative input)，或 -4.8V -- +4.8V（gpio为Negative input），但电压上限实际上受限于VCC。如kite datasheet描述如下：  
![adc](https://github.com/dafengchen/Telink-doc/blob/master/pic/kite%20adc/adc.jpg)  

#### 2. ADC的参考电压能否设置使用ADC_VREF_VBAT_N？  
&nbsp;&nbsp;&nbsp;&nbsp; 答：不能。虽然在程序中有此选项，但在datasheet的register table中，明确仅支持0.6， 0.9和1.2V，没有其他的选项。  
![adc register](https://github.com/dafengchen/Telink-doc/blob/master/pic/kite%20adc/adc%20register.png)  

#### 3. ADC是否支持外部参考电压？  
&nbsp;&nbsp;&nbsp;&nbsp; 答：不支持。  

#### 4. ADC的采样精度是多少？  
&nbsp;&nbsp;&nbsp;&nbsp; 答：目前ADC的采样精度在+-20mv左右。在新版芯片中增加了ADC校准，采样精度可达 +-10 mv以内。  

### 参考文档  
---  
* [kite datasheet](http://wiki.telink-semi.cn/doc/ds/DS_TLSR8258-E_Datasheet%20for%20Telink%20BLE%20IEEE802.15.4%20Multi-Standard%20Wireless%20SoC%20TLSR8258.pdf) 的ADC章节  
* kite handbook 的“低电压检测”章节  
