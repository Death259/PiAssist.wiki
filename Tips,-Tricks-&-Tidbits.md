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


***
**Various Linux Commands**

There are a couple commands that you will likely use `cp`, `rm`, `man`, `sudo`, `cd`, `chmod` and `chown`. 

`sudo` - Allows you to perform actions that normally would be blocked due to permissions. Often times the permissions are setup in such a way to keep users from doing things that could break the system. In the case of something like emulation station, you're being blocked from modifying the theme. Rather then change the permissions on the directories, we can use sudo to perform any actions necessary. Example use: `sudo cp filename.ext /etc/emulationstation/theme/`


`cp` - Allows you to copy files or directories from one folder to another. You can use arguments such as `-r` to copy recursively, meaning that the directory and everything underneath will be copied over. Example use: `cp filename.ext /etc/emulationstation`


`rm` - Allows you to delete files and if you use the right arguments you can remove directories as well. Example use: `rm filename.ext`


`man` - This command shows you what is referred to as the man page or manual page. It gives you all the information you need to know about a specific command, much like a manual. Example Use: `man cp`


`chmod` - Changes the permissions on a file or directory. This can be done a number of ways. For instance, to add execute permissions you can simply: `chmod +x filename.ext` To change permissions as a whole you can use something like: `chmod 755 filename.ext`. When you use `chmod 755` you are changing the permissions for 3 different groups: user, group and others. The permissions themselves are given numeric values: Read = 4, Write = 2 and Execute = 1. To figure out the permissions you can add the numbers up. For instance read and write permissions is 4 + 2, so you would use 6. Read, Write and Execute would be 4 +2 + 1, so  you would use 7. These combinations of numbes make up the 755 in the example. The 755 example gives the user read, write and execute, group gets read and execute and lastly, other gets read and execute as well.


`chown` - Allows you to change the group or owner of a certain file or directory. To set the owner you can use `chown UserName filename.ext`. To set the group you can use `chown :groupname filename.ext`. To set the owner and the group at the same time, you can use `chown username:groupname filename.ext`. You can set the permissions on a direectory and any subsequent files/directories with the -R argument. For example: `chown -R UserName:GroupName /etc/emulationstation/`.