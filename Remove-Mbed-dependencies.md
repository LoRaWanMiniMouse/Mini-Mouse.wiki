# Introduction
MM is currently implemented using mbed library. It i very convenient and easy to deploy on many platform already supported by arm bed. But MM is already implemented to easily remove mbed dependencies. Contributors are welcome to propose an implementation without any mbed references.
This guide will describe in detail all the mbed dependencies and will give guideline to remove mbed library from MM stack.
It is a mandatory step to reduce the memory foot print of the MM stack.

# Mcu/platform Setup .
the Mbed os tools take in charge the setup of the platform (clock configuration / peripherals init) . It is very convenient but not easily configurable. This code is executed before to jump in the main. 
Without mbed tools , user have to implement the setup of it mcu/board at the beginning of the main.

# Easy Part
The current MM code already include few api files to abstract the mcu dependencies.
  
