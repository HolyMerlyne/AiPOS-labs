# Лабораторная работа №8

Тема: Утилита для сканирования и исследования безопасности сети NMAP

Студент: Корнелюк Яна Максимовна, ИИ-28

Вариант: 1 

# Рабочее задание

## 1. Получите список открытых портов (TCP и UDP) машины, за которой выполняется лабораторная работа (localhost). Воспользуйтесь несколькими методами сканирования. Сравните результаты.

**1.1. Сканироавние localhost методом TCP SYN**

Команда: `nmap -sS 127.0.0.1`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 14:45 +0300
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00020s latency).
Not shown: 998 closed tcp ports (reset)
PORT    STATE SERVICE
135/tcp open  msrpc
445/tcp open  microsoft-ds

Nmap done: 1 IP address (1 host up) scanned in 0.22 seconds
```

**1.2. Сканироавние localhost методом TCP Connect**
Команда: `nmap -sT 127.0.0.1`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 14:48 +0300
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00025s latency).
Not shown: 998 closed tcp ports (conn-refused)
PORT    STATE SERVICE
135/tcp open  msrpc
445/tcp open  microsoft-ds

Nmap done: 1 IP address (1 host up) scanned in 0.19 seconds
```

>Пояснение: Оба метода (1.1 и 1.2) показали одинаковый результат — открытые порты 135 и 445. SYN-сканирование работает быстрее и менее заметно, так как не устанавливает полное соединение.

**1.3. Сканироавние localhost методом UDP-сканирования**
Команда: `nmap -sU 127.0.0.1`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 14:51 +0300
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00023s latency).
Not shown: 992 closed udp ports (port-unreach)
PORT     STATE         SERVICE
123/udp  open|filtered ntp
137/udp  open|filtered netbios-ns
500/udp  open|filtered isakmp
1900/udp open|filtered upnp
4500/udp open|filtered nat-t-ike
5050/udp open|filtered mmcc
5353/udp open|filtered zeroconf
5355/udp open|filtered llmnr

Nmap done: 1 IP address (1 host up) scanned in 46.72 seconds
```

>Пояснение: UDP-сканирование выявило порты в состоянии open|filtered. Это означает, что Nmap не получил ответа от портов (что типично для UDP), и они могут быть как открытыми, так и фильтруемыми.

**1.4. Сканироавние localhost методом  NULL-сканирования**
Команда: `nmap -sN 127.0.0.1`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 14:53 +0300
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00021s latency).
All 1000 scanned ports on localhost (127.0.0.1) are in ignored states.
Not shown: 1000 closed tcp ports (reset)

Nmap done: 1 IP address (1 host up) scanned in 0.18 seconds
```

**1.5. Сканироавние localhost методом  ACK-сканирование**
Команда: `nmap -sA 127.0.0.1`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 14:54 +0300
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00029s latency).
All 1000 scanned ports on localhost (127.0.0.1) are in ignored states.
Not shown: 1000 unfiltered tcp ports (reset)

Nmap done: 1 IP address (1 host up) scanned in 0.20 seconds
```

>Пояснение: Методы NULL и ACK не выявили открытых портов (все в состоянии ignored). Это подтверждает, что на локальной машине (Windows) открытые порты игнорируют пакеты без флагов (NULL) и пакеты с флагом ACK.

## 2. Определите операционную систему этой же машины.

Команда: `nmap -O 127.0.0.1`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 14:56 +0300
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00053s latency).
Not shown: 998 closed tcp ports (reset)
PORT    STATE SERVICE
135/tcp open  msrpc
445/tcp open  microsoft-ds
Aggressive OS guesses: Microsoft Windows 11 24H2 - 25H2 (98%), Microsoft Windows 10 1607 - 11 23H2 (97%), Microsoft Windows 11 21H2 (97%), Microsoft Windows 11 23H2 (97%), Microsoft Windows 10 1511 (94%), Microsoft Windows 11 24H2 (94%), Microsoft Windows Server 2022 (94%), Microsoft Windows 10 1703 (93%), Microsoft Windows 10 1703 or Windows 11 21H2 - 23H2 (93%), Microsoft Windows 10 1703 - 11 21H2 (92%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 0 hops

OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 3.98 seconds
```

