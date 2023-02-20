## Pre-Lab

- Extend this informed guessing attack against another target.  

- Trying to acquire easy to guess usernames/passwords is often the first step in the exploitation stage.  This is different from brute-force attempts which can be very processor-intensive, take a very long time and may not yield results.  

## CEWL

**CEWL** (The Custom Wordlist Generator)

- **Built-in** with _Kali Linux_

- CEWL crawls through websites to gather information to create **unique word lists** of varying sizes.

**Command Syntax:**

```cewl -d 2 -m 5 -w wordfile.txt https://example.com```

**-d** = _The depth of the word search crawl_

**-m** = _minimum length of letters in a word that would be grabbed_

## rsmangler

- rsmangler is a tool that takes wordlists and **mangles** them by adding _numbers, years, mix case, special characters and various other flags._

**Command Syntax:**

```cat wordfile.txt | rsmangler -m 8 -x 12 --file - > wordsmangled.txt```

**-m** = minimum character length of words to be generated

**-x** = maximum character length of words to be generated

wordsmangled.txt = _output file_

### Hydra

- Hydra is a tool that allows for _brute forcing and password guessing_

- Used it for SSH and HTTP in this lab

**Command Syntax for HTTP:**

```hydra -l frodo -P mangled.txt 10.0.5.21 http-get /admin/```

**-l** = _username_

_-P_ = _password txt file_

**/admin/** = page of the website we are trying to crack. 

**Command Syntax for SSH:**

```hydra -l frodo -P mangled.txt 10.0.5.21 -t 4 ssh```

### Problemos

The only problems I had were that my mangling command never gave me a indication that it finished... it just kept 'running' even after many hours. Hydra was also taking a long time to crack the SSH passwords as SSH has a lockout after three password failures. Overall, the lab was pretty straightforward, I knew what had to be done, and how to do it, it was just a lot of tweaking commands and parameters/flags as I went along. 