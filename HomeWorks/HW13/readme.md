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
S1(config)#int ra f0/2-4, f0/6-24, g0/1-2
S1(config-if-range)#sh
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
S2(config)#int ra f0/2-24, g0/1-2
S2(config-if-range)#sh
S1(config)#exit
S2#copy run sta
Destination filename [startup-config]? 
Building configuration...
[OK]
```

### Часть 2. Обнаружение сетевых ресурсов с помощью протокола CDP.

a.	На R1 используйте соответствующую команду show cdp, чтобы определить, сколько интерфейсов включено CDP, сколько из них включено и сколько отключено.

```
R1#show cdp interface 
Vlan1 is administratively down, line protocol is down
  Sending CDP packets every 60 seconds
  Holdtime is 180 seconds
GigabitEthernet0/0/0 is administratively down, line protocol is down
  Sending CDP packets every 60 seconds
  Holdtime is 180 seconds
GigabitEthernet0/0/1 is up, line protocol is up
  Sending CDP packets every 60 seconds
  Holdtime is 180 seconds
GigabitEthernet0/0/2 is administratively down, line protocol is down
  Sending CDP packets every 60 seconds
  Holdtime is 180 seconds
```

Сколько интерфейсов участвует в объявлениях CDP? Какие из них активны?

b.	На R1 используйте соответствующую команду show cdp, чтобы определить версию IOS, используемую на S1.

```
R1#sh cdp entry S1

Device ID: S1
Entry address(es): 
Platform: cisco 2960, Capabilities: Switch
Interface: GigabitEthernet0/0/1, Port ID (outgoing port): FastEthernet0/5
Holdtime: 134

Version :
Cisco IOS Software, C2960 Software (C2960-LANBASEK9-M), Version 15.0(2)SE4, RELEASE SOFTWARE (fc1)
Technical Support: http://www.cisco.com/techsupport
Copyright (c) 1986-2013 by Cisco Systems, Inc.
Compiled Wed 26-Jun-13 02:49 by mnguyen

advertisement version: 2
Duplex: full
```

Какая версия IOS используется на  S1? - Version 15.0(2)SE4.

c.	На S1 используйте соответствующую команду show cdp, чтобы определить, сколько пакетов CDP было выданных.

В CPT команду show cdp traffic не поддерживается.

d.	Настройте SVI для VLAN 1 на S1 и S2, используя IP-адреса, указанные в таблице адресации выше. Настройте шлюз по умолчанию для каждого коммутатора на основе таблицы адресов.

```
S1#en
S1#conf t
S1(config)#int vlan 1
S1(config-if)#ip address 10.22.0.2 255.255.255.0
S1(config-if)#no sh
S1(config-if)#exit
S1(config)#ip default-gateway 10.22.0.1
S1(config)#exitt
S1#copy run sta
Destination filename [startup-config]? 
Building configuration...
[OK]
```

```
S2#en
S2#conf t
S2(config)#int vlan 1
S2(config-if)#ip address 10.22.0.3 255.255.255.0
S2(config-if)#no sh
S2(config-if)#exit
S2(config)#ip default-gateway 10.22.0.1
S2(config)#exit
S2#copy run sta
Destination filename [startup-config]? 
Building configuration...
[OK]
```

e.	На R1 выполните команду show cdp entry S1 . 

```
R1#show cdp entry S1

Device ID: S1
Entry address(es): 
  IP address : 10.22.0.2
Platform: cisco 2960, Capabilities: Switch
Interface: GigabitEthernet0/0/1, Port ID (outgoing port): FastEthernet0/5
Holdtime: 165

Version :
Cisco IOS Software, C2960 Software (C2960-LANBASEK9-M), Version 15.0(2)SE4, RELEASE SOFTWARE (fc1)
Technical Support: http://www.cisco.com/techsupport
Copyright (c) 1986-2013 by Cisco Systems, Inc.
Compiled Wed 26-Jun-13 02:49 by mnguyen

advertisement version: 2
Duplex: full
```

Какие дополнительные сведения доступны теперь? - Добавился ip-адрес S1 коммутатора.

f.	Отключить CDP глобально на всех устройствах.

В режиме глобальной конфигурации выполним команду "no cdp run" на каждом устройстве. 

### Часть 3. Обнаружение сетевых ресурсов с помощью протокола LLDP.

a.	Введите соответствующую команду lldp, чтобы включить LLDP на всех устройствах в топологии.

Введем команду "lldp run" в режиме глобальной конфигурации на каждом устройстве.

b.	На S1 выполните соответствующую команду lldp, чтобы предоставить подробную информацию о S2. 

```
S1#sh lldp neighbors detail 
------------------------------------------------
Chassis id: 0010.1101.1701
Port id: Fa0/1
Port Description: FastEthernet0/1
System Name: S2
System Description:
Cisco IOS Software, C2960 Software (C2960-LANBASEK9-M), Version 15.0(2)SE4, RELEASE SOFTWARE (fc1)
Technical Support: http://www.cisco.com/techsupport
Copyright (c) 1986-2013 by Cisco Systems, Inc.
Compiled Wed 26-Jun-13 02:49 by mnguyen
Time remaining: 90 seconds
System Capabilities: B
Enabled Capabilities: B
Management Addresses - not advertised
Auto Negotiation - supported, enabled
Physical media capabilities:
    100baseT(FD)
    100baseT(HD)
    1000baseT(HD)
