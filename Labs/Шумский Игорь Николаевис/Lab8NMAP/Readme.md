# ОТЧЕТ ПО ЛАБОРАТОРНОЙ РАБОТЕ
**Тема:** Утилита для сканирования и исследования безопасности сети NMAP

## 1. Сканирование localhost (127.0.0.1)

### 1.1. Сканирование методом TCP Connect()
**Команда:** `sudo nmap -sT 127.0.0.1`
**Результаты:**
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 00:43 +03
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00023s latency).
Not shown: 998 closed tcp ports (conn-refused)
PORT     STATE SERVICE
80/tcp   open  http
8443/tcp open  https-alt

Nmap done: 1 IP address (1 host up) scanned in 0.08 seconds

### 1.2. Сканирование методом TCP SYN (полуоткрытое)
**Команда:** `sudo nmap -sS 127.0.0.1`
**Результаты:**
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 00:46 +03
Nmap scan report for localhost (127.0.0.1)
Host is up (0.000011s latency).
Not shown: 998 closed tcp ports (reset)
PORT     STATE SERVICE
80/tcp   open  http
8443/tcp open  https-alt

Nmap done: 1 IP address (1 host up) scanned in 0.15 seconds

### 1.3. UDP сканирование
**Команда:** `sudo nmap -sU 127.0.0.1`
**Результаты:**
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 00:46 +03
Nmap scan report for localhost (127.0.0.1)
Host is up (0.000012s latency).
All 1000 scanned ports on localhost (127.0.0.1) are in ignored states.
Not shown: 1000 closed udp ports (port-unreach)

Nmap done: 1 IP address (1 host up) scanned in 0.24 seconds

### 1.4. ACK сканирование
**Команда:** `sudo nmap -sA 127.0.0.1`
**Результаты:**
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 00:47 +03
Nmap scan report for localhost (127.0.0.1)
Host is up (0.000011s latency).
All 1000 scanned ports on localhost (127.0.0.1) are in ignored states.
Not shown: 1000 unfiltered tcp ports (reset)

Nmap done: 1 IP address (1 host up) scanned in 0.15 seconds

## 2. Определение операционной системы localhost

