Министерство образования Республики Беларусь
Учреждение образования
«Брестский Государственный технический университет»
Кафедра ИИТ

**Лабораторная работа №8**
По дисциплине «Аппаратное и программное обеспечение сетей»
Тема: «Утилита для сканирования и исследования безопасности сети NMAP»

**Выполнил:**
Студент 3 курса
Группы ИИ-28
Цибульскас В.С.

**Проверила:**
Прохорова С.С.

Брест 2026

---

**Цель работы:** изучение и практическое применение утилиты для сканирования и исследования безопасности сети nmap.

**Условия выполнения.** Работа выполнялась на ноутбуке Apple Silicon под управлением macOS 27.2.1 (ядро Darwin 27.2.0) с установленной утилитой Nmap 7.993. Сканирование localhost выполнялось по адресу 127.0.0.1. Хосты локальной сети сканировались в домашней сети 192.168.1.0/24 (шлюз 192.168.1.1, gpon.net, ZTE); адрес сканирующей машины — 192.168.1.18. Для методов, требующих «сырых» сокетов (TCP SYN, FIN, Xmas Tree, NULL, ACK, UDP, определение версий и ОС, сканирование IP-протоколов), nmap запускался с правами администратора (root). В командах для удалённых хостов указана опция `--send-ip`: на macOS отправка кадров в режиме raw Ethernet для части хостов не работала (nmap не получал ответы на ARP-запросы), а при `--send-ip` пакеты отправляются на уровне raw IP, а маршрутизацию и ARP выполняет ядро ОС. Опция `-Pn` отключает предварительное ping-сканирование хоста (полезно для хостов, не отвечающих на ICMP). В ходе работы Wi-Fi-подключение периодически переключалось между подсетями 192.168.1.0/24 и 192.168.2.0/24, поэтому часть сканирований хоста 192.168.1.4 выполнена через маршрутизатор (Network Distance: 2 hops).

**Ход работы:**

## 1. Получите список открытых портов (TCP и UDP) машины, за которой выполняется лабораторная работа (localhost). Воспользуйтесь несколькими методами сканирования. Сравните результаты.

### 1.1. Сканирование localhost методом TCP SYN

Команда: `nmap -sS 127.0.0.1`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:04 +0300
Nmap scan report for localhost (127.0.0.1)
Host is up (0.000029s latency).
Not shown: 997 closed tcp ports (reset)
PORT     STATE SERVICE
5000/tcp open  upnp
7000/tcp open  afs3-fileserver
8021/tcp open  ftp-proxy

Nmap done: 1 IP address (1 host up) scanned in 0.12 seconds
```

>Пояснение: метод TCP SYN (полуоткрытое сканирование) отправляет SYN-пакет и анализирует ответ. Открыты порты 5000/tcp, 7000/tcp и 8021/tcp — это службы AirPlay Receiver (AirTunes) в macOS; остальные 997 портов закрыты (nmap получил RST).

### 1.2. Сканирование localhost методом TCP connect()

Команда: `nmap -sT 127.0.0.1`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:04 +0300
Nmap scan report for localhost (127.0.0.1)
Host is up (0.000076s latency).
Not shown: 997 closed tcp ports (conn-refused)
PORT     STATE SERVICE
5000/tcp open  upnp
7000/tcp open  afs3-fileserver
8021/tcp open  ftp-proxy

Nmap done: 1 IP address (1 host up) scanned in 0.14 seconds
```

>Пояснение: метод TCP connect() устанавливает полноценное соединение через системный вызов connect(). Результат совпадает с SYN-сканированием — открыты те же порты 5000, 7000 и 8021; закрытые порты возвращают `conn-refused`. Метод не требует прав root, но он заметнее и медленнее, так как соединение устанавливается полностью.

### 1.3. Сканирование localhost методом UDP

Команда: `nmap -sU --host-timeout 180s 127.0.0.1`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:04 +0300
Nmap scan report for localhost (127.0.0.1)
Host is up (0.000029s latency).
Not shown: 996 closed udp ports (port-unreach)
PORT     STATE         SERVICE
53/udp   open          domain
137/udp  open|filtered netbios-ns
138/udp  open|filtered netbios-dgm
5353/udp open          zeroconf

Nmap done: 1 IP address (1 host up) scanned in 1.46 seconds
```

>Пояснение: UDP-сканирование отправляет пустые UDP-дейтаграммы. Открыты 53/udp (DNS, mDNSResponder) и 5353/udp (mDNS/zeroconf). Для портов 137/udp и 138/udp ответа не получено — состояние `open|filtered` (порт может быть открыт либо заблокирован фильтром). Остальные 996 UDP-портов закрыты (получено ICMP `port unreachable`).

### 1.4. Сканирование localhost методом NULL-сканирования

Команда: `nmap -sN 127.0.0.1`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:04 +0300
Nmap scan report for localhost (127.0.0.1)
Host is up (0.000038s latency).
Not shown: 997 closed tcp ports (reset)
PORT     STATE         SERVICE
5000/tcp open|filtered upnp
7000/tcp open|filtered afs3-fileserver
8021/tcp open|filtered ftp-proxy

Nmap done: 1 IP address (1 host up) scanned in 1.54 seconds
```

>Пояснение: NULL-сканирование отправляет TCP-пакет без установленных флагов. По RFC 793 открытые порты такие пакеты игнорируют, а закрытые отвечают RST. Поэтому порты 5000, 7000 и 8021 показаны как `open|filtered`, а остальные 997 — `closed` (reset). Совпадение с результатами SYN-сканирования подтверждает, что на локальной машине Unix-подобный стек (в Windows все порты выглядели бы закрытыми, так как Windows игнорирует такие пакеты).

### 1.5. Сканирование localhost методом ACK-сканирования

Команда: `nmap -sA 127.0.0.1`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:04 +0300
Nmap scan report for localhost (127.0.0.1)
Host is up (0.000025s latency).
All 1000 scanned ports on localhost (127.0.0.1) are in ignored states.
Not shown: 1000 unfiltered tcp ports (reset)

