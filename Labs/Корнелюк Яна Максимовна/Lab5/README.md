# Лабораторная работа №5

Студент: Корнелюк Яна Максимовна, ИИ-28

Вариант: 1 

## Схема сети с IP-адресами 

![1](<1.png>)
> *Рисунок 1. Схема сети.*

- R1-R4 - маршрутизаторы, соединенные в кольцо Serial-кабелями.
- PC1 подключен к R1 (Fa0/0), PC2 — к R2 (Fa0/0), PC3 — к R3 (Fa0/0), PC4 — к R4 (Fa0/0).
- Между роутерами использованы Serial-интерфейсы Se0/0/0 и Se0/0/1.

## Таблица IP-адресов

### Таблица сетей

| Сеть | Назначение | Адрес сети | Маска |
| --- | ---- | ---| --- |
| Net1 | PC1 - R1 | 192.168.1.0 | /24 |
| Net2 | R1 - R2 | 192.168.2.0 | /24 |
| Net3 | R2 - PC2 | 192.168.3.0 | /24 |
| Net4 | R2 - R3 | 192.168.4.0 | /24 |
| Net5 | R3 - PC3 | 192.168.5.0 | /24 |
| Net6 | R3 - R4 | 192.168.6.0 | /24 |
| Net7 | R4 - PC4 | 192.168.7.0 | /24 |
| Net8 | R4 - R1 | 192.168.8.0 | /24 |

### Таблица IP-адресов устройств

| Устройство | Интерфейс | IP-адрес | Маска | Шлюз |
| --- | ---- | ---| --- | --- |
| R1 | Fa0/0 (к PC1) | 192.168.1.1 | 255.255.255.0 | N/A |
| R1 | Se0/0/1 (к R2) | 192.168.2.1 | 255.255.255.0 | N/A |
| R1 | Se0/0/0 (к R4) | 192.168.8.1 | 255.255.255.0 | N/A |
| R2 | Fa0/0 (к PC2) | 192.168.3.1 | 255.255.255.0 | N/A |
| R2 | Se0/0/1 (к R1) | 192.168.2.2 | 255.255.255.0 | N/A |
| R2 | Se0/0/0 (к R3) | 192.168.4.1 | 255.255.255.0 | N/A |
| R3 | Fa0/0 (к PC3) | 192.168.5.1 | 255.255.255.0 | N/A |
| R3 | Se0/0/0 (к R2) | 192.168.4.2 | 255.255.255.0 | N/A |
| R3 | Se0/0/1 (к R4) | 192.168.6.1 | 255.255.255.0 | N/A |
| R4 | Fa0/0 (к PC4) | 192.168.7.1 | 255.255.255.0 | N/A |
| R4 | Se0/0/0 (к R1) | 192.168.8.2 | 255.255.255.0 | N/A |
| R4 | Se0/0/1 (к R3) | 192.168.6.2 | 255.255.255.0 | N/A |
| PC1 | - | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC2 | - | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 |
| PC3 | - | 192.168.5.10 | 255.255.255.0 | 192.168.5.1 |
| PC4 | - | 192.168.7.10 | 255.255.255.0 | 192.168.7.1 |


## Ход настройки статистической маршрутизации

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
interface FastEthernet0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit
interface Serial0/0/0
ip address 192.168.8.1 255.255.255.0
clock rate 64000
no shutdown
exit
interface Serial0/0/1
ip address 192.168.2.1 255.255.255.0
clock rate 64000
no shutdown
exit
end

!Настройка R2
enable
configure terminal
hostname R2
interface FastEthernet0/0
ip address 192.168.3.1 255.255.255.0
no shutdown
exit
interface Serial0/0/0
ip address 192.168.4.1 255.255.255.0
no shutdown
exit
interface Serial0/0/1
ip address 192.168.2.2 255.255.255.0
clock rate 64000
no shutdown
exit
end

!Настройка R3
enable
configure terminal
hostname R3
interface FastEthernet0/0
ip address 192.168.5.1 255.255.255.0
no shutdown
exit
interface Serial0/0/0
ip address 192.168.4.2 255.255.255.0
no shutdown
exit
interface Serial0/0/1
ip address 192.168.6.1 255.255.255.0
clock rate 64000
no shutdown
exit
end

