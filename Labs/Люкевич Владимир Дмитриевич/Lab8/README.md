Лабораторная работа 8: Утилита NMAP

Люкевич В.Д.
## 1. Сканирование localhost разными методами

### 1.1  TCP SYN-сканирование

Команда: ```sudo nmap -sS localhost```
    
Результат:
```
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-07 18:31 +03
Nmap scan report for localhost (127.0.0.1)
Host is up (0.0000010s latency).
Not shown: 998 closed tcp ports (reset)
PORT     STATE SERVICE
80/tcp   open  http
8443/tcp open  https-alt
Nmap done: 1 IP address (1 host up) scanned in 0.06 seconds
```
### 1.2 TCP Connect-сканировани
Команда: ``` nmap -sT localhost```

Результат:
```
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-07 18:32 +03
Nmap scan report for localhost (127.0.0.1)
Host is up (0.000043s latency).
Not shown: 998 closed tcp ports (conn-refused)
PORT     STATE SERVICE
80/tcp   open  http
8443/tcp open  https-alt

Nmap done: 1 IP address (1 host up) scanned in 0.02 seconds
```

### 1.3 UDP-сканирование

Команда: ``` sudo nmap -sU localhost```

Результат:
```
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-07 18:36 +03
Nmap scan report for localhost (127.0.0.1)
Host is up (0.0000020s latency).
All 1000 scanned ports on localhost (127.0.0.1) are in ignored states.
Not shown: 1000 closed udp ports (port-unreach)
Nmap done: 1 IP address (1 host up) scanned in 0.14 seconds
```
2. Определение ОС localhost

Команда: ```sudo nmap -A localhost```

Результат: 
```
  PORT     STATE SERVICE  VERSION
 80/tcp   open  http     nginx 1.24.0 (Ubuntu)
8443/tcp open  ssl/http nginx 1.24.0 (Ubuntu)
 ...
 No exact OS matches for host (If you know what OS is running on it, see   https://nmap.org/submit/ ).
...
 Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

## 3. Поиск активных хостов в сети

Команда: ```sudo nmap -sn 172.24.128.1/24```

Результат:
``` 
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-07 18:45 +03
Nmap scan report for DESKTOP-R291PI8.mshome.net (172.24.128.1)
Host is up (0.00060s latency).
MAC Address: 00:15:5D:63:EE:48 (Microsoft)
Nmap done: 256 IP addresses (1 host up) scanned in 1.90 seconds
```
## 4. Сканирование Хоста №1

Целевой хост №1: Шлюз по умолчанию (виртуальный адаптер Hyper-V), IP-адрес: 172.24.128.1.

TCP SYN Команда: ```sudo nmap -sS 172.24.128.1```

Результат: 
```
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-07 19:10 +03
Nmap scan report for DESKTOP-R291PI8.mshome.net (172.24.128.1)
Host is up (0.00031s latency).
All 1000 scanned ports on DESKTOP-R291PI8.mshome.net (172.24.128.1) are in ignored states.
Not shown: 1000 filtered tcp ports (no-response)
MAC Address: 00:15:5D:63:EE:48 (Microsoft)
```

ACK Команда: ```sudo nmap -sA 172.24.128.1```

Результат: 
```
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-07 19:11 +03
Nmap scan report for DESKTOP-R291PI8.mshome.net (172.24.128.1)
Host is up (0.00040s latency).
All 1000 scanned ports on DESKTOP-R291PI8.mshome.net (172.24.128.1) are in ignored states.
Not shown: 1000 filtered tcp ports (no-response)
MAC Address: 00:15:5D:63:EE:48 (Microsoft)

