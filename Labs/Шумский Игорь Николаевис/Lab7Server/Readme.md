# ОТЧЕТ ПО ЛАБОРАТОРНОЙ РАБОТЕ
**Настройка маршрута по умолчанию на устройствах Cisco**
**Вариант 3**

## 1. Схема сети с IP-адресами

![Variant3.png](Variant3.png)

**Соединения:**
- P1 ↔ R1 (FastEthernet0/0, Copper Cross-Over)
- P2 ↔ R2 (FastEthernet0/0, Copper Cross-Over)
- Server ↔ R3 (FastEthernet0/0, Copper Cross-Over)
- P4 ↔ R4 (FastEthernet0/0, Copper Cross-Over)
- R1 (Se0/0, DCE) ↔ R3 (Se0/0) — Serial DCE/DTE
- R3 (Se0/1, DCE) ↔ R4 (Se0/0) — Serial DCE/DTE
- R4 (Se0/1, DCE) ↔ R2 (Se0/0) — Serial DCE/DTE

## 2. Таблица IP-адресов

| Устройство | Интерфейс | IP-адрес | Маска | Шлюз по умолчанию |
|---|---|---|---|---|
| **R1** | FastEthernet0/0 | 192.168.1.1 | 255.255.255.0 | N/A |
| **R1** | Serial0/0 | 10.0.0.1 | 255.255.255.252 | N/A |
| **R2** | FastEthernet0/0 | 192.168.2.1 | 255.255.255.0 | N/A |
| **R2** | Serial0/0 | 10.0.0.10 | 255.255.255.252 | N/A |
| **R3** | FastEthernet0/0 | 192.168.3.1 | 255.255.255.0 | N/A |
| **R3** | Serial0/0 | 10.0.0.2 | 255.255.255.252 | N/A |
| **R3** | Serial0/1 | 10.0.0.5 | 255.255.255.252 | N/A |
| **R4** | FastEthernet0/0 | 192.168.4.1 | 255.255.255.0 | N/A |
| **R4** | Serial0/0 | 10.0.0.6 | 255.255.255.252 | N/A |
| **R4** | Serial0/1 | 10.0.0.9 | 255.255.255.252 | N/A |
| **P1** | NIC | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| **P2** | NIC | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| **Server** | NIC | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 |
| **P4** | NIC | 192.168.4.10 | 255.255.255.0 | 192.168.4.1 |

## 3. Ход настройки маршрута по умолчанию

### 3.1. Начальная конфигурация маршрутизаторов

**Настройка R1:**

enable
configure terminal
hostname R1
no ip domain-lookup
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
 exit
interface Serial0/0
 ip address 10.0.0.1 255.255.255.252
 clock rate 64000
 no shutdown
 exit
end
write

![Настройка1.png](Настройка1.png)

**Настройка R2:**

enable
configure terminal
hostname R2
no ip domain-lookup
interface FastEthernet0/0
 ip address 192.168.2.1 255.255.255.0
 no shutdown
 exit
interface Serial0/0
 ip address 10.0.0.10 255.255.255.252
 no shutdown
 exit
end
write


**Настройка R3:**

enable
configure terminal
hostname R3
no ip domain-lookup
interface FastEthernet0/0
 ip address 192.168.3.1 255.255.255.0
 no shutdown
 exit
interface Serial0/0
 ip address 10.0.0.2 255.255.255.252
 no shutdown
 exit
interface Serial0/1
 ip address 10.0.0.5 255.255.255.252
 clock rate 64000
 no shutdown
 exit
end
write


**Настройка R4:**

enable
configure terminal
hostname R4
no ip domain-lookup
interface FastEthernet0/0
 ip address 192.168.4.1 255.255.255.0
 no shutdown
 exit
interface Serial0/0
 ip address 10.0.0.6 255.255.255.252
 no shutdown
 exit
interface Serial0/1
 ip address 10.0.0.9 255.255.255.252
 clock rate 64000
 no shutdown
 exit
end
write


### 3.2. Настройка конечных устройств

![IPConfigP1.png](IPConfigP1.png)
![IPConfigServer.png](IPConfigServer.png)

### 3.3. Настройка протокола RIP

**На R1:**

configure terminal
router rip
 network 192.168.1.0
 network 10.0.0.0
 exit
end
write

![RouterRipR1.png](RouterRipR1.png)

**На R2:**

configure terminal
router rip
 network 192.168.2.0
 network 10.0.0.0
 exit
