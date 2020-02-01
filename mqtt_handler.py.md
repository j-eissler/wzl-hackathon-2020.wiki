This file contains the main functionality of the application.

It executes the following main tasks:
1. Read environment variables that contain required information like mqtt broker address or ports.
2. Create and intialize a new mqtt client instance 
3. Enter a loop that repeats at a specified interval, takes in mqtt data, formats it and sends it to ThingsBoard

These tasks are described in more detail in the following section:

## Environment variables
The advantage of using environment variables is that you can change them via the baleaCloud webinterface to adjust your devices to your network.

There are different types of environment variables. In this project we use **Application Environment Variables** and **Device Environment Variables**

### Application Environment Variables
These apply to every device running the application. Therefore they are useful if you want to specify settings that apply to multiple devices. In our case we only had one robot arm that provided data so we used **Application Environment Variables** to assign most of the mqtt and dashboard settings.

### Device Environment Variables
These only apply to the device that they belong to. They also **override** Application Environment Variables that have **the same name**. Therefore they can be used to change settings that are different for a specific device. We used them to provide the token that is needed to acces the ThingsBoard dashbaord since this token is unique for every device.

Environment Variables can be set from the "Environment Variables" tab in the balenaCloud webinterface.
[[https://github.com/j-eissler/wzl-hackathon-2020/blob/master/img/environment_variables_1.png]]

The mqtt_handler.py script requires the following environment to be set to work properly:
* **mqtt_broker_address**\
IP-Address of the mqtt broker that provides data.\
E.g.: 192.168.1.7
* **mqtt_broker_port**\
Port that the mqtt broker listens on.\
Standard: 1883
* **mqtt_broker_topic**\
Topic which this script should subscribe to.\
E.g. /tracedata
* **thingsboard_address**\
IP-Address of the ThingsBoard server.\
E.g. 192.168.11.37
* **thingsboard_port**\
Port that the ThingsBoard web api listens on.\
Standard: 9090
* **thingsboard_protocol**\
Protocol that the ThingsBoard webinterface uses.\
Either 'http' or 'https'
* **thingsboard_update_interval**\
Interval in which mqtt data is sent to ThingsBoard.\
Specified in seconds. Be aware that to many POST request can cause problems with updating your dashboard.


## MQTT Client