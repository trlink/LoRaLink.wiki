# Build an Heltec ESP32 WiFi LoRa v3 LoRaLink Node

If you have a 3d printer, print the STLs located under: [STL Files](https://github.com/trlink/LoRaLink/tree/main/LoRaLinkWeb/public_html/build/housing/Heltec%20ESP32v3)

Start with the bottom, print the ESP Cage and Feet 1 3x Feet 2 2x...

ESP Mount:

![ESP Mount](https://github.com/trlink/LoRaLink/assets/57213091/7587ccbe-f371-4146-89af-5d0c6877870f)



You need the following parts (Amazon):

* [DS3231](https://www.amazon.de/dp/B07GZHTKCS?psc=1&ref=ppx_yo2ov_dt_b_product_details)
* [INA219](https://www.amazon.de/dp/B0BL2XBYFQ?psc=1&ref=ppx_yo2ov_dt_b_product_details)
* [3.3v DCDC Reg](https://www.amazon.de/dp/B09Z28LTRD?psc=1&ref=ppx_yo2ov_dt_b_product_details)
* [GPS RX](https://www.amazon.de/dp/B088LR3488?psc=1&ref=ppx_yo2ov_dt_b_product_details)
* [LiPo](https://www.amazon.de/gp/product/B08TQSC5G9/ref=ppx_yo_dt_b_search_asin_image?ie=UTF8&psc=1)
* [Switch](https://www.amazon.de/dp/B0BTM3WQXN?psc=1&ref=ppx_yo2ov_dt_b_product_details)

And a genuine Heltec ESP32 v3 (I ordered mine from Ali-Express), other ESP32's will probably work too, but I could be possible that you need to modify the HardwareConfig.h file...

I put the additional 3.3v regulator in place, because the OLED will start flickering when everything is connected and WiFi is active. Seams that the onboard regulator does not provide enough power...


Place everything in the housing, glue the SD-Card adapter in his place, take care of the lock switch!
On the right side of the SD-Card & GPS Mount on the INA219 side you can remove the support (if printed with), I created the hole to route the wires through it...




Placement inside housing:

![20240123_122256](https://github.com/trlink/LoRaLink/assets/57213091/ce7a3dc5-ab37-4624-b119-0e5a7f0fef8d)

Solder the modules to the output of the 3.3v regulator (out), the input of the regulator and the ESP can be soldered to VBat (after INA219, so that you can measure the whole current consumption). You only need the TX-Wire from the GPS-Module:

![20240123_094215](https://github.com/trlink/LoRaLink/assets/57213091/0dcc9f0c-f09f-49a6-b590-20b1206c1f7a)

Use some glue to hold the GPS-RX in its place...

Now glue the ESP-mount together, when it is dry, glue it in the bottom housing:
You have to shorten the feet which stands on the 3.3v regulator.

![20240123_134728](https://github.com/trlink/LoRaLink/assets/57213091/69a208c0-6fdc-4b34-b386-c694e181ea5b)
