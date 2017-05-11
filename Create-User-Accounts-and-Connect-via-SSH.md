In order to install and later configure an SSH server you should first enter "apt-get install vim" followed by "apt-get install openssh-server." These commands install the SSH server. Navigate to correct directory by typing "cd /etc/ssh". Next enter "ls -ltra". Then type "cp sshd_config sshd_config.orig" before hitting enter and typing "vim sshd_config". Don't forget to uncomment line 52 to activate password activation. Type "pwd" and "ls -l". Type "diff sshd_config sshd_config.orig" and then "systemctl restart sshd".

Before you can begin creating a new user you should first open your Ubuntu terminal and go to root. In order to add a new user, type "adduser exampleuser". You will then be prompted to enter a password for this user. Once you have set your user's password you will be prompted to fill out fields regarding your room number, work phone, home phone, and the like. Fill out these blanks accordingly. You will be asked if the above information is correct. Once you have verified this type "y" for yes. Your new user account has now been created. You can now attempt to login by typing "su - exampleuser".

In order to connect via SSH you should start by opening Putty. Enter your IP address. If you are not sure what your IP address is go to your Ubuntu terminal and type "sudo ifconifg". Now that you have entered your IP address you may encounter a window that says something along the lines of "The server's host key is not cached in the registry." Just click yes to continue. You will then be asked to login. Login as the username that you created. In our case it was "exampleuser". Last but not least you should now type in the password you set your username to.  Congratulations! If you have made it this far you should now be successfully logged in!

You can use SSH on the command line to login to a user as well. Start by typing "ssh exampleuser@ip-address". It will then ask if you want to continue connecting. Type "y" for yes. You will then be prompted to enter the user's password. You should now be logged in.

![xixi](http://www.enissley.com/unix/xixi.png)
![quanh](http://www.enissley.com/unix/quanh.png)
![sicheng](http://www.enissley.com/unix/sicheng.png)





