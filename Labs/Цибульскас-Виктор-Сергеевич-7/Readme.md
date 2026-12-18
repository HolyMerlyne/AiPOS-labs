Министерство образования Республики Беларусь
Учреждение образования
«Брестский Государственный технический университет»
Кафедра ИИТ

**Лабораторная работа №7**
По дисциплине «Аппаратное и программное обеспечение сетей»
Тема: «Настройка маршрутизации по умолчанию на устройствах Cisco»

**Выполнил:**
Студент 3 курса
Группы ИИ-28
Цибульскас В.С.

**Проверила:**
Прохорова С.С.

Брест 2026

---

**Цель работы:** Настроить на маршрутизаторе R3 маршрут по умолчанию и распространить его по всей сети. С помощью команд `show` и утилиты `ping` удостовериться, что взаимодействие конечных устройств обеспечено.

**Ход работы:**

**Вариант 2**

**НАЧАЛЬНАЯ ТОПОЛОГИЯ:**

Схема варианта 2 — кольцо из четырёх маршрутизаторов R1–R2–R3–R4, соединённых последовательными (serial) каналами: R1–R2, R2–R3, R3–R4 и R4–R1. К каждому маршрутизатору подключена одна рабочая станция: P1 к R1, P2 к R2, P4 к R4; к R3 подключён узел Web-server (по аналогии с сетью из методички lab-6a.pdf, где сеть 192.168.3.0/24 с веб-сервером не включена в RIP и является внешней сетью, в сторону которой задаётся маршрут по умолчанию). Рабочие станции и сервер подключены кабелем crossover к интерфейсу Gi0/0 своего маршрутизатора. В качестве маршрутизаторов использована модель Cisco 1941 с установленным модулем HWIC-2T (два последовательных порта S0/0/0 и S0/0/1), как и в лабораторных работах №5 и №6.

![Схема сети варианта 2 с адресами](screenshoots/01_topology.png)

*Рисунок 1 — Топология сети варианта 2 с адресами сетей.*

**ТАБЛИЦА ЗАПОЛНЕНИЯ**

| Устройство | Интерфейс | IP-адрес | Маска подсети | Шлюз по умолчанию | Куда подключен |
| :--- | :--- | :--- | :--- | :--- | :--- |
| P1 | FastEthernet0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 | R1 (Gi0/0) |
| P2 | FastEthernet0 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 | R2 (Gi0/0) |
| P4 | FastEthernet0 | 192.168.4.10 | 255.255.255.0 | 192.168.4.1 | R4 (Gi0/0) |
| Web-server | FastEthernet0 | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 | R3 (Gi0/0) |
| R1 | Gi0/0 | 192.168.1.1 | 255.255.255.0 | N/A | P1 |
| R1 | Se0/0/0 | 10.0.0.1 | 255.255.255.252 | N/A | R2 (Se0/0/1) |
| R1 | Se0/0/1 | 10.0.0.14 | 255.255.255.252 | N/A | R4 (Se0/0/0) |
| R2 | Gi0/0 | 192.168.2.1 | 255.255.255.0 | N/A | P2 |
| R2 | Se0/0/0 | 10.0.0.5 | 255.255.255.252 | N/A | R3 (Se0/0/1) |
| R2 | Se0/0/1 | 10.0.0.2 | 255.255.255.252 | N/A | R1 (Se0/0/0) |
| R3 | Gi0/0 | 192.168.3.1 | 255.255.255.0 | N/A | Web-server |
| R3 | Se0/0/0 | 10.0.0.9 | 255.255.255.252 | N/A | R4 (Se0/0/1) |
| R3 | Se0/0/1 | 10.0.0.6 | 255.255.255.252 | N/A | R2 (Se0/0/0) |
| R4 | Gi0/0 | 192.168.4.1 | 255.255.255.0 | N/A | P4 |
| R4 | Se0/0/0 | 10.0.0.13 | 255.255.255.252 | N/A | R1 (Se0/0/1) |
| R4 | Se0/0/1 | 10.0.0.10 | 255.255.255.252 | N/A | R3 (Se0/0/0) |

