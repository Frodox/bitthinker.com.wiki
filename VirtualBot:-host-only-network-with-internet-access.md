На основе https://askubuntu.com/questions/293816/in-virtualbox-how-do-i-set-up-host-only-virtual-machines-that-can-access-the-in

Для UBUNTU 16.04

* В настройках VBox включаем Host-only адаптер `vboxnet0`, создаём
```
ip 192.168.56.1
netmask 255.255.255.0
no dhcp
```
* В настройкха виртуалки включаем 2 сетевых адаптера:
  * Adapter1: host only, vboxnet0 
  * Adapter2: NAT
* Загружаемся, смотрим имена интерфейсов `ls /sys/class/net`
* Смотрим по `ifconfig` --- какой из них host-only (сразу получит IP дефолтный)
* Приводим сетевой конфиг `/etc/network/interfaces` к виду:
```
# The loopback network interface
auto lo
iface lo inet loopback

# Host-only interface
auto eth1
iface eth1 inet static
        address         192.168.56.20
        netmask         255.255.255.0
        network         192.168.56.0
        broadcast       192.168.56.255

# NAT interface
auto eth2
iface eth2 inet dhcp
```
* рестартуем сеть `systemctl restart network`