Nmap done: 1 IP address (1 host up) scanned in 21.74 seconds
```


## 5. Комплексный анализ хостов №2-5

### Хост №2: Локальный IP машины WSL (172.24.136.82)

С чем работаем: Локальный IP машины WSL (172.24.136.82)

Команда: ```sudo nmap -sA 172.24.136.82```

Результат: 
```
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-07 19:45 +03
Nmap scan report for 172.24.136.82
Host is up (0.0000020s latency).
All 1000 scanned ports on 172.24.136.82 are in ignored states.
Not shown: 1000 unfiltered tcp ports (reset)
```
Команда: ```sudo nmap -sO 172.24.136.82```

Результат:
```
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-07 19:45 +03
    Nmap scan report for 172.24.136.82
    Host is up (0.0000020s latency).
    Not shown: 249 closed n/a protocols (proto-unreach)
    nmap: protocols.cc:193: const nprotoent* nmap_getprotbynum(int): Assertion `num >= 0 && num < UCHAR_MAX' failed.
    Aborted
```
Команда:  ```sudo nmap -sS -sV -sR -F 172.24.136.82 ```

Результат: 
```
    Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-07 19:46 +03
    Nmap scan report for 172.24.136.82
    Host is up (0.0000020s latency).
    Not shown: 98 closed tcp ports (reset)
    PORT     STATE SERVICE  VERSION
    80/tcp   open  http     nginx 1.24.0 (Ubuntu)
    8443/tcp open  ssl/http nginx 1.24.0 (Ubuntu)
    Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

    Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
    Nmap done: 1 IP address (1 host up) scanned in 25.29 seconds
```

Команда:```sudo nmap -O 172.24.136.82```

Результат:
```
    Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-07 19:46 +03
    Nmap scan report for 172.24.136.82
    Host is up (0.000064s latency).
    Not shown: 998 closed tcp ports (reset)
    PORT     STATE SERVICE
    80/tcp   open  http
    8443/tcp open  https-alt
    No exact OS matches for host (If you know what OS is running on it, see https://nmap.org/submit/ ).
    TCP/IP fingerprint:
    OS:SCAN(V=7.94SVN%E=4%D=12/7%OT=80%CT=1%CU=32628%PV=Y%DS=0%DC=L%G=Y%TM=6B16
    OS:E309%P=x86_64-pc-linux-gnu)SEQ(SP=102%GCD=1%ISR=109%TI=Z%CI=Z%II=I%TS=20
    OS:)OPS(O1=MFFD7ST11NWA%O2=MFFD7ST11NWA%O3=MFFD7NNT11NWA%O4=MFFD7ST11NWA%O5
    OS:=MFFD7ST11NWA%O6=MFFD7ST11)WIN(W1=FFCB%W2=FFCB%W3=FFCB%W4=FFCB%W5=FFCB%W
    OS:6=FFCB)ECN(R=Y%DF=Y%T=40%W=FFD7%O=MFFD7NNSNWA%CC=Y%Q=)T1(R=Y%DF=Y%T=40%S
    OS:=O%A=S+%F=AS%RD=0%Q=)T2(R=N)T3(R=N)T4(R=Y%DF=Y%T=40%W=0%S=A%A=Z%F=R%O=%R
    OS:D=0%Q=)T5(R=Y%DF=Y%T=40%W=0%S=Z%A=S+%F=AR%O=%RD=0%Q=)T6(R=Y%DF=Y%T=40%W=
    OS:0%S=A%A=Z%F=R%O=%RD=0%Q=)T7(R=Y%DF=Y%T=40%W=0%S=Z%A=S+%F=AR%O=%RD=0%Q=)U
    OS:1(R=Y%DF=N%T=40%IPL=164%UN=0%RIPL=G%RID=G%RIPCK=G%RUCK=G%RUD=G)IE(R=Y%DF
    OS:I=N%T=40%CD=S)

    Network Distance: 0 hops

    OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
    Nmap done: 1 IP address (1 host up) scanned in 24.32 seconds
```

### Хост №3: Шлюз виртуальной сети (172.24.128.1)

С чем работаем: Шлюз виртуальной сети (172.24.128.1)

Команда: ``` sudo nmap -sA 172.24.128.1```

Результат:
```
    Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-07 19:47 +03
    Nmap scan report for DESKTOP-R291PI8.mshome.net (172.24.128.1)
    Host is up (0.00024s latency).
    All 1000 scanned ports on DESKTOP-R291PI8.mshome.net (172.24.128.1) are in ignored states.
    Not shown: 1000 filtered tcp ports (no-response)
    MAC Address: 00:15:5D:63:EE:48 (Microsoft)

    Nmap done: 1 IP address (1 host up) scanned in 21.64 seconds
```