Локальным сетям выделены подсети /24 (255.255.255.0), межмаршрутизаторным каналам — /30 (255.255.255.252), то есть по два адреса на канал, как в примере из методички lab-6a.pdf.

Конфигурация конечных устройств (PC и Web-server) проводилась вручную через окно IP Config: адреса, маски и шлюзы заданы по таблице. Для всех ПК в качестве DNS-сервера указан 192.168.3.10 (Web-server). На Web-server включена служба HTTP и в службе DNS добавлена A-запись `www.site.ru` → `192.168.3.10`.

![IP-конфигурация P1](screenshoots/02_ip_pc.png)

*Рисунок 2 — IP-конфигурация P1 (Desktop → IP Configuration): статический адрес 192.168.1.10, маска 255.255.255.0, шлюз 192.168.1.1, DNS-сервер 192.168.3.10.*

**Базовая настройка (пример для R1)**

```text
enable
configure terminal

no ip domain-lookup
hostname R1

interface GigabitEthernet0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit

interface Serial0/0/0
ip address 10.0.0.1 255.255.255.252
clock rate 64000
no shutdown
exit

interface Serial0/0/1
ip address 10.0.0.14 255.255.255.252
no shutdown
exit

end
write memory
```

Аналогично настроены остальные маршрутизаторы:

- R2 — Gi0/0 192.168.2.1/24, Se0/0/0 10.0.0.5/30, Se0/0/1 10.0.0.2/30;
- R3 — Gi0/0 192.168.3.1/24, Se0/0/0 10.0.0.9/30, Se0/0/1 10.0.0.6/30;
- R4 — Gi0/0 192.168.4.1/24, Se0/0/0 10.0.0.13/30, Se0/0/1 10.0.0.10/30.

Команда `clock rate 64000` задана на DCE-концах последовательных каналов — интерфейсах Se0/0/0 маршрутизаторов R1–R4 (команда `show controllers serial 0/0/0` на каждом маршрутизаторе показывает `V.35, clock rate 64000`; порты Se0/0/1 являются DTE-концами).

**ПРОВЕРКА КОНФИГУРАЦИИ ИНТЕРФЕЙСОВ:**

`show ip interface brief`:

```text
R1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     192.168.1.1     YES manual up                    up
GigabitEthernet0/1     unassigned      YES NVRAM  administratively down down
Serial0/0/0            10.0.0.1        YES manual up                    up
Serial0/0/1            10.0.0.14       YES manual up                    up
Vlan1                  unassigned      YES NVRAM  administratively down down
```

```text
R2#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     192.168.2.1     YES manual up                    up
GigabitEthernet0/1     unassigned      YES NVRAM  administratively down down
Serial0/0/0            10.0.0.5        YES manual up                    up
Serial0/0/1            10.0.0.2        YES manual up                    up
Vlan1                  unassigned      YES NVRAM  administratively down down
```

```text
R3#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     192.168.3.1     YES manual up                    up
GigabitEthernet0/1     unassigned      YES NVRAM  administratively down down
Serial0/0/0            10.0.0.9        YES manual up                    up
Serial0/0/1            10.0.0.6        YES manual up                    up
Vlan1                  unassigned      YES NVRAM  administratively down down
```

```text
R4#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     192.168.4.1     YES manual up                    up
GigabitEthernet0/1     unassigned      YES NVRAM  administratively down down
Serial0/0/0            10.0.0.13       YES manual up                    up
Serial0/0/1            10.0.0.10       YES manual up                    up
Vlan1                  unassigned      YES NVRAM  administratively down down
```

Все адреса соответствуют таблице сетевых адресов, интерфейсы находятся в состоянии up/up.

![show ip interface brief на R1](screenshoots/03_show_interface_brief_r1.png)

*Рисунок 3 — Результат команды `show ip interface brief` на R1 (окно CLI Packet Tracer).*

**Настройка протокола RIP**

Для R1:

```text
R1(config)#router rip
R1(config-router)#network 192.168.1.0
R1(config-router)#network 10.0.0.0
R1(config-router)#exit
```

Для R2:

