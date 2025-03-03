
![image](https://github.com/user-attachments/assets/6ceee173-9077-4442-8ee6-7be136d3e54e)


ROUTER 1 CONFIGURATION:

Enable

Conf t

Hostname R1

Interface fastethernet 0/0

Ip address 192.168.0.1 255.255.255.0

No shutdown

Exit

Interface serial 0/0/0

Ip address 30.0.0.1 255.0.0.0

No shutdown

Exit

R2 CONFIGURATIONS 

Enable

Conf t

Hostname R2

Interface fastethernet 0/0

Ip address 20.0.0.1 255.0.0.0

No shutdown

Exit

Interface serial 0/0/0

Ip address 30.0.0.2 255.0.0.0

No shutdown 

Exit



MORE ROUTER 1 CONFIGURATIONS:

IP route 0.0.0.0 0.0.0.0 30.0.0.2

interface fastethernet 0/0

ip nat inside

exit

interface serial 0/0/0
IP nat outside

exit

![image](https://github.com/user-attachments/assets/403a4fcb-e570-4857-9f01-46c976e86ef9)