end
write


**На R3:**

configure terminal
router rip
 network 10.0.0.0
 exit
end
write


**На R4:**

configure terminal
router rip
 network 192.168.4.0
 network 10.0.0.0
 exit
end
write

![RouterRipR3Отличается.png](RouterRipR3Отличается.png)

### 3.4. Конфигурация маршрута по умолчанию на R3

**Шаг 1:** Создать маршрут по умолчанию на R3:

configure terminal
ip route 0.0.0.0 0.0.0.0 FastEthernet0/0
end
write

![RouterRipR3Отличается тот же скрин смотреть вниз.png](RouterRipR3Отличается.png)

**Шаг 2:** Проверить появление маршрута в таблице маршрутизации:

show ip route

![ShowIpRoute.png](ShowIpRoute.png)

**Шаг 3:** Распространить маршрут по умолчанию через RIP:

configure terminal
router rip
 default-information originate
 exit
end
write

![RouteRIPR3.png](RouteRIPR3.png)

## 4. Ход и результаты проверки и тестирования сети

### 4.1. Проверка статуса интерфейсов

**Команда:** `show ip interface brief`

**R1:**

R1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
FastEthernet0/0        192.168.1.1     YES manual up                    up
FastEthernet0/1        unassigned      YES unset  administratively down down
Serial0/0              10.0.0.1        YES manual up                    up
Serial0/1              unassigned      YES unset  administratively down down

![ShowIpInterfaceBrief.png](ShowIpInterfaceBrief.png)

**R3:**

R3#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
FastEthernet0/0        192.168.3.1     YES manual up                    up
FastEthernet0/1        unassigned      YES unset  administratively down down
Serial0/0              10.0.0.2        YES manual up                    up
Serial0/1              10.0.0.5        YES manual up                    up


**R4:**

R4#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
FastEthernet0/0        192.168.4.1     YES manual up                    up
FastEthernet0/1        unassigned      YES unset  administratively down down
Serial0/0              10.0.0.6        YES manual up                    up
Serial0/1              10.0.0.9        YES manual up                    up


**R2:**

R2#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
FastEthernet0/0        192.168.2.1     YES manual up                    up
FastEthernet0/1        unassigned      YES unset  administratively down down
Serial0/0              10.0.0.10       YES manual up                    up
Serial0/1              unassigned      YES unset  administratively down down


### 4.2. Проверка таблиц маршрутизации

**Команда:** `show ip route`

**R1:**

R1#show ip route
Codes: C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2
       i - IS-IS, su - IS-IS summary, L1 - IS-IS level-1, L2 - IS-IS level-2
       ia - IS-IS inter area, * - candidate default, U - per-user static route
       o - ODR, P - periodic downloaded static route, H - NHRP, l - LISP
       a - application route
       + - replicated route, % - next hop override, p - overrides from PfR

Gateway of last resort is 10.0.0.2 to network 0.0.0.0

     10.0.0.0/8 is variably subnetted, 3 subnets, 2 masks
C       10.0.0.0/30 is directly connected, Serial0/0
R       10.0.0.4/30 [120/1] via 10.0.0.2, 00:00:15, Serial0/0
R       10.0.0.8/30 [120/2] via 10.0.0.2, 00:00:15, Serial0/0
C       192.168.1.0/24 is directly connected, FastEthernet0/0
R       192.168.2.0/24 [120/3] via 10.0.0.2, 00:00:15, Serial0/0
R       192.168.4.0/24 [120/2] via 10.0.0.2, 00:00:15, Serial0/0
R*      0.0.0.0/0 [120/1] via 10.0.0.2, 00:00:15, Serial0/0

![ShowIpRouteR1.png](ShowIpRouteR1.png)

**R2:**

R2#show ip route
Codes: C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2
       i - IS-IS, su - IS-IS summary, L1 - IS-IS level-1, L2 - IS-IS level-2
       ia - IS-IS inter area, * - candidate default, U - per-user static route
       o - ODR, P - periodic downloaded static route, H - NHRP, l - LISP
       a - application route
       + - replicated route, % - next hop override, p - overrides from PfR

Gateway of last resort is 10.0.0.9 to network 0.0.0.0

     10.0.0.0/8 is variably subnetted, 3 subnets, 2 masks
