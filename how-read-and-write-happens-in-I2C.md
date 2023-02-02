
<img src="https://user-images.githubusercontent.com/113414009/215675233-9f45a56f-b212-4dbc-b5b2-3a78e0c250b9.png" width="600" height="200">
    
  
As shown in the above figure after start, the address is being sent by the master telling the responder's address.we have a **read bit** can also be called as **inverted write bit** which describes the operation to be performed with the slave.    
* In the figure the shaded part means the bus is controlled by master and non-shaded or white bits says the bus is in the hands of slave.  
If R==1,then READ happens,  
If R==0,then WRITE happens,    

**WRITE operation :**    
At the start the bus is in the hands of master when`START BIT = 0`is given by the master we have `ADDRESS of SLAVE =A6 A5 A4 A3 A2 A1 A0` starting from MSB after which the `READ BIT=0` is obtained  and the`ADDRESS of REGISTER=B6 B5 B4 B3 B2 B1 B0`followed by the`ACK=0`made by slave

![image](https://user-images.githubusercontent.com/113414009/215694891-e442cb6a-78f8-46bc-b158-6f79c8f9c3dc.png)


**READ operation :**  
Master while reading,sends start bit followed by address and at the end of address read bit is given as HIGH so master will read the data from particular register at that address from respective slave as shown,(see the red part)
  
![image](https://user-images.githubusercontent.com/113414009/215695122-0fa48d77-d84e-44aa-9750-d454ffc4e9c4.png)    
  
[REFERENCE](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwjn96iih_H8AhWVZ2wGHUTuCZQQFnoECA0QAw&url=https%3A%2F%2Fwww.ti.com%2Flit%2Fslva704&usg=AOvVaw2y9NsjvSmjzkF_5xn_OnYH)
