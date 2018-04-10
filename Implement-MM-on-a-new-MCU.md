# Introduction
The current MM propose an implementation running on a STM32L4, But the MM stack is written in order to be easily port on an other mcu.

# First Case : New Mcu/platform already support by mbed : 

Create a new project as describe in [MM compilation guide](https://github.com/LoRaWanMiniMouse/Mini-Mouse/wiki/MM-Compilation-Guide).
Replace the NUCLEO_L476RG target by the new target platform at the compilation step : [compiling program](https://github.com/LoRaWanMiniMouse/Mini-Mouse/wiki/MM-Compilation-Guide#compiling-the-program).
Flash Api and Timer Api will also be replaced as described in the next chapter.

# Second Case : New Mcu/platform not supported by Mbed: 
 ## Remove Mbed dependencies :
This [guide](https://github.com/LoRaWanMiniMouse/Mini-Mouse/wiki/Remove-Mbed-dependencies) describes in detail how to remove mbed depencies.
 ## Flash Api :

The MM stack saves in flash the LoRaWan context in order to restart (after reset or power off) without loosing the LoRa context exchanged with the network server.
The `class Flash` is mcu dependent and have to be implemented in case of a new mcu. The following methods must be completed :
``` c++
class Flash { 
public: 
    Flash(); 
    ~Flash(); 

    /** Initialize a flash IAP device 
     * 
     *  Should be called once per lifetime of the object. 
     *  @return 0 on success or a negative error code on failure 
     */ 
    int init(); 
 

    /** RestoreContext data from a flash device.  
     * 
     *  This method invokes memcpy - reads number of bytes from the address 
     * 
     *  @param buffer Buffer to write to 
     *  @param addr   Flash address to begin reading from 
     *  @param size   Size to read in bytes 
     *  @return       0 on success, negative error code on failure 
     */ 
    int RestoreContext(uint8_t *buffer, uint32_t addr, uint32_t size); 

 
    /** StoreContext data to flash
     *  To be safer this function have to implement a read/check data sequence after programation 
     *  
     * 
     *  @param buffer Buffer of data to be written 
     *  @param addr   Flash Address to begin writing to,
     *  @param size   Size to write in bytes,
     *  @return       0 on success, negative error code on failure 
     */ 
    int StoreContext(const void *buffer, uint32_t addr, uint32_t size); 

 
    /** Erase sectors 
     * 
     *  The state of an erased sector is undefined until it has been programmed 
     * 
     *  @param addr Address of a sector to begin erasing, 
     *  @param size Size to erase in bytes,
     *  @return     0 on success, negative error code on failure 
     */ 
    int erase(uint32_t addr, uint32_t size);  

 
    /** Get the flash start address  
     * 
     *  @return Flash start address  
     */ 
    uint32_t get_flash_start(); 

 
    /** Get the flash size 
     * 
     *  @return Flash size  
     */ 
    uint32_t get_flash_size(); 
}; 
```
## Rtc Api :
MM stack uses the low power RTC running on the low power clock. The following functions have to be implemented in case of a new MCU :
Important Note : Except at the beginning the RTC counter couldn't never be modified. (only read) 
``` c++
    /*!
    * RtcInit Function
    * \remark must be called before any call to initiliaze the timers
    * \param [IN]   void
    * \param [OUT]  void       
    */
    void     RtcInit            ( void ) ;
    
    /*!
    * RtcGetTimeSecond : return the Current Rtc time in Second 
    * \remark is used for :
    * \remark scheduling autonomous retransmissions (for exemple NbTrans) , transmitting MAC answers , basically any delay without accurate time constraints
    * \remark also used to measure the time spent inside the LoRaWAN process for the integrated failsafe
    * \param [IN]   void
    * \param [OUT]  uint32_t RTC time in Second       
    */
    uint32_t RtcGetTimeSecond       ( void ) ;
   /*!
    * RtcGetTimeMs : return the Current Rtc time in Ms 
    * \remark is used to timestamp radio events (end of TX), will also be used for future classB
    * \remark this function may be used by the application.
    * \param [IN]   void
    * \param [OUT]  uint32_t Current RTC time in ms wraps every 49 days       
    */
    uint32_t RtcGetTimeMs  ( void ) ;
```

##  Low Power Timer Api :
MM stack requires a low power timer (still running in deep sleep mode), this timer expires when the target time of reception windows is reached (RX1 or RX2). The [TimerIsr Routine ](https://github.com/LoRaWanMiniMouse/Mini-Mouse/blob/dev/MinimouseSrc/TimerIsrRoutine.cpp)is called when this timer trigs.
NOTE : This timer interruption have to set with the highest priority.     
In Case of new mcu, the following ` class LowPowerTimerLoRa ` have to be implemented :
```c++
    /*!
     * Constructor of LowPowerTimerLoRa
     *\remark This timer is dedicated to the LoraWanObject. It CANNOT be used by the application. This timer must be able to wake up the mcu when it expires.
     * \param [IN]  void
     * \param [OUT] void         
     */    
    LowPowerTimerLoRa          ( );
    ~LowPowerTimerLoRa         ( ){};
        
    /*!
    * LowPowerTimerLoRa Init
    *\remark initializes the dedicated LoRaWAN low power timer object. MCU specific.
    * \param [IN]  void
    * \param [OUT] void         
    */
    void LowPowerTimerLoRaInit ( void );
    /*!
    * LowPowerTimerLoRa AttachMsecond
    *
    * \param void (* _Func) (void *) a static method member of the current Obj
    * \param *_obj a pointer to the current objet
    * \param int delay in ms delay should be between 1ms and 16s.
    * \param [OUT] void         
    * \remark the code  Func =  _Func ; and obj  = _obj; isn't mcu dependent , and could be keep as already implemented
    * \remark starts the LoRaWAN dedicated timer and attaches the IRQ to the handling Interrupt Service Routine in the LoRaWAN object.
    */
    void StartTimerMsecond     ( void (* _Func) (void *) , void * _obj, int delay) ;
        
    /*!
    *  timerISR
    * \remark    Do Not Modify 
    */
    void timerISR              ( void ) { Func(obj); };
};
``` 



## Sleep Api :
MM stack itself doesn't require to set the mcu in deep sleep mode. But the main given as example demonstrate how to use the mm stack to reach a very low consumption. The following functions have to be implemented in case of a new MCU :

``` c++

    /*!
    * A function to set the mcu in low power mode  for duration seconds
     * \remark inside this function watchdog has to be manage to not reset the mcu
     * \param [IN]   int delay 
     * \param [OUT]  void       
     */
    void     GotoSleepSecond    ( int delay );
    
    /*!
    * A function to set the mcu in low power mode  for duration in milliseconds
    * \remark this f
    * \param [IN]   int delay 
    * \param [OUT]  void       
    */
    void     GotoSleepMSecond   ( int delay );
```
      
## Watchdog Api :
MM stack itself doesn't require to activate the watchdog protection. But the main given as example demonstrate how to use the watchdog to improve the robustness of the end user application. The following functions have to be implemented in case of a new MCU :
``` c++
#define WATCH_DOG_PERIOD_RELEASE 30 // this period have to be lower than the Watch Dog period of 32 seconds
    /* A function to init and start the Watchdog 
    * \remark The expired period = WATCH_DOG_PERIOD_RELEASE seconds
    * \param [IN]   void  
    * \param [OUT]  void       
    */
    void WatchDogStart ( void ) ;

    /* A function to release the Watchdog 
    * \remark Application have to call this function periodically (with a period <WATCH_DOG_PERIOD_RELEASE)
    *         If not , the mcu will reset.
    * \param [IN]   void  
    * \param [OUT]  void       
    */
    void WatchDogRelease ( void ) ;
```
