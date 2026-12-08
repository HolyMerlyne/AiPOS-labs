# Лабораторная работа №5. Настройка статической маршрутизации на устройствах Cisco

**Студент:** Манцевич Руслан Сергеевич  
**Вариант:** 7  

---

### 1. Топология

Собрана сеть в Cisco Packet Tracer согласно варианту №7: 4 маршрутизатора (**Cisco 2911**: `Router1` (`R1`), `Router2` (`R2`), `Router3` (`R3`), `Router4` (`R4`)) и 4 конечных устройства (`PC1`, `PC2`, `PC3`, `PC4`).

Связи и типы кабелей (на портах `GigabitEthernet` у Cisco 2911 поддерживается *Auto-MDIX*, поэтому работают как прямые, так и кроссоверные кабели):
* `PC1 (Fa0)` ↔ `R1 (Gig0/0)`, `PC2 (Fa0)` ↔ `R2 (Gig0/0)`, `PC3 (Fa0)` ↔ `R3 (Gig0/0)`, `PC4 (Fa0)` ↔ `R4 (Gig0/0)` — *Copper Cross-Over* (пунктир)
* `R1 (Gig0/1)` ↔ `R2 (Gig0/1)` — *Copper Straight-Through* (сплошная)
* `R1 (Gig0/2)` ↔ `R4 (Gig0/2)` — *Copper Straight-Through* (сплошная)
* `R2 (Gig0/2)` ↔ `R3 (Gig0/2)` — *Copper Straight-Through* (сплошная)
* `R3 (Gig0/1)` ↔ `R4 (Gig0/1)` — *Copper Cross-Over* (пунктир)
* `R1 (Se0/0/0, DCE)` ↔ `R3 (Se0/0/0, DTE)` — *Serial DCE/DTE* (синхронизация `clock rate 64000` задана на `R1`)

![1](topology.png)
> *Рисунок 1. Топология сети в Cisco Packet Tracer (Вариант 7).*

---

### 2. Таблица сетевых адресов

| Устройство | Интерфейс | IP-адрес | Маска подсети | Шлюз / Роль |
| :--- | :--- | :--- | :--- | :--- |
| **PC1** | FastEthernet0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| **PC2** | FastEthernet0 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| **PC3** | FastEthernet0 | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 |
| **PC4** | FastEthernet0 | 192.168.4.10 | 255.255.255.0 | 192.168.4.1 |
| **R1** | GigabitEthernet0/0 | 192.168.1.1 | 255.255.255.0 | — |
| **R1** | GigabitEthernet0/1 | 192.168.10.1 | 255.255.255.0 | — |
| **R1** | Serial0/0/0 | 192.168.11.1 | 255.255.255.0 | DCE (`clock rate 64000`) |
| **R1** | GigabitEthernet0/2 | 192.168.12.1 | 255.255.255.0 | — |
| **R2** | GigabitEthernet0/0 | 192.168.2.1 | 255.255.255.0 | — |
| **R2** | GigabitEthernet0/1 | 192.168.10.2 | 255.255.255.0 | — |
| **R2** | GigabitEthernet0/2 | 192.168.13.1 | 255.255.255.0 | — |
| **R3** | GigabitEthernet0/0 | 192.168.3.1 | 255.255.255.0 | — |
| **R3** | GigabitEthernet0/1 | 192.168.14.1 | 255.255.255.0 | — |
| **R3** | GigabitEthernet0/2 | 192.168.13.2 | 255.255.255.0 | — |
| **R3** | Serial0/0/0 | 192.168.11.2 | 255.255.255.0 | DTE |
| **R4** | GigabitEthernet0/0 | 192.168.4.1 | 255.255.255.0 | — |
| **R4** | GigabitEthernet0/1 | 192.168.14.2 | 255.255.255.0 | — |
| **R4** | GigabitEthernet0/2 | 192.168.12.2 | 255.255.255.0 | — |

---

### 3. Ход конфигурирования

#### Настройка интерфейсов и статической маршрутизации

