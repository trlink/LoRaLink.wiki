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


# Build a 433 MHz Ground Plane Antenna

As already mentioned: the antenna is the most important part of a radio station - the best radio is useless without a propper antenna...
If you buy these 433MHz antennas which are ment to be used for LoRa or Ham Radios, you'll probably get antennas which are not matching the desired frequency (I tested them all with the NanoVNA: even the 433MHz antennas offered for Ham Radios have an SWR around 1:2, which means that 50% of the input power doesn't leave the antenna (and are reflected into the transmitter)...

A bad SWR can cause the transmitter to be destroyed!

A ground plane antenna can simply be made at home (if you have a VNA, you can get a SWR of 1:1)...

I designed a 3d printable ground plane which can be diassembled for easy carry: 

![eav5n305](https://github.com/trlink/LoRaLink/assets/57213091/ff42d5d1-2e14-4290-bb96-f151b276c371)

You can use the following calculator to get the wire lengths for your frequency:

[Antenna Calculator](https://m0ukd.com/calculators/quarter-wave-ground-plane-antenna-calculator/)

You need:

* [SMA Connector](https://www.amazon.de/dp/B07YD1F4P3?psc=1&ref=ppx_yo2ov_dt_b_product_details)
* [Cable](https://www.amazon.de/dp/B09FXN7SS8?psc=1&ref=ppx_yo2ov_dt_b_product_details)

Print the [STL-Files](https://github.com/trlink/LoRaLink/tree/main/LoRaLinkWeb/public_html/build/housing/Antenna):

* 5x the rod
* 4x the connector
* 1x the base
* 1x the cap

When everything was printed, solder 4 wires to the base of the SMA connector and one wire to the center pin. If you have, put some shrinking tube on the center pin wire, to avoid a short circuit...

Screw the connector in the base and route the 4 wires through the holes in the base. Make sure, that the connectors are fitting on the base, if they are to tight, use sand paper, so that you can remove them. When everything fits and the connector is screwed in, use some hot glue to seal the holes at the base. If you want the whole antenna water tight, you can drill a hole into the cap and fill it with epoxy...
 
Now use a VNA and cut the wires till you reach an SWR of 1:1

You now have a portable ground plane for 433MHz (70cm).




