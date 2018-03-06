# Welcome to the GPIO_Thread wiki!
GPIO_Thread uses the [pulsedThread Library](https://github.com/jamieboyd/GPIO_Thread) for precise, independent timing of digital output pulses and trains on Raspberry Pi GPIO pins. This includes special functions like the PWM peripheral.
* SimpleGPIO_thread is a C++ class for simple pulse or train output on a single GPIO pin. A Python wrapper is provided for creating and controlling a SimpleGPIO_thread object from Python.
* HX711 is a C++ class to control an [HX711 Load Cell Amplifier](https://www.sparkfun.com/products/13879) HX711 load cell amplifier.

## 1) Low Level Hardware Control

1. GPIOlowLevel.h	- address offsets, plus macros and functions for low level access
2. GPIOlowLevel.cpp	- functions for peripheral mapping and global variables for those mappings

GPIOlowLevel.h provides constants containing address offsets, plus macros and functions for low level access to Raspberry Pi GPIO peripherals, without using a third-party library for peripheral access. The classes below all use the code in these two files.

The base address for peripheral access is different between different Pi versions. A constant defines which Raspberry Pi board to use. Comment out exactly one of the following 2 lines:

    //#define RPI
    #define RPI2

Define RPI2 if using a Raspberry Pi 3. It is expected that very few people will still be using a Raspberry Pi 1.

Low level memory for GPIO can be accessed through the newer /dev/gpiomem interface which does not require root access. Unfortunately, the PWM and clock hardware are NOT accessible through /dev/gpiomem, and must be accessed through /dev/mem, which requires running your programs with sudo or gksudo to get root access. A constant is defined for each interface:

    #define IFACE_DEV_GPIOMEM	1	// use this only for GPIO
    #define IFACE_DEV_MEM	0	// use this for GPIO or PWM and/or clock access

As a user of the classes described below, all you need to know is to use sudo or gksudo when accessing anything other than the GPIO peripheral, and the class (e.g. SimpleGPIO_thread) will use the appropriate interface.

GPIOlowLevel.cpp contains utility functions for peripheral mapping and global variables for the mappings. With the memory mappings available globally, only one instance is needed. The number of threads using each peripheral is also tracked, so the memory mapping can be deleted when it is no longer needed.
    bcm_peripheralPtr GPIOperi = nullptr; // memory mapping for GPIO peripheral
    int GPIOperi_users=0;  // number of threads using the GPIO peripheral mapping

## 2) SimpleGPIO_thread for Pulses and Trains
1. SimpleGPIO_thread.cpp/h	- C++ class for a thread to do a pulse or a train of pulses on a GPIO pin
2. SimpleGPIO_tester.cpp	- C++ application using SimpleGPIO_thread to do software pulse width modulation
3. SimpleGPIO_Py.cpp		- C++ code for a Python module to make and use a SimpleGPIO_thread from Python
4. SimpleGPIO_setup.py		- Python code to make and install the ptSimpleGPIO Python library
5. PTSimpleGPIO.py		- Python code that wraps the ptSimpleGPIO module in a Python object interface
6. PTSimpleGPIO_test.py		- Python code with tests for PTSimpleGPIO. May require oscilloscope, LED, or piezo

int pin, int polarity, unsigned int delayUsecs, unsigned int  durUsecs, unsigned int nPulses, int accuracyLevel

## 3) HX711 Load Cell Amplifier
* HX711.cpp/h		- C++ class to operate an HX711 Load Cell amplifier, with scaling and taring
* HX711_runner.cpp	- C++ application that makes an HX711 object and uses it to read weights
* HX711_Py.cpp		- C++ code to make a Python module to make and use an HX711 object from Python
* HX711_setup.py	- Python code to compile and install the HX711 Python module
* HX711.py		- Python code that wraps the HX711 module in a Python object interface

HX711 is a class to get values from an HX711 Load Cell amplifier. This entails writing a train of pulses on a clock pin while concomittantly reading from a data pin. The same pins are also used for input selection, gain selection and power down controls. When output data is not ready for retrieval, the data pin is held high by the HX711. While waiting for data to be ready, the clock pin should be held low by the Pi. When the data pin goes to low, it indicates data is ready for retrieval. By applying 25~27 positive clock pulses at the clock pin, data is shifted out from the data output pin of the HX711. Data is 24 bit two's-complement differential signal, min value is -8388608, max value is 8388607. Each clock pulse shifts out one bit, starting with the MSB bit first, until all 24 bits are shifted out. On the 25th pulse of the clock pin, the HX711 will pull the data pin back to high.

Input and gain selection is controlled by adding a number of extra input clock pulses to the train after the data is collected:

	Clock Pulses   Input channel   Gain
	25              A              128
	26              B              32
	27              A              64

The HX711 class always runs the HX711 with high gain, input channel A, by using 25 pulses. This maps onto a pulsedThread train with 25 pulses with 1 us delay and duration time. The number of weights obtained is set by the number of trains requested. The timing, number of pulses in the train, and threading is controlled by the pulsedThread superclass. The GPIO reading and writing is thus done from a separate thread. Note that only GPIO access is needed, so the HX711 class can be used without need of root access.