```text
R2(config)#router rip
R2(config-router)#network 192.168.2.0
R2(config-router)#network 10.0.0.0
R2(config-router)#exit
```

Для R3:

```text
R3(config)#router rip
R3(config-router)#network 10.0.0.0
R3(config-router)#exit
```

Для R4:

```text
R4(config)#router rip
R4(config-router)#network 192.168.4.0
R4(config-router)#network 10.0.0.0
R4(config-router)#exit
```

Командой `network` перечисляются только непосредственно подключённые к маршрутизатору сети. На R3 сеть 192.168.3.0/24 намеренно не включена в RIP: это «внешняя» сеть с веб-сервером, в сторону которой будет направлен маршрут по умолчанию. Сеть 10.0.0.0 является общей для всех последовательных каналов, поэтому указывается на каждом маршрутизаторе.

**Таблицы маршрутизации после настройки RIP (до настройки маршрута по умолчанию)**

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
C       10.0.0.0/30 is directly connected, Serial0/0/0
L       10.0.0.1/32 is directly connected, Serial0/0/0
R       10.0.0.4/30 [120/1] via 10.0.0.2, 00:00:06, Serial0/0/0
R       10.0.0.8/30 [120/1] via 10.0.0.13, 00:00:06, Serial0/0/1
C       10.0.0.12/30 is directly connected, Serial0/0/1
L       10.0.0.14/32 is directly connected, Serial0/0/1
     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.1.0/24 is directly connected, GigabitEthernet0/0
L       192.168.1.1/32 is directly connected, GigabitEthernet0/0
R    192.168.2.0/24 [120/1] via 10.0.0.2, 00:00:06, Serial0/0/0
R    192.168.4.0/24 [120/1] via 10.0.0.13, 00:00:06, Serial0/0/1
```

```text
R2#show ip route
Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 6 subnets, 2 masks
C       10.0.0.0/30 is directly connected, Serial0/0/1
L       10.0.0.2/32 is directly connected, Serial0/0/1
C       10.0.0.4/30 is directly connected, Serial0/0/0
L       10.0.0.5/32 is directly connected, Serial0/0/0
R       10.0.0.8/30 [120/1] via 10.0.0.6, 00:00:07, Serial0/0/0
R       10.0.0.12/30 [120/1] via 10.0.0.1, 00:00:07, Serial0/0/1
R    192.168.1.0/24 [120/1] via 10.0.0.1, 00:00:07, Serial0/0/1
     192.168.2.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.2.0/24 is directly connected, GigabitEthernet0/0
L       192.168.2.1/32 is directly connected, GigabitEthernet0/0
R    192.168.4.0/24 [120/2] via 10.0.0.6, 00:00:07, Serial0/0/0
                    [120/2] via 10.0.0.1, 00:00:07, Serial0/0/1
```

```text
R3#show ip route
Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 6 subnets, 2 masks
R       10.0.0.0/30 [120/1] via 10.0.0.5, 00:00:06, Serial0/0/1
C       10.0.0.4/30 is directly connected, Serial0/0/1
L       10.0.0.6/32 is directly connected, Serial0/0/1
C       10.0.0.8/30 is directly connected, Serial0/0/0
L       10.0.0.9/32 is directly connected, Serial0/0/0
R       10.0.0.12/30 [120/1] via 10.0.0.10, 00:00:06, Serial0/0/0
R    192.168.1.0/24 [120/2] via 10.0.0.5, 00:00:06, Serial0/0/1
                    [120/2] via 10.0.0.10, 00:00:06, Serial0/0/0
R    192.168.2.0/24 [120/1] via 10.0.0.5, 00:00:06, Serial0/0/1
     192.168.3.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.3.0/24 is directly connected, GigabitEthernet0/0
