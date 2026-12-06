# Лабораторная работа. Настройка NAT для IPv4.

## Топология:
![](Top.jpg)

## Таблица адресации:

|   Устройство   | interface    |   IP-адрес        |   Маска подсети  |  
|  ------------  |  ------------|  --------------   | -----------------|
|  R1            |  G0/0/0      |  209.165.200.230  | 255.255.255.248  |
|  R1            |  G0/0/1      |  192.168.1.1      | 255.255.255.0    |
|  R2            |  G0/0/0      |  209.165.200.225  | 255.255.255.248  | 
|  R2            |  Lo1         |  209.165.200.1    | 255.255.255.224  |
|  S1            |  VLAN 1      |  192.168.1.11     | 255.255.255.0    |
|  S2            |  VLAN 1      |  192.168.1.12     | 255.255.255.0    |
|  PC-A          |  NIC         |  192.168.1.2      | 255.255.255.0    | 
|  PC-B          |  NIC         |  192.168.1.3      | 255.255.255.0    |

## Цели:

### Часть 1. Создание сети и настройка основных параметров устройства.

### Часть 2. Настройка и проверка NAT для IPv4.

### Часть 3. Настройка и проверка PAT для IPv4.

### Часть 4. Настройка и проверка статического NAT для IPv4.

## Решение:

### Часть 1. Создание сети и настройка основных параметров устройства.

Шаг 1. Подключите кабели сети согласно приведенной топологии.

Шаг 2. Произведите базовую настройку маршрутизаторов.

```
Router>en
Router#conf t
Router(config)#hostname R1
R1(config)#no ip domain-lookup 
R1(config)#enable secret class
R1(config)#line con 0
R1(config-line)#password cisco
R1(config-line)#login
R1(config-line)#line vty 0 4
R1(config-line)#password cisco
R1(config-line)#login
R1(config-line)#exit
R1(config)#service password-encryption 
R1(config)#banner motd #Authorized Access Only!#
R1(config)#int g0/0/0
R1(config-if)#ip address 209.165.200.230 255.255.255.248
R1(config-if)#no sh
R1(config-if)#int g0/0/1
R1(config-if)#ip address 192.168.1.1 255.255.255.0
R1(config-if)#no sh
R1(config)#ip route 0.0.0.0 0.0.0.0 209.165.200.225
R1#copy run sta
Destination filename [startup-config]? 
Building configuration...
[OK]
```

```
Router>en
Router#conf t
Router(config)#hostname R2
R2(config)#no ip domain-lookup 
R2(config)#enable secret class
R2(config)#line con 0
R2(config-line)#password cisco
R2(config-line)#login
R2(config-line)#line vty 0 4
R2(config-line)#password cisco
R2(config-line)#login
R2(config-line)#exit
R2(config)#service password-encryption 
R2(config)#banner motd #Authorized Access Only!#
R2(config)#int g0/0/0
R2(config-if)#ip address 209.165.200.225 255.255.255.248
R2(config-if)#no sh
R2(config-if)#int lo1
R2(config-if)#ip address 209.165.200.1 255.255.255.224
R2(config-if)#no sh
R2(config)#ip route 0.0.0.0 0.0.0.0 209.165.200.230
R2#copy run sta
Destination filename [startup-config]? 
Building configuration...
[OK]
```