R       10.0.0.0/30 [120/2] via 10.0.0.9, 00:00:15, Serial0/0
R       10.0.0.4/30 [120/1] via 10.0.0.9, 00:00:15, Serial0/0
C       10.0.0.8/30 is directly connected, Serial0/0
C       192.168.2.0/24 is directly connected, FastEthernet0/0
R       192.168.1.0/24 [120/3] via 10.0.0.9, 00:00:15, Serial0/0
R       192.168.4.0/24 [120/1] via 10.0.0.9, 00:00:15, Serial0/0
R*      0.0.0.0/0 [120/1] via 10.0.0.9, 00:00:15, Serial0/0


**R4:**

R4#show ip route
Codes: C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2
       i - IS-IS, su - IS-IS summary, L1 - IS-IS level-1, L2 - IS-IS level-2
       ia - IS-IS inter area, * - candidate default, U - per-user static route
       o - ODR, P - periodic downloaded static route, H - NHRP, l - LISP
       a - application route
       + - replicated route, % - next hop override, p - overrides from PfR

Gateway of last resort is 10.0.0.5 to network 0.0.0.0

     10.0.0.0/8 is variably subnetted, 3 subnets, 2 masks
R       10.0.0.0/30 [120/1] via 10.0.0.5, 00:00:15, Serial0/0
C       10.0.0.4/30 is directly connected, Serial0/0
C       10.0.0.8/30 is directly connected, Serial0/1
C       192.168.4.0/24 is directly connected, FastEthernet0/0
R       192.168.1.0/24 [120/2] via 10.0.0.5, 00:00:15, Serial0/0
R       192.168.2.0/24 [120/1] via 10.0.0.9, 00:00:15, Serial0/1
R*      0.0.0.0/0 [120/1] via 10.0.0.5, 00:00:15, Serial0/0

### 4.3. Тестирование связности

**Тест 1: Ping с P1 на Server**


P1>ping 192.168.3.10
Pinging 192.168.3.10 with 32 bytes of data:
Request timed out.
Reply from 192.168.3.10: bytes=32 time=1ms TTL=125
Reply from 192.168.3.10: bytes=32 time=1ms TTL=125
Reply from 192.168.3.10: bytes=32 time=1ms TTL=125
Ping statistics for 192.168.3.10:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 1ms, Maximum = 1ms, Average = 1ms


**Тест 2: Ping с P2 на Server (самый длинный путь: P2→R2→R4→R3→Server)**


P2>ping 192.168.3.10
Pinging 192.168.3.10 with 32 bytes of data:
Request timed out.
Reply from 192.168.3.10: bytes=32 time=1ms TTL=124
Reply from 192.168.3.10: bytes=32 time=1ms TTL=124
Reply from 192.168.3.10: bytes=32 time=1ms TTL=124
Ping statistics for 192.168.3.10:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 1ms, Maximum = 1ms, Average = 1ms


**Тест 3: Ping с P4 на Server**


P4>ping 192.168.3.10
Pinging 192.168.3.10 with 32 bytes of data:
Reply from 192.168.3.10: bytes=32 time<1ms TTL=127
Reply from 192.168.3.10: bytes=32 time<1ms TTL=127
Reply from 192.168.3.10: bytes=32 time<1ms TTL=127
Reply from 192.168.3.10: bytes=32 time<1ms TTL=127
Ping statistics for 192.168.3.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms


![Ping.png](Ping.png)

### 4.4. Тестирование через Web-браузер

![ТестВеб.png](ТестВеб.png)

## 5. Вывод

В ходе выполнения лабораторной работы была собрана топология сети согласно Варианту 3, состоящая из 4 маршрутизаторов (R1, R2, R3, R4), 3 компьютеров (P1, P2, P4) и Web-сервера (Server-PT), соединенных в линейную цепочку R1–R3–R4–R2.

На маршрутизаторах настроена динамическая маршрутизация с использованием протокола **RIP**. На маршрутизаторе R3 настроен **маршрут по умолчанию** (`ip route 0.0.0.0 0.0.0.0 FastEthernet0/0`), который был распространен по всей сети с помощью команды `default-information originate` в режиме конфигурации RIP.

Тестирование связности с помощью утилиты `ping` и Web-браузера подтвердило корректность настройки: все конечные устройства (P1, P2, P4) могут успешно взаимодействовать с Web-сервером, несмотря на то, что сеть 192.168.3.0/24 не анонсируется через протокол RIP. Маршрут по умолчанию обеспечивает доставку пакетов к серверу через R3.