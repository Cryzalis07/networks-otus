# Лабораторная работа. Настройка протоколов CDP, LLDP и NTP.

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

a. С PC-B, запустите эхо-запрос интерфейса Lo1 (209.165.200.1) на R2

```
R1#sh ip nat tra
Pro  Inside global     Inside local       Outside local      Outside global
icmp 209.165.200.228:30192.168.1.3:30     209.165.200.1:30   209.165.200.1:30
icmp 209.165.200.228:31192.168.1.3:31     209.165.200.1:31   209.165.200.1:31
icmp 209.165.200.228:32192.168.1.3:32     209.165.200.1:32   209.165.200.1:32
icmp 209.165.200.228:33192.168.1.3:33     209.165.200.1:33   209.165.200.1:33
```

b.	С PC-A, запустите эхо-запрос интерфейса Lo1 (209.165.200.1) на R2. 

```
R1#sh ip nat tra
Pro  Inside global     Inside local       Outside local      Outside global
icmp 209.165.200.228:27192.168.1.2:27     209.165.200.1:27   209.165.200.1:27
icmp 209.165.200.228:28192.168.1.2:28     209.165.200.1:28   209.165.200.1:28
icmp 209.165.200.228:29192.168.1.2:29     209.165.200.1:29   209.165.200.1:29
icmp 209.165.200.228:30192.168.1.2:30     209.165.200.1:30   209.165.200.1:30
```

c.	Генерирует трафик с нескольких устройств для наблюдения PAT.

```
R1#sh ip nat tra
Pro  Inside global     Inside local       Outside local      Outside global
icmp 209.165.200.228:1024192.168.1.2:34     209.165.200.1:34   209.165.200.1:1024
icmp 209.165.200.228:27192.168.1.2:27     209.165.200.1:27   209.165.200.1:27
icmp 209.165.200.228:28192.168.1.2:28     209.165.200.1:28   209.165.200.1:28
icmp 209.165.200.228:29192.168.1.2:29     209.165.200.1:29   209.165.200.1:29
icmp 209.165.200.228:30192.168.1.2:30     209.165.200.1:30   209.165.200.1:30
icmp 209.165.200.228:31192.168.1.2:31     209.165.200.1:31   209.165.200.1:31
icmp 209.165.200.228:32192.168.1.2:32     209.165.200.1:32   209.165.200.1:32
icmp 209.165.200.228:33192.168.1.2:33     209.165.200.1:33   209.165.200.1:33
icmp 209.165.200.228:34192.168.1.3:34     209.165.200.1:34   209.165.200.1:34
icmp 209.165.200.228:35192.168.1.3:35     209.165.200.1:35   209.165.200.1:35
icmp 209.165.200.228:36192.168.1.3:36     209.165.200.1:36   209.165.200.1:36
icmp 209.165.200.228:37192.168.1.3:37     209.165.200.1:37   209.165.200.1:37
```

Шаг 4. На R1 удалите команды преобразования nat pool.

```
R1(config)#no ip nat inside source list 1 pool PUBLIC_ACCESS overload
R1(config)#no ip nat pool PUBLIC_ACCESS
```

Шаг 5. Добавьте команду PAT overload, указав внешний интерфейс.

```
R1(config)#ip nat inside source list 1 interface g0/0/0 overload 
```

Шаг 6. Протестируйте и проверьте конфигурацию.

a. С PC-B, запустите эхо-запрос интерфейса Lo1 (209.165.200.1) на R2. 

```
R1#sh ip nat tra
Pro  Inside global     Inside local       Outside local      Outside global
icmp 209.165.200.230:38192.168.1.3:38     209.165.200.1:38   209.165.200.1:38
icmp 209.165.200.230:39192.168.1.3:39     209.165.200.1:39   209.165.200.1:39
icmp 209.165.200.230:40192.168.1.3:40     209.165.200.1:40   209.165.200.1:40
icmp 209.165.200.230:41192.168.1.3:41     209.165.200.1:41   209.165.200.1:41
```

b.	Сделайте трафик с нескольких устройств для наблюдения PAT.