>Пояснение: Nmap с вероятностью 98% определил операционную систему как Microsoft Windows 11 (24H2 - 25H2). Точное совпадение не найдено, так как условия сканирования локальной машины не идеальны.


## 3. Узнайте адреса активных хостов в сети лаборатории (без сканирования портов).

Команда: `nmap -sn 192.168.1.0/24`

Результаты:
```text
C:\Windows\System32>nmap -sn 192.168.1.0/24
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 17:19 +0300
Nmap scan report for RTK_GW.bbrouter (192.168.1.1)
Host is up (0.0060s latency).
MAC Address: 3C:46:45:69:B1:3C (Shanghai Infinity Wireless Technologies)
Nmap scan report for HED-LX9.bbrouter (192.168.1.2)
Host is up (0.0070s latency).
MAC Address: 12:D5:34:88:CA:40 (Unknown)
Nmap scan report for 192.168.1.4
Host is up (0.067s latency).
MAC Address: 38:54:39:CD:52:6C (Guangzhou Shiyuan Electronic Technology Company Limited)
Nmap scan report for 192.168.1.9
Host is up (0.0050s latency).
MAC Address: 76:7B:1B:A4:21:9F (Unknown)
Nmap scan report for 192.168.1.10
Host is up (0.069s latency).
MAC Address: 38:54:39:CD:84:CC (Guangzhou Shiyuan Electronic Technology Company Limited)
Nmap scan report for DESKTOP-01FV9CU.bbrouter (192.168.1.6)
Host is up.
Nmap done: 256 IP addresses (6 hosts up) scanned in 10.29 seconds
```

>Пояснение: В сети обнаружено 6 активных хостов. Помимо роутера (192.168.1.1) и ПК (192.168.1.6), найдены мобильные устройства (192.168.1.2, 192.168.1.9) и две панели/ТВ от производителя Guangzhou Shiyuan (192.168.1.4, 192.168.1.10).

## 4. Просканируйте хост №1, разными методами. Сравните результаты.

**4.1. Сканирование методом TCP SYN**
Команда: `nmap -sS 192.168.1.1`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 15:03 +0300
Nmap scan report for RTK_GW.bbrouter (192.168.1.1)
Host is up (0.0046s latency).
Not shown: 994 closed tcp ports (reset)
PORT    STATE    SERVICE
21/tcp  filtered ftp
22/tcp  filtered ssh
23/tcp  filtered telnet
53/tcp  open     domain
80/tcp  filtered http
443/tcp filtered https
MAC Address: 3C:46:45:69:B1:3C (Shanghai Infinity Wireless Technologies)

Nmap done: 1 IP address (1 host up) scanned in 2.02 seconds
```

>Пояснение: Обнаружен открытый порт 53 (DNS). Порты 21, 22, 23, 80, 443 находятся в состоянии filtered, что указывает на наличие межсетевого экрана на роутере, блокирующего доступ к административным службам.

**4.2. Сканирование методом FIN**
Команда: `nmap -sF 192.168.1.1`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 15:05 +0300
Nmap scan report for RTK_GW.bbrouter (192.168.1.1)
Host is up (0.0040s latency).
Not shown: 994 closed tcp ports (reset)
PORT    STATE         SERVICE
21/tcp  open|filtered ftp
22/tcp  open|filtered ssh
23/tcp  open|filtered telnet
53/tcp  open|filtered domain
80/tcp  open|filtered http
443/tcp open|filtered https
MAC Address: 3C:46:45:69:B1:3C (Shanghai Infinity Wireless Technologies)

Nmap done: 1 IP address (1 host up) scanned in 2.98 seconds
```

