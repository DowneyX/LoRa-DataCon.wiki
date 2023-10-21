# Hardware Wiring Instructions

In this section, we provide detailed instructions for wiring the key components of your LoRa network project.

# ESP32 Microcontroller
![image](https://github.com/DowneyX/LoRa-DataCon/assets/57352505/4e47e396-7a87-41c7-9957-fdde99a94773)

## BME280 Sensor Wiring
- 3V3 to VIN
- GND to GND
- GPIO22 to SCL
- GPIO21 to SDA

## LoRa RFM95 Module Wiring
- 3V3 to 3.3V 
- GND to GND 
- GPIO 5 to NSS
- GPIO19 to DIO0
- GPIO14 to SCK
- GPIO12 to MISO
- GPIO13 to MOSI
- GPIO18 to RESET

# raspberry pi
![image](https://github.com/DowneyX/LoRa-DataCon/assets/57352505/d82a0a71-f641-434c-b24b-6cb5a7122553)

## LoRa RFM95 Module Wiring

- 3V3 to 3.3V
- GND to GND
- GPIO17 to DIO0
- GPIO10 to MOSI
- GPIO 9 to MISO
- GPIO11 to SCK
- GPIO 8 to NSS

# antenna for the LoRa RFM95 modules
one could use many types of antenna but for the sake of simplicity we will use a straight solid copper wire antenna.
The length of your antenna depends on the wavelength you will be using. You can calculate the wavelength using the following formula:

![image](https://github.com/DowneyX/LoRa-DataCon/assets/57352505/d53cc241-2f81-404d-9006-28c684680172)

your antenna should be 1/4 the size of the wavelength. you could calculate this yourself or
Alternatively, we have provided precalculated lengths for common LoRa frequencies:
- 433MHz: 173.1 mm
- 868MHz: 86.3 mm
- 915MHz: 81.9 mm

By following these wiring instructions, you'll ensure proper connections between your components, allowing your LoRa network to function smoothly and efficiently.