!Настройка R4
enable
configure terminal
hostname R4
interface FastEthernet0/0
ip address 192.168.7.1 255.255.255.0
no shutdown
exit
interface Serial0/0/0
ip address 192.168.8.2 255.255.255.0
no shutdown
exit
interface Serial0/0/1
ip address 192.168.6.2 255.255.255.0
clock rate 64000
no shutdown
exit
end
```

### 3. До настройки статики

Проверка конфигурации и активность интерфейсов маршрутизатора R1:

```text
R1#show ip interface brief
```

Проверка информации в таблице маршрутизации R1:

```text
R1#show ip route 
```

![3](<show_r1.png>)
> *Рисунок 3. Проверка правильности начальной конфигурации утройств.*

### 4. Настройка статических маршрутов

R1 (знает напрямую 1, 2, 8 → прописаны маршруты к 3, 4, 5, 6, 7):

```text
R1>enable
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#ip route 192.168.3.0 255.255.255.0 192.168.2.2
R1(config)#ip route 192.168.4.0 255.255.255.0 192.168.2.2
R1(config)#ip route 192.168.5.0 255.255.255.0 192.168.2.2
R1(config)#ip route 192.168.6.0 255.255.255.0 192.168.2.2
R1(config)#ip route 192.168.7.0 255.255.255.0 192.168.8.2
R1(config)#end
```

R2 (знает 2, 3, 4 → прописаны маршруты к 1, 5, 6, 7, 8):

```text
R2>enable 
R2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R2(config)#ip route 192.168.1.0 255.255.255.0 192.168.2.1
R2(config)#ip route 192.168.8.0 255.255.255.0 192.168.2.1
R2(config)#ip route 192.168.5.0 255.255.255.0 192.168.4.2
R2(config)#ip route 192.168.6.0 255.255.255.0 192.168.4.2
R2(config)#ip route 192.168.7.0 255.255.255.0 192.168.4.2
R2(config)#end
```

R3 (знает 4, 5, 6 → прописаны маршруты к 1, 2, 3, 7, 8):

```text
R3>enable
R3#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R3(config)#ip route 192.168.1.0 255.255.255.0 192.168.4.1
R3(config)#ip route 192.168.2.0 255.255.255.0 192.168.4.1
R3(config)#ip route 192.168.3.0 255.255.255.0 192.168.4.1
R3(config)#ip route 192.168.7.0 255.255.255.0 192.168.6.2
R3(config)#ip route 192.168.8.0 255.255.255.0 192.168.6.2
R3(config)#end
```

R4 (знает 6, 7, 8 → прописаны маршруты к 1, 2, 3, 4, 5):

```text
R4>enable 
R4#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R4(config)#ip route 192.168.1.0 255.255.255.0 192.168.8.1
R4(config)#ip route 192.168.2.0 255.255.255.0 192.168.8.1
R4(config)#ip route 192.168.3.0 255.255.255.0 192.168.6.1
R4(config)#ip route 192.168.4.0 255.255.255.0 192.168.6.1
R4(config)#ip route 192.168.5.0 255.255.255.0 192.168.6.1
R4(config)#end
```

![4](<r1_static_route.png>)
> *Рисунок 4. Ввод команд ip route на R1.*

### 5. Таблицы маршрутизации после настройки статики

На каждом роутере выполнена команда show ip route — появились статические маршруты (S) ко всем удалённым сетям.

![5](<show_static.png>)
> *Рисунок 5. Ввод команд ip route на R1 после статики.*

Для R2:

```text
S    192.168.1.0/24 [1/0] via 192.168.2.1
C    192.168.2.0/24 is directly connected, Serial0/0/1
C    192.168.3.0/24 is directly connected, FastEthernet0/0
C    192.168.4.0/24 is directly connected, Serial0/0/0
S    192.168.5.0/24 [1/0] via 192.168.4.2
S    192.168.6.0/24 [1/0] via 192.168.4.2
S    192.168.7.0/24 [1/0] via 192.168.4.2
S    192.168.8.0/24 [1/0] via 192.168.2.1
```

Для R3:

```text
S    192.168.1.0/24 [1/0] via 192.168.4.1
S    192.168.2.0/24 [1/0] via 192.168.4.1
S    192.168.3.0/24 [1/0] via 192.168.4.1
C    192.168.4.0/24 is directly connected, Serial0/0/0
C    192.168.5.0/24 is directly connected, FastEthernet0/0
C    192.168.6.0/24 is directly connected, Serial0/0/1
S    192.168.7.0/24 [1/0] via 192.168.6.2
S    192.168.8.0/24 [1/0] via 192.168.6.2
```

Для R4:

```text
S    192.168.1.0/24 [1/0] via 192.168.8.1
S    192.168.2.0/24 [1/0] via 192.168.8.1
S    192.168.3.0/24 [1/0] via 192.168.6.1
S    192.168.4.0/24 [1/0] via 192.168.6.1
S    192.168.5.0/24 [1/0] via 192.168.6.1
C    192.168.6.0/24 is directly connected, Serial0/0/1
C    192.168.7.0/24 is directly connected, FastEthernet0/0
C    192.168.8.0/24 is directly connected, Serial0/0/0
```

### 6. Проверка и тестирование сети

Ping с PC1 до PC2, PC3 и PC4:

![6](<ping_pc1.png>)
> *Рисунок 6. Ping с PC1.*

Статическая маршрутизация настроена правильно, PC2, PC3, PC4 посылают эхо ответы на эхо-запросы PC1. (`Reply from 192.168.3.10: bytes=32 time=96ms TTL=126`)

На PC1:

```text
PC>tracert 192.168.5.10

Tracing route to 192.168.5.10 over a maximum of 30 hops: 

  1   32 ms     32 ms     32 ms     192.168.1.1
  2   64 ms     48 ms     64 ms     192.168.2.2
  3   82 ms     96 ms     82 ms     192.168.4.2
  4   112 ms    128 ms    127 ms    192.168.5.10

Trace complete.
```

Результат: путь PC1 → R1 (192.168.1.1) → R2 (192.168.2.2) → R3 (192.168.4.2) → PC3 (192.168.5.10).