L       192.168.3.1/32 is directly connected, GigabitEthernet0/0
R    192.168.4.0/24 [120/1] via 10.0.0.10, 00:00:06, Serial0/0/0
```

```text
R4#show ip route
Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 6 subnets, 2 masks
R       10.0.0.0/30 [120/1] via 10.0.0.14, 00:00:07, Serial0/0/0
R       10.0.0.4/30 [120/1] via 10.0.0.9, 00:00:07, Serial0/0/1
C       10.0.0.8/30 is directly connected, Serial0/0/1
L       10.0.0.10/32 is directly connected, Serial0/0/1
C       10.0.0.12/30 is directly connected, Serial0/0/0
L       10.0.0.13/32 is directly connected, Serial0/0/0
R    192.168.1.0/24 [120/1] via 10.0.0.14, 00:00:07, Serial0/0/0
R    192.168.2.0/24 [120/2] via 10.0.0.9, 00:00:07, Serial0/0/1
                    [120/2] via 10.0.0.14, 00:00:07, Serial0/0/0
     192.168.4.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.4.0/24 is directly connected, GigabitEthernet0/0
L       192.168.4.1/32 is directly connected, GigabitEthernet0/0
```

Маршрутизаторы обменялись маршрутной информацией по протоколу RIP: R1, R2 и R4 получили маршруты ко всем сетям остальных маршрутизаторов и к межмаршрутизаторным подсетям 10.0.0.0/30–10.0.0.12/30. Сети 192.168.3.0/24 в таблицах R1, R2 и R4 нет — она не включена в RIP и доступна только самому R3 как непосредственно подключённая. Установлено `Gateway of last resort is not set`.

**КОНФИГУРАЦИЯ МАРШРУТА ПО УМОЛЧАНИЮ (на R3)**

```text
R3>enable
R3#configure terminal
R3(config)#ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/0
R3(config)#end
```

`show ip route` на R3:

```text
R3#show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is 0.0.0.0 to network 0.0.0.0

     10.0.0.0/8 is variably subnetted, 6 subnets, 2 masks
R       10.0.0.0/30 [120/1] via 10.0.0.5, 00:00:13, Serial0/0/1
C       10.0.0.4/30 is directly connected, Serial0/0/1
L       10.0.0.6/32 is directly connected, Serial0/0/1
C       10.0.0.8/30 is directly connected, Serial0/0/0
L       10.0.0.9/32 is directly connected, Serial0/0/0
R       10.0.0.12/30 [120/1] via 10.0.0.10, 00:00:13, Serial0/0/0
R    192.168.1.0/24 [120/2] via 10.0.0.5, 00:00:13, Serial0/0/1
                    [120/2] via 10.0.0.10, 00:00:13, Serial0/0/0
R    192.168.2.0/24 [120/1] via 10.0.0.5, 00:00:13, Serial0/0/1
     192.168.3.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.3.0/24 is directly connected, GigabitEthernet0/0
L       192.168.3.1/32 is directly connected, GigabitEthernet0/0
R    192.168.4.0/24 [120/1] via 10.0.0.10, 00:00:13, Serial0/0/0
S*   0.0.0.0/0 is directly connected, GigabitEthernet0/0
```

В таблице маршрутизации R3 появился маршрут по умолчанию `S* 0.0.0.0/0 is directly connected, GigabitEthernet0/0`, а строка `Gateway of last resort is 0.0.0.0 to network 0.0.0.0` подтверждает, что он стал шлюзом последней надежды. Маршрут направлен на интерфейс Gi0/0 — в сторону сети 192.168.3.0/24 с веб-сервером. (При задании маршрута на интерфейс IOS выводит предупреждение `%Default route without gateway, if not a point-to-point interface, may impact performance`, что для данной лабораторной работы допустимо — маршрут всё равно устанавливается в таблицу.)

![show ip route на R3 с маршрутом по умолчанию](screenshoots/04_show_ip_route_r3.png)

*Рисунок 4 — Таблица маршрутизации R3 после настройки маршрута по умолчанию: `S* 0.0.0.0/0 is directly connected, GigabitEthernet0/0`.*

**РАСПРОСТРАНЕНИЕ МАРШРУТА ПО УМОЛЧАНИЮ ПО СЕТИ**

```text
R3#configure terminal
R3(config)#router rip
R3(config-router)#default-information originate
R3(config-router)#exit
R3(config)#end
R3#write memory
```

После распространения маршрута по умолчанию проверим таблицы маршрутизации R1, R2 и R4:

```text
R1#show ip route
Gateway of last resort is 10.0.0.2 to network 0.0.0.0

     10.0.0.0/8 is variably subnetted, 6 subnets, 2 masks
