# Welcome to the FDCAN_QueueBuffer wiki!

## Description
This was a request from a STM32 user needing some help. This project gives you an idea on how to create a CAN bus gateway. It shows you how to create a CAN data structure and ring buffer (queue) to save several received CAN messages. Depending on how much data is being passed through, you may need to increase the queue size. The CAN message will be parsed in the main while loop. It also has a queue for Tx CAN messages.

When parsing the CAN messages, you have the option to manipulate the data and pass the data through to the other CAN bus side. 

## Disclaimer!
This has not been tested in an actual CAN bus environment and I also don't have this particular STM32H750 development board. This was quickly coded and may have some bugs. This project did however compile with no errors. I no longer have access to a FDCAN bus analyzer so I can't test FD format reliability but Classic CAN format should work fine. 

## Enable FIFO Interrupts
Be sure to enable the FIFO interrupts for each FDCAN peripheral 
![image](https://github.com/karlyamashita/FDCAN_QueueBuffer/assets/344712/5a4b8772-b772-4759-a443-ec30429774f5)

The CAN baud rate will need to be adjusted by user along with other parameters in the IOC file.

