# Лабораторная работа №5

Студент: Степанюк Артём Сергеевич

### Вариант 9

![[img/task.png]]

## Цель работы

Изучить принципы настройки статической маршрутизации на маршрутизаторах Cisco и обеспечить связность между конечными узлами сети.

## Ход работы

**Собранная схема сети:**

![[img/topology.png]]

| Устройство | Интерфейс | IP-адрес | Маска подсети | Шлюз | Подключение |
| --- | --- | --- | --- | --- | --- |
| P1 | FastEthernet0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 | R1 (Fa0/0) |
| P2 | FastEthernet0 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 | R2 (Fa0/0) |
| P3 | FastEthernet0 | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 | R3 (Fa0/0) |
| P4 | FastEthernet0 | 192.168.4.10 | 255.255.255.0 | 192.168.4.1 | R4 (Fa0/0) |
| R1 | Fa0/0 | 192.168.1.1 | 255.255.255.0 | N/A | P1 |
| R1 | Se0/0/0 | 192.168.14.1 | 255.255.255.0 | N/A | R4 (Se0/0/1) |
| R2 | Fa0/0 | 192.168.2.1 | 255.255.255.0 | N/A | P2 |
| R2 | Se0/0/0 | 192.168.23.2 | 255.255.255.0 | N/A | R3 (Se0/0/1) |
| R3 | Fa0/0 | 192.168.3.1 | 255.255.255.0 | N/A | P3 |
| R3 | Se0/0/1 | 192.168.23.1 | 255.255.255.0 | N/A | R2 (Se0/0/0) |
| R3 | Se0/0/0 | 192.168.34.2 | 255.255.255.0 | N/A | R4 (Se0/0/0) |
| R4 | Fa0/0 | 192.168.4.1 | 255.255.255.0 | N/A | P4 |
| R4 | Se0/0/1 | 192.168.14.2 | 255.255.255.0 | N/A | R1 (Se0/0/0) |
| R4 | Se0/0/0 | 192.168.34.1 | 255.255.255.0 | N/A | R3 (Se0/0/0) |

### Таблица сетевых адресов

| Сеть | Адрес сети   | Маска         | Назначение                     |
| ---- | ------------ | ------------- | ------------------------------ |
| 1    | 192.168.1.0  | 255.255.255.0 | LAN P1 – R1                    |
| 2    | 192.168.2.0  | 255.255.255.0 | LAN P2 – R2                    |
| 3    | 192.168.3.0  | 255.255.255.0 | LAN P3 – R3                    |
| 4    | 192.168.4.0  | 255.255.255.0 | LAN P4 – R4                    |
| 5    | 192.168.14.0 | 255.255.255.0 | Последовательный канал R1 – R4 |
| 6    | 192.168.23.0 | 255.255.255.0 | Последовательный канал R2 – R3 |
| 7    | 192.168.34.0 | 255.255.255.0 | Последовательный канал R3 – R4 |

### Конфигурация конечных устройств (PC)

Конфигурация конечных устройств (PC) проводилась вручную через окно **IP Config**. Маршрутизаторы настраивались через **CLI**.

Пример проверки настроек P1:

```text
C:\>ipconfig

FastEthernet0 Connection:(default port)

   IPv4 Address....................: 192.168.1.10
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: 192.168.1.1
```

### Базовая настройка (пример для R1)

```cisco
R1>enable
R1#configure terminal
R1(config)#hostname R1
R1(config)#no ip domain-lookup
R1(config)#interface FastEthernet0/0
R1(config-if)#ip address 192.168.1.1 255.255.255.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#interface FastEthernet0/1
R1(config-if)#no ip address
R1(config-if)#shutdown
R1(config-if)#exit
R1(config)#interface Serial0/0/0
R1(config-if)#ip address 192.168.14.1 255.255.255.0
R1(config-if)#clock rate 64000
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#end
R1#write memory
```

Для R4 дополнительно настроены последовательные интерфейсы:

```cisco
R4(config)#interface FastEthernet0/1
R4(config-if)#no ip address
R4(config-if)#shutdown
R4(config-if)#exit
R4(config)#interface Serial0/0/1
R4(config-if)#ip address 192.168.14.2 255.255.255.0
R4(config-if)#no shutdown
R4(config-if)#exit
R4(config)#interface Serial0/0/0
R4(config-if)#ip address 192.168.34.1 255.255.255.0
R4(config-if)#clock rate 64000
R4(config-if)#no shutdown
R4(config-if)#exit
```

### Настройка статической маршрутизации

На каждом маршрутизаторе в режиме глобальной конфигурации прописаны статические маршруты ко всем удалённым сетям.

**R1:**

```cisco
ip route 192.168.2.0 255.255.255.0 192.168.14.2
ip route 192.168.3.0 255.255.255.0 192.168.14.2
ip route 192.168.4.0 255.255.255.0 192.168.14.2
ip route 192.168.23.0 255.255.255.0 192.168.14.2
ip route 192.168.34.0 255.255.255.0 192.168.14.2
```

**R2:**

```cisco
ip route 192.168.1.0 255.255.255.0 192.168.23.1
ip route 192.168.3.0 255.255.255.0 192.168.23.1
ip route 192.168.4.0 255.255.255.0 192.168.23.1
ip route 192.168.14.0 255.255.255.0 192.168.23.1
ip route 192.168.34.0 255.255.255.0 192.168.23.1
```

**R3:**