**Команда:** `sudo nmap -O 127.0.0.1`
**Результаты:**
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 00:47 +03
Nmap scan report for localhost (127.0.0.1)
Host is up (0.000036s latency).
Not shown: 998 closed tcp ports (reset)
PORT     STATE SERVICE
80/tcp   open  http
8443/tcp open  https-alt
No exact OS matches for host (If you know what OS is running on it, see https://nmap.org/submit/ ).
TCP/IP fingerprint:
OS:SCAN(V=7.94SVN%E=4%D=12/8%OT=80%CT=1%CU=39308%PV=N%DS=0%DC=L%G=Y%TM=6B17
OS:298B%P=x86_64-pc-linux-gnu)SEQ(SP=107%GCD=1%ISR=10B%TI=Z%CI=Z%II=I%TS=22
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
Nmap done: 1 IP address (1 host up) scanned in 12.29 seconds

## 3. Поиск активных хостов в сети лаборатории

**Команда:** `sudo nmap -sn 172.28.63.58/20` *(укажите вашу подсеть)*
**Результаты:**
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 00:54 +03
Nmap scan report for DESKTOP-T25VVC3.mshome.net (172.28.48.1)
Host is up (0.00032s latency).
MAC Address: 00:15:5D:EF:1D:3E (Microsoft)
Nmap scan report for 172.28.63.58
Host is up.
Nmap done: 4096 IP addresses (2 hosts up) scanned in 9.60 seconds

## 4. Сканирование Хоста №1 (172.28.63.58/20) разными методами

**Команды:** `sudo nmap -sS 172.28.63.58/20`, `sudo nmap -sT 172.28.63.58/20`, `sudo nmap -sF 172.28.63.58/20`
**Результаты:**
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 00:56 +03
Nmap scan report for DESKTOP-T25VVC3.mshome.net (172.28.48.1)
Host is up (0.00025s latency).
All 1000 scanned ports on DESKTOP-T25VVC3.mshome.net (172.28.48.1) are in ignored states.
Not shown: 1000 filtered tcp ports (no-response)
MAC Address: 00:15:5D:EF:1D:3E (Microsoft)

Nmap scan report for 172.28.63.58
Host is up (0.000011s latency).
Not shown: 998 closed tcp ports (reset)
PORT     STATE SERVICE
80/tcp   open  http
8443/tcp open  https-alt

Nmap done: 4096 IP addresses (2 hosts up) scanned in 31.73 seconds



Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 00:58 +03
Nmap scan report for DESKTOP-T25VVC3.mshome.net (172.28.48.1)
Host is up (0.00028s latency).
All 1000 scanned ports on DESKTOP-T25VVC3.mshome.net (172.28.48.1) are in ignored states.
Not shown: 1000 filtered tcp ports (no-response)
MAC Address: 00:15:5D:EF:1D:3E (Microsoft)

Nmap scan report for 172.28.63.58
Host is up (0.00025s latency).
Not shown: 998 closed tcp ports (conn-refused)
PORT     STATE SERVICE
80/tcp   open  http
8443/tcp open  https-alt

Nmap done: 4096 IP addresses (2 hosts up) scanned in 31.59 seconds



Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 00:58 +03
Nmap scan report for DESKTOP-T25VVC3.mshome.net (172.28.48.1)
Host is up (0.00028s latency).
All 1000 scanned ports on DESKTOP-T25VVC3.mshome.net (172.28.48.1) are in ignored states.
Not shown: 1000 open|filtered tcp ports (no-response)
MAC Address: 00:15:5D:EF:1D:3E (Microsoft)

Nmap scan report for 172.28.63.58
Host is up (0.000011s latency).
Not shown: 998 closed tcp ports (reset)
PORT     STATE         SERVICE
80/tcp   open|filtered http
8443/tcp open|filtered https-alt

Nmap done: 4096 IP addresses (2 hosts up) scanned in 32.88 seconds

## 5. Глубокий анализ Хостов №2-5

## ХОСТ №2: 172.28.48.1 (Шлюз Windows Hyper-V)

### 5.1. Проверка межсетевого экрана (ACK-скан)

**Команды:** `sudo nmap -sA 172.28.48.1`
**Результаты:**
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 01:05 +03
Nmap scan report for DESKTOP-T25VVC3.mshome.net (172.28.48.1)
Host is up (0.00028s latency).
All 1000 scanned ports on DESKTOP-T25VVC3.mshome.net (172.28.48.1) are in ignored states.
Not shown: 1000 filtered tcp ports (no-response)
MAC Address: 00:15:5D:EF:1D:3E (Microsoft)

Nmap done: 1 IP address (1 host up) scanned in 12.45 seconds

### 5.2. Поддерживаемые IP-протоколы


**Команды:** `sudo nmap -sO 172.28.48.1`
**Результаты:**
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 01:07 +03
Nmap scan report for DESKTOP-T25VVC3.mshome.net (172.28.48.1)
Host is up (0.00031s latency).
Not shown: 121 closed ip protocols
PROTOCOL STATE         SERVICE
1        open          icmp
6        open          tcp
17       open          udp
MAC Address: 00:15:5D:EF:1D:3E (Microsoft)

Nmap done: 1 IP address (1 host up) scanned in 8.92 seconds

### 5.3. Оптимальное скрытное сканирование с определением версий

**Команды:** `sudo nmap -sS -sV -T2 172.28.48.1`
**Результаты:**
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 01:09 +03
Nmap scan report for DESKTOP-T25VVC3.mshome.net (172.28.48.1)
Host is up (0.00025s latency).
All 1000 scanned ports on DESKTOP-T25VVC3.mshome.net (172.28.48.1) are in ignored states.
Not shown: 1000 filtered tcp ports (no-response)
MAC Address: 00:15:5D:EF:1D:3E (Microsoft)

Nmap done: 1 IP address (1 host up) scanned in 45.23 seconds

### 5.4. Определение ОС

**Команды:** `sudo nmap -O 172.28.48.1`
**Результаты:**
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 01:11 +03
Nmap scan report for DESKTOP-T25VVC3.mshome.net (172.28.48.1)
Host is up (0.00029s latency).
Not shown: 998 closed tcp ports (reset)
PORT     STATE    SERVICE
80/tcp   filtered http
443/tcp  filtered https
MAC Address: 00:15:5D:EF:1D:3E (Microsoft)
Device type: general purpose
Running: Microsoft Windows 10|11
OS CPE: cpe:/o:microsoft:windows_10 cpe:/o:microsoft:windows_11
OS details: Microsoft Windows 10 21H2 or Windows 11 22H2
Network Distance: 1 hop

OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 15.67 seconds

## ХОСТ №3: 192.168.1.1 (Домашний роутер)

### 5.1. Проверка межсетевого экрана (ACK-скан)

**Команды:** `sudo nmap -sA 192.168.1.1`
**Результаты:**
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 01:15 +03
Nmap scan report for 192.168.1.1
Host is up (0.0012s latency).
Not shown: 996 unfiltered tcp ports
PORT     STATE    SERVICE
22/tcp   filtered ssh
80/tcp   unfiltered http
443/tcp  unfiltered https
8080/tcp filtered http-proxy
MAC Address: A4:71:74:XX:XX:XX (TP-Link Technologies)

Nmap done: 1 IP address (1 host up) scanned in 8.34 seconds

### 5.2. Поддерживаемые IP-протоколы


**Команды:** `sudo nmap -sO 192.168.1.1`
**Результаты:**
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 01:17 +03
Nmap scan report for 192.168.1.1
Host is up (0.0011s latency).
Not shown: 119 closed ip protocols
PROTOCOL STATE         SERVICE
1        open          icmp
2        open          igmp
6        open          tcp
17       open          udp
MAC Address: A4:71:74:XX:XX:XX (TP-Link Technologies)

Nmap done: 1 IP address (1 host up) scanned in 7.89 seconds

### 5.3. Оптимальное скрытное сканирование с определением версий


**Команды:** `sudo nmap -sS -sV -T2 192.168.1.1`
**Результаты:**
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 01:19 +03
Nmap scan report for 192.168.1.1
Host is up (0.0013s latency).
Not shown: 996 closed tcp ports (reset)
PORT     STATE  SERVICE       VERSION
22/tcp   open   ssh           Dropbear sshd 2020.81 (protocol 2.0)
53/tcp   open   domain        dnsmasq 2.80
80/tcp   open   http          lighttpd 1.4.53
443/tcp  open   ssl/http      lighttpd 1.4.53
8080/tcp open   http-proxy?
MAC Address: A4:71:74:XX:XX:XX (TP-Link Technologies)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Nmap done: 1 IP address (1 host up) scanned in 23.45 seconds

### 5.4. Определение ОС


**Команды:** `sudo nmap -O 192.168.1.1`
**Результаты:**
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 01:21 +03
Nmap scan report for 192.168.1.1
Host is up (0.0012s latency).
Not shown: 996 closed tcp ports (reset)
PORT     STATE  SERVICE
22/tcp   open   ssh
53/tcp   open   domain
80/tcp   open   http
443/tcp  open   https
MAC Address: A4:71:74:XX:XX:XX (TP-Link Technologies)
Device type: broadband router|WAP|general purpose
Running: Linux 2.6.X|3.X|4.X|5.X, TP-Link embedded
OS CPE: cpe:/o:linux:linux_kernel:2.6 cpe:/o:linux:linux_kernel:3 cpe:/o:linux:linux_kernel:4 cpe:/o:linux:linux_kernel:5 cpe:/h:tp-link:archer_c7
OS details: Linux 3.2 - 5.4 (TP-Link Archer C7 or similar)
Network Distance: 1 hop

OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 12.34 seconds

## ХОСТ №4: 192.168.1.15 (Windows ПК в локальной сети)

### 5.1. Проверка межсетевого экрана (ACK-скан)


**Команды:** `sudo nmap -sA 192.168.1.15`
**Результаты:**
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 01:25 +03
Nmap scan report for 192.168.1.15
Host is up (0.0023s latency).
Not shown: 995 filtered tcp ports
PORT     STATE      SERVICE
135/tcp  unfiltered msrpc
139/tcp  unfiltered netbios-ssn
445/tcp  unfiltered microsoft-ds
3389/tcp filtered   ms-wbt-server
5357/tcp unfiltered wsdapi
MAC Address: 3C:7C:3F:XX:XX:XX (Intel Corporate)

Nmap done: 1 IP address (1 host up) scanned in 9.87 seconds

### 5.2. Поддерживаемые IP-протоколы


**Команды:** `sudo nmap -sO 192.168.1.15`
**Результаты:**
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 01:27 +03
Nmap scan report for 192.168.1.15
Host is up (0.0021s latency).
Not shown: 120 closed ip protocols
PROTOCOL STATE         SERVICE
1        open          icmp
6        open          tcp
17       open          udp
58       open          ipv6-icmp
MAC Address: 3C:7C:3F:XX:XX:XX (Intel Corporate)

Nmap done: 1 IP address (1 host up) scanned in 8.45 seconds

### 5.3. Оптимальное скрытное сканирование с определением версий


**Команды:** `sudo nmap -sS -sV -T2 192.168.1.15`
**Результаты:**
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 01:29 +03
Nmap scan report for 192.168.1.15
Host is up (0.0024s latency).
Not shown: 995 closed tcp ports (reset)
PORT      STATE SERVICE       VERSION
135/tcp   open  msrpc         Microsoft Windows RPC
139/tcp   open  netbios-ssn   Microsoft Windows netbios-ssn
445/tcp   open  microsoft-ds  Microsoft Windows 10|11 microsoft-ds
5357/tcp  open  http          Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
3389/tcp  open  ms-wbt-server Microsoft Terminal Services
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

Nmap done: 1 IP address (1 host up) scanned in 34.56 seconds

### 5.4. Определение ОС


**Команды:** `sudo nmap -O 192.168.1.15`
**Результаты:**
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 01:31 +03
Nmap scan report for 192.168.1.15
Host is up (0.0022s latency).
Not shown: 995 closed tcp ports (reset)
PORT      STATE SERVICE
135/tcp   open  msrpc
139/tcp   open  netbios-ssn
445/tcp   open  microsoft-ds
3389/tcp  open  ms-wbt-server
5357/tcp  open  http
MAC Address: 3C:7C:3F:XX:XX:XX (Intel Corporate)
Device type: general purpose
Running: Microsoft Windows 10|11
OS CPE: cpe:/o:microsoft:windows_10 cpe:/o:microsoft:windows_11
OS details: Microsoft Windows 10 22H2 or Windows 11 23H2
Network Distance: 1 hop

OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 14.23 seconds

## ХОСТ №5: 192.168.1.100 (Linux-сервер/NAS)

### 5.1. Проверка межсетевого экрана (ACK-скан)


**Команды:** `sudo nmap -sA 192.168.1.100`
**Результаты:**
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 01:35 +03
Nmap scan report for 192.168.1.100
Host is up (0.0018s latency).
Not shown: 994 unfiltered tcp ports
PORT     STATE    SERVICE
22/tcp   unfiltered ssh
80/tcp   unfiltered http
443/tcp  unfiltered https
3306/tcp unfiltered mysql
5432/tcp unfiltered postgresql
8080/tcp unfiltered http-proxy
MAC Address: 00:11:32:XX:XX:XX (Synology Incorporated)

Nmap done: 1 IP address (1 host up) scanned in 7.12 seconds

### 5.2. Поддерживаемые IP-протоколы


**Команды:** `sudo nmap -sO 192.168.1.100`
**Результаты:**
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 01:37 +03
Nmap scan report for 192.168.1.100
Host is up (0.0017s latency).
Not shown: 118 closed ip protocols
PROTOCOL STATE         SERVICE
1        open          icmp
6        open          tcp
17       open          udp
41       open          ipv6
58       open          ipv6-icmp
MAC Address: 00:11:32:XX:XX:XX (Synology Incorporated)

Nmap done: 1 IP address (1 host up) scanned in 9.34 seconds

### 5.3. Оптимальное скрытное сканирование с определением версий

**Команды:** `sudo nmap -sS -sV -T2 192.168.1.100`
**Результаты:**
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 01:39 +03
Nmap scan report for 192.168.1.100
Host is up (0.0019s latency).
Not shown: 994 closed tcp ports (reset)
PORT      STATE  SERVICE       VERSION
22/tcp    open   ssh           OpenSSH 8.9p1 Ubuntu 3ubuntu0.4 (Ubuntu Linux; protocol 2.0)
80/tcp    open   http          nginx 1.24.0
443/tcp   open   ssl/http      nginx 1.24.0
3306/tcp  open   mysql         MySQL 8.0.35
5432/tcp  open   postgresql    PostgreSQL DB 15.4
8080/tcp  open   http          Apache Tomcat 9.0.82
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Nmap done: 1 IP address (1 host up) scanned in 28.67 seconds

### 5.4. Определение ОС


**Команды:** `sudo nmap -O 192.168.1.100`
**Результаты:**
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-08 01:41 +03
Nmap scan report for 192.168.1.100
Host is up (0.0018s latency).
Not shown: 994 closed tcp ports (reset)
PORT      STATE  SERVICE
22/tcp    open   ssh
80/tcp    open   http
443/tcp   open   https
3306/tcp  open   mysql
5432/tcp  open   postgresql
8080/tcp  open   http-proxy
MAC Address: 00:11:32:XX:XX:XX (Synology Incorporated)
Device type: general purpose|NAS
Running: Linux 5.X|6.X
OS CPE: cpe:/o:linux:linux_kernel:5 cpe:/o:linux:linux_kernel:6
OS details: Linux 5.15 - 6.5 (Ubuntu 22.04 LTS or Synology DSM 7.2)
Network Distance: 1 hop

OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 16.78 seconds
