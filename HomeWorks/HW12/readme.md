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
S1(config)#int ra f0/2-4, f0/7-24, g0/1-2
S1(config-if-range)#sh
S1(config-if-range)#int vlan 1
S1(config-if)#ip address 192.168.1.11 255.255.255.0
S1(config-if)#no sh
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
S2(config)#int ra f0/2-17, f0/19-24, g0/1-2
S2(config-if-range)#sh
S2(config-if-range)#int vlan 1
S2(config-if)#ip address 192.168.1.12 255.255.255.0
S2(config-if)#no sh
S2(config)#exit
S2#copy run sta
Destination filename [startup-config]? 
Building configuration...
[OK]
```

### Часть 2. Настройка и проверка NAT для IPv4.

Шаг 1. Настройте NAT на R1, используя пул из трех адресов 209.165.200.226-209.165.200.228.

```
R1(config)#access-list 1 permit 192.168.1.0 0.0.0.255 
R1(config)#ip nat pool PUBLIC_ACCESS 209.165.200.226 209.165.200.228 netmask 255.255.255.248
R1(config)#ip nat inside source list 1 pool PUBLIC_ACCESS
R1(config)#int g0/0/0
R1(config-if)#ip nat outside 
R1(config-if)#int g0/0/1
R1(config-if)#ip nat inside 
```

Шаг 2. Проверьте конфигурацию. 

a.	С PC-B, запустите эхо-запрос интерфейса Lo1 (209.165.200.1) на R2. На R1 отобразите таблицу NAT на R1.

```
R1#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
icmp 209.165.200.226:6 192.168.1.3:6      209.165.200.1:6    209.165.200.1:6
icmp 209.165.200.226:7 192.168.1.3:7      209.165.200.1:7    209.165.200.1:7
icmp 209.165.200.226:8 192.168.1.3:8      209.165.200.1:8    209.165.200.1:8
icmp 209.165.200.226:9 192.168.1.3:9      209.165.200.1:9    209.165.200.1:9
```

b.	С PC-A, запустите  эхо-запрос интерфейса Lo1 (209.165.200.1) на R2. На R1 отобразите таблицу NAT.

```
R1#show ip nat translations 
Pro  Inside global     Inside local       Outside local      Outside global
icmp 209.165.200.226:15192.168.1.2:15     209.165.200.1:15   209.165.200.1:15
icmp 209.165.200.226:16192.168.1.2:16     209.165.200.1:16   209.165.200.1:16
icmp 209.165.200.226:17192.168.1.2:17     209.165.200.1:17   209.165.200.1:17
icmp 209.165.200.226:18192.168.1.2:18     209.165.200.1:18   209.165.200.1:18
icmp 209.165.200.227:18192.168.1.3:18     209.165.200.1:18   209.165.200.1:18
icmp 209.165.200.227:19192.168.1.3:19     209.165.200.1:19   209.165.200.1:19
icmp 209.165.200.227:20192.168.1.3:20     209.165.200.1:20   209.165.200.1:20
icmp 209.165.200.227:21192.168.1.3:21     209.165.200.1:21   209.165.200.1:21
```

c.	Из S1, эхо-запрос интерфейса Lo1 (209.165.200.1) на R2.

```
R1#show ip nat translations 
Pro  Inside global     Inside local       Outside local      Outside global
icmp 209.165.200.226:16192.168.1.11:16    209.165.200.1:16   209.165.200.1:16
icmp 209.165.200.226:17192.168.1.11:17    209.165.200.1:17   209.165.200.1:17
icmp 209.165.200.226:18192.168.1.11:18    209.165.200.1:18   209.165.200.1:18
icmp 209.165.200.226:19192.168.1.11:19    209.165.200.1:19   209.165.200.1:19
icmp 209.165.200.226:20192.168.1.11:20    209.165.200.1:20   209.165.200.1:20
icmp 209.165.200.227:19192.168.1.2:19     209.165.200.1:19   209.165.200.1:19
icmp 209.165.200.227:20192.168.1.2:20     209.165.200.1:20   209.165.200.1:20
icmp 209.165.200.227:21192.168.1.2:21     209.165.200.1:21   209.165.200.1:21
icmp 209.165.200.227:22192.168.1.2:22     209.165.200.1:22   209.165.200.1:22
icmp 209.165.200.228:22192.168.1.3:22     209.165.200.1:22   209.165.200.1:22
icmp 209.165.200.228:23192.168.1.3:23     209.165.200.1:23   209.165.200.1:23
icmp 209.165.200.228:24192.168.1.3:24     209.165.200.1:24   209.165.200.1:24
icmp 209.165.200.228:25192.168.1.3:25     209.165.200.1:25   209.165.200.1:25
```

d.	Теперь запускаем пинг R2 Lo1 из S2.

```
S2#ping 209.165.200.1

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 209.165.200.1, timeout is 2 seconds:
.....
Success rate is 0 percent (0/5)

```

e. Команду "show ip nat translations verbose" CPT не поддерживает.

f. У меня в CPT достаточно быстро происходило освобождение ip-адресов, даже не приходилось использоваться команду: clear ip nat translations.

### Часть 3. Настройка и проверка PAT для IPv4.

Шаг 1. Удалите команду преобразования на R1.

```
R1(config)#no ip nat inside source list 1 pool PUBLIC_ACCESS
```

Шаг 2. Добавьте команду PAT на R1.

```
R1(config)#ip nat inside source list 1 pool PUBLIC_ACCESS overload 
```

Шаг 3. Протестируйте и проверьте конфигурацию.