C       10.0.0.0/30 is directly connected, Serial0/0/0
L       10.0.0.1/32 is directly connected, Serial0/0/0
R       10.0.0.4/30 [120/1] via 10.0.0.2, 00:00:18, Serial0/0/0
R       10.0.0.8/30 [120/1] via 10.0.0.13, 00:00:18, Serial0/0/1
C       10.0.0.12/30 is directly connected, Serial0/0/1
L       10.0.0.14/32 is directly connected, Serial0/0/1
     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.1.0/24 is directly connected, GigabitEthernet0/0
L       192.168.1.1/32 is directly connected, GigabitEthernet0/0
R    192.168.2.0/24 [120/1] via 10.0.0.2, 00:00:18, Serial0/0/0
R    192.168.4.0/24 [120/1] via 10.0.0.13, 00:00:18, Serial0/0/1
R*   0.0.0.0/0 [120/2] via 10.0.0.2, 00:00:18, Serial0/0/0
               [120/2] via 10.0.0.13, 00:00:18, Serial0/0/1
```

![show ip route на R1 после распространения маршрута по умолчанию](screenshoots/05_show_ip_route_r1.png)

*Рисунок 5 — Таблица маршрутизации R1 после распространения маршрута по умолчанию: маршрут `R* 0.0.0.0/0` получен по RIP через 10.0.0.2 и 10.0.0.13.*

```text
R2#show ip route
Gateway of last resort is 10.0.0.6 to network 0.0.0.0

     10.0.0.0/8 is variably subnetted, 6 subnets, 2 masks
C       10.0.0.0/30 is directly connected, Serial0/0/1
L       10.0.0.2/32 is directly connected, Serial0/0/1
C       10.0.0.4/30 is directly connected, Serial0/0/0
L       10.0.0.5/32 is directly connected, Serial0/0/0
R       10.0.0.8/30 [120/1] via 10.0.0.6, 00:00:19, Serial0/0/0
R       10.0.0.12/30 [120/1] via 10.0.0.1, 00:00:19, Serial0/0/1
R    192.168.1.0/24 [120/1] via 10.0.0.1, 00:00:19, Serial0/0/1
     192.168.2.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.2.0/24 is directly connected, GigabitEthernet0/0
L       192.168.2.1/32 is directly connected, GigabitEthernet0/0
R    192.168.4.0/24 [120/2] via 10.0.0.6, 00:00:19, Serial0/0/0
                    [120/2] via 10.0.0.1, 00:00:19, Serial0/0/1
R*   0.0.0.0/0 [120/1] via 10.0.0.6, 00:00:19, Serial0/0/0
```

```text
R4#show ip route
Gateway of last resort is 10.0.0.9 to network 0.0.0.0

     10.0.0.0/8 is variably subnetted, 6 subnets, 2 masks
R       10.0.0.0/30 [120/1] via 10.0.0.14, 00:00:19, Serial0/0/0
R       10.0.0.4/30 [120/1] via 10.0.0.9, 00:00:19, Serial0/0/1
C       10.0.0.8/30 is directly connected, Serial0/0/1
L       10.0.0.10/32 is directly connected, Serial0/0/1
C       10.0.0.12/30 is directly connected, Serial0/0/0
L       10.0.0.13/32 is directly connected, Serial0/0/0
R    192.168.1.0/24 [120/1] via 10.0.0.14, 00:00:19, Serial0/0/0
R    192.168.2.0/24 [120/2] via 10.0.0.9, 00:00:19, Serial0/0/1
                    [120/2] via 10.0.0.14, 00:00:19, Serial0/0/0
     192.168.4.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.4.0/24 is directly connected, GigabitEthernet0/0
