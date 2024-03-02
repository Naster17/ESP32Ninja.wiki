<!-- toc -->
- [Components](#components)
- [Display](#display)
- [Buttons](#buttons)
- [Battery](#battery)
- [SD Card](#sd)
- [IR](#ir)
- [LoRa](#lora)



## Components
<a name="components"></a>

|        Component          |              Feature            |           Link                                        |
| --------------------------|:-------------------------------:| -----------------------------------------------------:|
| Cart With All Components  | ⚠️Do not mix up the components and be careful ⚠️   |   [Share-a-cart](https://share-a-cart.com/get/ABYQX)  |
| ESP32-WROOM-32U           | Series U adds the ability to customize antennas | [Link](https://www.aliexpress.com/item/3256806150187598.html?spm=a2g0o.cart.0.0.3afd38daPgK5F1&mp=1) |
| TFT 1.8 Display           | Expanding the capabilities of the device and adding cool features | [Link](https://www.aliexpress.com/item/3256805923365102.html?spm=a2g0o.cart.0.0.3afd38daPgK5F1&mp=1) |
| Buttons (to choose)       | Calling attacks using hotkeys, controlling the device | [Link](https://www.aliexpress.com/item/3256804012681741.html?spm=a2g0o.cart.0.0.427a38da0B8DII&mp=1) |
| Battery 3.7v 700mAh       | Autonomous operation of the device | [Link](https://www.aliexpress.com/item/3256805609786723.html?spm=a2g0o.cart.0.0.427a38da0B8DII&mp=1) |
| Antenna 2.4Ghz 3dbi       | Expansion of the antenna port and the ability to use different antennas | [Link](https://www.aliexpress.com/item/3256801650797799.html?spm=a2g0o.cart.0.0.427a38da0B8DII&mp=1) | 
| SD Card Module            | Saving files and more              | [Link](https://www.aliexpress.com/item/3256805818698468.html?spm=a2g0o.cart.0.0.427a38da0B8DII&mp=1) |
| IR Receiver               | Reading infrared signals | [Link](https://www.aliexpress.com/item/3256806068951341.html?spm=a2g0o.cart.0.0.427a38da0B8DII&mp=1) |
| IR Transmitter            | Sending infrared signals | [Link](https://www.aliexpress.com/item/3256806068951341.html?spm=a2g0o.cart.0.0.427a38da0B8DII&mp=1) |
| Case                      | A place where it all comes together | [Link](https://www.aliexpress.com/item/1005006283741317.html?spm=a2g0o.cart.0.0.35cc38daARvHWK&mp=1) | 
| LoRa RA-2 with antenna         |Attacks on LoRa long-range networks  | [Link](https://www.aliexpress.com/item/1005004531962944.html?spm=a2g0o.cart.0.0.35cc38daARvHWK&mp=1) |


## Display 
<a name="display"></a>
![tft_to_esp32](https://github.com/Naster17/ESP32Ninja/assets/62520991/430529ff-ae5d-4550-b8cf-62feb900f7f8)
|   ESP32   |  Display  |
|-----------|-----------|
|   3.3V    |    VCC    |
|   GND     |    GND    |
|   17      |    CS     |
|   2       |    RESET  |
|   4       |    A0     |
|   23      |    SDA    |
|   18      |    SCK    |
|   15      |    LED    | 

You can use any pins later by changing them in settings.h

## Buttons
<a name="buttons"></a>

![buttons_to_esp32](https://github.com/Naster17/ESP32Ninja/assets/62520991/5777b704-c272-4132-b897-ac09d6cfd3f7)

|  ESP32  |  Button  |
|---------|----------|
|   32    |  UP      |
|   26    |  DOWN    |
|   33    |  LEFT    |
|   27    |  RIGHT   |
|   25    |  OK      |
|   36    |  FREE    |

pin 36 uses a pull-up resistor, This is due to a lack of pins

You can use any pins later by changing them in settings.h

## Battery
<a name="battery"></a>
![battary](https://github.com/Naster17/ESP32Ninja/assets/62520991/7d1c3680-2c82-475b-8e63-e24cf754bedf)

## SD Card
<a name="sd"></a>

![sq_to_esp32](https://github.com/Naster17/ESP32Ninja/assets/62520991/3f1b9680-dc7e-4e61-886a-277b5004d94b)

| ESP32  | SD module |
|--------|-----------|
| 3.3v   |   3.3v    |
|GND     |   GND     |
| 5      |   CS      |
| 23     |   MOSI    |
| 18     |  CLK      |
| 19     |  MISO     |

## IR Receiver and Transmitter
<a name="ir"></a>
![ir_to_esp32](https://github.com/Naster17/ESP32Ninja/assets/62520991/5e408f1c-3665-4940-8b83-b54eeadb0525)

| ESP32  | Receiver  |
|--------|-----------|
| 3.3v   |   +       |
| GND    |   -       |
| 22    |   out     |


| ESP32  |Transmitter|
|--------|-----------|
| 3.3v   |   +       |
|GND     |   -       |
| 21     |   out      |

## LoRa Ra-2
<a name="lora"></a>
![lora_to_esp32](https://github.com/Naster17/ESP32Ninja/assets/62520991/7c14fe15-e9ed-4451-a448-1b40dd7bf601)

| ESP32  |LoRa Ra-2  |
|--------|-----------|
| 3.3v   |   +       |
|  GND   |   -       |
| 18     |   SCK      |
| 19     | MISO |
| 23    | MOSI|
| 14    | NS |
| 13    | RST |
| DIO0 | 12 |