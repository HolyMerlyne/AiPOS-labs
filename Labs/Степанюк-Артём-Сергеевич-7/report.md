# Лабораторная работа №7

Студент: Степанюк Артём Сергеевич

### Вариант 9

![295](img/task.png)

## Цель работы

Настроить на маршрутизаторе R3 маршрут по умолчанию, распространить его по всей сети с помощью протокола RIP и проверить взаимодействие конечных устройств с помощью команд show и утилиты ping.

## Ход работы

**Собранная схема сети:**

![674](img/topology.png)

| Устройство | Интерфейс     | IP-адрес     | Маска подсети   | Шлюз        | Подключение  |
| ---------- | ------------- | ------------ | --------------- | ----------- | ------------ |
| P1         | FastEthernet0 | 192.168.1.10 | 255.255.255.0   | 192.168.1.1 | R1 (Fa0/0)   |
| P2         | FastEthernet0 | 192.168.2.10 | 255.255.255.0   | 192.168.2.1 | R2 (Fa0/0)   |
| P3         | FastEthernet0 | 192.168.3.10 | 255.255.255.0   | 192.168.3.1 | R3 (Fa0/0)   |
| P4         | FastEthernet0 | 192.168.4.10 | 255.255.255.0   | 192.168.4.1 | R4 (Fa0/0)   |
| R1         | Fa0/0         | 192.168.1.1  | 255.255.255.0   | N/A         | P1           |
| R1         | Se0/0/0       | 10.0.0.1     | 255.255.255.252 | N/A         | R2 (Se0/0/0) |
| R1         | Se0/0/1       | 10.0.0.5     | 255.255.255.252 | N/A         | R3 (Se0/0/0) |
| R2         | Fa0/0         | 192.168.2.1  | 255.255.255.0   | N/A         | P2           |
| R2         | Se0/0/0       | 10.0.0.2     | 255.255.255.252 | N/A         | R1 (Se0/0/0) |
| R2         | Se0/0/1       | 10.0.0.9     | 255.255.255.252 | N/A         | R3 (Se0/0/1) |
| R3         | Fa0/0         | 192.168.3.1  | 255.255.255.0   | N/A         | P3           |
| R3         | Se0/0/0       | 10.0.0.6     | 255.255.255.252 | N/A         | R1 (Se0/0/1) |
| R3         | Se0/0/1       | 10.0.0.10    | 255.255.255.252 | N/A         | R2 (Se0/0/1) |
| R3         | Se0/1/0       | 10.0.0.13    | 255.255.255.252 | N/A         | R4 (Se0/0/0) |
| R4         | Fa0/0         | 192.168.4.1  | 255.255.255.0   | N/A         | P4           |
| R4         | Se0/0/0       | 10.0.0.14    | 255.255.255.252 | N/A         | R3 (Se0/1/0) |


Конфигурация была взята из лабораторной работы №6.
Маршрут по умолчанию реализовывался для PC3. На маршрутизаторе R3 настроен статический маршрут по умолчанию через интерфейс FastEthernet0/0, сеть 192.168.3.0 исключена из анонсов RIP, после чего маршрут по умолчанию распространён в RIP командой `default-information originate`:

```cisco
R3>enable
R3#configure terminal
R3(config)#ip route 0.0.0.0 0.0.0.0 FastEthernet0/0
R3(config)#router rip
R3(config-router)#no network 192.168.3.0
R3(config-router)#default-information originate
R3(config-router)#end
R3#copy running-config startup-config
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
Gateway of last resort is 10.0.0.6 to network 0.0.0.0

     10.0.0.0/30 is subnetted, 4 subnets
C       10.0.0.0 is directly connected, Serial0/0/0
C       10.0.0.4 is directly connected, Serial0/0/1
R       10.0.0.8 [120/1] via 10.0.0.6, 00:00:12, Serial0/0/1
                 [120/1] via 10.0.0.2, 00:00:10, Serial0/0/0
R       10.0.0.12 [120/1] via 10.0.0.6, 00:00:12, Serial0/0/1
C    192.168.1.0/24 is directly connected, FastEthernet0/0
R    192.168.2.0/24 [120/1] via 10.0.0.2, 00:00:10, Serial0/0/0
R    192.168.4.0/24 [120/2] via 10.0.0.6, 00:00:12, Serial0/0/1
R*   0.0.0.0/0 [120/1] via 10.0.0.6, 00:00:12, Serial0/0/1
```

**R2:**

