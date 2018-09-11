Once I have faced with the necessity of running process as logged-in but nonactive user from root account. In fact I needed to run an instance of process per each logged-in user. For 10.9.x and earlier, launchctl‘s bsexec function was used for this purpose. bsexec allows you to start a process like a tool, script or application in a specific context. 
Starting in OS X Yosemite, Apple made a number of changes to the launchctl tool and added a new asuser function. The asuser function is designed to take the place of the bsexec function, in the context of starting processes in the context of a specific user account.  
The syntax is following:  
```bash
/bin/launchctl asuser <uid> /usr/bin/sudo -iu <username> <command to execute>  
```

```sudo -iu``` runs the shell specified by the target user's password database entry as a login shell. This means that login-specific resource files such as .profile or .login will be read by the shell.
We can retrieve all logged-in users by identifying the process identifier (PID) for the loginwindow process associated with the logged-in user, which can be accomplished by using the command below:

```bash
ps aux | grep -i "[l]oginwindow.app" | awk '{print $1}'  
```

We're gonna need to have uid either. To convert user name to uid, we can use ```id -u``` command which returns user identity.  
Now lets put it all together:  
```bash
execCmd="/your/command/to/execute"  
for user in $(ps aux | grep -i "[l]oginwindow.app" | awk '{print $1}'); do  
    uid=`id -u "$user"`  
    /bin/launchctl asuser "$uid" /usr/bin/sudo -iu "$user" $execCmd  
done  
```

You shouldn't use quotes around $execCmd, otherwise sudo treats it as a single path which maybe not true in general.  
BTW if you need to find out active logged-in user, just use:  
```bash
stat -f%Su /dev/console
```