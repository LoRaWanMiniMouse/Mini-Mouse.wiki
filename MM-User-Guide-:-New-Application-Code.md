# Introduction

This guide will describe how to implement a new application in MM source code.
MM source code contain an application specific directory : [UserCode](https://github.com/LoRaWanMiniMouse/Mini-Mouse/tree/dev/UserCode).
A basic application is given as example in [appli.cpp ](https://github.com/LoRaWanMiniMouse/Mini-Mouse/blob/dev/UserCode/appli.cpp)file. 
The uplink message is built in this file. In case of application downlink , this file will be probably the best place to analyse/decode it.

The [main.c](https://github.com/LoRaWanMiniMouse/Mini-Mouse/blob/dev/UserCode/main.cpp) manage the 
Lorawan process.
For more details about the main files given in example in this MM stack, read the dedicated wiki page.

## How to Create a Radio object :
Both sx1276, SX1261 radio are yet supported by MM. 
Radio directory contains the definition of the Radio Classes
Example to create an object sx1276 : 
##### `SX1276 RadioUser( LORA_SPI_MOSI, LORA_SPI_MISO, LORA_SPI_SCLK, LORA_CS, LORA_RESET );`
the [UserDefine.h](https://github.com/LoRaWanMiniMouse/Mini-Mouse/blob/dev/UserCode/UserDefine.h) file contains the pin declarations. Have to be set by the user according it board implementation.

## How to Create a LoRaWanObject :
MM implementation uses C++ template class. At the declaration of a lorawan object user have to give as template parameter the radio type ( in our example SX1276 ) and as parameter of the constructor the radio object itself.   
##### `LoraWanObject<LoraRegionsEU,SX1276> Lp( LoraWanKeys,&RadioUser,USERFLASHADRESS);`  

##  Region Settings
Up to now only EU868 region is supported by MM. But MM is written to easily integrate new region.
The region parameter type is also a template parameter of the lorawan object (example above).  

## LoraWan parameters



