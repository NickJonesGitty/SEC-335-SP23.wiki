## Pre-Lab

- The goals of this lab were to dive deeper into the functionality of Nmap and learn new parameters, and on top of this setup remmina on Kali to RDP onto a Windows 10 machine.

**Connectivity**

_i._ Turn the Win10 machine on. You should be able to send a ping from Win10 to Kali but not from kali to Win10

_ii._ Use nmap from kali to Win10 to establish a connection. This initiated an ARP request for the IP of the Win10 device: 

- ```sudo nmap 10.0.17.45 -p 9999'.```

## RDP

_i._ **Enable** RDP, and **add a user** if not already added)

_ii._ **Test** RDP is up by running:

- ```sudo nmap 10.0.17.45 -p 3389```

_iii._ **RDP port** should be shown as **open**. 

## Remmina

_i._ **Update** install packages

- ```sudo apt-get update``` 

_ii._ **Install** the **Remmina** package: 

- ```sudo apt-get -y install remmina```

_Remmina software should be installed._

_iii._ Open the application and click the button in the **top left** to **add a new connection.**

_iv._ Fill out the necessary information 

_v._ **Accept** the certificate when prompted

## Nmap options/parameters

Add ```-sV``` parameter which is mainly important for showing the **version field.**:  

- ```sudo nmap -sV 10.0.17.45 -p 3389```

Use the -A parameter that will provide us with OS detection, version detection, script scanning, and traceroute.

- ```sudo nmap -A 10.0.17.45 -p 3389```

_**This information is not always accurate!**_

Scanning range of ports:

- ```sudo nmap 10.0.17.45 -p 1-6000```

Scanning list of ports: ```sudo nmap -A 10.0.17.45 -p 135,139,445,3389```

## Reflection
Note: when trying to view ARP packets and other packets from the same devices in Wireshark filter for ethernet as ARP does not contain the IP address in the IP field.

Enable Network discovery and file and printer sharing on both Private and Guest or Public.

Overall this lab was quite smooth. The only few things to really take note of are mentioned above. It is fascinating how much information we are able to get from one host with one port by using nmap -A.