L       192.168.4.1/32 is directly connected, GigabitEthernet0/0
R*   0.0.0.0/0 [120/1] via 10.0.0.9, 00:00:19, Serial0/0/1
```

Команда `default-information originate` на R3 позволила распространить маршрут по умолчанию по всему кольцу: в таблицах маршрутизации R1, R2 и R4 появился маршрут `R* 0.0.0.0/0`, полученный по протоколу RIP (административное расстояние 120). У R2 и R4 метрика равна 1 (они непосредственно соединены с R3), у R1 — 2 (кратчайший путь до R3 через два транзитных маршрутизатора); R1 получил два равных маршрута — через R2 (10.0.0.2) и через R4 (10.0.0.13). Строки `Gateway of last resort` на R1, R2 и R4 теперь указывают на соседний маршрутизатор, через который передаётся трафик к сетям, отсутствующим в таблице маршрутизации (в том числе к сети веб-сервера 192.168.3.0/24).

**ПРОВЕРКА КОНФИГУРАЦИИ И ТЕСТИРОВАНИЕ СЕТИ:**

P1 – P4 (через кольцо R1–R4):

```text
C:\>ping 192.168.4.10
Pinging 192.168.4.10 with 32 bytes of data:

Reply from 192.168.4.10: bytes=32 time=23ms TTL=126
Reply from 192.168.4.10: bytes=32 time=18ms TTL=126
Reply from 192.168.4.10: bytes=32 time=26ms TTL=126
Reply from 192.168.4.10: bytes=32 time=18ms TTL=126

Ping statistics for 192.168.4.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 18ms, Maximum = 26ms, Average = 21ms
```

P4 – P1 (обратное направление):

```text
C:\>ping 192.168.1.10
Pinging 192.168.1.10 with 32 bytes of data:

Reply from 192.168.1.10: bytes=32 time=14ms TTL=126
Reply from 192.168.1.10: bytes=32 time=24ms TTL=126
Reply from 192.168.1.10: bytes=32 time=13ms TTL=126
Reply from 192.168.1.10: bytes=32 time=13ms TTL=126

Ping statistics for 192.168.1.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 13ms, Maximum = 24ms, Average = 16ms
```

P1 – P2 (через R1 и R2):

```text
C:\>ping 192.168.2.10
Pinging 192.168.2.10 with 32 bytes of data:

Reply from 192.168.2.10: bytes=32 time=13ms TTL=126
Reply from 192.168.2.10: bytes=32 time=2ms TTL=126
Reply from 192.168.2.10: bytes=32 time=25ms TTL=126
Reply from 192.168.2.10: bytes=32 time=25ms TTL=126

Ping statistics for 192.168.2.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 2ms, Maximum = 25ms, Average = 16ms
```

**Проверка маршрута по умолчанию (ping до Web-server 192.168.3.10):**

P1 – Web-server (сеть 192.168.3.0/24 не в RIP, трафик идёт по маршруту по умолчанию):

```text
C:\>ping 192.168.3.10
Pinging 192.168.3.10 with 32 bytes of data:

Reply from 192.168.3.10: bytes=32 time=27ms TTL=125
Reply from 192.168.3.10: bytes=32 time=29ms TTL=125
Reply from 192.168.3.10: bytes=32 time=29ms TTL=125
Reply from 192.168.3.10: bytes=32 time=36ms TTL=125

Ping statistics for 192.168.3.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 27ms, Maximum = 36ms, Average = 30ms
```

![ping с P1 до Web-server](screenshoots/06_ping.png)

*Рисунок 6 — Проверка маршрута по умолчанию: команда `ping 192.168.3.10` на P1 (окно Command Prompt Packet Tracer), потерь 0 %.*

P2 – Web-server:

```text
C:\>ping 192.168.3.10
Pinging 192.168.3.10 with 32 bytes of data:

Reply from 192.168.3.10: bytes=32 time=13ms TTL=126
Reply from 192.168.3.10: bytes=32 time=21ms TTL=126
Reply from 192.168.3.10: bytes=32 time=22ms TTL=126
Reply from 192.168.3.10: bytes=32 time=11ms TTL=126

Ping statistics for 192.168.3.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 11ms, Maximum = 22ms, Average = 16ms
```

P4 – Web-server:

```text
C:\>ping 192.168.3.10
Pinging 192.168.3.10 with 32 bytes of data:

Reply from 192.168.3.10: bytes=32 time=22ms TTL=126
Reply from 192.168.3.10: bytes=32 time=18ms TTL=126
Reply from 192.168.3.10: bytes=32 time=23ms TTL=126
Reply from 192.168.3.10: bytes=32 time=15ms TTL=126

Ping statistics for 192.168.3.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 15ms, Maximum = 23ms, Average = 19ms
```

P2 – P4 (через три маршрутизатора):

```text
C:\>ping 192.168.4.10
Pinging 192.168.4.10 with 32 bytes of data:

Reply from 192.168.4.10: bytes=32 time=35ms TTL=125
Reply from 192.168.4.10: bytes=32 time=31ms TTL=125
Reply from 192.168.4.10: bytes=32 time=43ms TTL=125
Reply from 192.168.4.10: bytes=32 time=30ms TTL=125

Ping statistics for 192.168.4.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 30ms, Maximum = 43ms, Average = 34ms
```

Все узлы доступны как в прямом, так и в обратном направлении, потери 0 %. Значения TTL (126 при двух транзитных маршрутизаторах и 125 при трёх) соответствуют числу пройденных маршрутизаторов. Доступ к узлу Web-server (192.168.3.10), сеть которого не анонсируется по RIP, осуществляется благодаря распространённому маршруту по умолчанию.

**Проверка веб-доступа (Web Browser):**

На PC1 выполняем разрешение имени и открываем сайт `www.site.ru`:

```text
C:\>nslookup www.site.ru
Server: [192.168.3.10]
Address:  192.168.3.10

Non-authoritative answer:
Name:   www.site.ru
Address:   192.168.3.10
```

В эмуляторе браузера на P1 (Desktop → Web Browser) вводим адрес `www.site.ru` и нажимаем Go. Страница загружена, сервер Web-server отдал стартовую страницу «Cisco Packet Tracer — Welcome to Cisco Packet Tracer. Opening doors to new opportunities. Mind Wide Open.». Это подтверждает, что маршрут по умолчанию на R3 настроен и распространён по сети правильно: P1, не имеющий сети 192.168.3.0/24 в таблице RIP, обращается к DNS- и HTTP-сервисам на узле 192.168.3.10 через шлюз последней надежды.

![Web Browser на P1: загружен www.site.ru](screenshoots/07_browser.png)

*Рисунок 7 — Проверка доступа к сайту `www.site.ru` в Web Browser на P1: страница с Web-server (192.168.3.10) загружена.*

Конфигурации сохранены на всех устройствах командой `write memory` (`copy running-config startup-config`). Итоговая проверка топологии в Packet Tracer (`pt_health_check`) — `Healthy topology`: нет упавших каналов, портов без адреса и дублирующихся IP-адресов.

**Вывод:** В ходе лабораторной работы была собрана сеть из четырёх маршрутизаторов Cisco 1941 по варианту 2 (кольцо R1–R2–R3–R4 с рабочими станциями P1, P2, P4 и веб-сервером Web-server на R3), настроена IP-адресация интерфейсов по таблице сетевых адресов и динамическая маршрутизация по протоколу RIP; сеть 192.168.3.0/24 с веб-сервером в RIP не включалась и является внешней. На маршрутизаторе R3 настроен статический маршрут по умолчанию `ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/0`, который сразу появился в таблице маршрутизации R3 как `S* 0.0.0.0/0` (Gateway of last resort is 0.0.0.0 to network 0.0.0.0), и выполненная в процессе RIP команда `default-information originate` распространила этот маршрут по всей сети. Команды `show ip interface brief` и `show ip route` подтвердили корректность адресации, активность всех интерфейсов, обмен маршрутной информацией по RIP и появление в таблицах R1, R2 и R4 маршрута по умолчанию `R* 0.0.0.0/0` через соседний маршрутизатор. Утилита `ping` подтвердила связность всех конечных устройств в обоих направлениях без потерь, а открытие сайта `www.site.ru` в браузере на PC1 — доступность сети веб-сервера 192.168.3.0/24 через маршрут по умолчанию.
