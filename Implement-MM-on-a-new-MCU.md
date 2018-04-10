# Introduction
The current MM propose an implementation running on a STM32L4, But the MM stack is written in order to be easily port on an other mcu.

# First Case : New Mcu/platform already support by mbed : 

Create a new project as describe in [MM compilation guide](https://github.com/LoRaWanMiniMouse/Mini-Mouse/wiki/MM-Compilation-Guide).
Replace the NUCLEO_L476RG target by the new target platform at the compilation step : [compiling program](https://github.com/LoRaWanMiniMouse/Mini-Mouse/wiki/MM-Compilation-Guide#compiling-the-program).
Flash Api and Timer Api will also be replaced as described in the next chapter.
 