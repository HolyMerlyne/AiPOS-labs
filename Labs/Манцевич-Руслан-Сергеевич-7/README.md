# Лабораторная работа №7. Настройка маршрута по умолчанию на устройствах Cisco

**Студент:** Манцевич Руслан Сергеевич  
**Вариант:** 7  

---

### 1. Топология

Собрана кольцевая сеть в Cisco Packet Tracer согласно варианту №7 (на базе топологии ЛР №6 с заменой `PC3` на веб-сервер): 4 маршрутизатора (**Cisco 2911**: `Router1` (`R1`), `Router2` (`R2`), `Router3` (`R3`), `Router4` (`R4`)), 3 конечных устройства (`PC1`, `PC2`, `PC4`) и сервер (`Server0` / Web-server).

Связи и типы кабелей (на портах `GigabitEthernet` у Cisco 2911 поддерживается *Auto-MDIX*, поэтому работают как прямые, так и кроссоверные кабели):
* `PC1 (Fa0)` ↔ `R1 (Gig0/0)`, `PC2 (Fa0)` ↔ `R2 (Gig0/0)`, `Server0 (Fa0)` ↔ `R3 (Gig0/0)`, `PC4 (Fa0)` ↔ `R4 (Gig0/0)` — *Copper Cross-Over* (пунктир)
* `R1 (Gig0/1)` ↔ `R2 (Gig0/1)` — *Copper Straight-Through* (сплошная)
* `R2 (Gig0/2)` ↔ `R3 (Gig0/2)` — *Copper Straight-Through* (сплошная)
* `R3 (Gig0/1)` ↔ `R4 (Gig0/1)` — *Copper Cross-Over* (пунктир)
* `R4 (Gig0/2)` ↔ `R1 (Gig0/2)` — *Copper Straight-Through* (сплошная)

![1](topology.png)
> *Рисунок 1. Топология сети в Cisco Packet Tracer (Вариант 7).*

---

### 2. Таблица сетевых адресов

| Устройство | Интерфейс | IP-адрес | Маска подсети | Шлюз по умолчанию |
| :--- | :--- | :--- | :--- | :--- |
| **PC1** | FastEthernet0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| **PC2** | FastEthernet0 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| **Web-server (`Server0`)** | FastEthernet0 | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 |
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

На **Web-server (`Server0`)** включены службы **HTTP** и **DNS** (добавлена A-запись `www.site.ru` → `192.168.3.10`). На клиентских ПК (`PC1`, `PC2`, `PC4`) в настройках IP указан DNS-сервер `192.168.3.10`.

---

### 3. Ход настройки маршрута по умолчанию

На всех маршрутизаторах предварительно настроены интерфейсы и протокол динамической маршрутизации **RIPv2** (`version 2`, `no auto-summary`) по схеме ЛР №6.

#### 3.1. Исключение сети Web-server из RIP на R3

Согласно методике (`lab-6a.pdf`), сеть `192.168.3.0/24` не должна анонсироваться соседям через RIP:

```cisco
R3>enable
R3#configure terminal
R3(config)#router rip
R3(config-router)#no network 192.168.3.0
R3(config-router)#exit
```

#### 3.2. Настройка статического маршрута по умолчанию на R3

На `R3` задаётся статический маршрут по умолчанию (`0.0.0.0 0.0.0.0`), направленный в выходной интерфейс `GigabitEthernet0/0` (к внешнему сегменту с Web-сервером):

```cisco
R3(config)#ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/0
```

#### 3.3. Распространение маршрута по умолчанию через RIP

Чтобы все остальные маршрутизаторы (`R1`, `R2`, `R4`) автоматически получили маршрут по умолчанию от `R3`, в конфигурации RIP на `R3` добавляется команда `default-information originate`:

```cisco
R3(config)#router rip
R3(config-router)#default-information originate
R3(config-router)#exit
R3(config)#exit
R3#copy running-config startup-config
```

#### 3.4. Обновление таблиц маршрутизации

Для ускорения сходимости на маршрутизаторах `R1`, `R2` и `R4` выполнен сброс таблиц маршрутизации и сохранение конфигурации:

```cisco
R1#clear ip route *
R1#copy running-config startup-config
```

---

### 4. Результаты проверки и тестирования

#### 4.1. Проверка таблицы маршрутизации на R3 (`show ip route`)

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
R       10.0.0.0/30 [120/1] via 10.0.0.5, 00:00:12, GigabitEthernet0/2
                    [120/1] via 10.0.0.10, 00:00:15, GigabitEthernet0/1
