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


## To configure MM stack user have to :
1. Create a radio type and a radio object : 
``` c++
SX1276  RadioUser( LORA_SPI_MOSI, LORA_SPI_MISO, LORA_SPI_SCLK, LORA_CS, LORA_RESET );
```
2. Set the LoRaWan Keys and select between APB/OTA mode 

this is done filling a `sLoRaWanKeys` structure : 
```c++
sLoRaWanKeys  LoraWanKeys ={LoRaMacNwkSKeyInit, LoRaMacAppSKeyInit, LoRaMacAppKeyInit, AppEuiInit, DevEuiInit, LoRaDevAddrInit,OTA_DEVICE};
```
Note : In APB mode only ` LoRaMacNwkSKey `, `LoRaMacAppSKey` and `LoRaDevaddr` are relevant.
       In OTA mode only ` LoRaMacAppKey`, `AppEuiInit` and  `DevEuiInit` are relevant.

3. Finally, create a LoRaWan Object : 

 This object requires in template parameters : the radio type, and the Region type.

 This object requires as parameters : the keys structure, the radio object itself, and the Flash address (to store context).
```c++
 LoraWanObject<LoraRegionsEU,SX1276> Lp( LoraWanKeys,&RadioUser,USERFLASHADRESS); 
```
## Build the Tx Frame :
In the [appli.cpp](https://github.com/LoRaWanMiniMouse/Mini-Mouse/blob/dev/UserCode/appli.cpp) creates the applicative Tx payload. 
User have to selects a Lora Port , a Msg Type and set the userpayload size : 
``` c++
    UserFport       = 3;
    UserPayloadSize = 14;
    MsgType = UNCONF_DATA_UP; 
```
User have to choose the DataRate strategy (as describe in [architecture](https://github.com/LoRaWanMiniMouse/Mini-Mouse/wiki/MM-architecture#mm-data-rate--radio-parameters-selection))
``` c++
eDataRateStrategy AppDataRate = STATIC_ADR_MODE; 
Lp.SetDataRateStrategy( AppDataRate );
```