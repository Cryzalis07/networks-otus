# Лабораторная работа. Настройка протоколов CDP, LLDP и NTP.

## Топология:
![](Top.jpg)

## Таблица адресации:

|   Устройство   | interface    |   IP-адрес        |   Маска подсети  |  Шлюз по умолчанию |
|  ------------  |  ------------|  --------------   | -----------------|  ------------------|
|  R1            |  Loopback1   |  172.16.1.1       | 255.255.255.0    |  -                 |
|  R1            |  G0/0/1      |  10.22.0.1        | 255.255.255.0    |  -                 |  
|  S1            |  SVI VLAN 1  |  10.22.0.2        | 255.255.255.0    |  10.22.0.1         |
|  S2            |  SVI VLAN 1  |  10.22.0.3        | 255.255.255.0    |  10.22.0.1         |

## Задачи:

### Часть 1. Создание сети и настройка основных параметров устройства.

### Часть 2. Обнаружение сетевых ресурсов с помощью протокола CDP.

### Часть 3. Обнаружение сетевых ресурсов с помощью протокола LLDP.

### Часть 4. Настройка и проверка NTP.

## Решение:

### Часть 1. Создание сети и настройка основных параметров устройства.

Шаг 1. Создайте сеть согласно топологии.

Шаг 2. Настройте базовые параметры для маршрутизатора.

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
R1(config)#int g0/0/1
R1(config-if)#ip address 10.22.0.1 255.255.255.0
R1(config-if)#no sh
R1(config)#int lo1
R1(config-if)#ip address 172.16.1.1 255.255.255.0
R1#copy run sta
Destination filename [startup-config]? 
Building configuration...
[OK]
```

Шаг 3. Настройте базовые параметры каждого коммутатора.

```
Switch>en
Switch#conf t
Switch(config)#hostname S1
S1(config)#no ip domain-lookup 
S1(config)#enable secret class
S1(config)#line con 0
S1(config-line)#password cisco
S1(config-line)#login
S1(config-line)#line vty 0 4
S1(config-line)#password cisco
S1(config-line)#login
S1(config-line)#exit
S1(config)#service password-encryption 
S1(config)#banner motd #Authorized Access Only!#
S1(config)#int vlan 1
S1(config-if)#ip address 10.22.0.2 255.255.255.0
S1(config-if)#no sh
S1(config-if)#exit
S1(config)#ip default-gateway 10.22.0.1
S1(config)#exit
S1#copy run sta
Destination filename [startup-config]? 
Building configuration...
[OK]
```

```
Switch>en
Switch#conf t
Switch(config)#hostname S2
S2(config)#no ip domain-lookup 
S2(config)#enable secret class
S2(config)#line con 0
S2(config-line)#password cisco
S2(config-line)#login
S2(config-line)#line vty 0 4
S2(config-line)#password cisco
S2(config-line)#login
S2(config-line)#exit
S2(config)#service password-encryption 
S2(config)#banner motd #Authorized Access Only!#
S2(config)#int vlan 1
S2(config-if)#ip ad
S2(config-if)#ip address 10.22.0.3 255.255.255.0
S2(config-if)#no sh
S2(config-if)#exit
S2(config)#ip default-gateway 10.22.0.1
S2#copy run sta
Destination filename [startup-config]? 
Building configuration...
[OK]
```