Nmap done: 1 IP address (1 host up) scanned in 0.12 seconds
```

>Пояснение: ACK-сканирование используется для определения правил фильтрации и никогда не показывает открытые порты. Все 1000 портов `unfiltered` (reset) — значит, на localhost фильтрация пакетов отсутствует.

### 1.6. Сравнение результатов

| Метод | Команда | Результат |
| :--- | :--- | :--- |
| TCP SYN | `-sS` | 5000, 7000, 8021/tcp — open; 997 closed (reset) |
| TCP connect | `-sT` | 5000, 7000, 8021/tcp — open; 997 closed (conn-refused) |
| UDP | `-sU` | 53, 5353/udp — open; 137, 138/udp — open\|filtered; 996 closed |
| NULL | `-sN` | 5000, 7000, 8021/tcp — open\|filtered; 997 closed (reset) |
| ACK | `-sA` | 1000 портов unfiltered (reset); открытые порты не определяются |

Методы SYN и TCP connect дали одинаковый список открытых TCP-портов (5000, 7000, 8021). NULL-сканирование подтвердило их состояние для Unix-подобного стека, ACK-сканирование показало отсутствие фильтрации, а UDP-сканирование дополнительно выявило открытые UDP-порты 53 и 5353 и порты 137/138 в состоянии `open|filtered`.

![Сканирование localhost методами TCP SYN и TCP connect](screenshots/01_localhost_sS_sT.png)

*Рисунок 1 — Сканирование localhost методами TCP SYN и TCP connect().*

![Сканирование localhost методами UDP, NULL и ACK](screenshots/02_localhost_sU_sN_sA.png)

*Рисунок 2 — Сканирование localhost методами UDP, NULL и ACK.*

## 2. Определите операционную систему этой же машины.

Команда: `nmap -O 127.0.0.1`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:04 +0300
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00015s latency).
Not shown: 997 closed tcp ports (reset)
PORT     STATE SERVICE
5000/tcp open  upnp
7000/tcp open  afs3-fileserver
8021/tcp open  ftp-proxy
Device type: general purpose
Running: Apple macOS 12.X
OS CPE: cpe:/o:apple:mac_os_x:12
OS details: Apple macOS 12 (Monterey) (Darwin 21.1.0 - 21.6.0)
Network Distance: 0 hops

OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 1.77 seconds
```

Дополнительно выполнено сканирование версий служб:

