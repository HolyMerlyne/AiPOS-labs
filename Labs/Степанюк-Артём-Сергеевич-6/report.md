# Лабораторная работа №6

Студент: Степанюк Артём Сергеевич

### Вариант 9

![407](img/task.png)

## Цель работы

Настроить динамическую маршрутизацию с помощью протокола RIP на маршрутизаторах Cisco и обеспечить взаимодействие конечных устройств между собой.

## Ход работы

**Собранная схема сети:**

![](img/topology.png)

| Устройство | Интерфейс | IP-адрес | Маска подсети | Шлюз | Подключение |
| --- | --- | --- | --- | --- | --- |
| P1 | FastEthernet0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 | R1 (Fa0/0) |
| P2 | FastEthernet0 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 | R2 (Fa0/0) |
| P3 | FastEthernet0 | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 | R3 (Fa0/0) |
| P4 | FastEthernet0 | 192.168.4.10 | 255.255.255.0 | 192.168.4.1 | R4 (Fa0/0) |
| R1 | Fa0/0 | 192.168.1.1 | 255.255.255.0 | N/A | P1 |
| R1 | Se0/0/0 | 10.0.0.1 | 255.255.255.252 | N/A | R2 (Se0/0/0) |
| R1 | Se0/0/1 | 10.0.0.5 | 255.255.255.252 | N/A | R3 (Se0/0/0) |
| R2 | Fa0/0 | 192.168.2.1 | 255.255.255.0 | N/A | P2 |
| R2 | Se0/0/0 | 10.0.0.2 | 255.255.255.252 | N/A | R1 (Se0/0/0) |
| R2 | Se0/0/1 | 10.0.0.9 | 255.255.255.252 | N/A | R3 (Se0/0/1) |
| R3 | Fa0/0 | 192.168.3.1 | 255.255.255.0 | N/A | P3 |
| R3 | Se0/0/0 | 10.0.0.6 | 255.255.255.252 | N/A | R1 (Se0/0/1) |
| R3 | Se0/0/1 | 10.0.0.10 | 255.255.255.252 | N/A | R2 (Se0/0/1) |
| R3 | Se0/1/0 | 10.0.0.13 | 255.255.255.252 | N/A | R4 (Se0/0/0) |
| R4 | Fa0/0 | 192.168.4.1 | 255.255.255.0 | N/A | P4 |
| R4 | Se0/0/0 | 10.0.0.14 | 255.255.255.252 | N/A | R3 (Se0/1/0) |

### Таблица сетевых адресов

| Сеть | Адрес сети  | Маска           | Назначение                     |
| ---- | ----------- | --------------- | ------------------------------ |
| 1    | 192.168.1.0 | 255.255.255.0   | LAN P1 – R1                    |
| 2    | 192.168.2.0 | 255.255.255.0   | LAN P2 – R2                    |
| 3    | 192.168.3.0 | 255.255.255.0   | LAN P3 – R3                    |
| 4    | 192.168.4.0 | 255.255.255.0   | LAN P4 – R4                    |
| 5    | 10.0.0.0    | 255.255.255.252 | Последовательный канал R1 – R2 |
| 6    | 10.0.0.4    | 255.255.255.252 | Последовательный канал R1 – R3 |
| 7    | 10.0.0.8    | 255.255.255.252 | Последовательный канал R2 – R3 |
| 8    | 10.0.0.12   | 255.255.255.252 | Последовательный канал R3 – R4 |

### Конфигурация конечных устройств (PC)

 Базовая настройка (пример для R1):

```cisco
R1>enable
R1#configure terminal
R1(config)#hostname R1
R1(config)#no ip domain-lookup
R1(config)#interface FastEthernet0/0
R1(config-if)#ip address 192.168.1.1 255.255.255.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#interface Serial0/0/0
R1(config-if)#ip address 10.0.0.1 255.255.255.252
R1(config-if)#clock rate 64000
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#interface Serial0/0/1
R1(config-if)#ip address 10.0.0.5 255.255.255.252
R1(config-if)#clock rate 64000
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#end
R1#write memory
```

