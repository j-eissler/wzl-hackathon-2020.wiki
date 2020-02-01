This file contains the main functionality of the application.

It executes the following main tasks:
1. Read environment variables that contain required information like mqtt broker address or ports.
2. Create and intialize a new mqtt client instance 
3. Enter a loop that repeats at a specified interval, takes in mqtt data, formats it and sends it to ThingsBoard

These tasks are described in more detail in the following section:

## Environment variables
The advantage of using environment variables is that you can change them via the baleaCloud webinterface. 

There are different types of environment variables. This software uses **Application Environment Variables** and **Device Environment Variables**