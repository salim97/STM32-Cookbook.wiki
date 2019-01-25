# TFT ILI9341

# hardware Setup
i'm using ITDB02-2.2S module is 2.2" SPI TFT LCD 
url : https://www.itead.cc/wiki/ITDB02-2.2S

make sur level switch is on 3V3, because stm32f103c8 working voltage is 3v3 
so SPI between STM32 and TFT is 3v3
but TFT need 5v power supply

## Wire

| STm32F103C8 | TFT ILI9341 |
|--------|---------|
| 5V    | VCC     |
| GND     | 5V      |
| PA0    | D7      |
| PA0    | D7      |
| PA0    | D7      |
| PA0    | D7      |