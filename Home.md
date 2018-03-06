# Welcome to the GPIO_Thread wiki!
GPIO_Thread uses the [pulsedThread Library](https://github.com/jamieboyd/GPIO_Thread)for precise, independent timing of digital output pulses and trains on Raspberry Pi GPIO pins. This includes special functions like the PWM peripheral.
* SimpleGPIO_thread is a C++ class for simple pulse or train output on a single GPIO pin. A Python wrapper is provided for creating and controlling a SimpleGPIO_thread object from Python.
* HX711 is a C++ class to control an [HX711 Load Cell Amplifier](https://www.sparkfun.com/products/13879)HX711 load cell amplifier

## 1) Low Level Hardware Control

Class to get values from a HX711 Load Cell amplifier with scaling and taring
	Pin PD_SCK (clockPin) and DOUT (dataPin) are used for data retrieval, input selection, 
	gain selection and power down controls.
	When output data is not ready for retrieval, digital output pin DOUT is high.
	Serial clock input PD_SCK should be low. When DOUT goes to low, it indicates data is ready for retrieval.
	By applying 25~27 positive clock pulses at the PD_SCK pin, data is shifted out from the DOUT output pin.
	Each PD_SCK pulse shifts out one bit, starting with the MSB bit first, until all 24 bits are shifted out.
	The 25th pulse at PD_SCK input will pull DOUT pin back to high.
	Input and gain selection is controlled by adding a number of extra input PD_SCK pulses to the train
	after the data is collected

	PD_SCK Pulses   	Input channel   Gain
	25               		A              	128
	26               		B              	32
	27               		A              	64

	This code always runs the HX711 with high gain, input channel A, by using 25 pulses
		
	Data is 24 bit two's-complement differential signal
	min value is -8388608, max value is 8388607
	
	This maps onto a pulsedThread train with 25 pulses with 1 us delay and duration time