C       10.0.0.4/30 is directly connected, GigabitEthernet0/2
L       10.0.0.6/32 is directly connected, GigabitEthernet0/2
C       10.0.0.8/30 is directly connected, GigabitEthernet0/1
L       10.0.0.9/32 is directly connected, GigabitEthernet0/1
R       10.0.0.12/30 [120/1] via 10.0.0.10, 00:00:15, GigabitEthernet0/1
R    192.168.1.0/24 [120/2] via 10.0.0.5, 00:00:12, GigabitEthernet0/2
                    [120/2] via 10.0.0.10, 00:00:15, GigabitEthernet0/1
R    192.168.2.0/24 [120/1] via 10.0.0.5, 00:00:12, GigabitEthernet0/2
     192.168.3.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.3.0/24 is directly connected, GigabitEthernet0/0
L       192.168.3.1/32 is directly connected, GigabitEthernet0/0
R    192.168.4.0/24 [120/1] via 10.0.0.10, 00:00:15, GigabitEthernet0/1
S*   0.0.0.0/0 is directly connected, GigabitEthernet0/0
```

#### 4.2. Проверка таблицы маршрутизации на R1 (`show ip route`)

```text
R1#show ip route
Gateway of last resort is 10.0.0.2 to network 0.0.0.0

     10.0.0.0/8 is variably subnetted, 6 subnets, 2 masks
C       10.0.0.0/30 is directly connected, GigabitEthernet0/1
L       10.0.0.1/32 is directly connected, GigabitEthernet0/1
R       10.0.0.4/30 [120/1] via 10.0.0.2, 00:00:29, GigabitEthernet0/1
R       10.0.0.8/30 [120/1] via 10.0.0.13, 00:00:09, GigabitEthernet0/2
C       10.0.0.12/30 is directly connected, GigabitEthernet0/2
L       10.0.0.14/32 is directly connected, GigabitEthernet0/2
     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.1.0/24 is directly connected, GigabitEthernet0/0
L       192.168.1.1/32 is directly connected, GigabitEthernet0/0
R    192.168.2.0/24 [120/1] via 10.0.0.2, 00:00:29, GigabitEthernet0/1
R    192.168.4.0/24 [120/1] via 10.0.0.13, 00:00:09, GigabitEthernet0/2
R*   0.0.0.0/0 [120/2] via 10.0.0.2, 00:00:07, GigabitEthernet0/1
               [120/2] via 10.0.0.13, 00:00:07, GigabitEthernet0/2
```

* В таблице `R1` установлена строка `Gateway of last resort is 10.0.0.2 to network 0.0.0.0` и динамический маршрут по умолчанию `R* 0.0.0.0/0 [120/2]` через `R2` и `R4`.
* Отдельного маршрута к сети `192.168.3.0/24` в таблице нет — доступ к `Web-server` осуществляется именно через маршрут по умолчанию.

#### 4.3. Проверка связности (`ping` с PC1 до Web-server)

```text
C:\>ping 192.168.3.10

Pinging 192.168.3.10 with 32 bytes of data:

Reply from 192.168.3.10: bytes=32 time=1ms TTL=125
Reply from 192.168.3.10: bytes=32 time<1ms TTL=125
Reply from 192.168.3.10: bytes=32 time<1ms TTL=125
Reply from 192.168.3.10: bytes=32 time<1ms TTL=125

Ping statistics for 192.168.3.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 1ms, Average = 0ms
```

#### 4.4. Проверка доступа к веб-серверу через браузер на PC1

В **Web Browser** на `PC1` открыт адрес `http://www.site.ru`. Страница успешно загрузилась, что подтверждает корректную работу DNS и маршрута по умолчанию для прикладного HTTP-трафика:

![2](browser.png)
> *Рисунок 2. Успешная загрузка веб-страницы `http://www.site.ru` с `PC1`.*

---

### 5. Вывод

В ходе лабораторной работы на маршрутизаторе `R3` был настроен статический маршрут по умолчанию (`ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/0`), сеть `192.168.3.0/24` исключена из анонсов RIP, а маршрут по умолчанию автоматически распространён на остальные маршрутизаторы (`R1`, `R2`, `R4`) с помощью команды `default-information originate`.

Таблицы маршрутизации на `R1`, `R2` и `R4` содержат запись `R* 0.0.0.0/0` без явного маршрута к `192.168.3.0/24`. Утилита `ping` (`0% loss`, `TTL=125` — 3 перехода через маршрутизаторы) и открытие сайта `http://www.site.ru` в браузере подтвердили полную работоспособность маршрутизации по умолчанию.