Команда: `nmap -sS -sV 127.0.0.1`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:04 +0300
Nmap scan report for localhost (127.0.0.1)
Host is up (0.000033s latency).
Not shown: 997 closed tcp ports (reset)
PORT     STATE SERVICE    VERSION
5000/tcp open  rtsp?
7000/tcp open  rtsp?
8021/tcp open  tcpwrapped
2 services unrecognized despite returning data. If you know the service/version, please submit the following fingerprints at https://nmap.org/cgi-bin/submit.cgi?new-service :
==============NEXT SERVICE FINGERPRINT (SUBMIT INDIVIDUALLY)==============
SF-Port5000-TCP:V=7.993%I=7%D=12/16%Time=6B22C4A9%P=arm-apple-darwin27.0.0
SF:%r(GetRequest,91,"HTTP/1\.1\x20403\x20Forbidden\r\nContent-Length:\x200
SF:\r\nServer:\x20AirTunes/1005\.13\.5\r\nX-Apple-ProcessingTime:\x200\r\n
SF:X-Apple-RequestReceivedTimestamp:\x20377513035\r\n\r\n")%r(RTSPRequest,
SF:91,"RTSP/1\.0\x20403\x20Forbidden\r\nContent-Length:\x200\r\nServer:\x2
SF:0AirTunes/1005\.13\.5\r\nX-Apple-ProcessingTime:\x200\r\nX-Apple-Reques
SF:tReceivedTimestamp:\x20377513086\r\n\r\n");
==============NEXT SERVICE FINGERPRINT (SUBMIT INDIVIDUALLY)==============
SF-Port7000-TCP:V=7.993%I=7%D=12/16%Time=6B22C4AE%P=arm-apple-darwin27.0.0
SF:%r(RTSPRequest,91,"RTSP/1\.0\x20403\x20Forbidden\r\nContent-Length:\x20
SF:0\r\nServer:\x20AirTunes/1005\.13\.5\r\nX-Apple-ProcessingTime:\x201\r\
SF:nX-Apple-RequestReceivedTimestamp:\x20377513032\r\n\r\n");

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 12.59 seconds
```

>Пояснение: nmap определил семейство Apple macOS (Darwin): `OS details: Apple macOS 12 (Monterey) (Darwin 21.1.0 - 21.6.0)`, `Device type: general purpose`, `Network Distance: 0 hops`. База отпечатков nmap содержит сигнатуры до macOS 12, поэтому фактически установленная на машине более новая macOS 27.2.1 (Darwin 27.2.0) отнесена к ближайшему семейству Apple macOS/Darwin. Сканирование версий подтвердило, что порты 5000 и 7000 отвечают как `AirTunes/1005.13.5` (AirPlay Receiver), а 8021 — `tcpwrapped`. Точное совпадение версии ОС не найдено (условия сканирования localhost неидеальны), но семейство ОС определено однозначно.

![Определение ОС и версий служб localhost](screenshots/03_localhost_O_sV.png)

*Рисунок 3 — Определение операционной системы (`nmap -O`) и версий служб (`nmap -sS -sV`) localhost.*

## 3. Узнайте адреса активных хостов в сети лаборатории (без сканирования портов).

Команда: `nmap -sn -PR --send-ip -T4 192.168.1.0/24`

Результаты (служебные предупреждения `sendto` для неотвечающих адресов опущены):
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:26 +0300
Nmap scan report for gpon.net (192.168.1.1)
Host is up (0.014s latency).
MAC Address: 30:CC:21:FA:FF:B4 (zte)
Nmap scan report for 192.168.1.3 (192.168.1.3)
Host is up (0.27s latency).
MAC Address: A4:50:46:20:45:55 (Xiaomi Communications)
Nmap scan report for 192.168.1.4 (192.168.1.4)
Host is up (0.072s latency).
MAC Address: 3C:0B:4F:D7:BD:D2 (Intertech Services AG)
Nmap scan report for 192.168.1.5 (192.168.1.5)
Host is up (0.014s latency).
MAC Address: 7C:1C:4E:42:6E:A4 (LG Innotek)
Nmap scan report for 192.168.1.6 (192.168.1.6)
Host is up (0.63s latency).
MAC Address: 86:95:CF:D1:1D:47 (Unknown)
Nmap scan report for 192.168.1.12 (192.168.1.12)
Host is up (0.11s latency).
MAC Address: 96:D2:16:42:30:D9 (Unknown)
Nmap scan report for 192.168.1.13 (192.168.1.13)
Host is up (0.30s latency).
MAC Address: 8A:FA:1A:77:E3:E9 (Unknown)
Nmap scan report for 192.168.1.14 (192.168.1.14)
Host is up (0.059s latency).
MAC Address: B8:7B:C5:7F:D5:0C (Apple)
Nmap scan report for 192.168.1.18 (192.168.1.18)
Host is up.
Nmap done: 256 IP addresses (9 hosts up) scanned in 25.75 seconds
```

>Пояснение: ping-сканирование (`-sn`) определяет только активные хосты, без сканирования портов. В сети 192.168.1.0/24 обнаружено 9 активных хостов, включая собственную машину 192.168.1.18. MAC-адреса и производители устройств:

| IP-адрес | MAC-адрес | Производитель (по базе nmap) | Примечание |
| :--- | :--- | :--- | :--- |
| 192.168.1.1 | 30:CC:21:FA:FF:B4 | zte | шлюз по умолчанию (gpon.net) — хост №1 |
| 192.168.1.3 | A4:50:46:20:45:55 | Xiaomi Communications | хост №2 |
| 192.168.1.4 | 3C:0B:4F:D7:BD:D2 | Intertech Services AG | хост №5 |
| 192.168.1.5 | 7C:1C:4E:42:6E:A4 | LG Innotek | хост №3 (LG Smart TV) |
| 192.168.1.6 | 86:95:CF:D1:1D:47 | Unknown | — |
| 192.168.1.12 | 96:D2:16:42:30:D9 | Unknown | — |
| 192.168.1.13 | 8A:FA:1A:77:E3:E9 | Unknown | — |
| 192.168.1.14 | B8:7B:C5:7F:D5:0C | Apple | хост №4 (iPhone/iPad) |
| 192.168.1.18 | — | — | собственная машина (сканирующий хост) |

Для дальнейшего сканирования выбраны: хост №1 — 192.168.1.1 (шлюз), хосты №2–5 — 192.168.1.3, 192.168.1.4, 192.168.1.5 и 192.168.1.14 соответственно.

![Ping-сканирование сети 192.168.1.0/24](screenshots/04_ping_sweep.png)

*Рисунок 4 — Поиск активных хостов в сети 192.168.1.0/24 (`nmap -sn`).*

## 4. Просканируйте хост №1, разными методами. Сравните результаты.

Хост №1 — шлюз по умолчанию 192.168.1.1 (gpon.net, ZTE).

### 4.1. Сканирование методом TCP SYN

Команда: `nmap -sS -Pn --send-ip --host-timeout 180s 192.168.1.1`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:26 +0300
Nmap scan report for gpon.net (192.168.1.1)
Host is up (0.011s latency).
Not shown: 996 closed tcp ports (reset)
PORT    STATE    SERVICE
23/tcp  filtered telnet
53/tcp  open     domain
80/tcp  open     http
443/tcp open     https
MAC Address: 30:CC:21:FA:FF:B4 (zte)

Nmap done: 1 IP address (1 host up) scanned in 2.91 seconds
```

>Пояснение: открыты порты 53/tcp (domain), 80/tcp (http) и 443/tcp (https); порт 23/tcp (telnet) — filtered; остальные 996 портов закрыты (reset).

### 4.2. Сканирование методом FIN

Команда: `nmap -sF -Pn --send-ip --host-timeout 180s 192.168.1.1`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:26 +0300
Nmap scan report for gpon.net (192.168.1.1)
Host is up (0.0081s latency).
Not shown: 996 closed tcp ports (reset)
PORT    STATE         SERVICE
23/tcp  open|filtered telnet
53/tcp  open|filtered domain
80/tcp  open|filtered http
443/tcp open|filtered https
MAC Address: 30:CC:21:FA:FF:B4 (zte)

Nmap done: 1 IP address (1 host up) scanned in 2.85 seconds
```

### 4.3. Сканирование методом Xmas Tree

Команда: `nmap -sX -Pn --send-ip --host-timeout 180s 192.168.1.1`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:26 +0300
Nmap scan report for gpon.net (192.168.1.1)
Host is up (0.013s latency).
Not shown: 996 closed tcp ports (reset)
PORT    STATE         SERVICE
23/tcp  open|filtered telnet
53/tcp  open|filtered domain
80/tcp  open|filtered http
443/tcp open|filtered https
MAC Address: 30:CC:21:FA:FF:B4 (zte)

Nmap done: 1 IP address (1 host up) scanned in 1.66 seconds
```

### 4.4. Сканирование методом NULL

Команда: `nmap -sN -Pn --send-ip --host-timeout 180s 192.168.1.1`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:26 +0300
Nmap scan report for gpon.net (192.168.1.1)
Host is up (0.0091s latency).
Not shown: 996 closed tcp ports (reset)
PORT    STATE         SERVICE
23/tcp  open|filtered telnet
53/tcp  open|filtered domain
80/tcp  open|filtered http
443/tcp open|filtered https
MAC Address: 30:CC:21:FA:FF:B4 (zte)

Nmap done: 1 IP address (1 host up) scanned in 1.74 seconds
```

>Пояснение: FIN-, Xmas Tree- и NULL-сканирование показали одинаковый результат: порты 23, 53, 80 и 443 — `open|filtered`, остальные 996 — closed (reset). Встроенный стек ZTE (Unix-подобный) игнорирует пакеты с нестандартными флагами на открытых портах и отвечает RST на закрытые, поэтому данные методы не позволяют точно определить состояние портов.

### 4.5. Сканирование методом ACK

Команда: `nmap -sA -Pn --send-ip --host-timeout 180s 192.168.1.1`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:26 +0300
Nmap scan report for gpon.net (192.168.1.1)
Host is up (0.017s latency).
Not shown: 999 unfiltered tcp ports (reset)
PORT   STATE    SERVICE
23/tcp filtered telnet
MAC Address: 30:CC:21:FA:FF:B4 (zte)

Nmap done: 1 IP address (1 host up) scanned in 1.78 seconds
```

>Пояснение: 999 портов `unfiltered` (reset), и только 23/tcp — `filtered`. Это показывает, что на шлюзе есть правило фильтрации для порта telnet 23; остальные порты не фильтруются (stateful-межсетевой экран не обнаружен).

### 4.6. UDP-сканирование (20 наиболее популярных портов)

Команда: `nmap -sU --top-ports 20 -T4 -Pn --send-ip --host-timeout 90s 192.168.1.1`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:27 +0300
Nmap scan report for gpon.net (192.168.1.1)
Host is up (0.017s latency).

PORT      STATE         SERVICE
53/udp    open          domain
67/udp    open|filtered dhcps
68/udp    closed        dhcpc
69/udp    closed        tftp
123/udp   closed        ntp
135/udp   closed        msrpc
137/udp   closed        netbios-ns
138/udp   closed        netbios-dgm
139/udp   closed        netbios-ssn
161/udp   closed        snmp
162/udp   closed        snmptrap
445/udp   closed        microsoft-ds
500/udp   closed        isakmp
514/udp   closed        syslog
520/udp   closed        route
631/udp   closed        ipp
1434/udp  closed        ms-sql-m
1900/udp  closed        upnp
4500/udp  closed        nat-t-ike
49152/udp closed        unknown

Nmap done: 1 IP address (1 host up) scanned in 5.97 seconds
```

>Пояснение: из 20 проверенных UDP-портов открыт 53/udp (domain — DNS-сервер шлюза); 67/udp (dhcps) — `open|filtered`; остальные 18 портов закрыты.

### 4.7. Определение версий служб

Команда: `nmap -sS -sV -Pn --send-ip --host-timeout 240s 192.168.1.1`

Результаты (длинный фрагмент фингерпринта HTTP-службы опущен):
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:26 +0300
Nmap scan report for gpon.net (192.168.1.1)
Host is up (0.027s latency).
Not shown: 996 closed tcp ports (reset)
PORT    STATE    SERVICE        VERSION
23/tcp  filtered telnet
53/tcp  open     domain         Unbound
80/tcp  open     http
443/tcp open     ssl/tcpwrapped
MAC Address: 30:CC:21:FA:FF:B4 (zte)

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 10.16 seconds
```

>Пояснение: 53/tcp обслуживает Unbound (DNS-сервер шлюза), 80/tcp — HTTP (веб-интерфейс ZTE F670L: в ответе страница с заголовком F670L), 443/tcp — `ssl/tcpwrapped`, 23/tcp — filtered. Таким образом, хост №1 — оптический терминал ZTE F670L (GPON) с DNS-сервером Unbound и веб-интерфейсом управления.

### 4.8. Сравнение результатов сканирования хоста №1

| Метод | Открытые порты | Фильтруемые порты | Закрытые порты |
| :--- | :--- | :--- | :--- |
| TCP SYN (`-sS`) | 53, 80, 443 | 23 | 996 |
| FIN (`-sF`) | не определяются (23, 53, 80, 443 — open\|filtered) | — | 996 |
| Xmas Tree (`-sX`) | не определяются (23, 53, 80, 443 — open\|filtered) | — | 996 |
| NULL (`-sN`) | не определяются (23, 53, 80, 443 — open\|filtered) | — | 996 |
| ACK (`-sA`) | не определяются | 23 (999 unfiltered) | — |
| UDP, топ-20 (`-sU`) | 53/udp | 67/udp (open\|filtered) | 18 портов |

Метод TCP SYN оказался единственным из «скрытых» методов, давшим точное состояние TCP-портов. Методы FIN, Xmas Tree и NULL для данного встроенного стека неэффективны (все проверяемые порты получили состояние `open|filtered`). ACK-сканирование выявило единственное фильтруемое правило — порт 23/tcp. UDP-сканирование подтвердило работу DNS на 53/udp, а определение версий идентифицировало Unbound и веб-интерфейс ZTE F670L.

![Хост №1: TCP SYN и определение версий](screenshots/05_host1_sS_sV.png)

*Рисунок 5 — Хост №1 (192.168.1.1): TCP SYN-сканирование и определение версий служб.*

![Хост №1: FIN, Xmas Tree, NULL и ACK](screenshots/06_host1_sF_sX_sN_sA.png)

*Рисунок 6 — Хост №1 (192.168.1.1): FIN-, Xmas Tree-, NULL- и ACK-сканирование.*

## 5. Для четырех хостов (№2-5), выполните следующие действия:
## 5.1. Определите, защищен ли хост межсетевым экраном.
## 5.2. Определите поддерживаемые протоколы.
## 5.3. Выберите оптимальный метод сканирования портов, чтобы избежать обнаружения. Определите открытые и фильтрованные порты и по возможности версии служб. При необходимости используйте RPC-сканирование.
## 5.4. Определите операционную систему.

Для выбора «скрытного» метода в п. 5.3 для всех хостов использовано TCP SYN-сканирование (`-sS`, полуоткрытое соединение без установления полного TCP-сеанса), с замедленным темпом `-T2` (polite — меньше запросов в единицу времени, сложнее обнаружить IDS) и ключом `-F` (100 наиболее распространённых портов, чтобы уменьшить число зондирующих пакетов). Фрагментация пакетов (`-f`) не использовалась: на macOS nmap выдаёт предупреждение `Packet fragmentation selected on a host other than Linux, OpenBSD, FreeBSD, or NetBSD. This may or may not work`, и сканирование с `-f` не завершалось. RPC-сканирование (`-sR`) не потребовалось — RPC-служб на хостах не обнаружено.

### Хост №2 — 192.168.1.3 (Xiaomi Communications)

**5.1. Определение защиты межсетевым экраном**

Команда: `nmap -sA -Pn --send-ip --host-timeout 120s 192.168.1.3`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:27 +0300
Nmap scan report for 192.168.1.3 (192.168.1.3)
Host is up (0.021s latency).
All 1000 scanned ports on 192.168.1.3 (192.168.1.3) are in ignored states.
Not shown: 1000 unfiltered tcp ports (reset)
MAC Address: A4:50:46:20:45:55 (Xiaomi Communications)

Nmap done: 1 IP address (1 host up) scanned in 0.97 seconds
```

>Пояснение: все 1000 портов `unfiltered` (reset) — stateful-межсетевой экран отсутствует. MAC-адрес A4:50:46:20:45:55 принадлежит Xiaomi Communications (вероятно, Android-устройство).

**5.2. Определение поддерживаемых протоколов**

Команда: `nmap -sO -Pn --send-ip -T4 --max-retries 1 --host-timeout 180s 192.168.1.3`

Результаты (служебные сообщения о росте RTTVAR и ошибках sendto опущены):
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:27 +0300
Warning: 192.168.1.3 giving up on port because retransmission cap hit (1).
Nmap scan report for 192.168.1.3 (192.168.1.3)
Host is up (2.1s latency).
Not shown: 234 open|filtered n/a protocols (no-response)
PROTOCOL STATE  SERVICE
0        closed hopopt
1        open   icmp
5        closed st
7        closed cbt
20       closed hmp
28       closed irtp
34       closed 3pc
44       closed ipv6-frag
59       closed ipv6-nonxt
61       closed anyhost
68       closed anydistribfs
75       closed pvp
84       closed iptm
122      closed sm
158      closed unknown
159      closed unknown
163      closed unknown
164      closed unknown
171      closed unknown
172      closed unknown
185      closed unknown
220      closed unknown
MAC Address: A4:50:46:20:45:55 (Xiaomi Communications)

Nmap done: 1 IP address (1 host up) scanned in 164.49 seconds
```

>Пояснение: достоверно подтверждён только протокол ICMP (1) — open. Ещё 21 протокол закрыт (получено ICMP `protocol unreachable`), 234 протокола — `open|filtered` (ответа нет, в том числе на зонды TCP и UDP). Поскольку TCP-соединения на хост проходят (см. п. 5.1 и 5.3), можно говорить о поддержке ICMP и TCP; UDP достоверно не определен.

**5.3. Скрытное сканирование портов и определение версий служб**

Команда: `nmap -sS -sV -T2 -Pn --send-ip -F --host-timeout 240s 192.168.1.3`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:29 +0300
Nmap scan report for 192.168.1.3 (192.168.1.3)
Host is up (0.27s latency).
All 100 scanned ports on 192.168.1.3 (192.168.1.3) are in ignored states.
Not shown: 100 closed tcp ports (reset)
MAC Address: A4:50:46:20:45:55 (Xiaomi Communications)

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 17.82 seconds
```

>Пояснение: среди 100 проверенных портов открытых нет — все 100 закрыты (reset). Полное сканирование 1000 портов при определении ОС (п. 5.4) также показало, что все 1000 портов закрыты. Служб, доступных по сети, на хосте не обнаружено.

**5.4. Определение операционной системы**

Команда: `nmap -O --osscan-guess -Pn --send-ip --host-timeout 240s 192.168.1.3`

Результаты (TCP/IP fingerprint опущен):
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:30 +0300
Nmap scan report for 192.168.1.3 (192.168.1.3)
Host is up (0.023s latency).
All 1000 scanned ports on 192.168.1.3 (192.168.1.3) are in ignored states.
Not shown: 1000 closed tcp ports (reset)
MAC Address: A4:50:46:20:45:55 (Xiaomi Communications)
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
Aggressive OS guesses: Amazon Fire TV (91%), Amazon Fire TV or Kindle Paperwhite (91%), Android 4.4.2 (91%), Avocent ACS 5000 console server (Linux 2.6.11) (91%), AXIS 206 Network Camera (91%), BlackBox Coalesce wireless collaborations system (Android 5.1) (91%), Brocade Fabric OS 7.4.1 (Linux 2.6.14) (91%), Cisco MDS 9000 switch (91%), Cisco NX-OS 6.2 (91%), Control4 HC-300 home controller or Mobotix M22 camera (91%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop

OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 6.60 seconds
```

>Пояснение: на хосте нет ни одного открытого порта, поэтому nmap предупреждает, что результаты определения ОС могут быть недостоверны (для точного определения нужен хотя бы один открытый и один закрытый порт). Наиболее вероятные версии — Android-устройства (Amazon Fire TV, Android 4.4.2 и др., 91 %); MAC-адрес Xiaomi Communications подтверждает, что это устройство Xiaomi на Android. Точное совпадение ОС не найдено.

![Хост №2 (Xiaomi): ACK, протоколы, скрытное сканирование и ОС](screenshots/07_host2_xiaomi.png)

*Рисунок 7 — Хост №2 (192.168.1.3): ACK-сканирование, сканирование протоколов, скрытное сканирование портов и определение ОС.*

### Хост №3 — 192.168.1.5 (LG Innotek, LG Smart TV)

**5.1. Определение защиты межсетевым экраном**

Команда: `nmap -sA -Pn --send-ip --host-timeout 120s 192.168.1.5`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:30 +0300
Nmap scan report for 192.168.1.5 (192.168.1.5)
Host is up (0.019s latency).
All 1000 scanned ports on 192.168.1.5 (192.168.1.5) are in ignored states.
Not shown: 1000 unfiltered tcp ports (reset)
MAC Address: 7C:1C:4E:42:6E:A4 (LG Innotek)

Nmap done: 1 IP address (1 host up) scanned in 0.68 seconds
```

>Пояснение: все 1000 портов `unfiltered` (reset) — межсетевой экран отсутствует. MAC-адрес 7C:1C:4E:42:6E:A4 принадлежит LG Innotek.

**5.2. Определение поддерживаемых протоколов**

Команда: `nmap -sO -Pn --send-ip -T4 --max-retries 1 --host-timeout 180s 192.168.1.5`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:30 +0300
Warning: 192.168.1.5 giving up on port because retransmission cap hit (1).
Nmap scan report for 192.168.1.5 (192.168.1.5)
Host is up (0.075s latency).
Not shown: 227 open|filtered n/a protocols (no-response), 26 closed n/a protocols (proto-unreach)
PROTOCOL STATE SERVICE
1        open  icmp
6        open  tcp
17       open  udp
MAC Address: 7C:1C:4E:42:6E:A4 (LG Innotek)

Nmap done: 1 IP address (1 host up) scanned in 21.51 seconds
```

>Пояснение: хост поддерживает протоколы ICMP (1), TCP (6) и UDP (17) — все три open; 26 протоколов закрыты (ICMP `protocol unreachable`), 227 — `open|filtered` (нет ответа).

**5.3. Скрытное сканирование портов и определение версий служб**

Команда: `nmap -sS -sV -T2 -Pn --send-ip -F --host-timeout 240s 192.168.1.5`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:30 +0300
Nmap scan report for 192.168.1.5 (192.168.1.5)
Host is up (0.015s latency).
Not shown: 99 closed tcp ports (reset)
PORT     STATE SERVICE VERSION
3000/tcp open  ppp?
MAC Address: 7C:1C:4E:42:6E:A4 (LG Innotek)

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 53.57 seconds
```

>Пояснение: открыт порт 3000/tcp; nmap по номеру предполагает службу `ppp`, но её версия не распознана (`ppp?`). Уточняющее сканирование порта 3000 с определением версии (`nmap -sT -sV -p 3000 --version-all 192.168.1.5`) показало: `3000/tcp open http LG smart TV http service`. Полное сканирование 1000 портов при определении ОС дополнительно выявило открытые порты 3001/tcp (nessus) и 9998/tcp (distinct32) — это веб-интерфейс и служебные порты телевизора LG (webOS). Открытых фильтруемых портов в топ-100 нет.

**5.4. Определение операционной системы**

Команда: `nmap -O --osscan-guess -Pn --send-ip --host-timeout 240s 192.168.1.5`

Результаты (TCP/IP fingerprint опущен):
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:31 +0300
Nmap scan report for 192.168.1.5 (192.168.1.5)
Host is up (0.029s latency).
Not shown: 997 closed tcp ports (reset)
PORT     STATE SERVICE
3000/tcp open  ppp
3001/tcp open  nessus
9998/tcp open  distinct32
MAC Address: 7C:1C:4E:42:6E:A4 (LG Innotek)
Aggressive OS guesses: Linux 3.2 - 4.14 (94%), Linux 3.10 - 4.11 (92%), Linux 4.4 (91%), Linux 3.8 - 3.16 (91%), OpenWrt Chaos Calmer 15.05 (Linux 3.18) or Designated Driver (Linux 4.1 or 4.4) (91%), Linux 4.10 (91%), Android 5.0 - 6.0.1 (Linux 3.4) (91%), Android 8 - 9 (Linux 3.18 - 4.4) (91%), Linux 3.2 - 3.16 (91%), Linux 4.5 (91%)
No exact OS matches for host (If you know what OS is running on it, see https://nmap.org/submit/ ).

Network Distance: 1 hop

OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 13.24 seconds
```

>Пояснение: хост определён как Linux-система: наиболее вероятные варианты — Linux 3.2–4.14 (94 %), Linux 3.10–4.11 (92 %), Linux 4.4 (91 %), OpenWrt/Android (91 %). Вместе с MAC-адресом LG Innotek и открытым портом 3000 (LG smart TV http service) это подтверждает, что хост №3 — телевизор LG Smart TV на базе Linux (webOS). Точное совпадение ОС не найдено (сигнатуры webOS в базе nmap отсутствуют).

![Хост №3 (LG Smart TV): ACK, протоколы, сканирование портов и ОС](screenshots/08_host3_lgtv.png)

*Рисунок 8 — Хост №3 (192.168.1.5): ACK-сканирование, сканирование протоколов, скрытное сканирование портов и определение ОС.*

### Хост №4 — 192.168.1.14 (Apple)

**5.1. Определение защиты межсетевым экраном**

Команда: `nmap -sA -Pn --send-ip --host-timeout 120s 192.168.1.14`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:31 +0300
Nmap scan report for 192.168.1.14 (192.168.1.14)
Host is up (0.014s latency).
All 1000 scanned ports on 192.168.1.14 (192.168.1.14) are in ignored states.
Not shown: 1000 unfiltered tcp ports (reset)
MAC Address: B8:7B:C5:7F:D5:0C (Apple)

Nmap done: 1 IP address (1 host up) scanned in 2.64 seconds
```

>Пояснение: все 1000 портов `unfiltered` (reset) — межсетевой экран отсутствует. MAC-адрес B8:7B:C5:7F:D5:0C принадлежит Apple.

**5.2. Определение поддерживаемых протоколов**

Команда: `nmap -sO -Pn --send-ip -T4 --max-retries 1 --host-timeout 180s 192.168.1.14`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:31 +0300
Nmap scan report for 192.168.1.14 (192.168.1.14)
Host is up (0.074s latency).
Not shown: 253 open|filtered n/a protocols (no-response)
PROTOCOL STATE SERVICE
1        open  icmp
6        open  tcp
17       open  udp
MAC Address: B8:7B:C5:7F:D5:0C (Apple)

Nmap done: 1 IP address (1 host up) scanned in 6.14 seconds
```

>Пояснение: хост поддерживает протоколы ICMP (1), TCP (6) и UDP (17) — open; 253 протокола — `open|filtered` (нет ответа).

**5.3. Скрытное сканирование портов и определение версий служб**

Команда: `nmap -sS -sV -T2 -Pn --send-ip -F --host-timeout 240s 192.168.1.14`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:31 +0300
Nmap scan report for 192.168.1.14 (192.168.1.14)
Host is up (0.022s latency).
All 100 scanned ports on 192.168.1.14 (192.168.1.14) are in ignored states.
Not shown: 100 closed tcp ports (reset)
MAC Address: B8:7B:C5:7F:D5:0C (Apple)

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 13.22 seconds
```

>Пояснение: среди 100 портов топа открытых нет — все 100 закрыты (reset). Полное сканирование 1000 портов при определении ОС (п. 5.4) выявило открытый порт 62078/tcp (iphone-sync) — он не входит в список 100 наиболее распространённых портов, поэтому `-F` его пропустил. Порт 62078 — служба синхронизации Apple iOS (lockdownd/iphone-sync).

**5.4. Определение операционной системы**

Команда: `nmap -O --osscan-guess -Pn --send-ip --host-timeout 240s 192.168.1.14`

Результаты (TCP/IP fingerprint опущен):
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:32 +0300
Nmap scan report for 192.168.1.14 (192.168.1.14)
Host is up (0.043s latency).
Not shown: 999 closed tcp ports (reset)
PORT      STATE SERVICE
62078/tcp open  iphone-sync
MAC Address: B8:7B:C5:7F:D5:0C (Apple)
Aggressive OS guesses: Apple iOS 15.0 - 15.6 (Darwin 21.1.0 - 21.6.0) (93%), Apple iOS 17 (93%), Apple macOS 11 (Big Sur) - 13 (Ventura) or iOS 16 (Darwin 20.6.0 - 22.4.0) (92%), Apple macOS 14.6 (Sonoma) (Darwin 23.6.0) (91%), Apple iOS 26 (91%), Apple iOS 18 (89%), Apple watchOS 7 (Darwin 20.0.0) (89%), Apple macOS 26.0 (Tahoe) or iOS 26 (Darwin 25.0.0) (89%), Apple macOS 10.13 (High Sierra) - 10.15 (Catalina) or iOS 11.0 - 14.3 (Darwin 17.0.0 - 20.2.0) (89%), Apple macOS 10.14 (Mojave) (Darwin 18.7.0) (89%)
No exact OS matches for host (If you know what OS is running on it, see https://nmap.org/submit/ ).

Network Distance: 1 hop

OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 14.59 seconds
```

>Пояснение: устройство Apple — наиболее вероятные варианты: Apple iOS 15.0–15.6 (Darwin 21.1.0–21.6.0) (93 %), Apple iOS 17 (93 %), Apple iOS 26 (91 %), Apple iOS 18 (89 %), Apple TV 5 (89 %) и др. Открытый порт 62078/tcp (iphone-sync) и MAC Apple подтверждают, что это iPhone/iPad. Точное совпадение версии ОС не найдено.

![Хост №4 (Apple): ACK, протоколы, сканирование портов и ОС](screenshots/09_host4_apple.png)

*Рисунок 9 — Хост №4 (192.168.1.14): ACK-сканирование, сканирование протоколов, скрытное сканирование портов и определение ОС.*

### Хост №5 — 192.168.1.4 (Intertech Services AG)

**5.1. Определение защиты межсетевым экраном**

Команда: `nmap -sA -Pn --send-ip --host-timeout 120s 192.168.1.4`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 20:41 +0300
Nmap scan report for 192.168.1.4 (192.168.1.4)
Host is up (0.017s latency).
All 1000 scanned ports on 192.168.1.4 are in ignored states.
Not shown: 1000 unfiltered tcp ports (reset)
MAC Address: 3C:0B:4F:D7:BD:D2 (Intertech Services AG)

Nmap done: 1 IP address (1 host up) scanned in 1.97 seconds
```

>Пояснение: все 1000 портов `unfiltered` (reset) — stateful-межсетевой экран отсутствует. MAC-адрес 3C:0B:4F:D7:BD:D2 принадлежит Intertech Services AG.

**5.2. Определение поддерживаемых протоколов**

Команда: `nmap -sO -Pn --send-ip -T4 --max-retries 1 --host-timeout 60s 192.168.1.4`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 21:36 +0300
Warning: 192.168.1.4 giving up on port because retransmission cap hit (1).
Nmap scan report for 192.168.1.4 (192.168.1.4)
Host is up (0.048s latency).
Not shown: 240 open|filtered n/a protocols (no-response)
PROTOCOL STATE  SERVICE
1        open   icmp
6        open   tcp
20       closed hmp
21       closed prm
38       closed idpr-cmtp
44       closed ipv6-frag
45       closed idrp
87       closed tcf
111      closed ipx-in-ip
120      closed uti
126      closed crtp
161      closed unknown
177      closed unknown
219      closed unknown
221      closed unknown
222      closed unknown

Nmap done: 1 IP address (1 host up) scanned in 9.09 seconds
```

>Пояснение: достоверно подтверждена поддержка протоколов ICMP (1) и TCP (6) — open; 14 протоколов закрыты (ICMP `protocol unreachable`), 240 протоколов, включая UDP (17), — `open|filtered` (ответа нет).

**5.3. Скрытное сканирование портов и определение версий служб**

Команда: `nmap -sS -sV -T2 -Pn --send-ip -F --host-timeout 180s 192.168.1.4`

Результаты:
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 21:02 +0300
Nmap scan report for 192.168.1.4 (192.168.1.4)
Host is up (0.091s latency).
All 100 scanned ports on 192.168.1.4 are in ignored states.
Not shown: 100 closed tcp ports (reset)

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 68.47 seconds
```

>Пояснение: все 100 портов топа закрыты (reset), фильтруемых портов нет. Полное сканирование 1000 портов при определении ОС (п. 5.4) также показало, что все порты закрыты. Служб, доступных по TCP, на хосте не обнаружено.

**5.4. Определение операционной системы**

Команда: `nmap -O --osscan-guess -Pn --send-ip --host-timeout 120s 192.168.1.4`

Результаты (TCP/IP fingerprint опущен):
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-16 21:03 +0300
Nmap scan report for 192.168.1.4 (192.168.1.4)
Host is up (0.044s latency).
All 1000 scanned ports on 192.168.1.4 are in ignored states.
Not shown: 1000 closed tcp ports (reset)
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
Device type: remote management|general purpose|specialized|storage-misc
Running: Cisco embedded, Linux 2.6.X|3.X, Synology DiskStation Manager 6.X
OS CPE: cpe:/h:cisco:4402_wireless_lan_controller cpe:/o:linux:linux_kernel:2.6.22 cpe:/o:linux:linux_kernel:2.6 cpe:/a:synology:diskstation_manager:6 cpe:/o:linux:linux_kernel:3.10
OS details: Cisco 4402 wireless LAN controller, Linux 2.6.22, Linux 2.6.23-gentoo-r3, Linux 2.6.27, Google Mini search appliance v.4.6.4G66, Synology DiskStation Manager 6 (Linux 3.10)
Network Distance: 2 hops

OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 5.21 seconds
```

>Пояснение: на хосте нет открытых портов, поэтому nmap предупреждает о недостоверности результата (`OSScan results may be unreliable`). Наиболее вероятные варианты — встраиваемая Linux-система: Cisco 4402 WLC, Linux 2.6.22/2.6.23/2.6.27, Synology DiskStation Manager 6 (Linux 3.10), Google Mini search appliance. Точное совпадение ОС не найдено. Сканирование ОС выполнялось, когда Wi-Fi-соединение сканирующей машины переключилось на подсеть 192.168.2.0/24, поэтому трафик до 192.168.1.4 шёл через шлюз 192.168.2.1 (Network Distance: 2 hops).

![Хост №5 (Intertech): ACK, протоколы, сканирование портов и ОС](screenshots/10_host5_intertech.png)

*Рисунок 10 — Хост №5 (192.168.1.4): ACK-сканирование, сканирование протоколов, скрытное сканирование портов и определение ОС.*

### Сводка по хостам №2–5

| Хост | IP | MAC / производитель | Защита МЭ (ACK) | Протоколы (`-sO`) | Открытые порты | Вероятная ОС |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| №2 | 192.168.1.3 | A4:50:46:20:45:55 / Xiaomi Communications | нет (1000 unfiltered) | ICMP open; 234 open\|filtered; 21 closed | нет | Android-устройство Xiaomi (точно не определено) |
| №3 | 192.168.1.5 | 7C:1C:4E:42:6E:A4 / LG Innotek | нет (1000 unfiltered) | ICMP, TCP, UDP open; 227 open\|filtered; 26 closed | 3000, 3001, 9998 (LG smart TV http service) | Linux (webOS), LG Smart TV |
| №4 | 192.168.1.14 | B8:7B:C5:7F:D5:0C / Apple | нет (1000 unfiltered) | ICMP, TCP, UDP open; 253 open\|filtered | 62078 (iphone-sync) | Apple iOS (iPhone/iPad) |
| №5 | 192.168.1.4 | 3C:0B:4F:D7:BD:D2 / Intertech Services AG | нет (1000 unfiltered) | ICMP, TCP open; 240 open\|filtered; 14 closed | нет | Linux/встраиваемая (Synology DSM / Linux 2.6–3.x / Cisco embedded), недостоверно |

**Вывод:** В ходе лабораторной работы изучены и практически применены методы сканирования утилиты Nmap. Для localhost (127.0.0.1) методами TCP SYN, TCP connect, UDP, NULL и ACK получены согласованные результаты: открыты TCP-порты 5000, 7000 и 8021 (службы AirPlay Receiver/AirTunes) и UDP-порты 53 и 5353; фильтрации пакетов нет; операционная система отнесена nmap к семейству Apple macOS/Darwin. Ping-сканированием сети 192.168.1.0/24 без сканирования портов обнаружено 9 активных хостов. Хост №1 (шлюз 192.168.1.1, ZTE F670L) просканирован методами SYN, FIN, Xmas Tree, NULL, ACK, UDP и определения версий: открыты 53/tcp (Unbound), 80/tcp (веб-интерфейс ZTE F670L), 443/tcp, 53/udp; порт 23/tcp фильтруется; методы FIN/Xmas/NULL для этого стека неэффективны. Для четырёх хостов №2–5 ACK-сканирование показало отсутствие stateful-межсетевых экранов (все порты unfiltered), сканирование протоколов подтвердило поддержку ICMP/TCP (и UDP у LG TV и Apple-устройства), скрытное SYN-сканирование с `-T2` и `-F` выявило открытые порты 3000/3001/9998 у телевизора LG и 62078 у устройства Apple, а определение ОС позволило предположить Android (Xiaomi), Linux/webOS (LG Smart TV), Apple iOS (iPhone/iPad) и встраиваемую Linux-систему (Intertech Services AG).
