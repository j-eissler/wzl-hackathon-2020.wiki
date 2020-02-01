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
Dashboards are what is later available to the customer. We can create new dashboards, customize them and give customers access to certain dashboards.\
Dashboards can either be newly created or imported.\
_(This repository contains a file called `dashboard-template.json` which can be imported to create a basic dashboard.)_
[[https://github.com/j-eissler/wzl-hackathon-2020/blob/master/img/thingsboard_5.png]]

With some configuration a dashboard could look something like this:


# Entities
Data that gets send to ThingsBoard from our application is recognized as `telemetry data`. You can see information about the received telemetry data in the `Latest Telemetry` tab in the device menu. 
[[https://github.com/j-eissler/wzl-hackathon-2020/blob/master/img/thingsboard_8.png]]

This telemetry data is then stored in an `entity`. This entity can be used to visualize information about our devices by using them in a variety of widgets, e.g. graphs.
[[https://github.com/j-eissler/wzl-hackathon-2020/blob/master/img/thingsboard_6.png]]

You can select what entity controls what data element of the graph by assigning them to the corresponding datasource.
[[https://github.com/j-eissler/wzl-hackathon-2020/blob/master/img/thingsboard_7.png]]

