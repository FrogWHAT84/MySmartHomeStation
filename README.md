## MySmartHomeStation
An e-paper home station with temperature and humidity sensors on board. The idea is to it to be smart home station for information, and to work through esp home (so basically you can put there anything)
<img width="1057" height="644" alt="Screenshot_81a" src="https://github.com/user-attachments/assets/90afb88e-8e7d-4942-91cd-71cf9c28b0d7" />
<img width="340" height="500" alt="Screenshot_88" src="https://github.com/user-attachments/assets/a2569e18-2cab-4b2b-ad0f-7dfdefbe014a" />
<img width="1592" height="771" alt="Screenshot_79" src="https://github.com/user-attachments/assets/f5247564-97e8-462c-ab63-51463018842e" />
There is also an GPIO expansion, so you can add more sensors for smart home, for example VOC/CO2 sensors.

##  Features
#E-Ink screeen
#temperature and humidity sensor
#Light meter based on photoresistor
#GPIO Expansion pins

##  Firmware
Just assemble what you want in ESPhome in HomeAssistant

## Story
I have seen some amount of videos where people praise such a typo smart screens for smart home. I also heve smart home, so i thought of making something like this. I wanted something samll, for the shelf in my room. Also, i wanted it to have temp and humidity measurments. So i had to choose the parts... I found small display, to it to not die in few hours, i have chosen my beloved esp 32 c6 n8 with thread/zigbee support, and i added pins for the expansion. The hardest part of it all was chosing the right display, because e-ink displays are expensive😅. Because i have already made a few PCB's, i havent ran i any big technical issue, except of wondering how to cnnect the display.   

##  BOM
| Part | Qty | Unit | Total |
| :--- | :---: | :---: | :---: |
| ESP32-C6-DEV-KIT-N8-M | 1 | $9.00 | **$9.00** |
| e-Paper E-Ink 2.9" 296x128 - Waveshare 12956 | 1 | $15.00 | **$15.00** |
| SHT30 | 1 | $2.50 | **$2.50** |
| Photoresistor | 1 | $0.10 | **$0.10** |
| Resistors | 5 | $0.10 | **$0.50** |
| **Total** | | | **$27.10** |
