---
title: Display engineering guides
---

# Display engineering guides from SuccessLCD

An index of the engineering guides published on [successlcd.com](https://successlcd.com/), grouped by topic. Each entry links to the full article. For module references by size, resolution and interface, see the [module index](./) on the home page of this site.


## Code

- [SuccessLCD_SevenSegment Arduino library](https://github.com/successlcd/SuccessLCD_SevenSegment): seven-segment character encoding, number formatting and bit-order remapping for LED digits and segment LCDs

## Calculators

- [TFT pixel clock and interface bandwidth calculator](https://successlcd.com/tft-display-pixel-clock-bandwidth-calculator/): pixel clock, frame-buffer size and RGB, LVDS, MIPI DSI and SPI bandwidth
- [Screen size, active area and PPI calculator](https://successlcd.com/lcd-screen-size-active-area-ppi-calculator/): active-area width and height, aspect ratio, pixel pitch and pixel density
- [MCU display RAM and frame buffer calculator](https://successlcd.com/mcu-display-frame-buffer-ram-calculator/): the RAM a microcontroller needs to drive a display

## Interfaces and bring-up

- [TFT LCD interface guide: RGB, LVDS, MIPI DSI, SPI](https://successlcd.com/tft-lcd-interface-guide-rgb-lvds-mipi-spi/): choosing a display interface for a host controller
- [MIPI vs LVDS vs RGB](https://successlcd.com/mipi-vs-lvds-vs-rgb-lcd-interface/): interface comparison
- [MIPI DSI interface: lanes, bit rate, video and command mode](https://successlcd.com/mipi-dsi-interface/): per-lane bit rate from the pixel clock, video vs command mode
- [Which interface to require on an OEM TFT module](https://successlcd.com/oem-tft-display-interface-options/): native SPI, RGB, MIPI DSI, LVDS and eDP by size
- [LVDS TFT LCD modules: EMI, signal integrity and PCB layout](https://successlcd.com/lvds-tft-lcd-emi-signal-integrity/): LVDS and FPD-Link mapping, where EMI comes from, 100 ohm pair layout
- [LCD interfaces: I2C vs SPI vs UART vs parallel](https://successlcd.com/lcd-interface-i2c-spi-uart-parallel/): choosing an interface for character, graphic and small TFT modules
- [UART serial LCDs and baud rate](https://successlcd.com/uart-serial-lcd-baud-rate/): update time per baud rate, clock error, TTL vs RS-232 vs RS-485 wiring
- [Raspberry Pi display interfaces: DSI, DPI, SPI or HDMI](https://successlcd.com/raspberry-pi-display/): Pi 4 and Pi 5 DSI lanes and connectors, DPI GPIO use, SPI panels, HDMI boards
- [ESP32 display: SPI, 8080, RGB or MIPI DSI](https://successlcd.com/esp32-display/): which buses each ESP32 chip supports and SPI frame rate limits
- [LCD controller board: matching one to a TFT panel](https://successlcd.com/lcd-controller-board/): what an HDMI to LVDS or eDP controller board does and when a panel needs one
- [How to read an LCD datasheet](https://successlcd.com/how-to-read-an-lcd-datasheet/): module spec vs driver IC datasheet, absolute maximum ratings, active vs viewing area
- [RGB565 vs RGB666 vs RGB888](https://successlcd.com/rgb565-vs-rgb666-vs-rgb888/): color depth on TFT displays


## Driver and controller ICs

- [ILI9341 vs ST7789 vs ILI9488](https://successlcd.com/ili9341-vs-st7789-vs-ili9488/): SPI TFT driver ICs compared by resolution, pixel format, frame time and initialization
- [ST7789 display driver](https://successlcd.com/st7789-display-driver/): interfaces, init sequence and common problems
- [GC9A01 display driver](https://successlcd.com/gc9a01-display-driver/): pinout, SPI speed, init sequence and fixes
- [ILI9488 display driver](https://successlcd.com/ili9488-display-driver/): SPI 18-bit color, speed, init and fixes
- [ST7796 display driver](https://successlcd.com/st7796-display-driver/): SPI speed, init sequence and ST7796 vs ILI9488
- [ST7701S display driver](https://successlcd.com/st7701s-display-driver/): RGB + SPI, MIPI DSI, command banks and init
- [ILI9881C display driver](https://successlcd.com/ili9881c-display-driver/): MIPI DSI lanes, command pages and init
- [LCD controller and driver ICs](https://successlcd.com/lcd-controller-driver-ic-guide/): segment, character, graphic and TFT driver ICs such as HT1621, HD44780, ST7565 and ILI9341
- [GT911 touch controller: I2C address, reset and registers](https://successlcd.com/gt911-touch-controller/): address 0x5D or 0x14 set by INT during reset, reset timing, reading points from 0x814E
- [Touch screen controller: what it does and how to choose one](https://successlcd.com/touch-screen-controller/): capacitive and resistive touch controllers, sensor channels and touch points
- [CST816S touch controller](https://successlcd.com/cst816s-touch-controller/): I2C address, standby, registers and fixes
- [I2C character LCD adapters (PCF8574)](https://successlcd.com/i2c-lcd-adapter-pcf8574/): 0x27 vs 0x3F addresses, port-to-pin wiring, 3.3 V levels and troubleshooting

## TFT sizes and selection

- [What is a TFT LCD display](https://successlcd.com/what-is-a-tft-lcd-display/): structure, working principle and OEM selection checklist
- [Small TFT LCD display comparison](https://successlcd.com/small-tft-lcd-display-comparison/): 1.3- to 3.5-inch TFTs by interface, driver IC, panel type and connector
- [Round TFT LCD displays](https://successlcd.com/round-tft-lcd-display/): circular 1.3- to 3.1-inch TFTs, UI and interface choices
- [Square TFT LCD modules, 480 x 480 and 720 x 720](https://successlcd.com/square-tft-lcd-display/): 4-inch references with capacitive touch, pixel density and frame buffer size
- [3.5 inch displays, 320 x 240 vs 320 x 480 vs 480 x 640](https://successlcd.com/3-5-inch-tft-display/): pixel pitch and frame buffer, SPI vs RGB frame rates
- [4.3 inch display size, 480 x 272 vs 800 x 480](https://successlcd.com/4-3-inch-tft-display/): active area vs module outline, pixel pitch, frame buffer and pixel clock
- [5-inch TFT displays, 800 x 480 vs 480 x 272 vs 480 x 854](https://successlcd.com/5-inch-tft-display/): pixel density, frame buffer and pixel clock, RGB vs LVDS
- [7 inch displays, 800 x 480 vs 1024 x 600](https://successlcd.com/7-inch-tft-display/): how big a 7-inch screen is, pixel clock and memory, RGB vs LVDS vs MIPI
- [10.1 inch LCD display: 1024 x 600 vs 1280 x 800](https://successlcd.com/10-1-inch-lcd-display/): active area, outline, LVDS clock and single link, MIPI DSI portrait panels
- [What can be customized on a TFT LCD module](https://successlcd.com/tft-lcd-customization-options/): why the cell size is fixed, and how backlight, FPC, interface, touch and cover glass change
- [IPS vs TFT display](https://successlcd.com/ips-vs-tft-display/): TFT backplane vs IPS, TN and VA liquid-crystal modes
- [TN vs IPS LCD displays](https://successlcd.com/tn-vs-ips-lcd-display/): viewing angle, color and cost trade-offs
- [VA vs IPS display](https://successlcd.com/va-vs-ips-display/): contrast, viewing angle and VA negative segment LCDs
- [OLED vs TFT LCD](https://successlcd.com/oled-vs-tft-lcd/): contrast, sunlight, burn-in, temperature and lifetime trade-offs
- [LCD vs LED display](https://successlcd.com/lcd-vs-led-display/): how LCDs work, LCD types and LCD vs LED
- [E-paper vs LCD](https://successlcd.com/e-paper-vs-lcd/): power, refresh speed, readability and cost for low-power products
- [Low power display options compared](https://successlcd.com/low-power-display/): reflective segment LCD, memory LCD, e-paper, OLED and TFT
- [Active matrix vs passive matrix LCD](https://successlcd.com/active-matrix-vs-passive-matrix-lcd/): how the two drive schemes differ

## Monochrome, segment and character LCD

- [What is an LCD module (LCM)](https://successlcd.com/what-is-an-lcd-module/): LCD glass vs panel vs module, COB and COG builds and what to specify
- [LCD glass: construction, sizing and drawing](https://successlcd.com/lcd-glass/): layers of a bare LCD cell and glass outline versus viewing area
- [Monochrome LCD types: TN, HTN, STN, FSTN, DFSTN and VA](https://successlcd.com/monochrome-lcd-types/): contrast, viewing angle, multiplexing and positive vs negative mode
- [Segment LCD duty and bias](https://successlcd.com/segment-lcd-duty-bias/): multiplexing, the bias rule, LCD voltage, AC drive and frame frequency
- [Segment LCD design and pin map](https://successlcd.com/segment-lcd-design-pin-map/): counting segments, static vs multiplexed pin counts, COM/SEG assignment
- [Custom 7-segment LCD displays: 7, 14 and 16-segment digits](https://successlcd.com/7-segment-lcd-display/): digit formats, pin counts and artwork design
- [Digital-7 and 7-segment fonts](https://successlcd.com/digital-7-segment-font-lcd/): font licences, font vs segment LCD glass, a character chart and 7-segment encoding
- [Wide temperature segment LCD](https://successlcd.com/wide-temperature-segment-lcd/): -40 to +80 C design, temperature compensation and low duty
- [Character LCD modules: 16x2, 16x4 and 20x4](https://successlcd.com/character-lcd-module-guide/): formats, pinout, HD44780 commands and initialization
- [16x1, 8x1 and 40x2 character LCDs](https://successlcd.com/16x1-8x1-40x2-character-lcd/): HD44780 DDRAM addresses, the split 16x1 type and init settings
- [Graphic LCD resolutions](https://successlcd.com/graphic-lcd-resolutions/): 128x64 to 320x240 compared by text capacity, display memory, controller and duty
- [Graphic LCD display modules](https://successlcd.com/graphic-lcd-display-modules/): dot-matrix monochrome modules, controllers and builds
- [COG vs COB LCD modules](https://successlcd.com/cog-vs-cob-lcd/): where the driver sits, footprint, booster capacitors and ITO resistance
- [COG LCD display](https://successlcd.com/cog-lcd-display/): chip-on-glass construction
- [LCD contrast and V0 adjustment](https://successlcd.com/lcd-contrast-v0-adjustment/): potentiometer wiring, blank screen vs solid blocks, negative VEE for 3.3 V
- [LCD backlight LEDs](https://successlcd.com/lcd-backlight-led-guide/): which LCDs need a backlight, LED colors, series resistor calculation and PWM
- [LCD backlight module guide](https://successlcd.com/lcd-backlight-module-guide/): structure, edge-lit vs direct-lit
- [LCD viewing direction: 6 o'clock vs 12 o'clock](https://successlcd.com/lcd-viewing-direction/): what the clock position on a drawing means and how to choose it
- [LCD zebra connectors](https://successlcd.com/lcd-zebra-connector-guide/): layer pitch, 10 to 15 % compression, layers per pad, PCB pads and holders
- [FPC vs FFC and LCD connection types](https://successlcd.com/fpc-vs-ffc-lcd-connection-guide/): flexible circuits vs flat cables, plus pins, zebra, heat seal and COG connections

## Optics, touch and cover glass

- [LCD brightness in nits](https://successlcd.com/lcd-brightness-nits-guide/): what a nit is, 300 vs 500 vs 1000 nits and outdoor readability
- [Brightness enhancement film: BEF and DBEF](https://successlcd.com/brightness-enhancement-film/): how prism and reflective polarizer films raise on-axis brightness
- [Transflective LCD display](https://successlcd.com/transflective-lcd-display/): transflective versus transmissive and high brightness TFT
- [Sunlight-readable TFT LCD displays](https://successlcd.com/sunlight-readable-tft-lcd-display/): brightness, reflection and bonding options
- [Optical bonding vs air gap](https://successlcd.com/optical-bonding-vs-air-gap-lcd/): readability, cost and repairability
- [Anti-glare vs anti-reflective cover glass for displays](https://successlcd.com/anti-glare-vs-anti-reflective/): AG scatters and AR cancels reflections, 4 percent per surface
- [Capacitive vs resistive touch screens](https://successlcd.com/capacitive-vs-resistive-touch-screen/): choosing PCAP or resistive touch for OEM displays
- [Capacitive touch panel structures](https://successlcd.com/capacitive-touch-panel-structures/): G+G, G+F, GFF, OGS, on-cell and in-cell compared
- [Capacitive touch with gloves, water and thick glass](https://successlcd.com/capacitive-touch-gloves-water-thick-glass/): mutual vs self capacitance and glass-equivalent cover thickness
- [LCD touch display modules](https://successlcd.com/lcd-touch-screen-module-guide/): touch panel types, stack structures, touch interfaces and integration checks
- [Waterproof touch screen displays: sealing an OEM front to IP65](https://successlcd.com/waterproof-touch-screen-display/): what IP65, IP66, IP67 and IP69K test
- [Custom TFT with optical bonding and a PCAP touch screen for a control panel](https://successlcd.com/custom-tft-optical-bonding-pcap-control-panel/): cover glass and IK rating, air gap vs bonding contrast arithmetic

## Reliability, faults and sourcing

- [Common LCD display problems](https://successlcd.com/lcd-display-problems/): lines, ghosting, image retention, dark spots, leaks and fading
- [Can LCD screens burn in?](https://successlcd.com/can-lcd-screens-burn-in/): LCD image retention vs OLED burn-in, how to clear it and how designers prevent it
- [TFT LCD image retention](https://successlcd.com/tft-lcd-image-retention/): causes and prevention
- [Camera banding or LCD flicker](https://successlcd.com/lcd-camera-banding-flicker/): reading a phone video of an LCD
- [LCD ESD protection](https://successlcd.com/lcd-esd-protection-guide/): IEC 61000-4-2 test levels and design measures for enclosure, FPC, host board and firmware
- [Rugged display modules: what to specify for harsh environments](https://successlcd.com/rugged-display/): temperature inside the enclosure and ambient contrast with and without optical bonding
- [Component obsolescence in LCD and TFT displays](https://successlcd.com/display-component-obsolescence/): which parts go end of life, PCN and last-time-buy terms
- [OEM vs ODM vs CM for LCD displays](https://successlcd.com/oem-vs-odm-lcd-display/): who owns the design, approval drawing and tooling, change notices, end of life
- [LCD module sample validation checklist](https://successlcd.com/lcd-module-sample-validation-checklist-for-oems/): what to test before production
- [TFT LCD array substrate structure](https://successlcd.com/tft-lcd-array-substrate-structure/): layers and pixel circuit

## Applications

- [Medical LCD displays](https://successlcd.com/medical-lcd-display/): display selection for medical equipment
- [How to choose a TFT LCD for industrial HMI](https://successlcd.com/how-to-choose-tft-lcd-module-industrial-hmi/): selection points for control panels
- [Automotive HUD TFT LCD guide](https://successlcd.com/automotive-hud-tft-lcd-display-technology/): the TFT LCD as the picture generation unit of a head-up display
- [EV charger with screen: display, touch and cover glass](https://successlcd.com/ev-charger-display/): sun readability, PCAP touch in rain and gloves, impact rating
- [What to specify for a transflective TFT LCD in vehicles, rail and aircraft](https://successlcd.com/transflective-tft-lcd-transportation/): ambient light range, reflective vs transmissive contrast and dimming

Questions about a display for a product: [sales@successlcd.com](mailto:sales@successlcd.com).
