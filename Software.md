Configuring the software for your LoRa network is a critical step to ensure the seamless operation of the hardware components. On this page, we'll guide you through the software setup for the microcontroller and central processor.

# ESP32 Microcontroller

## Firmware Installation
For ESP32 development, we recommend installing MicroPython. 
Here's how to do it:

**Download MicroPython:** Visit the official MicroPython website at https://micropython.org/download/ESP32_GENERIC/ and download the latest firmware.

**Flashing Firmware:** Use tools like esptool or any other suitable flashing tool to install the MicroPython firmware on your ESP32. Follow the tool-specific instructions for flashing.

## ESP32 software
After installing the firmware, you can set up the LoRa client software as follows:

Download the LoRa-client Files: Access the LoRa-client files from our repository [here](https://github.com/DowneyX/LoRa-DataCon/tree/main/lora-client) repository. 

Transfer Files: Transfer these files to your ESP32 using tools like ampy or any other utility that allows you to manage files on your ESP32. You can customize the message interval or other parameters in the config.py or main.py file to suit your needs.

## Operation
With the firmware and software in place, follow these steps to set the ESP32 in motion:

**Reset ESP32:** Press the EN button on your ESP32 board to reset it. The device will begin sending data from the BME280 sensor at regular intervals via LoRa.

# Raspberry pi central processor.

## OS
In this guide, we will be using the latest version of Raspbian. You may opt for other Linux distributions if you prefer. We assume that you already have a working version of Raspbian installed on your Raspberry Pi. If not, you can follow the installation guide [here](https://www.raspberrypi.com/documentation/computers/getting-started.html#install-an-operating-system).

## Software
For the central processor LoRa server, follow these steps:

Download Software: Access the central processor software from our GitHub repository [here](https://github.com/DowneyX/LoRa-DataCon/tree/main/LoRa-server).

Setup and Execution: To initiate the software, follow these commands:

Activate the virtual environment:
`source env/bin/activate`
than to run the program run:
`python app.py`
You should now be able to receive messages from your ESP32 microcontroller on your Raspberry Pi central processor!
