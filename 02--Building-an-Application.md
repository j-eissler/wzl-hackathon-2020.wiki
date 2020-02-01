* Clone this repository, change into `mqtt_handler` directory and run `balea.cmd push <your_application_name>`.\
This will upload the files in your current directory and start a build using the provided docker. You have to make sure that you are in the same directory as the `Dockerfile.template` as this is whats tells balena what to build. When you see the unicorn, the build process was successfull.\
_(The files in this repository are explained in this wiki)_
[[https://github.com/j-eissler/wzl-hackathon-2020/blob/master/img/build_1.png]]

* Your devices assigned to this application will now start pulling the new updated version. They will switch their status to 'Updating' after a short time. This means they are currently downloading and setting up the docker images you just built.
[[https://github.com/j-eissler/wzl-hackathon-2020/blob/master/img/build_2.png]]

* After the update is complete the logs will show that the new container boots up and the application starts working.
[[https://github.com/j-eissler/wzl-hackathon-2020/blob/master/img/build_3.png]]
