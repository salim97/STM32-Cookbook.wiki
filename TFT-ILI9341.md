# TFT ILI9341

# hardware Setup
i'm using ITDB02-2.2S module is 2.2" SPI TFT LCD 

url : https://www.itead.cc/wiki/ITDB02-2.2S

make sur level switch is on 3V3, because stm32f103c8 working voltage is 3v3 
so SPI between STM32 and TFT is 3v3
but TFT need 5v power supply

## Wire

| STM32F103C8 | TFT ILI9341 |
|-------------|-------------|
| 5V          | VCC         |
| GND         | GND         |
| PA0         | D/C         |
| PA1         | CS          |
| PA2         | RST         |
| PA5         | SCK         |
| PA6         | MISO        |
| PA7         | MOSI        |
| 5V          | LED A       |

See also: https://easyeda.com/benabadji.mohammed.salim/STM32F103C8-Blue-Pill-TFT-ILI9341-ITDB02-2.2S

# Code source

https://github.com/salim97/STM32-Cookbook/tree/master/TFT%20ILI9341%20ITBD02-2.2S



