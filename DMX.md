# What is DMX?
DMX is a communication standard that is designed to allow for communication of data between lighting fixtures, and lighting consoles. DMX lines are grouped into universes. One DMX universe can contain up to 512 values, called addresses. These address can represent any number between 0, and 255. An address can represent anything. It can represent a value of intensity, or a value of color, or even where a moving head light is pointed. 

![image](https://github.com/user-attachments/assets/89e7e757-9ea1-4866-a9bc-4313d98c79fa)


# DMX over network
Many lighting infrastructures now use network standards such as sACN, or ETC NET. These are just methods of communication between devices close to to DMX, but are les limiting. Many network implementations allow for two way communication, and also have the capacity for multiple universes per network. This allows for all your dmx and lighting data to be transmitted over a single ethernet cable. This also allows for multi console lighting networks.

![image](https://github.com/user-attachments/assets/2d4dbfbf-987d-4bdf-85bf-fdeb679ee0f3)


# 16 bit communication
Some fixtures such as moving head lights need more fine control than 255 values. For example, a moving head light needs to have precise movement. The solution is to use two 8 bit channels, to produce one 16 bit channel. This increases the amount of values from 255, to 65,535 values. This is something you would program in at the console level.

![image](https://github.com/user-attachments/assets/30c5070f-7a4f-4ab7-a626-6f93f01d62e8)


