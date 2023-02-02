## I2C protocol - **START and STOP**

I2C communication is initiated from the master device with an I2C start condition. If the bus is open, an I2C master may claim the bus for communication by sending an I2C START condition. To do this, the master device first pulls the SDA low and then pulls the SCL low. This sequence indicates that the master device is claiming the I2C bus for communication, forcing other master devices on the bus to hold their communication.
When the master device has completed its communication, it releases the SCL high and then releases the SDA high. This indicates an I2C STOP condition. This releases the bus to allow other masters to communicate or to allow for the same master to 11 communicate with another device.   

![Untitled Diagram drawio (21)](https://user-images.githubusercontent.com/106074838/215311332-33cd35b5-4e24-42cf-ad3b-55ffe06d9c61.png)

                 START and STOP  

## **What is I2C protocol.**    

I2c (Inter-Integrated Circuit) protocol is a serial communication protocol and is normally used for short distance communication means communication within same circuit board. It's a simple bus having 2 wires for data communication between master and slaves they are SDA and SCL. SDA is data signal line (Serial data), SCL is clock signal line(Serial clock used for all data communication).   
I2C supports multi-master and multi-slaves, so many masters can use the bus at a given time with some priority(arbitration). It is a half duplex protocol (either master or slave can send data at a time through SDA line). Either write or read operation can be performed via bus at a time.
 
## **Start and stop conditions in i2C.**   
I2c has extra start and stop bits called overhead bits. By default SDA and SCL lines have high impedance (because of the presence of pull up resistor on the bus, the bus lines are driven to logic high) hence by default, the bus lines will be in logic high condition (1). Whenever the SDA line is logic 0 and SCL line is logic 1, the masters can recognize the start condition and hence drives the data over the bus. After the successful transmission of data over the bus, SDA line is driven to logic high (1) and SCL will be in the same logic 1 state, this indicates the stop condition in i2c.    
**START CONDITION :** SDA = logic 0;  SCL = logic 1;       
**STOP CONDITION :** SDA = logic 1;   SCL = logic 1;    

## Is there any device in i2c to give priority to the master during arbitration?  
     
 NO, there is no external device for arbitration. In i2c masters doesn't have any priority, but priority is known by the slave address. Slaves which has most zeores in their address, and the during transfer of addresses from masters on the SDA bus, the first master which transfers the data '0' will have higher priority.     

## How data transfer is terminated by least priority master.       

Data transfer by multiple masters are terminated based on the wired-AND connection of the SDA bus between the masters. After AND-operation only single data is transferred over the bus, Now there will be comparison between the sda_o and sda_i of all the masters which were transferring data. The master whose sda_a and sda_i still getting matched will continue its transmission. But, the masters whose sda_o and sda_i are different will terminates its data transfer assuming another master has already taken the bus.  

## How i2c is zero dominant.  

I2c device has tristate buffer, which drives certain datas or values from master to slave. There is a pull resistor connected to the VCC end and no resistor towards the ground. Pull up resistance holds certain resistance value, hence flow of current will not be easy through that path. Incase if both Logic '1' and logic '0' is trying to be transmitted over the SDA bus, comparitively logic '0' can flow easily than logic '1' as the path for logic '0' is connected to ground with a zero resistance. Hence logic '0'(zero) is dominant in i2c.     

## What is a tri-state buffer?
   A digital buffer circuit whose output can be “electronically” disconnected from its output circuitry when required. This type of Buffer is known as a 3-State Buffer or more commonly a Tri-state Buffer.

A Tri-state Buffer act like as an input controlled switch with an output that can be electronically turned “ON” or “OFF” by means of an external “Control” or “Enable” ( EN ) signal input. This control signal can be either a logic “0” or a logic “1”. The signal resulting in the Tri-state Buffer being in one state allowing its output to operate normally producing the required output or in another state were its output is blocked or disconnected.

A tri-state buffer requires has two inputs. One is the data input and the other is the enable or control input as shown.
![tri](https://user-images.githubusercontent.com/113415528/215247963-313f73d0-95de-4367-a98d-23ef1ddb152a.png)

            Fig. Tri-state Buffer  

Truth table:  

|Data|Control/Enable|Output|
|------|-----|-------|
|0|0|z|
|1|0|z|
|0|1|0|
|1|1|1|                  
## How tristate buffer helps in driving values from master to slave.  
There are 3 pins for tristate buffer sda_oen/scl_oen, sda_0/scl_o and sda_i/scl_i. Let us see how datas are driven on SDA bus. if sda_oen is logic '1', tristate buffer is turned on and the value which is given at the input pin will be driven at the output pin as well. if sda_oen is logic '0', then the tristate buffer is turned off hence there will be no flow of data from the input pin to the output pin.   
    
**For logic '1' on SDA** : `sda_oen = 0 `; `sda_o = x `; `sda_i = Z` ; so value 'Z' is driven on the SDA bus which gets connected to the VCC end and hence logic '1' will be transferred on SDA bus. As there is a pullup resistor "Rp" the current will be limited and prevents damage of the device.                
**For logic '0' on SDA**: `sda_oen = 1 `; `sda_o = 0`; `sda_i = 0 `; so value '0' is driven on the SDA bus which gets connected to the Gnd end and hence logic '0' will be transferred on SDA bus. As there is no resistance in this path the current flow happens very easily.    

## How can you make i3c as dominant 1.   
 
Earlier we used a pullup resistor on the VCC end, and towards the ground, there was no resistance. Hence the path with low resistance had higher priority and zero was dominant. Now, in order to make i3c as dominant '1' remove the pullup resistor on the VCC end and place the pulldown resistor towards the ground end. Hence the path for flow on current(data) is easy towards the VCC, Hence logic 1 may have higher priority compared to logic '0'.   


## Can one master talk to another master or one slave talk to another in i2c protocol?   
The concept of master and slave is based on the addresses. 

## Features  
* Two wire communication so less space,less power,less interconnections.
* It is a true multi-controller bus, including collision detection and arbitration to prevent
data corruption if two or more controllers simultaneously initiate data transfer.
* Serial, 8-bit oriented, bidirectional data transfers can be made at up to 100 kbit/s in the
Standard-mode, up to 400 kbit/s in the Fast-mode, up to 1 Mbit/s in Fast-mode Plus, or
up to 3.4 Mbit/s in the High-speed mode.
* Serial, 8-bit oriented, unidirectional data transfers up to 5 Mbit/s in Ultra Fast-mode  
* default pull up resistors make less switching thus saves power avoiding power consumption. 