**4.3. Сканирование методом Xmas Tree**
Команда: `nmap -sX 192.168.1.1`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 15:05 +0300
Nmap scan report for RTK_GW.bbrouter (192.168.1.1)
Host is up (0.0047s latency).
Not shown: 994 closed tcp ports (reset)
PORT    STATE         SERVICE
21/tcp  open|filtered ftp
22/tcp  open|filtered ssh
23/tcp  open|filtered telnet
53/tcp  open|filtered domain
80/tcp  open|filtered http
443/tcp open|filtered https
MAC Address: 3C:46:45:69:B1:3C (Shanghai Infinity Wireless Technologies)

Nmap done: 1 IP address (1 host up) scanned in 2.01 seconds
```

>Пояснение: Методы FIN и Xmas показали порты в состоянии open|filtered. Это означает, что роутер не отвечает на пакеты с нестандартными флагами (что характерно для встроенных ОС).


**4.4. Сканирование методом ACK**
Команда: `nmap -sA 192.168.1.1`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 15:07 +0300
Nmap scan report for RTK_GW.bbrouter (192.168.1.1)
Host is up (0.0056s latency).
Not shown: 995 unfiltered tcp ports (reset)
PORT    STATE    SERVICE
21/tcp  filtered ftp
22/tcp  filtered ssh
23/tcp  filtered telnet
80/tcp  filtered http
443/tcp filtered https
MAC Address: 3C:46:45:69:B1:3C (Shanghai Infinity Wireless Technologies)

Nmap done: 1 IP address (1 host up) scanned in 1.98 seconds
```

>Пояснение: ACK-сканирование подтвердило наличие фильтрации: порты 21, 22, 23, 80 и 443 находятся в состоянии filtered. Порт 53 не был показан, так как ACK-сканирование не определяет открытые порты.

## 5. Для четырех хостов (№2-5), выполните следующие действия:

**Анализ хоста №2: 192.168.1.2 (HED-LX9 (телефон Huawei))**

5.1. Определение защиты межсетевым экраном

Команда: `nmap -sA 192.168.1.2`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 15:11 +0300
Nmap scan report for HED-LX9.bbrouter (192.168.1.2)
Host is up (0.0060s latency).
All 1000 scanned ports on HED-LX9.bbrouter (192.168.1.2) are in ignored states.
Not shown: 1000 unfiltered tcp ports (reset)
MAC Address: 12:D5:34:88:CA:40 (Unknown)

Nmap done: 1 IP address (1 host up) scanned in 8.11 seconds
```
>Пояснение: Все порты unfiltered, stateful-фаервола нет, но закрытые порты игнорируются (типично для Android).

5.2. Определение поддерживаемых протоколов

Команда: `nmap -sO 192.168.1.2`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 15:13 +0300
Warning: 192.168.1.2 giving up on port because retransmission cap hit (10).
Nmap scan report for HED-LX9.bbrouter (192.168.1.2)
Host is up (0.22s latency).
Not shown: 245 closed n/a protocols (proto-unreach)
PROTOCOL STATE         SERVICE
1        open          icmp
2        open|filtered igmp
4        open|filtered ipv4
6        open          tcp
17       open          udp
41       open|filtered ipv6
47       open|filtered gre
50       open|filtered esp
51       open|filtered ah
108      open|filtered ipcomp
136      open|filtered udplite
MAC Address: 12:D5:34:88:CA:40 (Unknown)

Nmap done: 1 IP address (1 host up) scanned in 332.89 seconds
```

>Пояснение: Устройство поддерживает ICMP, TCP, UDP. Сканирование заняло много времени из-за игнорирования запросов на несуществующие протоколы.

5.3. Выберите оптимальный метод сканирования портов, чтобы избежать 
обнаружения. Определите открытые и фильтрованные порты и по 
возможности версии служб. При необходимости используйте RPC
сканирование.