```
R1#sh ip nat tra
Pro  Inside global     Inside local       Outside local      Outside global
icmp 209.165.200.230:1024192.168.1.2:42     209.165.200.1:42   209.165.200.1:1024
icmp 209.165.200.230:1025192.168.1.2:43     209.165.200.1:43   209.165.200.1:1025
icmp 209.165.200.230:1026192.168.1.2:44     209.165.200.1:44   209.165.200.1:1026
icmp 209.165.200.230:1027192.168.1.2:45     209.165.200.1:45   209.165.200.1:1027
icmp 209.165.200.230:39192.168.1.2:39     209.165.200.1:39   209.165.200.1:39
icmp 209.165.200.230:40192.168.1.2:40     209.165.200.1:40   209.165.200.1:40
icmp 209.165.200.230:41192.168.1.2:41     209.165.200.1:41   209.165.200.1:41
icmp 209.165.200.230:42192.168.1.3:42     209.165.200.1:42   209.165.200.1:42
icmp 209.165.200.230:43192.168.1.3:43     209.165.200.1:43   209.165.200.1:43
icmp 209.165.200.230:44192.168.1.3:44     209.165.200.1:44   209.165.200.1:44
icmp 209.165.200.230:45192.168.1.3:45     209.165.200.1:45   209.165.200.1:45
icmp 209.165.200.230:46192.168.1.3:46     209.165.200.1:46   209.165.200.1:46
icmp 209.165.200.230:47192.168.1.3:47     209.165.200.1:47   209.165.200.1:47
icmp 209.165.200.230:48192.168.1.3:48     209.165.200.1:48   209.165.200.1:48
icmp 209.165.200.230:49192.168.1.3:49     209.165.200.1:49   209.165.200.1:49
icmp 209.165.200.230:50192.168.1.3:50     209.165.200.1:50   209.165.200.1:50
icmp 209.165.200.230:51192.168.1.3:51     209.165.200.1:51   209.165.200.1:51
```

### Часть 4. Настройка и проверка статического NAT для IPv4.

Шаг 1. На R1 очистите текущие трансляции и статистику.

Шаг 2. На R1 настройте команду NAT, необходимую для статического сопоставления внутреннего адреса с внешним адресом.

```
R1(config)#ip nat inside source static 192.168.1.2 209.165.200.229
```

Шаг 3. Протестируйте и проверьте конфигурацию.

a. Давайте проверим, что статический NAT работает. На R1 отобразите таблицу NAT на R1.

```
R1#sh ip nat tra
Pro  Inside global     Inside local       Outside local      Outside global
icmp 209.165.200.229:62192.168.1.2:62     209.165.200.1:62   209.165.200.1:62
icmp 209.165.200.229:63192.168.1.2:63     209.165.200.1:63   209.165.200.1:63
icmp 209.165.200.229:64192.168.1.2:64     209.165.200.1:64   209.165.200.1:64
icmp 209.165.200.229:65192.168.1.2:65     209.165.200.1:65   209.165.200.1:65
---  209.165.200.229   192.168.1.2        ---                ---
```

b. Таблица перевода показывает, что статическое преобразование действует. Проверьте это, запустив ping  с R2 на 209.165.200.229.

```
R2#ping 209.165.200.229

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 209.165.200.229, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/3 ms
```

c.	На R1 отобразите таблицу NAT на R1 с помощью команды show ip nat translations.

```
R1#sh ip nat tra
Pro  Inside global     Inside local       Outside local      Outside global
icmp 209.165.200.229:16192.168.1.2:16     209.165.200.225:16 209.165.200.225:16
icmp 209.165.200.229:17192.168.1.2:17     209.165.200.225:17 209.165.200.225:17
icmp 209.165.200.229:18192.168.1.2:18     209.165.200.225:18 209.165.200.225:18
icmp 209.165.200.229:19192.168.1.2:19     209.165.200.225:19 209.165.200.225:19
icmp 209.165.200.229:20192.168.1.2:20     209.165.200.225:20 209.165.200.225:20
---  209.165.200.229   192.168.1.2        ---                ---
```

