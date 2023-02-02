## I2C  (Inter Integrated Circuit)

I2C is serial communication and synchronous protocol, that allows a master to initiate communication with a slave device.  
I2C connects many peripherals which work at slow speed, it is normally used for short distance communication means communication within same circuit board.
  
<img src="https://user-images.githubusercontent.com/110448382/215161279-772dc9cf-ac97-42cf-ac49-fb8c64da4534.png" width="500" height="250">  

          Figure 1: Basics of I2C communication protocol


I2C is a Bi-directional bus, meaning the master can both write to the slave and read from the slave.  
it is have two serial bus lines between master and slave, serial clock (SCL) and serial data (SDA). 
I2C is multi-master multi-slave.
it is half duplex (either master or slave can send data at same time through SDA line). either read or write operation possible via bus at a single time. 


**Block Diagram:**
     
<img src="https://user-images.githubusercontent.com/110448382/215161366-b939f561-fb2a-4e80-bab1-8fbc83b4268b.png" width="700" height="300" >

                         Figure 2: Diagram of I2C communication protocol



here in block diagram 5 device connected to the same I2C bus.
R1 and R2 are the pull-up register which required for I2c devices to communicate properly.  
If address width is 7-bit then we can have 128 slave addresses or if 10-bit then we can have 1024 slave addresses.

**SCL :** clock signal line (serial clock used for all data communication)  
**SDA :** data signal line (serial data)


**I2C communication speed :**  

-> Standard Mode : 100 Kbps  
-> Fast Mode : 400 Kbps  
-> Fast Mode Plus : 1 Mbps  
-> High-Speed Mode : 3.4 Mbps  
-> Ultra Fast Mode : 5 Mbps  
  
## Why I2C is needed?   
As the number of devices needed to be accumulated on the board increased there was a need of a simple protocol - no complex wiring,less power, multi_master and multi_slave communication. Then Philips(NXP semiconductors) came up with I2C that satisfied the need.     
**Features of I2C**  
 <img src="https://user-images.githubusercontent.com/110484152/215243303-30006d03-5a1f-4d28-8de5-b0123dfe4f7c.png" width="400" height="200">
                                                  
               Block diagram of an I2C system  

* I2C requires a mere two wires, like asynchronous serial, but those two wires can support up to 128 peripheral devices. Also, unlike SPI, I2C can support a multi-controller system, allowing more than one controller to communicate with all peripheral devices on the bus (although the controller devices can't talk to each other over the bus and must take turns using the bus lines).
* Data rates fall between asynchronous serial and SPI,most I2C devices can communicate at 100kHz or 400kHz. There is some overhead with I2C for every 8 bits of data to be sent, one extra bit of meta data (the "ACK/NACK" bit) must be transmitted.
* The hardware required to implement I2C is more complex than SPI, but less than asynchronous serial. It can be fairly trivially implemented in software.   


