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
* **thingsboard_token**\
Token needed to access the ThingsBoard rest api.
This token is unique to each device.

## MQTT Client
The mqtt client is connected to the broker using the environment variables explained above. 
Then a callback method is specified that gets called whenever the client receives new messages on the subscribed topic. This method stores the raw string received from the broker in the variable `current_mqtt_message`. This allows us to access the latest mqtt message whenever we want instead of having to handle a new message when the broker sends one. That way the administrator can set the environment variable `thingsboard_update_interval` to suit his needs while avoiding too much unnecessary traffic.
The command `mqtt_client.loop_start()` enables the mqtt client and lets it listen to all incoming messages on subscribed topics. 

We then use our own loop to control how often we want format the mqtt data and send it to ThingsBoard.


## Format Raw Input
The function `format_raw_input(raw_mqtt_input)` takes in the string from the variable `current_mqtt_message`, removes unwanted characters and separates the information segments into a list. This makes it easier to handle them later on.
This list is then returned and can be used in the next function.

## Send to Dashboard
The function `send_to_dashboard(mqtt_output_list)` takes in the formatted list from the previous function, converts it into a .json-file and then sends it to ThingsBoard via POST request using the settings and token specified in the environment variables.