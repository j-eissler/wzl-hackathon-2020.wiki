* Clone this repository, change into `mqtt_handler` directory and run `balea.cmd push <your_application_name>`.\
This will upload the files in your current directory and start a build using the provided docker. When you see the unicorn, the build process was successfull.\
_(The files are explained in the README file that you can find in the same directory.)_
[[https://github.com/j-eissler/wzl-hackathon-2020/blob/master/img/build_1.png]]

* Your devices should switch their status to 'Updating' after a short time. This means they are currently downloading and setting up the docker images you just built.
[[https://github.com/j-eissler/wzl-hackathon-2020/blob/master/img/build_2.png]]

* After the update is complete the logs will show that the new container boots up and the application starts working.
[[https://github.com/j-eissler/wzl-hackathon-2020/blob/master/img/build_3.png]]
