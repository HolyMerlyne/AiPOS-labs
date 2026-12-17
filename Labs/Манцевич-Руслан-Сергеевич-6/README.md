# Лабораторная работа №6. Настройка динамической маршрутизации с помощью протокола RIP на устройствах Cisco

**Студент:** Манцевич Руслан Сергеевич  
**Вариант:** 7  

---

### 1. Топология

Собрана кольцевая сеть в Cisco Packet Tracer согласно варианту №7: 4 маршрутизатора (**Cisco 2911**: `Router1` (`R1`), `Router2` (`R2`), `Router3` (`R3`), `Router4` (`R4`)) и 4 конечных устройства (`PC1`, `PC2`, `PC3`, `PC4`).

Связи и типы кабелей (на портах `GigabitEthernet` у Cisco 2911 поддерживается *Auto-MDIX*, поэтому работают как прямые, так и кроссоверные кабели):
* `PC1 (Fa0)` ↔ `R1 (Gig0/0)`, `PC2 (Fa0)` ↔ `R2 (Gig0/0)`, `PC3 (Fa0)` ↔ `R3 (Gig0/0)`, `PC4 (Fa0)` ↔ `R4 (Gig0/0)` — *Copper Cross-Over* (пунктир)
* `R1 (Gig0/1)` ↔ `R2 (Gig0/1)` — *Copper Straight-Through* (сплошная)
* `R2 (Gig0/2)` ↔ `R3 (Gig0/2)` — *Copper Straight-Through* (сплошная)
* `R3 (Gig0/1)` ↔ `R4 (Gig0/1)` — *Copper Cross-Over* (пунктир)
* `R4 (Gig0/2)` ↔ `R1 (Gig0/2)` — *Copper Straight-Through* (сплошная)

![1](topology.png)
> *Рисунок 1. Топология сети в Cisco Packet Tracer (Вариант 7).*

---

### 2. Таблица сетевых адресов

Для локальных сегментов используются подсети `/24`, для межмаршрутизаторных каналов — подсети `/30` из адресного пространства `10.0.0.0/8` (по аналогии с методическими указаниями `lab5-b.pdf`).

| Устройство | Интерфейс | IP-адрес | Маска подсети | Шлюз по умолчанию |
| :--- | :--- | :--- | :--- | :--- |
| **PC1** | FastEthernet0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| **PC2** | FastEthernet0 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| **PC3** | FastEthernet0 | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 |
| **PC4** | FastEthernet0 | 192.168.4.10 | 255.255.255.0 | 192.168.4.1 |
| **R1** | GigabitEthernet0/0 | 192.168.1.1 | 255.255.255.0 | — |
| **R1** | GigabitEthernet0/1 | 10.0.0.1 | 255.255.255.252 | — |
| **R1** | GigabitEthernet0/2 | 10.0.0.14 | 255.255.255.252 | — |
| **R2** | GigabitEthernet0/0 | 192.168.2.1 | 255.255.255.0 | — |
| **R2** | GigabitEthernet0/1 | 10.0.0.2 | 255.255.255.252 | — |
| **R2** | GigabitEthernet0/2 | 10.0.0.5 | 255.255.255.252 | — |
| **R3** | GigabitEthernet0/0 | 192.168.3.1 | 255.255.255.0 | — |
| **R3** | GigabitEthernet0/1 | 10.0.0.9 | 255.255.255.252 | — |
| **R3** | GigabitEthernet0/2 | 10.0.0.6 | 255.255.255.252 | — |
| **R4** | GigabitEthernet0/0 | 192.168.4.1 | 255.255.255.0 | — |
| **R4** | GigabitEthernet0/1 | 10.0.0.10 | 255.255.255.252 | — |
| **R4** | GigabitEthernet0/2 | 10.0.0.13 | 255.255.255.252 | — |

---

### 3. Ход конфигурирования

#### 3.1. Настройка интерфейсов маршрутизаторов

