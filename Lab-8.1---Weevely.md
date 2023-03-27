## Wiresharking Webshell Traffic

Put a traditional webshell on pippin

_i._ Use FTP credentials on pippin 

_ii._ Grab a local copy of the simple-backdoor shell script; put in somewhere you'll remember.  

_iii._ Upload the simple-backdoor shell script to the /upload directory on FTP.

-  Use "get" and "put" as well as cd and ls to navigate FTP. 

Run a command via the URL (cmd=cat+/etc/passwd)

Capture this traffic with a filter of port 80.

Find an 80 tcp packet and follow the TCP stream to find the command and results captured in Wireshark. 

## Weevely

Run the following to setup a Weevely agent. 

```weevely generate <password> <agent_name.php>```

Set a password and create a name for the agent. 

_i._ Use FTP credentials on pippin again 
  
_ii._ Upload the Weevely agent script to the /upload directory on FTP.

Encrypt command execution with this command:

```weevely <target_url> <password>```

- Use the target URL or IP, and the password you created for the agent earlier. 

**You should be connected and able to run commands via the cmd. **

**The following will have an encrypted TCP stream such that commands and outputs cannot be seen in internet traffic. **