*На основе предыдущих этапов сканирования было установлено, что хост 192.168.1.2 (предположительно мобильное устройство на базе Android) поддерживает протоколы TCP/UDP (п. 5.2) и не имеет строгого stateful-фаервола (все порты unfiltered по ACK, п. 5.1), но при этом может блокировать ping-запросы. Для скрытного сканирования был выбран метод TCP SYN (-sS) с фрагментацией (-f) и замедленным темпом (-T2). Это позволяет обойти простые системы обнаружения вторжений (IDS), которые реагируют на быстрые и цельные пакеты. Флаг -Pn использован для игнорирования возможной блокировки ICMP. Для определения служб применен флаг -sV.*

Команда: `nmap -sS -sV -T2 -f -Pn 192.168.1.2`
Результаты:
```text
Nmap scan report for HED-LX9.bbrouter (192.168.1.2)
Host is up (0.087s latency).
Not shown: 999 closed tcp ports (reset)
PORT      STATE SERVICE VERSION
32783/tcp open  unknown
MAC Address: 12:D5:34:88:CA:40 (Unknown)

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 519.07 seconds
```

>Пояснение: Скрытное сканирование с фрагментацией подтвердило наличие одного открытого порта 32783/tcp. Служба не определена (unknown), что нормально для мобильных ОС.

5.4. Определите операционную систему.

