**Q. Is LightAPRS 2.0 upgraded version of LightAPRS 1.0?**

**A.** Exactly. Basic differences between LightAPRS 1.0 and LightAPRS 2.0 are:
- LightAPRS 2.0 has a faster CPU and Flash/Ram doubled
- LightAPRS 2.0 does not need CH3G0G driver for USB serial port.
- LightAPRS 2.0 does not need to configure Board Manager (such as MightyCore) for Arduino.
- LightAPRS 2.0 has a better regulator (wider input voltage range)

**Q. Can I use LightAPRS 2.0 with High Altitude Balloon (HAB) flights such as latex weather balloons?**

**A.** Exactly. But LightAPRS trackers are mainly designed for pico balloon flights, for HABs, we suggest our new product: https://github.com/lightaprs/LightHABTracker-1.0

**Q. Can you share dimensioning for the mounting holes?**

![lightaprs-2-0-dimensions](https://github.com/lightaprs/LightAPRS-1.0/assets/48382675/2fa43a3c-f65c-4c4c-91b4-86a2a2f6e422)

**Q. What is Pico Balloon?**

**A.** A pico balloon is a small beacon tied to a relatively normal balloon filled with helium or hydrogen. The beacon is very light and can contain various sensors measuring basic atmospheric variables – there are no limits to your creativity. The data is obtained by radio transmission using unlicensed or licensed bands. When inflated correctly, the balloon can rise up to 10 kilometers (with party balloons), where it floats and drifts with the air streams. A pico balloon presents a very interesting challenge for makers – be it working with the limited weight, limited power options or radio communication. Join https://groups.io/g/picoballoon mail group to learn more about the pico balloon hobby.

**Q. Do I need a permission to launch a pico balloon?**

A. No you don't. Since pico balloons are very small and light, you are FAA 101 exempt. Please check out [this page](https://medium.com/loonar-technologies/faa-101-how-to-legally-get-your-high-altitude-balloon-to-near-space-742a0acf0c45) for detailed info.

**Q. For tracking a pico ballon around the world, using amateur radio frequencies is not the only option ?**

**A.** Not anymore. Thanks to public LoRaWAN networks such as [TTN](https://www.thethingsnetwork.org/) (The Things Network) and [Helium.com](https://www.helium.com/) and our LoRa Tracker https://github.com/lightaprs/LightTracker-1.0 

**Q. Is LightAPRS 2.0 frequency agile like LightAPRS-W 1.0?**

**A.** Yes it's. LightAPRS 2.0's VHF (APRS) radio module supports 144 to 146 MHz and software (open source) automatically change APRS region settings based on GPS location.

![image](https://user-images.githubusercontent.com/48382675/192888026-8a426cf0-b3a2-4cb1-bb3c-9c54d86ee520.png)

**Q. What about power consumption? Lower than LightAPRS 1.0?**

**A.** Yes, a little bit lower due to new regulator and MCU.

**Q. I'm interested in pico balloon flights but I have no experience. What kind of balloon, solar panel, capacitor, etc. should I use?**

A. Please check out our wiki page Tips & Tricks for Pico Balloons:  https://github.com/lightaprs/LightAPRS-2.0/wiki/Tips-&-Tricks-for-Pico-Balloons

**Q. What kind of antenna do i need to use on LightAPRS 2.0?**

A. You can use any type. For airborne projects (such as pico balloons) we suggest quarter wave monopole antenna for VHF (2m APRS) because this makes your payload lighter. So just cut a light 50 cm. wire and solder it to antenna footprint (VHF) Since your payload is airborne and radio module is powerful, you don't need an extra wire for ground.

**Q. How can I track my balloon?**

Tracker: https://amateur.sondehub.org/

Predictor: https://predict.sondehub.org/

Burst Calculator: https://sondehub.org/calc/

## Support

If you have any questions or need support, please contact support@lightaprs.com
