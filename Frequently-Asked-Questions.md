## Frequently Asked Questions


* [How Do I launch the application?](#how-do-i-launch-the-application)
* [I get a "Could not create Java virtual machine" error when launching.](#i-get-a-could-not-create-java-virtual-machine-error-when-launching)

### How Do I launch the application?

After building the source or extracting a release archive you will need to go to the /bin folder and run the "mtg-desktop-companion.bat" script (for Windows) or the "mtg-desktop-companion.sh" script (Linux/Unix).


### I get a "Could not create Java virtual machine" error when launching.

Make sure you have Jave SE installed. [https://www.oracle.com/technetwork/java/javase/downloads/index.html](https://www.oracle.com/technetwork/java/javase/downloads/index.html)

Install JDK : 
* [windows](https://docs.oracle.com/en/java/javase/11/install/installation-jdk-microsoft-windows-platforms.html)
* [linux](https://docs.oracle.com/en/java/javase/22/install/installation-jdk-linux-platforms.html#GUID-19D58769-FD72-4353-A935-40FCD82A7A81)

This is different from the standard JRE install that you would normally get. You will need to install Java SE version 21 or higher to run the application.

* Install on raspberry Pi : 
1. Install sdkman with command `curl -s "https://get.sdkman.io" | bash`
2. Install latest Oracle / openjdk release : ex : `sdk install java 23.0.1-oracle` and answer "set as default" to yes



