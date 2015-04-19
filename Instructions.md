**Instructions for Using the PiAssist.sh**

In order to use the script file, you have to get it either on the pi itself or on a usb drive and have that plugged into the pi.

If you have your Pi on the network either via WiFi or Ethernet, you can remotely move files to/from the Pi with [WinSCP](http://winscp.net/eng/index.php).

Once you have the file accessible to your pi, then you need to navigate to where the script file is and use the following command:

`chmod +x PiAssist.sh`

This allows the script file to be run/executed.

Once you have done that, you can run the script with: 

`./PiAssist.sh`

Some parts of the script require it to be run as ROOT. In order to do this, you can use the following command:

`sudo ./PiAssist.sh`