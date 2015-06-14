This the communications in this project were mainly done by email, Google hangout, in person meeting in campus and out of campus. Our group did not have a formal group meetings that meet every same day at at a specific time. The details of The following were some of the formal meetings we had:

**First Meeting**
* Discussed about the approach to the project.

**Second Meeting**
* From the researches conducted, group members found that using an opensource virtualization environment is would be a good way to implement the emulation environment,and researches made indicate using snapshot would be one way of restoring the state machine at boot up that could make the emulator fast.
* Decided to use Oracle Virtualbox
* It was agreed that every group member should install Virtualbox to the host machine that is assigned to him, make sure installation is made properly, download at Android ISO for Android 4.4, install it in the VirtualBox and take the at-least one snapshot for the virtual machine, test every thing works fine.

**Third Meeting**
* Every group member was successful installing VirtualBox in the host machine assigned to the member
* Members agreed to install download at Android ISO for Android 5.0, install it in the VirtualBox and take the at-least one snapshot for the virtual machine, test every thing works fine.
* Members agreed on to make sure that After installing the second Android ISO the emulation environment is going to perform the emulation task properly.

**Fourth Meeting**
* Python code was decided to be the scripting language for automation.
* Initial automation of VirtualBox startup was shown to be possible using python.  Members all installed python 2.7.5 as an initial test.
* VirtualBox has both a CLI and API for the python language.  Additional tests will be done to determine which is better to hook into for this project.

**Fifth Meeting**
* Python automation is done, and python scripting for automated installation is in progress.  
* The VirtualBox CLI was determined to be the easiest fit for the project at this time.  
* ADB installation was now progressing after figuring out the issue with the network bridge and port forwarding.  * The team was able to successfully interface with the emulator over ADB and install packages.
* Testing of the fakeGPS app is now underway, initial test on team machines look positive.

**Sixth Meeting**
* Testing of the fakeGPS app was successful on all versions of android except for 4.4, it would not display the map.
* Sensor simulator software was found by Omar that would automate sensor data to the emulator over ADB.  It is called OpenIntent.
* Added OpenIntent to the software stack that had to be deployed with the python files.  Installation wrapper is nearing completion and has been successfully tested on Windows and Linux.
* OpenIntent software allows for our project to simulate all similar sensors across platforms, this is a big win for us.

**Seventh meeting**
* The installation package is now done.
* Windows and Mac OS can now be installed from the software stack without any internet connection, but Linux still requires an internet connection.
* Python startup code is now has parameters so that it can be automated via wrapper scripts for extensibility.
* Golden production of code is now on google drive.
* Started working on documentation and poster.

**Eighth Meeting**
* Poster work continues.
* Presentation discussion underway.
* Team decides to have two demo machines on the Mac minis to show equal hardware running the different software.
* Test bench of the OpenIntent software and startup speed between the VirtualBox emulation and the Android SDK chosen as the drivers of the presentation. 

