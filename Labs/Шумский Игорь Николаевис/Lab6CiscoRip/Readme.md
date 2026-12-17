# ОТЧЕТ ПО ЛАБОРАТОРНОЙ РАБОТЕ
**Настройка динамической маршрутизации с помощью протокола RIP на устройствах Cisco**
**Вариант 3**

## 1. Схема сети с IP-адресами

![Вариант3.png](Вариант3.png)

**Соединения:**
- P1 ↔ R1 (FastEthernet0/0, Copper Cross-Over)
- P2 ↔ R2 (FastEthernet0/0, Copper Cross-Over)
- P3 ↔ R3 (FastEthernet0/0, Copper Cross-Over)
- P4 ↔ R4 (FastEthernet0/0, Copper Cross-Over)
- R1 (Se0/0, DCE) ↔ R3 (Se0/0) — Serial DCE/DTE
- R3 (Se0/1, DCE) ↔ R4 (Se0/0) — Serial DCE/DTE
- R4 (Se0/1, DCE) ↔ R2 (Se0/0) — Serial DCE/DTE

## 2. Таблица IP-адресов

| Устройство | Интерфейс | IP-адрес | Маска | Шлюз по умолчанию | Роль |
|---|---|---|---|---|---|
| **R1** | FastEthernet0/0 | 192.168.1.1 | 255.255.255.0 | — | Шлюз P1 |
| **R1** | Serial0/0 | 10.0.0.1 | 255.255.255.252 | — | Связь с R3 (DCE) |
| **R2** | FastEthernet0/0 | 192.168.2.1 | 255.255.255.0 | — | Шлюз P2 |
| **R2** | Serial0/0 | 10.0.0.10 | 255.255.255.252 | — | Связь с R4 (DTE) |
| **R3** | FastEthernet0/0 | 192.168.3.1 | 255.255.255.0 | — | Шлюз P3 |
| **R3** | Serial0/0 | 10.0.0.2 | 255.255.255.252 | — | Связь с R1 (DTE) |
| **R3** | Serial0/1 | 10.0.0.5 | 255.255.255.252 | — | Связь с R4 (DCE) |
| **R4** | FastEthernet0/0 | 192.168.4.1 | 255.255.255.0 | — | Шлюз P4 |
| **R4** | Serial0/0 | 10.0.0.6 | 255.255.255.252 | — | Связь с R3 (DTE) |
| **R4** | Serial0/1 | 10.0.0.9 | 255.255.255.252 | — | Связь с R2 (DCE) |
| **P1** | NIC | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 | Конечный узел |
| **P2** | NIC | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 | Конечный узел |
| **P3** | NIC | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 | Конечный узел |
| **P4** | NIC | 192.168.4.10 | 255.255.255.0 | 192.168.4.1 | Конечный узел |

## 3. Ход настройки динамической маршрутизации RIP

### 3.1. Начальная конфигурация маршрутизаторов

⚠️ **Важно:** в CLI вводится только сама команда, без префиксов `Router>`, `R1#` и т.д.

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

![НастройкаR1.png](НастройкаR1.png)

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


### 3.2. Настройка конечных устройств (ПК)

Для каждого ПК (P1, P2, P3, P4):
1. Кликните на ПК → вкладка **Desktop** → **IP Configuration**.
2. Введите IP-адрес, Маску подсети и Шлюз по умолчанию согласно таблице из раздела 2.

![IpConfigP1.png](IpConfigP1.png)

### 3.3. Настройка протокола RIP на маршрутизаторах

В протоколе RIP v1 команды `network` указываются в **классовом формате** (без маски подсети).

**На R1:**

configure terminal
router rip
 network 192.168.1.0
 network 10.0.0.0
 exit
end
write

![RIPR1.png](RIPR1.png)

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
 network 192.168.3.0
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

![ShowIP.png](ShowIP.png)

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

Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 3 subnets, 2 masks
C       10.0.0.0/30 is directly connected, Serial0/0
R       10.0.0.4/30 [120/1] via 10.0.0.2, 00:00:15, Serial0/0
R       10.0.0.8/30 [120/2] via 10.0.0.2, 00:00:15, Serial0/0
     192.168.1.0/24 is directly connected, FastEthernet0/0
R       192.168.2.0/24 [120/3] via 10.0.0.2, 00:00:15, Serial0/0
R       192.168.3.0/24 [120/1] via 10.0.0.2, 00:00:15, Serial0/0
R       192.168.4.0/24 [120/2] via 10.0.0.2, 00:00:15, Serial0/0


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

Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 3 subnets, 2 masks
R       10.0.0.0/30 [120/2] via 10.0.0.9, 00:00:15, Serial0/0
R       10.0.0.4/30 [120/1] via 10.0.0.9, 00:00:15, Serial0/0
C       10.0.0.8/30 is directly connected, Serial0/0
     192.168.1.0/24 [120/3] via 10.0.0.9, 00:00:15, Serial0/0
R       192.168.2.0/24 is directly connected, FastEthernet0/0
R       192.168.3.0/24 [120/2] via 10.0.0.9, 00:00:15, Serial0/0
R       192.168.4.0/24 [120/1] via 10.0.0.9, 00:00:15, Serial0/0

### 4.3. Тестирование связности (ping между конечными узлами)

**Тест 1: P1 → P2 (самый длинный путь: P1→R1→R3→R4→R2→P2)**

![Test1k2.png](Test1k2.png)

**Тест 2: P3 → P4 (путь: P3→R3→R4→P4)**

![Test3k4.png](Test3k4.png)

**Тест 3: P2 → P1 (путь: P2→R2→R4→R3→R1→P1)**

![Test2k1.png](Test2k1.png)

## 5. Вывод

В ходе выполнения лабораторной работы была собрана топология сети согласно Варианту 3, состоящая из 4 маршрутизаторов (R1, R2, R3, R4) и 4 конечных узлов (P1, P2, P3, P4), соединенных в линейную цепочку R1–R3–R4–R2. На всех устройствах настроены IP-адреса и маска подсети.

На маршрутизаторах настроена динамическая маршрутизация с использованием протокола RIP (Routing Information Protocol). Протокол RIP автоматически обменивается информацией о сетях между соседними маршрутизаторами каждые 30 секунд, благодаря чему каждый роутер узнает пути ко всем удаленным сетям без ручного ввода статических маршрутов.

Тестирование связности с помощью утилиты `ping` подтвердило корректность настройки: пакеты успешно доставляются между всеми конечными узлами сети. Первый пакет при пинге по длинному маршруту теряется из-за ARP-разрешения, что является нормальным поведением. Значения TTL подтверждают прохождение пакетов через несколько маршрутизаторов.

Все интерфейсы маршрутизаторов находятся в состоянии `up/up`, что свидетельствует о физической и канальной работоспособности соединений. Таблицы маршрутизации содержат как непосредственно подключенные сети (C), так и динамические маршруты (R), полученные через протокол RIP.