```text
R2#show ip route
Gateway of last resort is 10.0.0.10 to network 0.0.0.0

     10.0.0.0/30 is subnetted, 4 subnets
C       10.0.0.0 is directly connected, Serial0/0/0
R       10.0.0.4 [120/1] via 10.0.0.10, 00:00:21, Serial0/0/1
                 [120/1] via 10.0.0.1, 00:00:18, Serial0/0/0
C       10.0.0.8 is directly connected, Serial0/0/1
R       10.0.0.12 [120/1] via 10.0.0.10, 00:00:21, Serial0/0/1
R    192.168.1.0/24 [120/1] via 10.0.0.1, 00:00:18, Serial0/0/0
C    192.168.2.0/24 is directly connected, FastEthernet0/0
R    192.168.4.0/24 [120/2] via 10.0.0.10, 00:00:21, Serial0/0/1
R*   0.0.0.0/0 [120/1] via 10.0.0.10, 00:00:21, Serial0/0/1
```

**R3:**

```text
R3#show ip route
Gateway of last resort is 0.0.0.0 to network 0.0.0.0

     10.0.0.0/30 is subnetted, 4 subnets
R       10.0.0.0 [120/1] via 10.0.0.9, 00:00:22, Serial0/0/1
                 [120/1] via 10.0.0.5, 00:00:21, Serial0/0/0
C       10.0.0.4 is directly connected, Serial0/0/0
C       10.0.0.8 is directly connected, Serial0/0/1
C       10.0.0.12 is directly connected, Serial0/1/0
R    192.168.1.0/24 [120/1] via 10.0.0.5, 00:00:21, Serial0/0/0
R    192.168.2.0/24 [120/1] via 10.0.0.9, 00:00:22, Serial0/0/1
C    192.168.3.0/24 is directly connected, FastEthernet0/0
R    192.168.4.0/24 [120/1] via 10.0.0.14, 00:00:23, Serial0/1/0
S*   0.0.0.0/0 is directly connected, FastEthernet0/0
```

**R4:**

```text
R4#show ip route
Gateway of last resort is 10.0.0.13 to network 0.0.0.0

     10.0.0.0/30 is subnetted, 4 subnets
R       10.0.0.0 [120/2] via 10.0.0.13, 00:00:01, Serial0/0/0
R       10.0.0.4 [120/1] via 10.0.0.13, 00:00:01, Serial0/0/0
R       10.0.0.8 [120/1] via 10.0.0.13, 00:00:01, Serial0/0/0
C       10.0.0.12 is directly connected, Serial0/0/0
R    192.168.1.0/24 [120/2] via 10.0.0.13, 00:00:01, Serial0/0/0
R    192.168.2.0/24 [120/2] via 10.0.0.13, 00:00:01, Serial0/0/0
C    192.168.4.0/24 is directly connected, FastEthernet0/0
R*   0.0.0.0/0 [120/1] via 10.0.0.13, 00:00:01, Serial0/0/0
```

### Пинг

**P1 – P3:**

```text
C:\>ping 192.168.3.10

Pinging 192.168.3.10 with 32 bytes of data:

Reply from 192.168.3.10: bytes=32 time=15ms TTL=126
Reply from 192.168.3.10: bytes=32 time=36ms TTL=126
Reply from 192.168.3.10: bytes=32 time=36ms TTL=126
Reply from 192.168.3.10: bytes=32 time=10ms TTL=126

Ping statistics for 192.168.3.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 10ms, Maximum = 36ms, Average = 24ms
```

**P2 – P3:**

```text
C:\>ping 192.168.3.10

Pinging 192.168.3.10 with 32 bytes of data:

Reply from 192.168.3.10: bytes=32 time=1ms TTL=126
Reply from 192.168.3.10: bytes=32 time=9ms TTL=126
Reply from 192.168.3.10: bytes=32 time=1ms TTL=126
Reply from 192.168.3.10: bytes=32 time=9ms TTL=126

Ping statistics for 192.168.3.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 1ms, Maximum = 9ms, Average = 5ms
```

**P4 – P3:**

```text
C:\>ping 192.168.3.10

Pinging 192.168.3.10 with 32 bytes of data:

Reply from 192.168.3.10: bytes=32 time=1ms TTL=126
Reply from 192.168.3.10: bytes=32 time=1ms TTL=126
Reply from 192.168.3.10: bytes=32 time=30ms TTL=126
Reply from 192.168.3.10: bytes=32 time=20ms TTL=126

Ping statistics for 192.168.3.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 1ms, Maximum = 30ms, Average = 13ms
```

## Вывод

В ходе лабораторной работы на маршрутизаторе R3 был настроен статический маршрут по умолчанию `ip route 0.0.0.0 0.0.0.0 FastEthernet0/0` и его распространение по сети с помощью протокола RIP командой `default-information originate`. Сеть 192.168.3.0/24 была исключена из анонсов RIP на R3, поэтому остальные маршрутизаторы узнали маршрут по умолчанию `R* 0.0.0.0/0` через R3. С помощью команд `show ip route` и `ping` подтверждена полная доступность PC3 со всех компьютеров сети: все проверочные пинги прошли без потерь.
