# Лабораторная работа №7

Тема: НАСТРОЙКА МАРШРУТИЗАЦИИ ПО УМОЛЧАНИЮ НА УСТРОЙСТВАХ CISCO

Студент: Корнелюк Яна Максимовна, ИИ-28

Вариант: 1 

## Схема сети с IP-адресами 

![1](<1.png>)
> *Рисунок 1. Схема сети.*

- R1-R4 - маршрутизаторы, соединенные в кольцо Serial-кабелями.
- PC1 подключен к R1 (Fa0/0), PC2 — к R2 (Fa0/0), PC3 — к R3 (Fa0/0), Sr4 — к R4 (Fa0/0).

## Таблица IP-адресов

### Таблица IP-адресов устройств

| Устройство | Интерфейс | IP-адрес | Маска | Шлюз |
| --- | ---- | ---| --- | --- |
| R1 | Fa0/0 (к PC1) | 192.168.1.1 | 255.255.255.0 | N/A |
| R1 | Se0/0/0 (к R2) | 10.0.0.1 | 255.255.255.252 | N/A |
| R1 | Se0/0/1 (к R3) | 10.0.0.5 | 255.255.255.252 | N/A |
| R1 | Se0/1/0 (к R4) | 10.0.0.9 | 255.255.255.252 | N/A |
| R2 | Fa0/0 (к PC2) | 192.168.2.1 | 255.255.255.0 | N/A |
| R2 | Se0/0/0 (к R1) | 10.0.0.2 | 255.255.255.252 | N/A |
| R3 | Fa0/0 (к PC3) | 192.168.3.1 | 255.255.255.0 | N/A |
| R3 | Se0/0/1 (к R1) | 10.0.0.6 | 255.255.255.252 | N/A |
| R3 | Se0/0/0 (к R4) | 10.0.0.13 | 255.255.255.252 | N/A |
| R4 | Fa0/0 (к PC4) | 192.168.4.1 | 255.255.255.0 | N/A |
| R4 | Se0/0/0 (к R1) | 10.0.0.10 | 255.255.255.252 | N/A |
| R4 | Se0/0/1 (к R3) | 10.0.0.14 | 255.255.255.252 | N/A |
| PC1 | - | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC2 | - | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| Sr3 | - | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 |
| PC4 | - | 192.168.4.10 | 255.255.255.0 | 192.168.4.1 |


## Ход настройки маршрута по протоколу RIP

### 1. Настройка IP-адресов на ПК

Для каждого ПК в Packet Tracer: Desktop → IP Configuration — введены IP, маска и шлюз согласно таблице IP-адресов устройств.

![2](<ip_pc.png>)
> *Рисунок 2. IP-адрес для ПК1.*

### 2. Настройка IP-адресов на маршрутизаторах

```text
!Настройка R1
enable
configure terminal
hostname R1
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
R1(config)#interface Serial0/1/0
R1(config-if)#ip address 10.0.0.9 255.255.255.252
R1(config-if)#clock rate 64000
R1(config-if)#no shutdown
R1(config-if)#exit
end

!Настройка R2
enable
configure terminal
hostname R2
R2(config)#no ip domain-lookup
R2(config)#interface FastEthernet0/0
R2(config-if)#ip address 192.168.2.1 255.255.255.0
R2(config-if)#no shutdown
R2(config-if)#exit
R2(config)#interface Serial0/0/0
R2(config-if)#ip address 10.0.0.2 255.255.255.252
R2(config-if)#clock rate 64000
R2(config-if)#no shutdown
R2(config-if)#exit
end

!Настройка R3
enable
configure terminal
hostname R3
R3(config)#no ip domain-lookup
R3(config)#interface FastEthernet0/0
R3(config-if)#ip address 192.168.3.1 255.255.255.0
R3(config-if)#no shutdown
R3(config-if)#exit
R3(config)#interface Serial0/0/1
R3(config-if)#ip address 10.0.0.6 255.255.255.252
R3(config-if)#clock rate 64000
R3(config-if)#no shutdown
R3(config-if)#exit
R3(config)#interface Serial0/0/0
R3(config-if)#ip address 10.0.0.13 255.255.255.252
R3(config-if)#clock rate 64000
R3(config-if)#no shutdown
R3(config-if)#exit
end

!Настройка R4
enable
configure terminal
hostname R4
R4(config)#no ip domain-lookup
R4(config)#interface FastEthernet0/0
R4(config-if)#ip address 192.168.4.1 255.255.255.0
R4(config-if)#no shutdown
R4(config-if)#exit
R4(config)#interface Serial0/0/1
R4(config-if)#ip address 10.0.0.10 255.255.255.252
R4(config-if)#clock rate 64000
R4(config-if)#no shutdown
R4(config-if)#exit
R4(config)#interface Serial0/0/0
R4(config-if)#ip address 10.0.0.14 255.255.255.252
R4(config-if)#clock rate 64000
R4(config-if)#no shutdown
R4(config-if)#exit
end
```