```cisco
! Настройка R1 (DCE на Serial0/0/0)
Router>enable
Router#configure terminal
Router(config)#hostname R1
R1(config)#no ip domain-lookup
R1(config)#interface GigabitEthernet0/0
R1(config-if)#ip address 192.168.1.1 255.255.255.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#interface GigabitEthernet0/1
R1(config-if)#ip address 192.168.10.1 255.255.255.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#interface GigabitEthernet0/2
R1(config-if)#ip address 192.168.12.1 255.255.255.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#interface Serial0/0/0
R1(config-if)#ip address 192.168.11.1 255.255.255.0
R1(config-if)#clock rate 64000
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#ip route 192.168.2.0 255.255.255.0 192.168.10.2
R1(config)#ip route 192.168.3.0 255.255.255.0 192.168.11.2
R1(config)#ip route 192.168.4.0 255.255.255.0 192.168.12.2
R1(config)#exit
R1#copy running-config startup-config

! Настройка R2
Router>enable
Router#configure terminal
Router(config)#hostname R2
R2(config)#no ip domain-lookup
R2(config)#interface GigabitEthernet0/0
R2(config-if)#ip address 192.168.2.1 255.255.255.0
R2(config-if)#no shutdown
R2(config-if)#exit
R2(config)#interface GigabitEthernet0/1
R2(config-if)#ip address 192.168.10.2 255.255.255.0
R2(config-if)#no shutdown
R2(config-if)#exit
R2(config)#interface GigabitEthernet0/2
R2(config-if)#ip address 192.168.13.1 255.255.255.0
R2(config-if)#no shutdown
R2(config-if)#exit
R2(config)#ip route 192.168.1.0 255.255.255.0 192.168.10.1
R2(config)#ip route 192.168.3.0 255.255.255.0 192.168.13.2
R2(config)#ip route 192.168.4.0 255.255.255.0 192.168.13.2
R2(config)#exit
R2#copy running-config startup-config

! Настройка R3 (DTE на Serial0/0/0)
Router>enable
Router#configure terminal
Router(config)#hostname R3
R3(config)#no ip domain-lookup
R3(config)#interface GigabitEthernet0/0
R3(config-if)#ip address 192.168.3.1 255.255.255.0
R3(config-if)#no shutdown
R3(config-if)#exit
R3(config)#interface GigabitEthernet0/1
R3(config-if)#ip address 192.168.14.1 255.255.255.0
R3(config-if)#no shutdown
R3(config-if)#exit
R3(config)#interface GigabitEthernet0/2
R3(config-if)#ip address 192.168.13.2 255.255.255.0
R3(config-if)#no shutdown
R3(config-if)#exit
R3(config)#interface Serial0/0/0
R3(config-if)#ip address 192.168.11.2 255.255.255.0
R3(config-if)#no shutdown
R3(config-if)#exit
R3(config)#ip route 192.168.1.0 255.255.255.0 192.168.11.1
R3(config)#ip route 192.168.2.0 255.255.255.0 192.168.13.1
R3(config)#ip route 192.168.4.0 255.255.255.0 192.168.14.2
R3(config)#exit
R3#copy running-config startup-config

! Настройка R4
Router>enable
Router#configure terminal
Router(config)#hostname R4
R4(config)#no ip domain-lookup
R4(config)#interface GigabitEthernet0/0
R4(config-if)#ip address 192.168.4.1 255.255.255.0
R4(config-if)#no shutdown
R4(config-if)#exit
R4(config)#interface GigabitEthernet0/1
R4(config-if)#ip address 192.168.14.2 255.255.255.0
R4(config-if)#no shutdown
R4(config-if)#exit
R4(config)#interface GigabitEthernet0/2
R4(config-if)#ip address 192.168.12.2 255.255.255.0
R4(config-if)#no shutdown
R4(config-if)#exit
R4(config)#ip route 192.168.1.0 255.255.255.0 192.168.12.1
R4(config)#ip route 192.168.2.0 255.255.255.0 192.168.12.1
R4(config)#ip route 192.168.3.0 255.255.255.0 192.168.14.1
R4(config)#exit
R4#copy running-config startup-config
```

Синтаксис команды `ip route <сеть_назначения> <маска_подсети> <адрес_следующего_узла>` задаёт статический маршрут через IP-адрес соседнего маршрутизатора (next-hop).

---

### 4. Вывод консоли: статус интерфейсов, таблица маршрутизации и тестирование

#### Проверка состояния интерфейсов на R1 (`show ip interface brief`)

