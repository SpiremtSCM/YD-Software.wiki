## Hardware and Software
1. Water Meter
<img src="https://github.com/SpiremtSCM/YD-Software/raw/main/images/Wireless%20Water%20Meter.JPG" width="500">

2. IR (Infrared) Tool with USB Cable
<img src="https://github.com/SpiremtSCM/YD-Software/raw/main/images/IR%20Tool%20with%20USB%20Cable.JPG" width="500">

3. Computer
4. [Download YD Software](https://github.com/SpiremtSCM/YD-Software/raw/main/YD_English.exe)

## Read Historical Data
### 1. Set Up
1. Connect IR tool to computer through USB and pair IR tool with meter. Make sure the infrared LEDs are aligned. 
<img src="https://github.com/SpiremtSCM/YD-Software/raw/main/images/Water%20Meter%20with%20IR%20Tool.JPG" width="500">

2. Open YD.exe.

3. Open COM port.
<img src="https://github.com/SpiremtSCM/YD-Software/blob/main/images/COM_port_eng_20.png">

### 2. Wake Up IR Communication
1. Go to Special tab.
2. Click on Wake button. The software will send out a series of 5 to wake up meter. Wait until clock symbol shows up on meter display. Try again if failed to wake up on first try.
<img src="https://github.com/SpiremtSCM/YD-Software/blob/main/images/Wake_meter_eng_20.png">

<img src="https://github.com/SpiremtSCM/YD-Software/raw/main/images/Meter%20Display.JPG" width="500">

### 3. Read Historical data
1. Go to Read tab.
2. Click on ReadByF. Wait until meter data show up in software.
<img src="https://github.com/SpiremtSCM/YD-Software/blob/main/images/Read_meter_and_EEprom.png">

3. Go to Read EEprom tab. 


* To read monthly data, click on readmonthly(24). Readings on the first days of the last 24 months will start showing up below. The starting date can be set by the date selector on the right. 
* To read daily data, click on readdaily(2Y). Daily readings of the last 2 years will start showing up below. The starting date can be set by the date selector on the right. 
* To read data on specific date, click on read daily. Reading on that date will show up below. The date can be set by the date selector on the right. 
* To stop readings generating below, click on stop. 
* To clear the data below, click on clearTable.
* To export an Excel file of the data below, click on export. The file will be located under the same folder where the software root folder (YD_English) is.

<img src="https://github.com/SpiremtSCM/YD-Software/blob/main/images/Historical_Data.png">
<img src="https://github.com/SpiremtSCM/YD-Software/blob/main/images/Report_Location.png">

4. Close software and disconnect IR tool. The IR communication on meter will turn off automatically after a while to save battery.