Для R3 дополнительно настроены последовательные интерфейсы:

```cisco
R3(config)#interface Serial0/0/0
R3(config-if)#ip address 10.0.0.6 255.255.255.252
R3(config-if)#no shutdown
R3(config-if)#exit
R3(config)#interface Serial0/0/1
R3(config-if)#ip address 10.0.0.10 255.255.255.252
R3(config-if)#no shutdown
R3(config-if)#exit
R3(config)#interface Serial0/1/0
R3(config-if)#ip address 10.0.0.13 255.255.255.252
R3(config-if)#clock rate 64000
R3(config-if)#no shutdown
R3(config-if)#exit
```

### Настройка RIP

На каждом маршрутизаторе в режиме конфигурации протокола RIP указаны сети, которые должны передаваться по протоколу маршрутизации.

**R1:**

```cisco
router rip
network 192.168.1.0
network 10.0.0.0
```

**R2:**

```cisco
router rip
network 192.168.2.0
network 10.0.0.0
```

**R3:**

```cisco
router rip
network 192.168.3.0
network 10.0.0.0
```

**R4:**

```cisco
router rip
network 192.168.4.0
network 10.0.0.0
```

### Сохранение конфигурации

```text
R1#copy running-config startup-config
Destination filename [startup-config]?
Building configuration...
[OK]
```

### Проверка конфигурации

Проверка состояния интерфейсов (пример для R3):

```text
R3#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
FastEthernet0/0        192.168.3.1     YES manual up                    up
FastEthernet0/1        unassigned      YES NVRAM  administratively down down
Serial0/0/0            10.0.0.6        YES manual up                    up
Serial0/0/1            10.0.0.10       YES manual up                    up
Serial0/1/0            10.0.0.13       YES manual up                    up
Serial0/1/1            unassigned      YES unset  down                  down
Vlan1                  unassigned      YES NVRAM  administratively down down
```

Проверка таблиц маршрутизации:

**R1:**

```text
R1#show ip route
Gateway of last resort is not set

     10.0.0.0/30 is subnetted, 4 subnets
C       10.0.0.0 is directly connected, Serial0/0/0
C       10.0.0.4 is directly connected, Serial0/0/1
R       10.0.0.8 [120/1] via 10.0.0.2, 00:00:06, Serial0/0/0
                 [120/1] via 10.0.0.6, 00:00:05, Serial0/0/1
R       10.0.0.12 [120/1] via 10.0.0.6, 00:00:05, Serial0/0/1
C    192.168.1.0/24 is directly connected, FastEthernet0/0
R    192.168.2.0/24 [120/1] via 10.0.0.2, 00:00:06, Serial0/0/0
R    192.168.3.0/24 [120/1] via 10.0.0.6, 00:00:05, Serial0/0/1
R    192.168.4.0/24 [120/2] via 10.0.0.6, 00:00:05, Serial0/0/1
```

**R2:**

```text
R2#show ip route
Gateway of last resort is not set

     10.0.0.0/30 is subnetted, 4 subnets
C       10.0.0.0 is directly connected, Serial0/0/0
R       10.0.0.4 [120/1] via 10.0.0.1, 00:00:07, Serial0/0/0
                 [120/1] via 10.0.0.10, 00:00:07, Serial0/0/1
C       10.0.0.8 is directly connected, Serial0/0/1
R       10.0.0.12 [120/1] via 10.0.0.10, 00:00:07, Serial0/0/1
R    192.168.1.0/24 [120/1] via 10.0.0.1, 00:00:07, Serial0/0/0
C    192.168.2.0/24 is directly connected, FastEthernet0/0
R    192.168.3.0/24 [120/1] via 10.0.0.10, 00:00:07, Serial0/0/1
R    192.168.4.0/24 [120/2] via 10.0.0.10, 00:00:06, Serial0/0/1
```

