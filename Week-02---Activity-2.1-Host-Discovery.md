# Lab Goals: 

_a._ Enumerate the hosts (50 ips) in our target network 10.0.5.0-.50/24 using various techniques and tools. Nmap, ping, and fping are used to check if hosts are active, and return a list of active IPs which we will output to a separate sweep.txt file.  


## Create multiple (Nmap, fping, and ping) one-liner code executions in an attempt to return IPs that are active/Respond

***- Code is written in Kali Linux***

Command Usage: 

_**Ping Command:**_

```bash
for ip in $(seq 2 50); do ping -c 1 "10.0.5.$ip" | grep -lz " 0% packet loss" && echo "10.0.5.$ip">>sweep.txt ; done
```
_**Fping**_ Command:

```bash
sudo fping --quiet -sga 10.0.5.2 10.0.5.50 >> sweep2.txt
```

_**Nmap Command:**_
```bash
sudo nmap -n -vv -sn 10.0.5.2-50 -oG - | grep "Up" | cut -d ' ' -f 2 >> sweep3.txt
```
### Notes:
_i._ Fping is a much more simple syntax and is much quicker in returning results. 

_ii._ The method of inputting IPs was different in my two methods, though I don't know if that's because the command requires differently or if I just did it differently. 

_iii._ Nmap -sn was nice for a specified IP, but that can also be specified to do many IPs I think. 

_iv._ I believe _**ICMP was used for Deliverable 2**_ as well as for _**fping in deliverable 3**_. 

_v._ _**TCP and UDP are the protocols in Nmap**_, so there are differences within protocol usage.

_vi._ Nmap can take a **long** time, be prepared to wait, or find an alternative