### 3. Проверка правильности начальной конфигурации устройств (До настройки)

Проверка конфигурации и активность интерфейсов маршрутизатора R1:

```text
R1#show ip interface brief
```

![3](<show_r1.png>)
> *Рисунок 3. Проверка правильности начальной конфигурации утройств.*

### 4. Настройка протокола RIP

R1:

```text
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#router rip
R1(config-router)#network 192.168.1.0
R1(config-router)#network 10.0.0.0
R1(config-router)#exit
R1(config)#end
```

R2:

```text
R2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R2(config)#router rip
R2(config-router)#network 192.168.2.0
R2(config-router)#network 10.0.0.0
R2(config-router)#exit
```

R3:

```text
R3#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R3(config)#router rip
R3(config-router)#network 10.0.0.0
R3(config-router)#exit
R3(config)#end
```
> сеть 192.168.3.0/24 не включается в RIP — это «внешняя» сеть, куда будет идти маршрут по умолчанию.
R4:

```text
R4#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R4(config)#router rip
R4(config-router)#network 192.168.4.0
R4(config-router)#network 10.0.0.0
R4(config-router)#exit
R4(config)#end
```

### 5. Таблицы маршрутизации после настройки протокола RIP

После настройки RIP маршрутизаторы обменялись служебной информацией. Проверка таблицы маршрутизации на R1 командой show ip route показала, что R1 видит все сети схемы:

- Сети с меткой C — напрямую подключенные.
- Сети с меткой R — изученные по протоколу RIP
![4](<show_rip.png>)
> *Рисунок 4. Ввод команд ip route на R1 после настройки протокола.*

Для R2:

```text
     10.0.0.0/30 is subnetted, 4 subnets
C       10.0.0.0 is directly connected, Serial0/0/0
R       10.0.0.4 [120/1] via 10.0.0.1, 00:00:13, Serial0/0/0
R       10.0.0.8 [120/1] via 10.0.0.1, 00:00:13, Serial0/0/0
R       10.0.0.12 [120/2] via 10.0.0.1, 00:00:13, Serial0/0/0
R    192.168.1.0/24 [120/1] via 10.0.0.1, 00:00:13, Serial0/0/0
C    192.168.2.0/24 is directly connected, FastEthernet0/0
R    192.168.4.0/24 [120/2] via 10.0.0.1, 00:00:13, Serial0/0/0
```

Для R3:

```text
     10.0.0.0/30 is subnetted, 4 subnets
R       10.0.0.0 [120/1] via 10.0.0.5, 00:00:13, Serial0/0/1
C       10.0.0.4 is directly connected, Serial0/0/1
R       10.0.0.8 [120/1] via 10.0.0.5, 00:00:13, Serial0/0/1
                 [120/1] via 10.0.0.14, 00:00:19, Serial0/0/0
C       10.0.0.12 is directly connected, Serial0/0/0
R    192.168.1.0/24 [120/1] via 10.0.0.5, 00:00:13, Serial0/0/1
R    192.168.2.0/24 [120/2] via 10.0.0.5, 00:00:13, Serial0/0/1
C    192.168.3.0/24 is directly connected, FastEthernet0/0
R    192.168.4.0/24 [120/1] via 10.0.0.14, 00:00:19, Serial0/0/0
```

Для R4:

