# Object Creation
* First we need to create one or more customers that should later receive machine data over the ThingsBoard dashboard.
[[https://github.com/j-eissler/wzl-hackathon-2020/blob/master/img/thingsboard_1.png]]

* Next we create Assets which represent the locations where the devices are located. These assets can be assigned to customers to make the distribution of devices clearer.
[[https://github.com/j-eissler/wzl-hackathon-2020/blob/master/img/thingsboard_2.png]]

* Then we create the devices that should be reached via the dashboard.
These devices can be assigned to the customers aswell.
[[https://github.com/j-eissler/wzl-hackathon-2020/blob/master/img/thingsboard_3.png]]

Devices receive a randomly generated `access token` that is used to access them via the REST api. The access token can then be used in the baleaCloud as an environment variable to grant applications access to the device settings on the dashboard.\
_(see wiki page "mqtt_handler.py" on how to use environment variables)_
[[https://github.com/j-eissler/wzl-hackathon-2020/blob/master/img/thingsboard_4.png]]

# Dashboards