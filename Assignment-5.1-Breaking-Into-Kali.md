## Pre-Lab

- Learn a method of getting into a single-user Kali shell, and changing root password. 

- Gain access to a machine, or recover lost passwords.

## Breaking Into Kali

_i._ **Restart** the machine and as it is restarting _spam the spacebar_ until a menu appears

_ii._ Once the menu appears select _Kali GNU/Linux_.

_iii._ In here you will look for the line _linux_. At the end of this line add the following  

```single init=/bin/bash```

_iv._ CTRL+X to save the file and exit.

Upon bootup, you will be in the **root console**.

### Mounting/Password Change

**Mount** the "/" directory

```mount -rw -o remount /```

You can now **change the password** of the **root** user.

```passwd```

Run "sync", and then "umount /" to finish up. 

Restart the machine in vsphere. 