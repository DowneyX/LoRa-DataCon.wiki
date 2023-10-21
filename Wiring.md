# esp32
![image](https://github.com/DowneyX/LoRa-DataCon/assets/57352505/4e47e396-7a87-41c7-9957-fdde99a94773)

## BME280
3V3 to VIN
GND to GND
GPIO22 to SCL
GPIO21 to SDA

## LoRa RFM95 module
3V3 to 3.3V 
GND to GND 
GPIO 5 to NSS
GPIO19 to DIO0
GPIO14 to SCK
GPIO12 to MISO
GPIO13 to MOSI
GPIO18 to RESET

# raspberry pi
![image](https://github.com/DowneyX/LoRa-DataCon/assets/57352505/d82a0a71-f641-434c-b24b-6cb5a7122553)

## LoRa RFM95 module

3V3 to 3.3V
GND to GND
GPIO17 to DIO0
GPIO10 to MOSI
GPIO 9 to MISO
GPIO11 to SCK
GPIO 8 to NSS

# antenna for the LoRa RFM95 modules
one could use many types of antenna but for the sake of simplicity we will use a straight solid copper wire antenna.
The size of your antenna is going to be dependent on what frequency you will be using. the length of the antenna should be 1/4 of the wavelength. you can calculate the wavelength using the following formula. 
![image](https://github.com/DowneyX/LoRa-DataCon/assets/57352505/d53cc241-2f81-404d-9006-28c684680172)

or you can use the values we calculated for you.
- 433MHz: 173.1 mm
- 868MHz: 86.3 mm
- 915MHz 8.19 cm