```cisco
! Настройка интерфейсов R1
Router>enable
Router#configure terminal
Router(config)#hostname R1
R1(config)#no ip domain-lookup
R1(config)#interface GigabitEthernet0/0
R1(config-if)#ip address 192.168.1.1 255.255.255.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#interface GigabitEthernet0/1
R1(config-if)#ip address 10.0.0.1 255.255.255.252
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#interface GigabitEthernet0/2
R1(config-if)#ip address 10.0.0.14 255.255.255.252
R1(config-if)#no shutdown
R1(config-if)#exit

! Настройка интерфейсов R2
Router>enable
Router#configure terminal
Router(config)#hostname R2
R2(config)#no ip domain-lookup
R2(config)#interface GigabitEthernet0/0
R2(config-if)#ip address 192.168.2.1 255.255.255.0
R2(config-if)#no shutdown
R2(config-if)#exit
R2(config)#interface GigabitEthernet0/1
R2(config-if)#ip address 10.0.0.2 255.255.255.252
R2(config-if)#no shutdown
R2(config-if)#exit
R2(config)#interface GigabitEthernet0/2
R2(config-if)#ip address 10.0.0.5 255.255.255.252
R2(config-if)#no shutdown
R2(config-if)#exit

! Настройка интерфейсов R3
Router>enable
Router#configure terminal
Router(config)#hostname R3
R3(config)#no ip domain-lookup
R3(config)#interface GigabitEthernet0/0
R3(config-if)#ip address 192.168.3.1 255.255.255.0
R3(config-if)#no shutdown
R3(config-if)#exit
R3(config)#interface GigabitEthernet0/1
R3(config-if)#ip address 10.0.0.9 255.255.255.252
R3(config-if)#no shutdown
R3(config-if)#exit
R3(config)#interface GigabitEthernet0/2
R3(config-if)#ip address 10.0.0.6 255.255.255.252
R3(config-if)#no shutdown
R3(config-if)#exit

! Настройка интерфейсов R4
Router>enable
Router#configure terminal
Router(config)#hostname R4
R4(config)#no ip domain-lookup
R4(config)#interface GigabitEthernet0/0
R4(config-if)#ip address 192.168.4.1 255.255.255.0
R4(config-if)#no shutdown
R4(config-if)#exit
R4(config)#interface GigabitEthernet0/1
R4(config-if)#ip address 10.0.0.10 255.255.255.252
R4(config-if)#no shutdown
R4(config-if)#exit
R4(config)#interface GigabitEthernet0/2
R4(config-if)#ip address 10.0.0.13 255.255.255.252
R4(config-if)#no shutdown
R4(config-if)#exit
```

#### 3.2. Настройка динамической маршрутизации RIPv2

Используются команды `version 2` и `no auto-summary`, чтобы протокол передавал маски подсетей (поддержка VLSM для `/24` и `/30`) и не суммировал маршруты на границах классов.

```cisco
! Настройка RIP на R1
R1(config)#router rip
R1(config-router)#version 2
R1(config-router)#no auto-summary
R1(config-router)#network 192.168.1.0
R1(config-router)#network 10.0.0.0
R1(config-router)#exit
R1#copy running-config startup-config

! Настройка RIP на R2
R2(config)#router rip
R2(config-router)#version 2
R2(config-router)#no auto-summary
R2(config-router)#network 192.168.2.0
R2(config-router)#network 10.0.0.0
R2(config-router)#exit
R2#copy running-config startup-config

! Настройка RIP на R3
R3(config)#router rip
R3(config-router)#version 2
R3(config-router)#no auto-summary
R3(config-router)#network 192.168.3.0
R3(config-router)#network 10.0.0.0
R3(config-router)#exit
R3#copy running-config startup-config

! Настройка RIP на R4
R4(config)#router rip
R4(config-router)#version 2
R4(config-router)#no auto-summary
R4(config-router)#network 192.168.4.0
R4(config-router)#network 10.0.0.0
R4(config-router)#exit
R4#copy running-config startup-config
```

---

### 4. Вывод консоли: статус интерфейсов, таблица маршрутизации и тестирование

#### 4.1. Проверка состояния интерфейсов на R1 (`show ip interface brief`)

| Интерфейс | IP-адрес | OK? | Метод | Статус | Протокол |
| :--- | :--- | :--- | :--- | :--- | :--- |
| GigabitEthernet0/0 | 192.168.1.1 | YES | manual | up | up |
| GigabitEthernet0/1 | 10.0.0.1 | YES | manual | up | up |
| GigabitEthernet0/2 | 10.0.0.14 | YES | manual | up | up |