Команда: ```sudo nmap -sO 172.24.128.1```

Результат: 
```
    Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-07 19:48 +03
    Nmap scan report for DESKTOP-R291PI8.mshome.net (172.24.128.1)
    Host is up (0.00022s latency).
    All 256 scanned ports on DESKTOP-R291PI8.mshome.net (172.24.128.1) are in ignored states.
    Not shown: 256 open|filtered n/a protocols (no-response)
    MAC Address: 00:15:5D:63:EE:48 (Microsoft)
```

Команда:```sudo nmap -sS -sV -sR -F 172.24.128.1```

Результат: 
```
    Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-07 19:48 +03
    Nmap scan report for DESKTOP-R291PI8.mshome.net (172.24.128.1)
    Host is up (0.00015s latency).
    All 100 scanned ports on DESKTOP-R291PI8.mshome.net (172.24.128.1) are in ignored states.
    Not shown: 100 filtered tcp ports (no-response)
    MAC Address: 00:15:5D:63:EE:48 (Microsoft)

    Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
    Nmap done: 1 IP address (1 host up) scanned in 3.32 seconds
```
Команда: ```sudo nmap -O 172.24.128.1```

Результат:
``` 
    Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-07 19:48 +03
    Nmap scan report for DESKTOP-R291PI8.mshome.net (172.24.128.1)
    Host is up (0.00021s latency).
    All 1000 scanned ports on DESKTOP-R291PI8.mshome.net (172.24.128.1) are in ignored states.
    Not shown: 1000 filtered tcp ports (no-response)
    MAC Address: 00:15:5D:63:EE:48 (Microsoft)
    Too many fingerprints match this host to give specific OS details
    Network Distance: 1 hop

    OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
    Nmap done: 1 IP address (1 host up) scanned in 24.20 seconds
```

### Хост №4: Устройство в локальной сети (192.168.100.6)

С чем работаем: Устройство в локальной сети (192.168.100.6)

Команда:```sudo nmap -sA 192.168.100.6```

Результат: 
```
    Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-07 19:49 +03
    Nmap scan report for 192.168.100.6
    Host is up (0.039s latency).
    All 1000 scanned ports on 192.168.100.6 are in ignored states.
    Not shown: 1000 unfiltered tcp ports (reset)

    Nmap done: 1 IP address (1 host up) scanned in 16.72 seconds
```
Команда:```sudo nmap -sO 192.168.100.6 ```

Результат: 
```
    Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-07 19:49 +03
    map scan report for 192.168.100.6
    Host is up (0.085s latency).
    Not shown: 253 open|filtered n/a protocols (no-response)
    PROTOCOL STATE SERVICE
    1        open  icmp
    6        open  tcp
    17       open  udp

    Nmap done: 1 IP address (1 host up) scanned in 25.45 seconds
```
Команда:```sudo nmap -sS -sV -sR -F 192.168.100.6```

Результат:
```
    Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-07 19:50 +03
    Nmap scan report for 192.168.100.6
    Host is up (0.0061s latency).
    All 100 scanned ports on 192.168.100.6 are in ignored states.
    Not shown: 100 closed tcp ports (reset)

    Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
    Nmap done: 1 IP address (1 host up) scanned in 13.39 seconds
```
Команда:```sudo nmap -O 192.168.100.6```