Media Attachment Unit type: 10
Vlan ID: 1
------------------------------------------------
Chassis id: 00D0.BC3D.B502
Port id: Gig0/0/1
Port Description: GigabitEthernet0/0/1
System Name: R1
System Description:
Cisco IOS XE Software, Version 03.13.04.S - Extended Support Release
Cisco IOS Software, ISR Software (X86_64_LINUX_IOSD-UNIVERSALK9-M), Version 15.5(3)S5, RELEASE SOFTWARE (fc2)
Technical Support: http://www.cisco.com/techsupport
Copyright (c) 1986-2017 by Cisco Systems, Inc.
Compiled Mon 05-Oct-15 11:24 by mcpre
Time remaining: 90 seconds
System Capabilities: R
Enabled Capabilities: R
Management Addresses - not advertised
Auto Negotiation - supported, enabled
Physical media capabilities:
    100baseT(FD)
Media Attachment Unit type: 10
Vlan ID: 1

Total entries displayed: 2
```

Что такое chassis ID  для коммутатора S2? - Это MAC-адрес порта, через которые соединены соседние сетевые устройства.

c.	Соединитесь через консоль на всех устройствах и используйте команды LLDP, необходимые для отображения топологии физической сети только из выходных данных команды show.

```
R1#sh lldp neighbors detail 
------------------------------------------------
Chassis id: 00E0.F7DC.9205
Port id: Fa0/5
Port Description: FastEthernet0/5
System Name: S1
System Description:
Cisco IOS Software, C2960 Software (C2960-LANBASEK9-M), Version 15.0(2)SE4, RELEASE SOFTWARE (fc1)
Technical Support: http://www.cisco.com/techsupport
Copyright (c) 1986-2013 by Cisco Systems, Inc.
Compiled Wed 26-Jun-13 02:49 by mnguyen
Time remaining: 90 seconds
System Capabilities: B
Enabled Capabilities: B
Management Addresses - not advertised
Auto Negotiation - supported, enabled
Physical media capabilities:
    100baseT(FD)
    100baseT(HD)
    1000baseT(HD)
Media Attachment Unit type: 10
Vlan ID: 1

Total entries displayed: 1
```

```
S2#sh lldp neighbors detail 
------------------------------------------------
Chassis id: 00E0.F7DC.9201
Port id: Fa0/1
Port Description: FastEthernet0/1
System Name: S1
System Description:
Cisco IOS Software, C2960 Software (C2960-LANBASEK9-M), Version 15.0(2)SE4, RELEASE SOFTWARE (fc1)
Technical Support: http://www.cisco.com/techsupport
Copyright (c) 1986-2013 by Cisco Systems, Inc.
Compiled Wed 26-Jun-13 02:49 by mnguyen
Time remaining: 90 seconds
System Capabilities: B
Enabled Capabilities: B
Management Addresses - not advertised
Auto Negotiation - supported, enabled
Physical media capabilities:
    100baseT(FD)
    100baseT(HD)
    1000baseT(HD)
Media Attachment Unit type: 10
Vlan ID: 1

Total entries displayed: 1
```

### Часть 4. Настройка и проверка NTP.

Шаг 1. Выведите на экран текущее время.

|   Дата         |   Время      |   Часовой пояс    |   Источник времени |
|  ------------  |  ------------|  --------------   | -------------------|
|  02.03.1993    |  1:54:38     |  UTC              |   по умолчанию     |

Шаг 2. Установите время.

```
R1#clock set 13:00:00 12 dec 2026
```

Шаг 3. Настройте главный сервер NTP.

```
R1#conf t
R1(config)#ntp master 4
R1(config)#exi
```

Шаг 4. Настройте клиент NTP.

a.	Выполните соответствующую команду на S1 и S2, чтобы просмотреть настроенное время. Запишите текущее время,  в следующей таблице.

S1 

|   Дата         |   Время      |   Часовой пояс    |
|  ------------  |  ------------|  --------------   |
|  02.03.1993    |  2:16:24     |  UTC              |

S2

|   Дата         |   Время      |   Часовой пояс    |
|  ------------  |  ------------|  --------------   |
|  02.03.1993    |  2:16:24     |  UTC              |

b.	Настройте S1 и S2 в качестве клиентов NTP. Используйте соответствующие команды NTP для получения времени от интерфейса G0/0/1 R1, а также для периодического обновления календаря или аппаратных часов коммутатора.

```
S1(config)#ntp server 10.22.0.1
```

```
S2(config)#ntp server 10.22.0.1
```

Команда "ntp update-calendar" в CPT не поддерживается.

Шаг 5. Проверьте настройку NTP.

```
S1#sh clock det
13:49:45.701 UTC Sat Dec 12 2026
Time source is NTP
S1#sh ntp associations 

address         ref clock       st   when     poll    reach  delay          offset            disp
*~10.22.0.1     127.127.1.1     4    15       16      377    0.00           0.00              0.12
 * sys.peer, # selected, + candidate, - outlyer, x falseticker, ~ configured
```

```
S2#sh clock de
13:50:4.475 UTC Sat Dec 12 2026
Time source is NTP
S2#sh ntp associations 

address         ref clock       st   when     poll    reach  delay          offset            disp
*~10.22.0.1     127.127.1.1     4    3        16      177    0.00           0.00              0.12
 * sys.peer, # selected, + candidate, - outlyer, x falseticker, ~ configured
```
