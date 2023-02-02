
<img src="https://user-images.githubusercontent.com/113414009/215675233-9f45a56f-b212-4dbc-b5b2-3a78e0c250b9.png" width="600" height="200">
    
  
As shown in the above figure after start, the address is being sent by the master telling the responder's address.we have a **read bit** can also be called as **inverted write bit** which describes the operation to be performed with the slave.    
* In the figure the shaded part means the bus is controlled by master and non-shaded or white bits says the bus is in the hands of slave.  
If R==1,then READ happens,  
If R==0,then WRITE happens,    

**WRITE operation :**    
* At the start the bus is in the hands of master when`START BIT = 0`is given by the master.
* We have `ADDRESS of SLAVE` starting from MSB after which the `READ BIT=0` is obtained after this the bus will be handed over to slave by arbiter to get `ACK=0`.
* After acknowledgement from the slave the bus will be handed back to the Master/controller to send `data`,after each `byte` the slave will respond with acknowledgment till all the data has being sent.
* When the operation is finished a stop bit `p`  will be sent indicating the end of operation and release of bus.

![image](https://user-images.githubusercontent.com/113414009/216313044-63ff47dc-374b-4bd9-ac1a-218190686a83.png)  

               Bit frame while write operation

**READ operation :**    
* READ happens similar to WRITE with `READ BIT=1` and ACK will be given by the Master this time.
* Here Master will be transmitter till address ACK is obtained and then the bus is handled to Slave and it will be the transmitter since then, seeking acknowledgment from master for each byte 
* Finally when all the data is being read,master will make the `negative ack` means will hold the bus high indicating the finish of transfer and gets hold of the bus back to give a stop bit saying finish of operation.
  
![image](https://user-images.githubusercontent.com/113414009/216313593-3c1f591a-840c-46a5-a65d-3aef5bf30c16.png)

            Bit frame while read operation

