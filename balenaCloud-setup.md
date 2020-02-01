* First step is to create a new application. These applications run in docker and can be distributed across multiple devices.
[[https://github.com/j-eissler/wzl-hackathon-2020/blob/master/img/app_creation_1.png]]

* Give the application a name and select your device.\
_(Since we had problems with our balenaFin board we switched to a Raspberry Pi. The process is quite similar for both though since the board is based on the Raspberry Pi.)_
[[https://github.com/j-eissler/wzl-hackathon-2020/blob/master/img/app_creation_2.png]]

* Add a new device...
[[https://github.com/j-eissler/wzl-hackathon-2020/blob/master/img/app_creation_3.png]]

* ... and download the balenaOS image. Instructions on how to flash the image to your device are provided on the right side of the window.
[[https://github.com/j-eissler/wzl-hackathon-2020/blob/master/img/app_creation_4.png]]

* After flashing and waiting a few minutes the device will show up in the balenaCloud webinterface.
[[https://github.com/j-eissler/wzl-hackathon-2020/blob/master/img/app_creation_5.png]]


* To create a new docker image for your application you need to install the balena CLI. We'll use it to connect to our balenaCloud and push and build new versions of our application.\
\
Installation instructions: https://github.com/balena-io/balena-cli/blob/master/INSTALL.md

* Open a PowerShell window and log in using 
`balena.cmd login`
[[https://github.com/j-eissler/wzl-hackathon-2020/blob/master/img/balena_login_1.png]]

* Select `Web authorization` and confirm.
You should have logged in successfully and you can now start building your new applications.