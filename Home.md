# Welcome to the FDCAN_QueueBuffer wiki!

## Description
This project gives you a general idea on how to create a CAN data structure and ring buffer (queue) to save several received CAN messages. The CAN message will be parsed in the main while loop. It also has a queue for Tx CAN messages.

## Disclaimer!
This has not been tested in an actual CAN bus environment. This was quickly coded and may have some bugs. This project did however compile with no errors.

## Enable FIFO Interrupts
Be sure to enable the FIFO interrupts for each FDCAN peripheral 
![image](https://github.com/karlyamashita/FDCAN_QueueBuffer/assets/344712/5a4b8772-b772-4759-a443-ec30429774f5)

The CAN baud rate will need to be adjusted by user along with other parameters in the IOC file.

