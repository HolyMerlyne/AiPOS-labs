# Цель работы:
Изучение и практическое применение утилиты для сканирования и исследования безопасности сети nmap.

# Ход работы

Лабораторная работа выполнялась в виртуальном окружении (VirtualBox) на базе Kali Linux. Для моделирования удаленных хостов использовалась технология контейнеризации Docker. Была создана изолированная подсеть `172.20.0.0/24` (labnet), в которой запущены контейнеры, имитирующие различные сетевые сервисы.

## Задание 1. Сканирование localhost разными методами

Были выполнены следующие команды:

- TCP SYN: `sudo nmap -sS localhost`
- TCP connect: `nmap -sT localhost`
- UDP: `sudo nmap -sU localhost`
- Комбинированное TCP+UDP: `sudo nmap -sTU localhost`
- Сканирование по умолчанию: `nmap localhost`
- Определение ОС: `sudo nmap -O localhost`

**Вывод:** на localhost (Kali Linux) открыт только UDP-порт 5353 (zeroconf). Остальные порты закрыты. ОС не определяется из-за особенностей виртуальной машины.

![localhost TCP SYN](screenshots/TCP_SYN.png)
![localhost TCP connect](screenshots/TCP_connect.png)
![localhost UDP](screenshots/udp_scan.png)
![localhost TCP+UDP](screenshots/TCP_UDP.png)
![localhost default](screenshots/nmap.png)
![localhost OS](screenshots/os.png)

## Задание 2. Определение операционной системы localhost

Команда `sudo nmap -O localhost` не смогла точно определить ОС, так как система работает в виртуальной машине. В выводе указано, что слишком много отпечатков соответствуют хосту.

## Задание 3. Поиск активных хостов в сети

Сеть была создана командой:
`sudo docker network create --subnet=172.20.0.0/24 labnet`

Затем были запущены контейнеры:
- `target1` (`172.20.0.10`) — уязвимый сервер с множеством сервисов
- `ssh_server` (`172.20.0.11`) — OpenSSH
- `web_nginx` (`172.20.0.12`) — Nginx
- `redis` (`172.20.0.13`) — Redis

Поиск активных хостов без сканирования портов:
`sudo nmap -sn 172.20.0.0/24`

![Создание сети](screenshots/docker_network.png)
![Поиск активных хостов](screenshots/containers_network.png)

## Задание 4. Сканирование хоста №1 (`172.20.0.10`) разными методами

Хост №1 — контейнер `target1` с множеством открытых портов (SMTP, HTTP, rpcbind, MySQL, PostgreSQL и др.).

- TCP SYN: `sudo nmap -sS -Pn 172.20.0.10`
- TCP connect: `sudo nmap -sT -Pn 172.20.0.10`
- ACK: `sudo nmap -sA -Pn 172.20.0.10`
- FIN: `sudo nmap -sF -Pn 172.20.0.10`

**Сравнение:** SYN и connect показали одинаковый набор открытых портов. ACK-сканирование показало, что все порты нефильтруемые (unfiltered), то есть хост не защищен межсетевым экраном. FIN-сканирование показало порты как `open|filtered`, так как целевая ОС (Linux) не отвечает RST на FIN-пакеты на открытых портах.

![target1 SYN](screenshots/target1.png)
![target1 sT](screenshots/target1_sT.png)
![target1 ACK](screenshots/target1_ACK.png)
![target1 FIN](screenshots/target1_FIN.png)
![target1 OS](screenshots/target1_os.png)

## Задание 5. Исследование хостов №2–5

### Хост №2 (`172.20.0.11` — SSH-сервер)