**R3:**

```text
R3#show ip route
Gateway of last resort is not set

     10.0.0.0/30 is subnetted, 4 subnets
R       10.0.0.0 [120/1] via 10.0.0.5, 00:00:07, Serial0/0/0
                 [120/1] via 10.0.0.9, 00:00:07, Serial0/0/1
C       10.0.0.4 is directly connected, Serial0/0/0
C       10.0.0.8 is directly connected, Serial0/0/1
C       10.0.0.12 is directly connected, Serial0/1/0
R    192.168.1.0/24 [120/1] via 10.0.0.5, 00:00:07, Serial0/0/0
R    192.168.2.0/24 [120/1] via 10.0.0.9, 00:00:07, Serial0/0/1
C    192.168.3.0/24 is directly connected, FastEthernet0/0
R    192.168.4.0/24 [120/1] via 10.0.0.14, 00:00:06, Serial0/1/0
```

**R4:**

```text
R4#show ip route
Gateway of last resort is not set

     10.0.0.0/30 is subnetted, 4 subnets
R       10.0.0.0 [120/2] via 10.0.0.13, 00:00:06, Serial0/0/0
R       10.0.0.4 [120/1] via 10.0.0.13, 00:00:06, Serial0/0/0
R       10.0.0.8 [120/1] via 10.0.0.13, 00:00:06, Serial0/0/0
C       10.0.0.12 is directly connected, Serial0/0/0
R    192.168.1.0/24 [120/2] via 10.0.0.13, 00:00:06, Serial0/0/0
R    192.168.2.0/24 [120/2] via 10.0.0.13, 00:00:06, Serial0/0/0
R    192.168.3.0/24 [120/1] via 10.0.0.13, 00:00:06, Serial0/0/0
C    192.168.4.0/24 is directly connected, FastEthernet0/0
```

### Пинг

**P1 – P2:**

```text
C:\>ping 192.168.2.10

Pinging 192.168.2.10 with 32 bytes of data:

Reply from 192.168.2.10: bytes=32 time=32ms TTL=126
Reply from 192.168.2.10: bytes=32 time=37ms TTL=126
Reply from 192.168.2.10: bytes=32 time=32ms TTL=126
Reply from 192.168.2.10: bytes=32 time=20ms TTL=126

Ping statistics for 192.168.2.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 20ms, Maximum = 37ms, Average = 30ms
```

**P3 – P1:**

```text
C:\>ping 192.168.1.10

Pinging 192.168.1.10 with 32 bytes of data:

Reply from 192.168.1.10: bytes=32 time=1ms TTL=126
Reply from 192.168.1.10: bytes=32 time=42ms TTL=126
Reply from 192.168.1.10: bytes=32 time=37ms TTL=126
Reply from 192.168.1.10: bytes=32 time=16ms TTL=126

Ping statistics for 192.168.1.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 1ms, Maximum = 42ms, Average = 24ms
```

**P2 – P4:**

```text
C:\>ping 192.168.4.10

Pinging 192.168.4.10 with 32 bytes of data:

Reply from 192.168.4.10: bytes=32 time=21ms TTL=125
Reply from 192.168.4.10: bytes=32 time=21ms TTL=125
Reply from 192.168.4.10: bytes=32 time=60ms TTL=125
Reply from 192.168.4.10: bytes=32 time=77ms TTL=125

Ping statistics for 192.168.4.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 21ms, Maximum = 77ms, Average = 44ms
```

## Вывод

В ходе лабораторной работы была собрана сеть из четырёх маршрутизаторов и четырёх ПК, настроена IP-адресация и динамическая маршрутизация по протоколу RIP.  С помощью команд `show ip route` и утилиты `ping` подтверждена полная доступность всех конечных узлов сети: все проверочные пинги прошли без потерь.
