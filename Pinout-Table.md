## Pinout Table for Explore Labs ESP8266 WiFi Internet of Things (IoT) Breakout. [Link](http://www.explorelabs.com/explore-labs-esp8266-wifi-internet-of-things-iot-breakout).

| Pin Name     | Function       |
| :----------- |:-------------- |
| Vin   | Input Voltage Pin: 3.3V to 5.0V     |
| 3Vo     | This is the output pin of the onboard 3.3V Voltage Regulator. It provides a clean and regulated 3.3V output to the ESP8266EX chipset. It can also be used by the user to provide power to external devices or sensors. Maximum current that can be sourced easily would be approximately 250mA to 300mA after leaving enough for the on board chip and LEDs.       |
| 0 | GPIO0, SPI_CS2, CLK_OUT [Also connected to user controlled button and Red LED which shows Wi-Fi working state.] |
| 12 | MTDI, I2SI_DATA, HSPIQ_MISO, GPIO12, UART0_DTR (U0DTR). [Can also be used as a link (signal) light to indicate communication status between the device and the server.] |
| 14 | MTMS, I2SI_WS, HSPI_CLK, GPIO14, UART0_DSR (U0DSR) |
| ADC | TOUT, ADC (Analog Input). Can be used as an Analog to Digital Converter. Or, to check the power voltage of VDD3P3 pins - Amplifier Pins. This pin is 1.0V only! Take care in using this pin for measuring analog voltages. You can use it with a resistor divider network. |
| 16 | XPD_DCDC, RTC_GPIO0, EXT_WAKEUP, DEEPSLEEP, BT_XTAL_EN. Deep-Sleep Wakeup. |
| EN | CHIP_PU, CH_PD. Chip Enable. Default: Pulled High to enable ESP8266. Connect to Ground to turn off ESP8266 chipset. |
|GND|Ground Connection.|
|Tx|UART0_TXD (U0TXD), SPI_CS1, GPIO1, CLK_RTC. UART Tx during flash programming. This pin is 5V tolerant.|
|Rx|UART0_RXD (U0RXD), I2SO_DATA, GPIO3, CLK_XTAL. UART Rx during flash programming. This pin is 5V tolerant.|
|RST|EXT_RSTB. External reset input signal (Low voltage level: Active). This pin is 3.3V only!|
|5|GPIO5, CLK_RTC.|
|4|GPIO4, CLK_XTAL.|
|2|GPIO2, I2S)_WS, UART1_TXD (U1TXD), UART0_TXD (U0TXD). UART_Tx during Flash Programming|
|15|MTDO, I2SO_BCK, HSPI_CS, GPIO15, UART0_RTS (U0RTS)|
|13|MTCK, I2SI_BCK, HSPID_MOSI, GPIO13, UART0_CTS (U0CTS)|
|GND|Ground Connection.|
|DTR|Connected to Reset pin of ESP8266 with a 1 uF capacitor|
|Tx|UART Tx during flash programming; GPIO1. This pin is 5V tolerant.|
|Rx|UART Rx during flash programming; GPIO3. This pin is 5V tolerant.|
|Vin|FTDI Vin. Can also be used as an input to the board. Input Voltage Pin: 3.3V to 5.0V|
|NC|Not Connected.|
|GND|Ground Connection.|
|SD_CLK|SPICLK, GPIO6, UART1_CTS (U1CTS)|
|SD_DATA0|SPIQ, GPIO7, UART1_TXD (U1TXD)|
|SD_DATA1|SPID, GPIO8, UART1_RXD (U1RXD)|
|SD_DATA2|SPIHD, GPIO9, HSPI_HD|
|SD_DATA3|SPIWP, GPIO10, HSPI_WP|
|SD_CMD|SPICS0, GPIO11, UART1_RTS (U1RTS)|

**UTXD, CH_PD, RST, VCC, GND, GPIO2, GPIO0, URXD -** These pins are also present on an ESP-01 module.

**DTR, TX, RX, VIN NC, GND -** FTDI Cable Compatible pins.

**GPIO6, GPIO7, GPIO8, GPIO9, GPIO10 and GPIO11 -** These pins are not available as they are connected to the SPI Flash Memory on the board.