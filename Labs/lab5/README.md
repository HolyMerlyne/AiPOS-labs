# Лабораторная работа №5. Настройка статической маршрутизации на устройствах Cisco

## Цель работы
Изучить принципы статической маршрутизации. Настроить взаимодействие конечных устройств (PC1 и PC2), находящихся в разных сетях, используя два маршрутизатора Cisco. Проверить связность с помощью утилиты `ping` и команды `show ip route`.

## Схема сети и таблица адресов
В ходе работы была собрана топология, состоящая из двух маршрутизаторов (R1, R2) и двух компьютеров (PC0, PC1).
* Сеть 1 (PC0 - R1): 192.168.1.0/24
* Сеть 2 (R1 - R2): 192.168.2.0/24
* Сеть 3 (R2 - PC1): 192.168.3.0/24

| Устройство | Интерфейс | IP-адрес | Маска подсети | Шлюз по умолчанию |
| :--- | :--- | :--- | :--- | :--- |
| **PC0** | FastEthernet0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| **R1** | GigabitEthernet0/0 | 192.168.1.1 | 255.255.255.0 | N/A |
| **R1** | GigabitEthernet0/1 | 192.168.2.1 | 255.255.255.0 | N/A |
| **R2** | GigabitEthernet0/1 | 192.168.2.2 | 255.255.255.0 | N/A |
| **R2** | GigabitEthernet0/0 | 192.168.3.1 | 255.255.255.0 | N/A |
| **PC1** | FastEthernet0 | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 |

## Ход выполнения работы

### 1. Настройка маршрутизатора R1
На интерфейсы были назначены IP-адреса и включено их административное состояние (`no shutdown`).
```text
R1(config)# interface GigabitEthernet0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# interface GigabitEthernet0/1
R1(config-if)# ip address 192.168.2.1 255.255.255.0
R1(config-if)# no shutdown


R2(config)# interface GigabitEthernet0/0
R2(config-if)# ip address 192.168.3.1 255.255.255.0
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# interface GigabitEthernet0/1
R2(config-if)# ip address 192.168.2.2 255.255.255.0
R2(config-if)# no shutdown

Для обеспечения связи между сетями 192.168.1.0 и 192.168.3.0 были прописаны статические маршруты.

На R1 (маршрут до сети PC1 через интерфейс R2):

text
R1(config)# ip route 192.168.3.0 255.255.255.0 192.168.2.2
На R2 (маршрут до сети PC0 через интерфейс R1):

text
R2(config)# ip route 192.168.1.0 255.255.255.0 192.168.2.

Результаты проверки
С устройства PC0 была проверена достижимость устройства PC1 с помощью команды ping.

text
C:\>ping 192.168.3.10
Pinging 192.168.3.10 with 32 bytes of data:
Request timed out.
Request timed out.
Reply from 192.168.3.10: bytes=32 time<1ms TTL=126
Reply from 192.168.3.10: bytes=32 time<1ms TTL=126
Ping statistics for 192.168.3.10:
    Packets: Sent = 4, Received = 2, Lost = 2 (50% loss),
(Первые пакеты теряются из-за процесса ARP при первом обращении).

```markdown
### Топология сети
![Топология](screenshots/topology.png)

### Таблица маршрутизации (show ip route)
![Маршруты](screenshots/show_ip_route.png)

### Проверка связи (ping)
![Ping](screenshots/ping.png)