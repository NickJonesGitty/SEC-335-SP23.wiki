## Pre-Lab

Leverage DNS services to find more information about the targets on networks. DNS can offer a lot of information to penetration testers. By studying hostnames, naming conventions, hierarchical namespaces, and IP resolution, testers can refine their attack strategies to exploit a poorly configured DNS server with valuable information.

## DNS Enumeration

DNS resolution via specific DNS servers :

```nslookup [host] [dns server]```

```nmap [host] --dns-servers [dns server]```

## Reflection

Range is not a function of bash you need to use seq.
${seq 1 249}
Nmap reverse lookup is great for IP lookup
Overall this activity took time as I had to mess with the syntax for various commands. However, I had no real issues other than permission issues which may be due to the directory being linked to my GitHub. This issue is not too concerning as root user can still perform the needed commands.