1. **Защита межсетевым экраном:** `sudo nmap -sA -Pn 172.20.0.11` — все порты unfiltered (reset), значит, хост не защищен МЭ.
2. **Поддерживаемые протоколы:** `sudo nmap -sO -Pn 172.20.0.11` — открыты TCP, UDP, ICMP; остальные протоколы `open|filtered` или закрыты.
3. **Оптимальный метод сканирования:** `sudo nmap -sS -sV 172.20.0.11` — открыт порт 2222/tcp, служба OpenSSH 10.3 (protocol 2.0).
4. **Определение ОС:** `sudo nmap -O 172.20.0.11` — определена как Linux (`x86_64-pc-linux-gnu`).

![SSH sA](screenshots/ssh_sA.png)
![SSH sO](screenshots/ssh_sO.png)
![SSH sV](screenshots/ssh_sv.png)
![SSH OS](screenshots/ssh_o.png)

### Хост №3 (`172.20.0.12` — Nginx)

1. **Защита МЭ:** `sudo nmap -sA -Pn 172.20.0.12` — все порты unfiltered, МЭ нет.
2. **Протоколы:** `sudo nmap -sO -Pn 172.20.0.12` — открыты TCP, UDP, ICMP.
3. **Сканирование портов:** `sudo nmap -sS -sV 172.20.0.12` — открыт порт 80/tcp, nginx 1.31.8.
4. **ОС:** `sudo nmap -O 172.20.0.12` — Linux (`x86_64-pc-linux-gnu`).

![Nginx sA](screenshots/Nginx_sA.png)
![Nginx sO](screenshots/Nginx_SO.png)
![Nginx sV](screenshots/Nginx_sv.png)
![Nginx OS](screenshots/Nginx_o.png)

### Хост №4 (`172.20.0.13` — Redis)

1. **Защита МЭ:** `sudo nmap -sA -Pn 172.20.0.13` — все порты unfiltered, МЭ нет.
2. **Протоколы:** `sudo nmap -sO -Pn 172.20.0.13` — открыты TCP, UDP, ICMP.
3. **Сканирование портов:** стандартное сканирование `sudo nmap -sS -sV 172.20.0.13` не показало портов, так как Redis работает на порту 6379, который не входит в первую тысячу. Прицельное сканирование: `sudo nmap -sS -sV -Pn -p 6379 172.20.0.13` — порт 6379/tcp открыт, служба redis, версия Redis key-value store 8.10.3.
4. **ОС:** `sudo nmap -O 172.20.0.13` — ОС не определена (слишком много совпадений отпечатков).

![Redis sA](screenshots/Redis_sA.png)
![Redis sO](screenshots/Redis_sO.png)
![Redis sV](screenshots/Redis_sv.png)
![Redis 6379](screenshots/Redis_sv_6379.png)
![Redis OS](screenshots/Redis_o.png)

### Хост №5 (`10.0.2.2` — ноутбук с Windows)

1. **Защита МЭ:** `sudo nmap -sA -Pn 10.0.2.2` — все порты unfiltered, МЭ нет.
2. **Протоколы:** `sudo nmap -sO -Pn 10.0.2.2` — открыты TCP, UDP, ICMP.
3. **Сканирование портов:** `sudo nmap -sS -sV 10.0.2.2` — открыты 53/tcp (domain, dnsmasq 2.45), 135/tcp (msrpc, Microsoft Windows RPC), 445/tcp (microsoft-ds).
4. **ОС:** `sudo nmap -O 10.0.2.2` — определена как Windows (с большей вероятностью QEMU virtual NIC, но стек Windows).

![Laptop sA](screenshots/laptop_sA.png)
![Laptop sO](screenshots/laptop_sO.png)
![Laptop sV](screenshots/laptop_sv.png)
![Laptop OS](screenshots/laptop_o.png)

# Вывод:
В ходе выполнения лабораторной работы я изучил и практически применил утилиту nmap для сканирования и исследования безопасности сети. Были освоены различные методы сканирования (TCP SYN, TCP connect, UDP, FIN, ACK, сканирование протоколов, определение версий служб и ОС). С помощью Docker была смоделирована изолированная сеть, что позволило безопасно и наглядно отработать все команды.