| Интерфейс | IP-адрес | OK? | Метод | Статус | Протокол |
| :--- | :--- | :--- | :--- | :--- | :--- |
| GigabitEthernet0/0 | 192.168.1.1 | YES | manual | up | up |
| GigabitEthernet0/1 | 192.168.10.1 | YES | manual | up | up |
| GigabitEthernet0/2 | 192.168.12.1 | YES | manual | up | up |
| Serial0/0/0 | 192.168.11.1 | YES | manual | up | up |

Статус `up/up` на всех задействованных интерфейсах подтверждает корректную работу физического (L1) и канального (L2) уровней.

#### Проверка таблицы маршрутизации на R1 и R2 (`show ip route`)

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

     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.1.0/24 is directly connected, GigabitEthernet0/0
L       192.168.1.1/32 is directly connected, GigabitEthernet0/0
S    192.168.2.0/24 [1/0] via 192.168.10.2
S    192.168.3.0/24 [1/0] via 192.168.11.2
S    192.168.4.0/24 [1/0] via 192.168.12.2
     192.168.10.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.10.0/24 is directly connected, GigabitEthernet0/1
L       192.168.10.1/32 is directly connected, GigabitEthernet0/1
     192.168.11.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.11.0/24 is directly connected, Serial0/0/0
L       192.168.11.1/32 is directly connected, Serial0/0/0
     192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.12.0/24 is directly connected, GigabitEthernet0/2
L       192.168.12.1/32 is directly connected, GigabitEthernet0/2
```

```text
R2#show ip route
[output omitted]

     192.168.1.0/24 is directly connected / static:
S    192.168.1.0/24 [1/0] via 192.168.10.1
     192.168.2.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.2.0/24 is directly connected, GigabitEthernet0/0
L       192.168.2.1/32 is directly connected, GigabitEthernet0/0
S    192.168.3.0/24 [1/0] via 192.168.13.2
S    192.168.4.0/24 [1/0] via 192.168.13.2
     192.168.10.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.10.0/24 is directly connected, GigabitEthernet0/1
L       192.168.10.2/32 is directly connected, GigabitEthernet0/1
     192.168.13.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.13.0/24 is directly connected, GigabitEthernet0/2
L       192.168.13.1/32 is directly connected, GigabitEthernet0/2
```

Маркер `S` и административное расстояние `[1/0]` подтверждают наличие статических маршрутов ко всем удалённым локальным сетям.

#### Проверка связности (`ping`)

Проверка с `PC1` до `PC2`, `PC3`, `PC4`, а также с `PC2` до `PC4`:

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

Reply from 192.168.3.10: bytes=32 time=2ms TTL=126
Reply from 192.168.3.10: bytes=32 time=1ms TTL=126
Reply from 192.168.3.10: bytes=32 time=1ms TTL=126
Reply from 192.168.3.10: bytes=32 time=1ms TTL=126

Ping statistics for 192.168.3.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 1ms, Maximum = 2ms, Average = 1ms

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

```text
! Проверка маршрута PC2 -> R2 -> R3 -> R4 -> PC4 (3 перехода, TTL=125)
C:\>ping 192.168.4.10

Pinging 192.168.4.10 with 32 bytes of data:

Reply from 192.168.4.10: bytes=32 time=1ms TTL=125
Reply from 192.168.4.10: bytes=32 time<1ms TTL=125
Reply from 192.168.4.10: bytes=32 time<1ms TTL=125
Reply from 192.168.4.10: bytes=32 time<1ms TTL=125

Ping statistics for 192.168.4.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 1ms, Average = 0ms
```

#### Разъяснение
* При первом обращении к новому узлу первый ICMP-пакет может теряться (`Request timed out`) из-за выполнения ARP-разрешения MAC-адресов в сегментах; последующие пакеты доставляются со 100% успешностью.
* Значение `TTL=126` при пингах от `PC1` до `PC2`, `PC3` и `PC4` подтверждает прохождение пакетов ровно через 2 маршрутизатора (до `PC3` трафик идёт напрямую по диагональному каналу `R1 — R3` через `Serial0/0/0`). При обращении от `PC2` к `PC4` пакеты проходят через 3 маршрутизатора (`R2 → R3 → R4`), поэтому `TTL=125`.
* Конфигурация всех маршрутизаторов сохранена в NVRAM командой `copy running-config startup-config`.