```cisco
ip route 192.168.1.0 255.255.255.0 192.168.34.1
ip route 192.168.2.0 255.255.255.0 192.168.23.2
ip route 192.168.4.0 255.255.255.0 192.168.34.1
ip route 192.168.14.0 255.255.255.0 192.168.34.1
```

**R4:**

```cisco
ip route 192.168.1.0 255.255.255.0 192.168.14.1
ip route 192.168.2.0 255.255.255.0 192.168.34.2
ip route 192.168.3.0 255.255.255.0 192.168.34.2
ip route 192.168.23.0 255.255.255.0 192.168.34.2
```

### Проверка конфигурации

Проверка состояния интерфейсов (пример для R4):

```text
R4#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
FastEthernet0/0        192.168.4.1     YES manual up                    up
FastEthernet0/1        unassigned      YES manual administratively down down
Serial0/0/0            192.168.34.1    YES manual up                    up
Serial0/0/1            192.168.14.2    YES manual up                    up
Vlan1                  unassigned      YES NVRAM  administratively down down
```

Проверка таблиц маршрутизации:

**R1:**

```text
R1#show ip route
Gateway of last resort is not set

C    192.168.1.0/24 is directly connected, FastEthernet0/0
S    192.168.2.0/24 [1/0] via 192.168.14.2
S    192.168.3.0/24 [1/0] via 192.168.14.2
S    192.168.4.0/24 [1/0] via 192.168.14.2
C    192.168.14.0/24 is directly connected, Serial0/0/0
S    192.168.23.0/24 [1/0] via 192.168.14.2
S    192.168.34.0/24 [1/0] via 192.168.14.2
```

**R2:**

```text
R2#show ip route
Gateway of last resort is not set

S    192.168.1.0/24 [1/0] via 192.168.23.1
C    192.168.2.0/24 is directly connected, FastEthernet0/0
S    192.168.3.0/24 [1/0] via 192.168.23.1
S    192.168.4.0/24 [1/0] via 192.168.23.1
S    192.168.14.0/24 [1/0] via 192.168.23.1
C    192.168.23.0/24 is directly connected, Serial0/0/0
S    192.168.34.0/24 [1/0] via 192.168.23.1
```

**R3:**

```text
R3#show ip route
Gateway of last resort is not set

S    192.168.1.0/24 [1/0] via 192.168.34.1
S    192.168.2.0/24 [1/0] via 192.168.23.2
C    192.168.3.0/24 is directly connected, FastEthernet0/0
S    192.168.4.0/24 [1/0] via 192.168.34.1
S    192.168.14.0/24 [1/0] via 192.168.34.1
C    192.168.23.0/24 is directly connected, Serial0/0/1
C    192.168.34.0/24 is directly connected, Serial0/0/0
```

**R4:**

```text
R4#show ip route
Gateway of last resort is not set

S    192.168.1.0/24 [1/0] via 192.168.14.1
S    192.168.2.0/24 [1/0] via 192.168.34.2
S    192.168.3.0/24 [1/0] via 192.168.34.2
C    192.168.4.0/24 is directly connected, FastEthernet0/0
C    192.168.14.0/24 is directly connected, Serial0/0/1
S    192.168.23.0/24 [1/0] via 192.168.34.2
C    192.168.34.0/24 is directly connected, Serial0/0/0
```

### Пинг

**P1 – P2:**

```text
C:\>ping 192.168.2.10

Pinging 192.168.2.10 with 32 bytes of data:

Reply from 192.168.2.10: bytes=32 time=30ms TTL=124
Reply from 192.168.2.10: bytes=32 time=40ms TTL=124
Reply from 192.168.2.10: bytes=32 time=25ms TTL=124
Reply from 192.168.2.10: bytes=32 time=28ms TTL=124

Ping statistics for 192.168.2.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 25ms, Maximum = 40ms, Average = 30ms
```

**P3 – P1:**

```text
C:\>ping 192.168.1.10

Pinging 192.168.1.10 with 32 bytes of data:

Reply from 192.168.1.10: bytes=32 time=28ms TTL=125
Reply from 192.168.1.10: bytes=32 time=7ms TTL=125
Reply from 192.168.1.10: bytes=32 time=10ms TTL=125
Reply from 192.168.1.10: bytes=32 time=2ms TTL=125

Ping statistics for 192.168.1.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 2ms, Maximum = 28ms, Average = 11ms
```

**P2 – P4:**

```text
C:\>ping 192.168.4.10

Pinging 192.168.4.10 with 32 bytes of data:

Reply from 192.168.4.10: bytes=32 time=15ms TTL=125
Reply from 192.168.4.10: bytes=32 time=17ms TTL=125
Reply from 192.168.4.10: bytes=32 time=37ms TTL=125
Reply from 192.168.4.10: bytes=32 time=31ms TTL=125

Ping statistics for 192.168.4.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 15ms, Maximum = 37ms, Average = 25ms
```

## Вывод

В ходе лабораторной работы была собрана сеть из четырёх маршрутизаторов Cisco 1841 и четырёх ПК, настроена IP-адресация и статическая маршрутизация. Все межмаршрутизаторные каналы выполнены последовательными на модулях WIC-2T, на DCE-сторонах R1, R2 и R4 задана тактовая частота 64000. С помощью команд `show ip route` и утилиты `ping` подтверждена полная доступность всех конечных узлов сети: все проверочные пинги прошли без потерь.

