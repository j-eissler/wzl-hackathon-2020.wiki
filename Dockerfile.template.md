This file is used to build the docker image.

It is based on the balena base image which already provides all the required settings to make it run on balenaOS.

The `RUN` commands are executed while building the image. Therefore we install all the prerequisites with `RUN` commands. 

The `CMD` commands get executed after the container (built from the image) has booted up on the device. We start our `mqtt_handler.py` script here.