* **Only two buses SDA and SCL each of one bit capacity means only one bit can be transferred at a time.**
* **initially they are pulled up means HIGH by default.**
* **To start a transaction open drain should drive low means SDA should go '0'**
* **As we can send only one bit at a time it consumes many clock cycles for a transfer based on data bits and address bits ,acknowledgement bits  and start and stop bits. start 1 bit,address 7 or 10 (fix only one),ack 1 bit,data 8 bits,ack 1 bit,stop 1 bit.**
* **In address MSB is sent first.**
* **For continuous transfer the address remains same but data is sent back to back alongwith ack bits.**
* **To start the sda line goes high to low and scl is high**
* **To stop the sda line goes low to high. and scl is high**
