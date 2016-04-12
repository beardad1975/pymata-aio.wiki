**_FirmataPlus_** 是StandardFirmata一個自訂的強化版本，包含在pymata-aio的套件中。
支援以下功能：

1. HC-SR04 超音波距離感測器
1. 旋轉編碼器(Rotary Encoder)
1. 支援步進馬達
1. 產生壓電式蜂鳴器音調


It is distributed as a zip file. If you downloaded the pyamta_aio distribution from Github and extracted the files, you will find a libraries.zip file in the FirmataPlus directory. You can also directly download it [here](https://github.com/MrYsLab/pymata-aio/blob/master/FirmataPlus/libraries.zip). Click on the "view raw" button to download.

Open the Arduino IDE and select File/Preferences to determine your _sketchbook_ location. 

![](https://github.com/MrYsLab/pymata-aio/blob/master/documentation/images/arduinoSketchDir.png)

Close the Arduino IDE and extract the libraries.zip file into the sketchbook location directory.

Re-open the Arduino IDE, select File/Examples/FirmataPlus/FiramataPlus and upload to your Arduino.

![standardfirmata](https://mryslab.github.io/pymata-aio/documentation/images/firmataplus.png)