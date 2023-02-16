
<img src="https://user-images.githubusercontent.com/113415528/219329231-39705c37-bef8-4103-85df-fce48ebec7a3.png" width="600" height="400">    
  
In general any i2c device has above type of pins which are internally maintained as shown so while verifying we need to connect these according to their respective functionality like assigning sda_i to sda_o only when sda_o is "0" with enable being high.  

## PULL UP resistor concept  
I2C has a pull up resistor to keep the buses high.