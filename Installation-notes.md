[Home] (Home)

To prepare an environment for the exercises, copy the contents of the USB drive to a suitable location on your hard drive and follow the steps below.

### Check for Java
* To run BurpsSuite, you will need a version of Java that is 1.6 or later
* Open a command line and type ‘java -version'
* If java is not found, install it from the USB drive software (there are installers for different operating systems in the Java folder)
* Once it is installed, try again running it in the command line window (you may need to close and re-open the command line window to make sure Java is on your path)
* If you already had Java installed and 'java -version' returned a version that is lower than 1.6 you will need to install a newer version from the Java folder

### Check for VirtualBox
* Check if you have it already installed
  * On Windows, open 'Control Panel -> Programs and Features' and look for 'Oracle VM VirtualBox'
  * On a MAC look in 'Applications' for 'VirtualBox.app'
* If VirtualBox is not installed or it is an old version then install it from the VirtualBox folder (there are installers for different operating systems)

### Import the VM image
* Launch VirtualBox
* Select ‘File -> Import Appliance’ and select the VM image **SPA2015OWASP.ova** from the USB drive folder then click ‘Next -> Import'

### Start the VM
* In VirtualBox you should see a VM called SPA2015_OWASP
* Select this VM and click the green 'Start' arrow
* If you get an error message about network settings, opt to configure the network settings.
  * Select a bridged adaptor
  * If this is unfamiliar territory then call for help!
* If you get an error message about finding a shared folder called **vagrant** just click **OK**
* Once the VM has booted up, you should have a window with a login prompt

### Check the VM IP address
* Log into the VM using the user **vagrant** password **vagrant**
* The IP address of the machine should be displayed as one of the messages as you log in (something like 192.168.0.45)
* Make a note of this IP address as you will need it to access Mutillidae
* Log out of the VM (exit or ^D)

### Check access to Mutillidae
* Open a browser and enter the URL **http://VM-IP-ADDRESS/mutillidae**
* If prompted to configure the database, click on the **Reset DB** link offered
* You should see the Mutillidae home screen

### Run up BurpSuite
* From the command line, cd to the folder where you copied the USB drive software
* Run the burp shell/batch file you find in there (burp.sh or burp.bat depending on your operating system)
* You should get a Java-based GUI application running up - this is BurpSuite

The next steps will be [configuring your browser to talk to BurpSuite...](Intro to BurpSuite)