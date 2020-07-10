# Overview
You can optionally attach an OLED display to monitor the status of RaSCSI. This can be especially useful when running "headless" (without a monitor). The RaSCSI board (akuker version) has the I2C bus available on a header, as well as 3.3v power and ground. 

Currently the following OLEDs are supported:
* MakerFocus 128x32 OLED: https://www.amazon.com/MakerFocus-Display-SSD1306-3-3V-5V-Arduino/dp/B079BN2J8V

If you're using a different OLED, **make sure that it will run at 3.3v**. Some only work with 5v controllers (such as the Arduino)


# How to install



# Additional Details

![OLED Schematic](images/OLED_Schematic.jpg | =100x)

![Oled on RASCSI](images/OLED_on_RaSCSI.jpg | width=100)
![OLED picture](images/OLED_picture.jpg | width=100)
https://github.com/adafruit/Adafruit_Python_SSD1306

