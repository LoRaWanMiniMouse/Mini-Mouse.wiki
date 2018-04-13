# Introduction
This guide will give a description of the 3 examples main files already implemented with MM stack.
These files are named : 
 1. main.cpp
 2. main4certification.cpp
 3. CraZyMain.cpp

# Detailed review of [main.cpp](https://github.com/LoRaWanMiniMouse/Mini-Mouse/blob/dev/UserCode/main.cpp)
This main file give an example of a usual LoRaWan application implementation.
In this example, the application layer process periodically the following sequence  :  
1. Build a LoRa Tx frame, 
2. Send this frame with the MM stack, 
3. in case of LoRa downlink, manages the receive frame,
4. goto to sleep.


To configure MM stack user have to :
Set the LoRaWan Keys and select between APB/OTA mode , this is done filling a `sLoRaWanKeys` structure : 
```c++
sLoRaWanKeys  LoraWanKeys ={LoRaMacNwkSKeyInit, LoRaMacAppSKeyInit, LoRaMacAppKeyInit, AppEuiInit, DevEuiInit, LoRaDevAddrInit,OTA_DEVICE};
```
Note : In APB mode only ` LoRaMacNwkSKey `, `LoRaMacAppSKey` and `LoRaDevaddr` are relevant.
       In OTA mode only ` LoRaMacAppKey`, `AppEuiInit` and  `DevEuiInit` are relevant