# Introduction
MM is currently implemented using mbed library. It is very convenient and easy to deploy on many platform already supported by arm bed. But MM is already implemented to easily remove mbed dependencies. Contributors are welcome to propose an implementation without any mbed references.
This guide will describe in detail all the mbed dependencies and will give guideline to remove mbed library from MM stack.
It is a mandatory step to reduce the memory foot print of the MM stack.
The ClassSTM32L0 proposes an implementation with non dependencies to Mbed library. 

# Mcu/platform Setup .
the Mbed os tools takes in charge the setup of the platform (clock configuration / peripherals init) . It is very convenient but not easily configurable. This code is executed before to jump in the main. 
Without mbed tools , user have to implement the setup of it mcu/board at the beginning of the main.

# Replace Current McuApi files
MMbed dependencies are only located in files of the repository [McuApi](https://github.com/LoRaWanMiniMouse/Mini-Mouse/tree/dev/McuApi) , this guide will review in detail these files .
## 1. Spi Api : 
Current MM implementation uses the SPI class already define in Mbed (SPI.h file of mbed library) .
The MM stack already implements a MMspi class to abstract the spi class from Mbed. To remove spi Mbed dependency, user have to implement the MMspi class with the following prototype : 
``` c++
class MMspi { 
public : 
    /** Create a SPI master connected to the specified pins
    *
    *  @param mosi SPI Master Out, Slave In pin
    *  @param miso SPI Master In, Slave Out pin
    *  @param sclk SPI Clock pin
    */
    MMspi( PinName mosi, PinName miso, PinName sclk ):pspi(mosi,miso,sclk) {// Must be completed};
    ~MMspi(){};
    /** Write to the SPI Slave and return the response
    *
    *  @param value Data to be sent to the SPI slave
    *
    *  @returns
    *    Response from the SPI slave
    */
    int write(int value){ 
        //return ( pspi.write( value ) );
       // Must be completed 
    };
    
    /** Configure the data transmission format
    *
    *  @param bits Number of bits per SPI frame (4 - 16)
    *  @param mode Clock polarity and phase mode (0 - 3)
    *
    * @code
    * mode | POL PHA
    * -----+--------
    *   0  |  0   0
    *   1  |  0   1
    *   2  |  1   0
    *   3  |  1   1
    * @endcode
    */
    void format(int bits, int mode = 0){// Must be completed};
        
    /** Set the spi bus clock frequency
    *
    *  @param hz SCLK frequency in hz (default = 1MHz)
    */
    void frequency(int hz = 1000000){// Must be completed};
}
```
 ## 2. Gpio Api : 
Current MM implementation uses the DigitalOut/In InterruptIn classes already define in Mbed .
The MM stack already implements a MMDigitalOut/MMDigitalIn/MMInterruptIn classes to abstract the DigitalOut/In/ InterruptIn classes from Mbed. To remove these Mbed dependencies, user have to implement the classes with the following prototype : 
```c++

class MMDigitalOut {
public :
    /** Create a DigitalOut connected to the specified pin
    *
    *  @param pin DigitalOut pin to connect to
    */
    MMDigitalOut(PinName pin) : DigOutMbed(pin) { // Must be completed};
        
    /** A shorthand for write the Pin value
    */
    MMDigitalOut& operator= (int value) {
        //DigOutMbed = value;
        //return *this;
        // Must be completed 
    }
};
```
```c++

class MMDigitalIn {
public :
    /** Create a DigitalIn connected to the specified pin
    *
    *  @param pin DigitalIn pin to connect to
    */
    MMDigitalIn(PinName pin) : DigInMbed(pin) {// Must be completed};
        
    /** An operator shorthand for read the pin value
    */
    operator int() {
        //return ( DigInMbed );
        // Must be completed
    }
};
```
```c++

class MMInterruptIn {
public:
    /** Create an InterruptIn connected to the specified pin
    *
    *  @param pin InterruptIn pin to connect to
    */
    MMInterruptIn(PinName pin) : InterruptInMbed ( pin ) { // Must be completed};
    
    /** Attach a function to call when a rising edge occurs on the input
    *
    *  @param func A pointer to a void function, or 0 to set as none
    */
    void rise(Callback<void()> func) {
        //InterruptInMbed.rise(func);
        // Must be completed
    }
```
Note : the last method ` void rise(Callback<void()> func)` is probably the most difficult part. The rise method have to be able to call a method of the current object which use the interrupt pin , in our case a RadioContainer object :
```c++
template <class R> void RadioContainer <R>::AttachIsr ( void ) {
    
     RadioGlobalIt.rise( callback ( this, &RadioContainer::IsrRadio ) );
     RadioTimeOutGlobalIt.rise( callback ( this , &RadioContainer::IsrRadio ) );
}
```
To do it mbed proposes a generic class : Callback, a part of this class could be reuse to implement the rise method of the class MMInterruptIn.
 ## 3. Timer Api : 
The current MM api timer implementation is mcu dependent, and have to be re written for an other mcu than the stm32L4.
The only depencies with mbed stack are the following functions : 
```c++
/** Waits for a number of seconds, with microsecond resolution (within
 *  the accuracy of single precision floating point).
 *
 *  @param s number of seconds to wait
 */
void wait(float s);
```
```c++
/** Waits a number of milliseconds.
 *
 *  @param ms the whole number of milliseconds to wait
 */
void wait_ms(int ms);

```
```c++
/** Send the microcontroller to deep sleep
 *
 * This processor is setup ready for deep sleep, and sent to sleep. This mode
 * has the same sleep features as sleep plus it powers down peripherals and clocks. All state
 * is still maintained.
 *
 * The processor can only be woken up by an external interrupt on a pin or a low power timer (or rtc )  interrupt.
 */
void sleep (void);
```
 ## 4. Serial Api (Optional) :
For debug purposes , MM can use serial connection as defined in [Define.h](https://github.com/LoRaWanMiniMouse/Mini-Mouse/blob/dev/MinimouseSrc/Define.h) :
``` c++
#if DEBUG_TRACE == 1
extern Serial pcf;
#define DEBUG_MSG(str)               pcf.printf(str)
#define DEBUG_PRINTF(fmt, args...)   pcf.printf(fmt, args)
``` 
Without mbed library, user have to implement a class Serial or at least a "printf" function.