Статус `up/up` на всех интерфейсах подтверждает активность физического и канального уровней.

#### 4.2. Проверка таблицы маршрутизации на R1 (`show ip route`)

```text
R1#show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 6 subnets, 2 masks
C       10.0.0.0/30 is directly connected, GigabitEthernet0/1
L       10.0.0.1/32 is directly connected, GigabitEthernet0/1
R       10.0.0.4/30 [120/1] via 10.0.0.2, 00:00:18, GigabitEthernet0/1
R       10.0.0.8/30 [120/1] via 10.0.0.13, 00:00:22, GigabitEthernet0/2
C       10.0.0.12/30 is directly connected, GigabitEthernet0/2
L       10.0.0.14/32 is directly connected, GigabitEthernet0/2
     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.1.0/24 is directly connected, GigabitEthernet0/0
L       192.168.1.1/32 is directly connected, GigabitEthernet0/0
R    192.168.2.0/24 [120/1] via 10.0.0.2, 00:00:18, GigabitEthernet0/1
R    192.168.3.0/24 [120/2] via 10.0.0.2, 00:00:18, GigabitEthernet0/1
                    [120/2] via 10.0.0.13, 00:00:22, GigabitEthernet0/2
R    192.168.4.0/24 [120/1] via 10.0.0.13, 00:00:22, GigabitEthernet0/2
```

* Маркер `R` обозначает маршруты, изученные по протоколу RIP (административное расстояние `120`, метрика — количество переходов *hop count*).
* К удалённой сети `192.168.3.0/24` автоматически найдены два равноценных маршрута с метрикой `[120/2]` — через `R2` (`10.0.0.2`) и через `R4` (`10.0.0.13`), что позволяет выполнять балансировку нагрузки.

#### 4.3. Проверка связности (`ping` с PC1)

```text
C:\>ping 192.168.2.10

Pinging 192.168.2.10 with 32 bytes of data:

Reply from 192.168.2.10: bytes=32 time<1ms TTL=126
Reply from 192.168.2.10: bytes=32 time<1ms TTL=126
Reply from 192.168.2.10: bytes=32 time<1ms TTL=126
Reply from 192.168.2.10: bytes=32 time<1ms TTL=126

Ping statistics for 192.168.2.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 192.168.3.10

Pinging 192.168.3.10 with 32 bytes of data:

Reply from 192.168.3.10: bytes=32 time=1ms TTL=125
Reply from 192.168.3.10: bytes=32 time=1ms TTL=125
Reply from 192.168.3.10: bytes=32 time=1ms TTL=125
Reply from 192.168.3.10: bytes=32 time=1ms TTL=125

Ping statistics for 192.168.3.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 1ms, Maximum = 1ms, Average = 1ms

C:\>ping 192.168.4.10

Pinging 192.168.4.10 with 32 bytes of data:

Reply from 192.168.4.10: bytes=32 time<1ms TTL=126
Reply from 192.168.4.10: bytes=32 time<1ms TTL=126
Reply from 192.168.4.10: bytes=32 time<1ms TTL=126
Reply from 192.168.4.10: bytes=32 time<1ms TTL=126

Ping statistics for 192.168.4.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

#### 4.4. Вывод
* Динамическая маршрутизация по протоколу **RIPv2** успешно настроена на всех маршрутизаторах `R1–R4`.
* Каждый маршрутизатор автоматически получил маршруты ко всем локальным (`192.168.1.0/24–192.168.4.0/24`) и транзитным (`10.0.0.0/30–10.0.0.12/30`) подсетям.
* Тестирование `ping` подтверждает полную связность между конечными узлами (`0% loss`). При обращении от `PC1` к `PC2` и `PC4` пакет проходит 2 маршрутизатора (`TTL=126`), к `PC3` — 3 маршрутизатора (`TTL=125`).
* В отличие от статической маршрутизации, при отказе одного из плеч кольца RIP автоматически перестроит таблицу маршрутизации и перенаправит трафик по резервному пути.
