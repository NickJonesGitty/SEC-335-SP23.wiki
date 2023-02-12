## Pre-Lab

Leverage DNS services to find more information about the targets on networks. DNS can offer a lot of information to penetration testers. By studying hostnames, naming conventions, hierarchical namespaces, and IP resolution, testers can refine their attack strategies to exploit a poorly configured DNS server with valuable information.

**Script**: [DNS-Resolver=Script](https://github.com/NickJonesGitty/SEC-335-SP23/blob/main/Week3/dns-resolver-jones.sh)

## DNS Enumeration

DNS resolution _via specific DNS servers_ :

- ```nslookup [host] [dns server]```

- ```nmap [host] --dns-servers [dns server]```

## Reflection

_This lab was difficult just because I don't have much experience with grep/awk/cut, and I continuously struggled with parsing the correct data out of temp files. the "range" built-in function does not exist in bash, you have to use ${seq x y} where x is the lowest and y is the highest number in the range. Using a reverse lookup seems nice for establishing an IP of a server or system, but it requires perfect syntax and many parameters to narrow target options. Github organization was not hard, it just took some time, to make it organized and clean-looking. Other than some syntax that took me time to figure out, the concept and goals of this lab were pretty clear._

