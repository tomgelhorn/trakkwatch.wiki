<img width="60%" alt="image" src="https://github.com/user-attachments/assets/474a03ae-d56e-4cda-aa46-5e9efe0dc497" />

| Board-Pin | Digitale Bezeichnung | GPIO   | Analog | I2C  | UART | SPI  | Versorgung | Nutzung                          |
|----------:|----------------------|--------|--------|------|------|------|-----------|----------------------------------|
| 1         | D0                   | GPIO2  | A0     |      |      |      |           | Spannungsmessung Akku            |
| 2         | D1                   | GPIO3  | A1     |      |      |      |           | DC (DISPLAY)            |
| 3         | D2                   | GPIO4  | A2     |      |      |      |           | Reset (DISPLAY)            |
| 4         | D3                   | GPIO5  | A3*    |      |      |      |           | Busy (DISPLAY) |
| 5         | D4                   | GPIO6  |        | SDA  |      |      |           | I2C SDA / Digital In/Out         |
| 6         | D5                   | GPIO7  |        | SCL  |      |      |           | I2C SCL / Digital In/Out         |
| 7         | D6                   | GPIO21 |        |      | TX   |      |           |          |
| 8         | 5V                   |        |        |      |      |      | 5V        | Externe 5V‑Versorgung             |
| 9         | GND                  |        |        |      |      |      | GND       | Masse                             |
| 10        | 3V3                  |        |        |      |      |      | 3V3       | 3,3V‑Versorgung                   |
| 11        | D10                  | GPIO10 |        |      |      | MOSI |           | SPI MOSI (DISPLAY)   |
| 12        | D9                   | GPIO9  |        |      |      | MISO |           | SPI Chip Select CS (DISPLAY)        |
| 13        | D8                   | GPIO8  |        |      |      | SCK  |           | SPI SCK (Display)      |
| 14        | D7                   | GPIO20 |        |      | RX   |      |           |          |

\*A3 (GPIO5) hängt an ADC2 und kann bei WLAN‑Nutzung unzuverlässig sein; für analoge Messungen besser ADC1‑Pins nutzen.


\*A3 (GPIO5) hängt an ADC2 und kann bei WLAN‑Nutzung unzuverlässig sein; für analoge Messungen besser ADC1‑Pins nutzen.