Результат: 
```
    Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-07 19:51 +03
    Nmap scan report for 192.168.100.6
    Host is up (0.044s latency).
    All 1000 scanned ports on 192.168.100.6 are in ignored states.
    Not shown: 1000 closed tcp ports (reset)
    Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
    Aggressive OS guesses: Citrix Access Gateway VPN gateway (95%), Linksys WRT610Nv3 WAP (95%), 3Com OfficeConnect 3CRWER100-75 wireless broadband router (94%), Adtran 424RG FTTH gateway (94%), Aerohive HiveOS 3.4 (94%), Aerohive HiveOS 5.1 (94%), Aerohive HiveOS 7.1 (94%), AirMagnet SmartEdge wireless sensor; or Foscam FI8904W, FI8910W, or FI8918W, or Instar IN-3010 surveillance camera (Linux 2.4) (94%), Alcatel-Lucent OmniPCX GD3 PBX (Linux 2.6.23) (94%), Allnet 2210 webcam, Cisco MDS 9124 or 9216i switch (SAN-OS 3.1 - 3.2), or Nortel IP Phone 1535 (94%)
    No exact OS matches for host (test conditions non-ideal).
    Network Distance: 2 hops

    OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
    Nmap done: 1 IP address (1 host up) scanned in 16.17 seconds
```

### Хост №5: Тестовый сервер Nmap (scanme.nmap.org)

С чем работаем: Тестовый сервер Nmap (scanme.nmap.org)

Команда: ```sudo nmap -sA scanme.nmap.org```
Результат: 
```
    Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-07 19:51 +03
    Nmap scan report for scanme.nmap.org (45.33.32.156)
    Host is up (0.24s latency).
    Other addresses for scanme.nmap.org (not scanned): 2600:3c01::f03c:91ff:fe18:bb2f
    Not shown: 998 unfiltered tcp ports (reset)
    PORT   STATE    SERVICE
    9/tcp  filtered discard
    25/tcp filtered smtp

    Nmap done: 1 IP address (1 host up) scanned in 22.27 seconds
```
Команда:``` sudo nmap -sO scanme.nmap.org```

Результат: 
```
    Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-07 19:51 +03
    Nmap scan report for scanme.nmap.org (45.33.32.156)
    Host is up (0.21s latency).
    Other addresses for scanme.nmap.org (not scanned): 2600:3c01::f03c:91ff:fe18:bb2f
    Not shown: 253 open|filtered n/a protocols (no-response)
    PROTOCOL STATE SERVICE
    1        open  icmp
    6        open  tcp
    17       open  udp

    Nmap done: 1 IP address (1 host up) scanned in 17.29 seconds
```
Команда: ```sudo nmap -sS -sV -sR -F scanme.nmap.org```

Результат:
```
    Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-07 19:52 +03
    Nmap scan report for scanme.nmap.org (45.33.32.156)
    Host is up (0.27s latency).
    Other addresses for scanme.nmap.org (not scanned): 2600:3c01::f03c:91ff:fe18:bb2f
    Not shown: 96 closed tcp ports (reset)
    PORT   STATE    SERVICE    VERSION
    9/tcp  filtered discard
    22/tcp open     tcpwrapped
    25/tcp filtered smtp
    80/tcp open     http       Apache httpd 2.4.7 ((Ubuntu))

    Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
    Nmap done: 1 IP address (1 host up) scanned in 12.57 seconds
```
Команда:``` sudo nmap -O scanme.nmap.org ```

Результат:
```
    Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-07 19:53 +03
    Nmap scan report for scanme.nmap.org (45.33.32.156)
    Host is up (0.20s latency).
    Other addresses for scanme.nmap.org (not scanned): 2600:3c01::f03c:91ff:fe18:bb2f
    Not shown: 994 closed tcp ports (reset)
    PORT      STATE    SERVICE
    9/tcp     filtered discard
    2/tcp    open     ssh
    25/tcp    filtered smtp
    80/tcp    open     http
    9929/tcp  open     nping-echo
    31337/tcp open     Elite
    Aggressive OS guesses: HP P2000 G3 NAS device (90%), Linux 5.0 (89%), Linux 5.0 - 5.4 (89%), Linux 4.10 (88%), Linux 3.1 (88%), Linux 3.2 (88%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (87%), OpenWrt 0.9 - 7.09 (Linux 2.4.30 - 2.4.34) (87%), OpenWrt White Russian 0.9 (Linux 2.4.30) (87%), OpenWrt Kamikaze 7.09 (Linux 2.6.22) (87%)
    No exact OS matches for host (test conditions non-ideal).
    Network Distance: 25 hops

    OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
    Nmap done: 1 IP address (1 host up) scanned in 18.83 seconds 
```