About the SmartMovt C001S module
================================

智芯C001S - This movement is a combination of a regular watch movement/gearbox and a Nordic Semiconductor ARM-based processor to provide connectivity and integration with other sensors. This module has been used by both the Lenovo Watch 9 and Lenovo Watch S. Likely, this is also the module as used in the Simble smartwatch as advertised by SmartMovt


Movement/PCB photos
-------------------

![](https://pixelfed.social/storage/m/ebbba457f15a41f29e66bf69f0a5a4d0c974249a/19dc92584914ec557fc762f338ebb32807264507/Jr0WyMZpTaHlEPzkOXU1ck0PFRdkZ8MwVznQussD.jpeg)
![](https://pixelfed.social/storage/m/ebbba457f15a41f29e66bf69f0a5a4d0c974249a/19dc92584914ec557fc762f338ebb32807264507/ItRuyeY40ZmgOyqC2W9LYhhJBZHxigTJBqSTNKpT.jpeg)
![](https://user-images.githubusercontent.com/1894/68459866-6fcc2100-0241-11ea-8b9a-3c3e7860f538.JPG)

Components
----------

  * nRF52832 (N52832 CIAABO) [product info](https://www.nordicsemi.com/Products/Low-power-short-range-wireless/nRF52832), [product brief](https://www.nordicsemi.com/-/media/Software-and-other-downloads/Product-Briefs/nRF52832-product-brief.pdf), [product spec](https://www.nordicsemi.com/-/media/DocLib/Other/Product_Spec/nRF52832PSv14.pdf?la=en)
    * Cortex-M4 at 64Mhz
      * 512kB Flash
      * 64kB RAM
    * 2.4 GHz transceiver
  * Miyota/Citizen LTD 3 hand [2035 movement](https://www.esslinger.com/miyota-citizen-ltd-3-hand-quartz-watch-movement-2035-overall-height-4-7mm/), [product info](https://miyotamovement.com/product/Super+2035/)
    * two-pole stepping motor
  * vibration motor
  * flash memory  
    Likely used to store the 30 day history, alarm settings, etc.
  * gyroscope/accelerometer  
    Likely used as the step counter and raise to wake function
  

Pin mapping
-----------

  * VBAT
  * VDO
  * BAT (might actually read BAT- as this is GND)
  * GND
  * M_RST
  * push buttons  
    These are pulled to GND and are identical to the outside button domes.
    * KEY1 (top button, not used)
    * KEY2 (middle button, crown)
    * KEY3 (bottom button, not used)
  * gyro and accelerometer ? (SPI)  
    * G_SDI
    * G_SDO
    * G_SCLK
    * G_CS
  * flash ? (SPI)  
    * F_SDI
    * F_SDO
    * F_SCLK
    * F_CS
  * Serial/UART ?
    * U_RX
    * U_TX
  * Stepper motor interface  
    These are directly connected to the other side of the PCB which interfaces with the movement module
    * MI+
    * MI-
  * two unnamed pads with pogo pins which are connected to GND
  * two battery terminal pads
    * CR2032 + (connected to VBAT)
    * CR2032 - (connected to BAT, GND)
  * SWD
    * F1 - SWDCLK
    * G1 - SWDIO


Note 1: also see the nRF52832 documentation for the [pin assignment](https://infocenter.nordicsemi.com/index.jsp?topic=%2Fcom.nordic.infocenter.nrf52832.ps.v1.1%2Fpin.html)

Note 2: the SPI devices do not share the CLK and data lines, so it looks like they are set up in a multi-master, meaning that each device has it's own set of pins.


External resources
------------------

  * https://4pda.ru/forum/lofiversion/index.php?t898070-1380.html
  * http://www.coredatalife.com/#/about (2015.08.10, SmartMovt homepage)
  * https://www.youtube.com/watch?v=5qTsNtHWjkY
  * https://github.com/Freeyourgadget/Gadgetbridge/issues/1156
  * http://www.poz1.com/lenovo-watch9-hacking/ (never published a part 2)
  * [智芯 SMART MOVT 超高性价比C001S 智能石英机芯/表芯](http://www.51sole.com/b2b/pd_135108451.htm)
  * https://forum.xda-developers.com/wiki/Lenovo_Watch_9
  * https://forum.xda-developers.com/wiki/Lenovo_Watch_S


Firmware
--------

  * Watch 9  
    http://prod.pmpd.ipowerful.cn/update/firmware/P1015/update.json
    * http://prod.resource.firmware.ipowerful.cn/1542768604_P1015_0.4.0.zip
  * Watch S  
    http://prod.pmpd.ipowerful.cn/update/firmware/P1019/update.json
    * http://prod.resource.firmware.ipowerful.cn/P1019_0.1.4.zip
  * Mirror: https://drive.google.com/open?id=1EyGYlB2SbQzdUDwIXIbD6FyzFrw3mbeS  
    Contains firmware for:
    * Lenovo Watch 9 (0.4.0)  
      https://drive.google.com/open?id=1kb4RDtBsEYl-BPpd_WdovNAgWf2KA7wc
    * Lenovo Watch S (0.1.4)  
      https://drive.google.com/open?id=1PjCDxN9llxPMbxMYVpoOUEV1eU1PoiIX
    * Lenovo Watch X (0.5.4)  
      https://drive.google.com/open?id=1JZDkPGviO6OAuAiBsD-P8Zm7Ih7FRuRo
    * Lenovo Watch X Plus (0.7.5)  
      https://drive.google.com/open?id=1-tlq4UhvH_Rm-KZ6nJAMSY4VK_Uv1y6A

Product images
--------------

![](http://cos.solepic.com/20171206/b_4093030_201712062028191114.jpg)
![](http://cos.solepic.com/20171206/b_4093030_201712062028186227.jpg)
![](http://cos.solepic.com/20171206/b_4093030_201712062028193528.jpg)
![](http://cos.solepic.com/20171206/b_4093030_201712062028181870.jpg)