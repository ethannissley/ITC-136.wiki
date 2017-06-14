``Here is the script my group and I came up with:
[Script Lab 2](https://github.com/atkozie/Script-Lab-2/wiki)

We ended up tackling task #3 from the Script Lab 2: 
* _Where am I and what is going on?: Write a script that will print your (the user's) location, username, uid, sudo privileges, and a list of all processes the user is running._

This script is ran by typing the name of our script "scriptlab2" on the commandline. 

    #!/bin/bash

    user=$( whoami)
    uid=$( id -u $user)
    processes=$( ps -aux | less )
    location=$( pwd )
    priv=$( sudo -l | grep \( )


    echo -en " This is a snapshot of your current system
    user is: $user
    UID : $uid
    Processes: $processes
    location: $location
    privileges: $priv
    "
**Variables**
* username - to get our username we used whoami to retrieve the user name that is logged in
* userid - we started with the id command with the -u option and the username we found above, this gives us only the UID and not all of the extra stuff
* processes - This command uses ps to obtain much more complete information about the processes currently on the system
* location - to get our location we used pwd (print working directory) and this writes the full pathname of the current working directory
* privileges - sudo -l so you can see all the privileges the user has, then piped to grep '(' to get the first opening parenthesis to limit the amount of information on the page

**Output**
* In each of these lines we echo how we want to display our information.