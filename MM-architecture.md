**MM architecture**

***

This page describes the architecture of the MM stack, the various processes running, the stack main state machine and the way timing critical and non-timing critical operations are handled.

***

The stack operation requires 3 main components:

**The LoRaWAN_process() function**
This function manages the state of the MAC and performs all the computation intensive (crypto) tasks of the MAC.
This function must be called periodically by the user’s application whenever the state of the MAC is NOT idle. The function is not timing critical, can be called at any time and can be interrupted by any IRQ (including the user’s IRQ). The only requirement is that this function must be called at least once between the end of the transmission and the beginning of the RX1 slot and once between the RX1 and RX2 slot. Therefore when the stack is active (state different from idle) a call periodicity of roughly 500mSec is recommended. The function can be called as often as wanted and may be called as many times as the user wants. When the function has no work to perform it returns immediately. The simplest application code to send a packet would therefore look like this:

> send_packet();  
> while (LoRaWAN_state != idle)  
> {  
> sleep(500msec);  
> LoRaWAN_process();  
> }  
> sleep_until_next_packet();  



**The radioISR routine**
This routine is called every time the radio produces an IRQ (rx_finished,tx_finished or time_out). The code executed depends on the state of the radio and the state of the MAC as set by the lorawan_process() function.
This routine is as short as possible and shall never take the MCU for more than a milli-second. 
This routine is un-interruptible, meaning that if a user’s IRQ is triggered during the execution of this routine, it will have to wait the end of the routine to be processed.

**The timerISR routine**
This routine is called when the dedicated MAC timer trigs. The code executed depends on the state of the radio and the state of the MAC as set by the lorawan_process() function.
This routine is as short as possible and shall never take the MCU for more than a milli-second.
This routine is un-interruptible, meaning that if a user’s IRQ is triggered during the execution of this routine, it will have to wait the end of the routine to be processed.

This architecture allows the user to perform timing critical operations in its application (example: read a sensor every 50mSec precisely) while running the MM stack on the same MCU. In that case the user must take care to call the LoRaWAN_process() only when there is sufficient time available before the next sensor acquisition. This can be achieved very simply by calling the LoRaWAN_process() function only immediately after a sensor reading. The radioISR and timingISR functions take a lot less than a mSec to return on a typical ARM platform and should have a minimal impact on the application timing (will delay the sensor reading operation by at most 1mSec in the worst case).

***