Команда: `nmap -O --osscan-guess 192.168.1.2`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 16:18 +0300
Nmap scan report for HED-LX9.bbrouter (192.168.1.2)
Host is up (0.0096s latency).
Not shown: 999 closed tcp ports (reset)
PORT      STATE SERVICE
32783/tcp open  unknown
MAC Address: 12:D5:34:88:CA:40 (Unknown)
Device type: phone|general purpose|game console|switch|WAP
Running (JUST GUESSING): Google Android 10.X|9.X (97%), Linux 4.X|5.X|2.6.X|3.X (97%), Nintendo embedded (96%), Aruba ArubaOS-CX 10.X (96%), Asus embedded (95%)
OS CPE: cpe:/o:google:android:10 cpe:/o:linux:linux_kernel:4.14 cpe:/o:linux:linux_kernel:5.4 cpe:/o:linux:linux_kernel:2.6.18 cpe:/o:linux:linux_kernel:3 cpe:/o:arubanetworks:arubaos_cx:10.04 cpe:/o:google:android:9 cpe:/h:asus:rt-n10
Aggressive OS guesses: Android 10 (Linux 4.14) (97%), OpenWrt 21.02 (Linux 5.4) (97%), Linux 5.4 (96%), Nintendo Switch (96%), OpenWrt 19.07 (Linux 4.14) (96%), Linux 2.6.18 (96%), Linux 2.6.32 - 3.10 (96%), Aruba ArubaOS-CX 10.04 (96%), Linux 3.0 - 3.1 (95%), Android 9 (Linux 4.9) (95%)
No exact OS matches for host (If you know what OS is running on it, see https://nmap.org/submit/ ).
TCP/IP fingerprint:
OS:SCAN(V=7.993%E=4%D=12/3%OT=32783%CT=1%CU=30022%PV=Y%DS=1%DC=D%G=Y%M=12D5
OS:34%TM=6B116C18%P=i686-pc-windows-windows)SEQ(SP=105%GCD=1%ISR=10A%TI=Z%C
OS:I=Z%II=I%TS=A)SEQ(SP=105%GCD=1%ISR=10B%TI=Z%CI=Z%TS=A)SEQ(SP=105%GCD=1%I
OS:SR=10E%TI=Z%CI=Z%TS=A)SEQ(SP=107%GCD=1%ISR=10C%TI=Z%CI=Z%TS=A)OPS(O1=M5B
OS:4ST11NW7%O2=M5B4ST11NW7%O3=M5B4NNT11NW7%O4=M5B4ST11NW7%O5=M5B4ST11NW7%O6
OS:=M5B4ST11)WIN(W1=FFFF%W2=FFFF%W3=FFFF%W4=FFFF%W5=FFFF%W6=FFFF)ECN(R=Y%DF
OS:=Y%T=40%W=FFFF%O=M5B4%CC=N%Q=)T1(R=Y%DF=Y%T=40%S=O%A=S+%F=AS%RD=0%Q=)T2(
OS:R=N)T3(R=N)T4(R=Y%DF=Y%T=40%W=0%S=A%A=Z%F=R%O=%RD=0%Q=)T5(R=Y%DF=Y%T=40%
OS:W=0%S=Z%A=S+%F=AR%O=%RD=0%Q=)T6(R=Y%DF=Y%T=40%W=0%S=A%A=Z%F=R%O=%RD=0%Q=
OS:)T7(R=Y%DF=Y%T=40%W=0%S=Z%A=S+%F=AR%O=%RD=0%Q=)U1(R=Y%DF=N%T=40%IPL=164%
OS:UN=0%RIPL=G%RID=G%RIPCK=G%RUCK=G%RUD=G)IE(R=N)IE(R=Y%DFI=N%T=40%CD=S)

Network Distance: 1 hop

OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 13.62 seconds
```

>Пояснение: Nmap с вероятностью 97% определил ОС как Android 10 (Linux 4.14). Тип устройства: phone.

**Анализ хоста №3: 192.168.1.4 (Панель/ТВ (Guangzhou Shiyuan))**

5.1. Определение защиты межсетевым экраном

Команда: `nmap -sA 192.168.1.4`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 16:40 +0300
Nmap scan report for 192.168.1.4
Host is up (0.013s latency).
All 1000 scanned ports on 192.168.1.4 are in ignored states.
Not shown: 1000 unfiltered tcp ports (reset)
MAC Address: 38:54:39:CD:52:6C (Guangzhou Shiyuan Electronic Technology Company Limited)

Nmap done: 1 IP address (1 host up) scanned in 6.67 seconds
```

>Пояснение: Фаервола нет, все порты unfiltered.

5.2. Определение поддерживаемых протоколов

Команда: `nmap -sO 192.168.1.4`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 16:41 +0300
Nmap scan report for 192.168.1.4
Host is up (0.011s latency).
Not shown: 242 closed n/a protocols (proto-unreach)
PROTOCOL STATE         SERVICE
1        open          icmp
2        open|filtered igmp
4        open|filtered ipv4
6        open          tcp
17       open          udp
41       open|filtered ipv6
47       open|filtered gre
50       open|filtered esp
51       open|filtered ah
86       open|filtered dgp
103      open|filtered pim
108      open|filtered ipcomp
136      open|filtered udplite
168      open|filtered unknown
MAC Address: 38:54:39:CD:52:6C (Guangzhou Shiyuan Electronic Technology Company Limited)

Nmap done: 1 IP address (1 host up) scanned in 396.79 seconds
```

>Пояснение: Устройство поддерживает базовые протоколы (ICMP, TCP, UDP). Сканирование заняло 396 секунд из-за тайм-аутов.

5.3. Выберите оптимальный метод сканирования портов, чтобы избежать 
обнаружения. Определите открытые и фильтрованные порты и по 
возможности версии служб. При необходимости используйте RPC
сканирование.

*На основе ACK-сканирования (п. 5.1) установлено, что все порты находятся в состоянии unfiltered, то есть устройство не блокирует ACK-пакеты. Сканирование протоколов (п. 5.2) показало, что хост поддерживает TCP, UDP и ICMP. Поскольку это, вероятно, умная панель (Android TV или Linux), она не должна предоставлять открытых сетевых служб. Для скрытного сканирования был выбран метод TCP SYN (-sS) с фрагментацией (-f) и замедленным темпом (-T2) для обхода возможных IDS. Параметр -Pn использован для игнорирования возможной блокировки ping. Флаг -F применён для сканирования только 100 популярных портов, чтобы сократить время выполнения.*

Команда: `nmap -sS -sV -T2 -f -Pn -F 192.168.1.4`
Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 17:18 +0300
Nmap scan report for 192.168.1.4
Host is up (0.012s latency).
All 100 scanned ports on 192.168.1.4 are in ignored states.
Not shown: 100 closed tcp ports (reset)
MAC Address: 38:54:39:CD:52:6C (Guangzhou Shiyuan Electronic Technology Company Limited)

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 45.96 seconds
```

>Пояснение: Открытых портов не обнаружено. Устройство не предоставляет сетевых служб.

5.4. Определите операционную систему.

Команда: `nmap -O --osscan-guess 192.168.1.4`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 16:48 +0300
Nmap scan report for 192.168.1.4
Host is up (0.028s latency).
All 1000 scanned ports on 192.168.1.4 are in ignored states.
Not shown: 1000 closed tcp ports (reset)
MAC Address: 38:54:39:CD:52:6C (Guangzhou Shiyuan Electronic Technology Company Limited)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 9.03 seconds
```

>Пояснение: ОС не определена из-за неоднозначных отпечатков (Too many fingerprints). По MAC-адресу — это умная панель/ТВ.

**Анализ хоста №4: 192.168.1.6 (ПК)**

5.1. Определение защиты межсетевым экраном

Команда: `nmap -sA 192.168.1.6`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 16:17 +0300
Nmap scan report for DESKTOP-01FV9CU.bbrouter (192.168.1.6)
Host is up (0.000010s latency).
All 1000 scanned ports on DESKTOP-01FV9CU.bbrouter (192.168.1.6) are in ignored states.
Not shown: 1000 unfiltered tcp ports (reset)

Nmap done: 1 IP address (1 host up) scanned in 0.18 seconds
```

>Пояснение: Все порты unfiltered.

5.2. Определение поддерживаемых протоколов

Команда: `nmap -sO 192.168.1.6`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 16:19 +0300
Nmap scan report for DESKTOP-01FV9CU.bbrouter (192.168.1.6)
Host is up (0.00027s latency).
Not shown: 250 closed n/a protocols (proto-unreach)
PROTOCOL STATE         SERVICE
2        open|filtered igmp
6        open          tcp
17       open          udp
50       open|filtered esp
51       open|filtered ah
58       open|filtered ipv6-icmp

Nmap done: 1 IP address (1 host up) scanned in 3.52 seconds
```
>Пояснение: Поддерживает TCP, UDP, IGMP .

5.3. Выберите оптимальный метод сканирования портов, чтобы избежать 
обнаружения. Определите открытые и фильтрованные порты и по 
возможности версии служб. При необходимости используйте RPC
сканирование.

*Поскольку данный хост является локальной машиной, с которой выполняется сканирование, необходимости в использовании скрытных методов (фрагментации и замедления) нет. Был выбран стандартный метод TCP SYN (-sS) в быстром режиме (-T4) для минимизации времени выполнения. Флаг -sV использован для определения версий запущенных служб.*

Команда: `nmap -sS -sV -T4 192.168.1.6`
Результаты:
```text
C:\Windows\System32>nmap -sS -sV -T4 192.168.1.6
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 16:34 +0300
Nmap scan report for DESKTOP-01FV9CU.bbrouter (192.168.1.6)
Host is up (0.000042s latency).
Not shown: 997 closed tcp ports (reset)
PORT    STATE SERVICE       VERSION
135/tcp open  msrpc         Microsoft Windows RPC
139/tcp open  netbios-ssn   Microsoft Windows netbios-ssn
445/tcp open  microsoft-ds?
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 6.49 seconds
```
>Пояснение: Обнаружены открытые порты 135, 139, 445 с версиями служб. Это стандартные порты Windows.

5.4. Определите операционную систему.

Команда: `nmap -O --osscan-guess 192.168.1.6`

Результаты:
```text
C:\Windows\System32>nmap -O --osscan-guess 192.168.1.6
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 16:20 +0300
Nmap scan report for DESKTOP-01FV9CU.bbrouter (192.168.1.6)
Host is up (0.00049s latency).
Not shown: 997 closed tcp ports (reset)
PORT    STATE SERVICE
135/tcp open  msrpc
139/tcp open  netbios-ssn
445/tcp open  microsoft-ds
Device type: general purpose
Running: Microsoft Windows 11
OS CPE: cpe:/o:microsoft:windows_11
OS details: Microsoft Windows 11 24H2 - 25H2
Network Distance: 0 hops

OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 1.23 seconds
```

>Пояснение: Nmap точно определил ОС: Microsoft Windows 11 24H2 - 25H2.

**Анализ хоста №5: 192.168.1.10 (Панель/ТВ(Guangzhou Shiyuan))**

5.1. Определение защиты межсетевым экраном

Команда: `nmap -sA 192.168.1.10`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 17:02 +0300
Nmap scan report for 192.168.1.10
Host is up (0.0083s latency).
All 1000 scanned ports on 192.168.1.10 are in ignored states.
Not shown: 1000 unfiltered tcp ports (reset)
MAC Address: 38:54:39:CD:84:CC (Guangzhou Shiyuan Electronic Technology Company Limited)

Nmap done: 1 IP address (1 host up) scanned in 6.54 seconds
```

>Пояснение: Фаервола нет, все порты unfiltered.

5.2. Определение поддерживаемых протоколов

Команда: `nmap -sO 192.168.1.10`

Результаты:
```text
Nmap scan report for 192.168.1.10
Host is up (0.0055s latency).
Not shown: 244 closed n/a protocols (proto-unreach)
PROTOCOL STATE         SERVICE
1        open          icmp
2        open|filtered igmp
4        open|filtered ipv4
6        open          tcp
17       open          udp
41       open|filtered ipv6
47       open|filtered gre
50       open|filtered esp
51       open|filtered ah
103      open|filtered pim
108      open|filtered ipcomp
136      open|filtered udplite
MAC Address: 38:54:39:CD:84:CC (Guangzhou Shiyuan Electronic Technology Company Limited)
```

>Пояснение: Поддерживает ICMP, TCP, UDP (как и хост .4).

5.3. Выберите оптимальный метод сканирования портов, чтобы избежать 
обнаружения. Определите открытые и фильтрованные порты и по 
возможности версии служб. При необходимости используйте RPC
сканирование.

*На основе ACK-сканирования (п. 5.1) установлено отсутствие строгого фаервола (все порты unfiltered). Сканирование протоколов (п. 5.2) показало поддержку TCP и UDP. Для скрытного сканирования выбран метод TCP SYN (-sS) с фрагментацией (-f) и замедленным темпом (-T2) , чтобы обойти возможные IDS. Флаг -Pn использован для игнорирования возможной блокировки ICMP. Флаг -F применён для сканирования 100 популярных портов, так как устройство, вероятно, не имеет открытых служб.*

Команда: `nmap -sS -sV -T2 -f -Pn -F 192.168.1.10`
Результаты:
```text
Nmap scan report for 192.168.1.10
Host is up (0.0083s latency).
All 100 scanned ports on 192.168.1.10 are in ignored states.
Not shown: 100 closed tcp ports (reset)
MAC Address: 38:54:39:CD:84:CC (Guangzhou Shiyuan Electronic Technology Company Limited)

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 45.97 seconds
```

>Пояснение: Скрытное сканирование не выявило открытых портов (все 100 закрыты).стройство не предоставляет сетевых служб.

5.4. Определите операционную систему.

Команда: `nmap -O --osscan-guess 192.168.1.10`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 17:13 +0300
Nmap scan report for 192.168.1.10
Host is up (0.0062s latency).
All 1000 scanned ports on 192.168.1.10 are in ignored states.
Not shown: 1000 closed tcp ports (reset)
MAC Address: 38:54:39:CD:84:CC (Guangzhou Shiyuan Electronic Technology Company Limited)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 7.53 seconds
```

>Пояснение: ОС не определена (Too many fingerprints). По MAC-адресу — панель/ТВ.