```text
     10.0.0.0/30 is subnetted, 4 subnets
R       10.0.0.0 [120/1] via 10.0.0.9, 00:00:07, Serial0/0/1
R       10.0.0.4 [120/1] via 10.0.0.9, 00:00:07, Serial0/0/1
                 [120/1] via 10.0.0.13, 00:00:09, Serial0/0/0
C       10.0.0.8 is directly connected, Serial0/0/1
C       10.0.0.12 is directly connected, Serial0/0/0
R    192.168.1.0/24 [120/1] via 10.0.0.9, 00:00:07, Serial0/0/1
R    192.168.2.0/24 [120/2] via 10.0.0.9, 00:00:07, Serial0/0/1
C    192.168.4.0/24 is directly connected, FastEthernet0/0
```

### 6. Маршрут по умолчанию (только на R3)

**Добавление:**
```text
R3>enable
R3#configure terminal
R3(config)#ip route 0.0.0.0 0.0.0.0 FastEthernet0/0
R3(config)#router rip
R3(config-router)#default-information originate
R3(config-router)#exit
R3(config)#exit
R3#write
```
**Проверка:***

![5](<check.png>)
> *Рисунок 5. Ввод команд ip route на R3 после настройки маршрута по умолчанию.*

Для R1:
```text
R1>show ip route
Codes: C - connected, S - static, I - IGRP, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is 10.0.0.6 to network 0.0.0.0

     10.0.0.0/30 is subnetted, 4 subnets
C       10.0.0.0 is directly connected, Serial0/0/0
C       10.0.0.4 is directly connected, Serial0/0/1
C       10.0.0.8 is directly connected, Serial0/1/0
R       10.0.0.12 [120/1] via 10.0.0.6, 00:00:13, Serial0/0/1
                  [120/1] via 10.0.0.10, 00:00:10, Serial0/1/0
C    192.168.1.0/24 is directly connected, FastEthernet0/0
R    192.168.2.0/24 [120/1] via 10.0.0.2, 00:00:20, Serial0/0/0
R    192.168.4.0/24 [120/1] via 10.0.0.10, 00:00:10, Serial0/1/0
R*   0.0.0.0/0 [120/1] via 10.0.0.6, 00:00:13, Serial0/0/1
```

Для R2:
```text
R2>show ip route
Codes: C - connected, S - static, I - IGRP, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is 10.0.0.1 to network 0.0.0.0

     10.0.0.0/30 is subnetted, 4 subnets
C       10.0.0.0 is directly connected, Serial0/0/0
R       10.0.0.4 [120/1] via 10.0.0.1, 00:00:16, Serial0/0/0
R       10.0.0.8 [120/1] via 10.0.0.1, 00:00:16, Serial0/0/0
R       10.0.0.12 [120/2] via 10.0.0.1, 00:00:16, Serial0/0/0
R    192.168.1.0/24 [120/1] via 10.0.0.1, 00:00:16, Serial0/0/0
C    192.168.2.0/24 is directly connected, FastEthernet0/0
R    192.168.4.0/24 [120/2] via 10.0.0.1, 00:00:16, Serial0/0/0
R*   0.0.0.0/0 [120/2] via 10.0.0.1, 00:00:16, Serial0/0/0
```
Для R4:
```text
R4>show ip route
Codes: C - connected, S - static, I - IGRP, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is 10.0.0.13 to network 0.0.0.0

     10.0.0.0/30 is subnetted, 4 subnets
R       10.0.0.0 [120/1] via 10.0.0.9, 00:00:07, Serial0/0/1
R       10.0.0.4 [120/1] via 10.0.0.9, 00:00:07, Serial0/0/1
                 [120/1] via 10.0.0.13, 00:00:24, Serial0/0/0
C       10.0.0.8 is directly connected, Serial0/0/1
C       10.0.0.12 is directly connected, Serial0/0/0
R    192.168.1.0/24 [120/1] via 10.0.0.9, 00:00:07, Serial0/0/1
R    192.168.2.0/24 [120/2] via 10.0.0.9, 00:00:07, Serial0/0/1
C    192.168.4.0/24 is directly connected, FastEthernet0/0
R*   0.0.0.0/0 [120/1] via 10.0.0.13, 00:00:24, Serial0/0/0
```
![6](<ping.png>)
> *Рисунок 6. Проверка работы через ping.*

### 7. Проверка маршрута по умолчанию (Web Browser)

Заходим на PC1 в эмулятор браузера и вбиваем сайт `www.site.ru` и нажимаем OK.
Сайт загрузился, что говорит о правильной конфигурации устройств.
![7](<browser.png>)
> *Рисунок 6. Проверка работы через browser.*