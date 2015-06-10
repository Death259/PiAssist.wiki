### Retropie Defaults
* Username: pi
* Password: raspberry
* Hostname: retropie

***


### Important File Locations
* Roms: `/home/pi/RetroPie/roms/`
* Emulator BIOS: `/home/pi/RetroPie/BIOS/`


***

If you have a Windows PC that you want to use to transfer files to your Pi or remotely manage your pi from, you should get [WinSCP](http://winscp.net/eng/download.php) and [Putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html). WinSCP works similar to most FTP software and makes moving files to and from your Pi a breeze. Putty allows you to SSH (essentially remote into) and use the command line interface (CLI). From within the CLI, you can use all of the functionality that the PiAssist provides.


To change the password for the pi account, you need to be at the command line and simply type `passwd`. This can be either through SSH or directly on the Pi. This will prompt you for the original password and then will ask for a new one.