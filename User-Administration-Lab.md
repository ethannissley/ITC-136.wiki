**1. Who has logged in?  (via ssh and via the terminal)**

     last

**2. Who is currently logged in?**

     who -u

**3. Disable a user**.

     passwd -l seattleethan

     passwd -u seattleethan

**4. Log a user out of your machine (without disabling their account... pretend they left for vacation and forgot to log out.**

     who -u

     kill 
**5. Remove a user from the system along with their home dir.**

     killall -9 -u seattleethan

     deluser --remove-home seattleethan

**6. Stop all processes run by a user.**

     killall -u seattleethan

**7. If you wanted a file to be automatically copied to the home dir of every new user you create, where would you put it?**

     cd /etc/skel  

     echo "file" >> file.text

     adduser

**8. If you wanted a script to execute each time a user logged in, where would you put it?**

    cd /etc/skel

    vim .profile

    edit .profile
