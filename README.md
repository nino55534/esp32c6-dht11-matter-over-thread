# esp32c6-dht11-matter-over-thread


## Development Environment and Setup

The development environments used for this project were **ESP-IDF** and **ESP-Matter**, which are the official frameworks provided by Espressif for programming ESP32 chips. Installing these environments can sometimes be challenging.

Everything you need for instalation can be found here https://docs.espressif.com/projects/esp-matter/en/latest/esp32/
check out:
2. Developing with the SDK
-1 ESP-IDF Setup
-2 ESP Matter Setup

Although integration with **Visual Studio Code** is possible, running the framework directly from the terminal provides better control and clearer insight into the development environment. At the moment, **Arduino IDE cannot be used** for this type of implementation because it does not yet provide official Thread support for ESP32 boards.

---

## Connecting esp32c6 and Dirigera hub via thread

Implementing **Matter over Thread** from scratch can be complex, therefore it is recommended to use the provided example projects as a starting point. These examples are located in the `examples` directory inside the `esp-matter` folder created during installation.

For this project, the official **Light example** from ESP-Matter was used as a starting point and then modified according to the requirements of the temperature sensor implementation. Instead of building the Matter stack from scratch, the existing implementation was adapted to support temperature measurement and reporting.

All code segments that were not necessary for this project were commented out. These modifications are clearly visible in the project source files.

Using the Light example as a base significantly simplified the development process and ensured stable Matter over Thread functionality while allowing customization for the DHT11 temperature sensor.

Set up enviornment with export.sh 
```bash
~/esp/esp-idf/export.sh
~/esp/esp-matter/export.sh
```

From the same terminal navigate to the directory where your code is located, for example:
```bash
cd ~/esp/esp-matter/examples/light
```

```bash
idf.py set-target esp32c6
```


```bash
idf.py menuconfig
```
After menuconfig command, window should pop up. With / you can search for components we want to manipulate.

CONFIG_OPENTHREAD_ENABLED=y
CONFIG_OPENTHREAD_SRP_CLIENT=y
CONFIG_OPENTHREAD_DNS_CLIENT=y
CONFIG_OPENTHREAD_LOG_LEVEL_DYNAMIC=n
CONFIG_OPENTHREAD_LOG_LEVEL_NOTE=y
CONFIG_OPENTHREAD_CLI=n
CONFIG_LWIP_IPV6_AUTOCONFIG=n
CONFIG_LWIP_IPV6_NUM_ADDRESSES=8
CONFIG_LWIP_MULTICAST_PING=y
CONFIG_USE_MINIMAL_MDNS=n
CONFIG_ENABLE_EXTENDED_DISCOVERY=y
CONFIG_ENABLE_WIFI_STATION=n
CONFIG_ENABLE_WIFI_AP=n (this setting should be set to n by deafult when you save your configuration)


```bash
idf.py build
idf.py flash monitor 
```
If the correct port is not selected automatically, you can manually specify it:
```bash
ls /dev/tty.*   # identify your device port
idf.py -p /dev/xxxx flash monitor
```
If everything is running, you can scan QR code with Dirigera app. QR code can be found here:
https://docs.espressif.com/projects/esp-matter/en/latest/esp32/developing.html#commissioning-and-control


## Overview
The **DHT11** is a sensor used for measuring air temperature and humidity.  
In this project, only the **temperature measurement** is used. The sensor operates in a temperature range of **0–50 °C**.

The sensor is connected on a breadboard using three pins:

- **VCC** – 3.3 V  
- **DATA**  
- **GND**

The **DATA** pin is connected to the ESP32-C6 and uses a **pull-up resistor**.  
Sensor readings are performed periodically every **5 minutes**.

The **ESP32-C6** microcontroller provides built-in **Thread, BLE, and Wi-Fi** connectivity. In this project, the **Matter** application layer running over the **Thread** protocol is used.

---

## Matter over Thread Communication
To enable successful communication between the ESP32-C6 device and the **Dirigera Hub**, an application layer protocol above Thread is required. **Matter** was selected because Thread alone does not provide interoperability, while Matter enables universal communication between smart devices regardless of vendor.

The ESP32-C6 is configured as a **Matter over Thread** device and is added to the Dirigera Hub using a **Matter QR code** through the mobile application.  
After successful pairing, the ESP32-C6 sends measured temperature data to the Dirigera Hub.

The hub must connect to the device within the **commissioning window (300 seconds)**. After commissioning is completed and clusters and attributes are established, the temperature values become visible in the application.

---

## Development Environment
The following development environments were used:

- **ESP-IDF**
- **ESP-Matter**

These environments provide example templates containing predefined configurations such as:

- Flash memory configuration
- FreeRTOS settings
- OpenThread stack configuration
- Matter configuration

Before running `idf.py build`, configurations must be adjusted in **menuconfig** to enable **Thread communication** and disable **Wi-Fi**.

Predefined **CMakeLists** files define how the project is built by specifying `.cpp` and `.c` source files included in the build. Using the provided templates proved to be the most reliable approach and reduced build errors.


