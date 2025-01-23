In this lab, we used 1 router, 2 switches and multiple ethernet cords and on serial console cable to connect router to PC.

We then opened device manager to see what COM port it is using.

Then, we connected the cable to console port on router > powered on switch then opened Putty on workstation. 

Under Connection - Go to Serial and enter the following
Serial Line to Connect: COM port from Step 2
Bits per sec    :  9600 
Data bits       :     8 
Parity          :  none 
Stop bits       :     1 
Flow control    :  none
Under Session - Select Serial and change the COM port to the # from Step 2:
Click Open - Hit Enter and you should have access!

Next on putty, we manually set IP's for the router, and 2 laptops then on each kali box, we configured each box with the correct IP address. 

Then we tested router to each laptop witch was successful then laptop to laptop witch was also successful.

