Для того чтобы создать раздел в `tmpfs` достаточно выполнить команду:
```bash
mkdir /mnt/tmpfs
mount -t tmpfs -o size=10G tmpfs /mnt/tmpfs
```
после чего каталог `/mnt/tmpfs` будет примонтирован в RAM, и его максимально допустимый размер - 10Gb. 
Формат команды следующий:

```bash
mount -t [TYPE] -o size=[SIZE] [FSTYPE] [MOUNTPOINT]
```
где:
* `[TYPE]` - тип RAM (**`tmpfs`** или `ramfs`) для использования. Рекомендуется использовать `tmpfs` как более новую и функциональную.
* `[SIZE]` - максимально допустимый размер ФС.
* `[FSTYPE]` - какой тип ФС использовать в точке монтирования (`tmpgs`, `ext4`, ...).
* `[MOUNTPOINT]` - точка монтирования

- - -

## /tmp

Чтобы примонтировать `/tmp` в `tmpfs`, необходимо добавить в `/etc/fstab` следующие строчки:
```bash
tmpfs   /tmp    tmpfs   nodev,nosuid,size=2G          0  0
```
или включить соответствующий сервис `systemd`:
```
// текущий статус
# systemctl is-enabled tmp.mount
disabled
# systemctl enable tmp.mount
...
```

Примонтировать "на лету" можно по аналогии с командами выше:
```bash
mount -t tmpfs -o size=2G tmpfs /tmp
```

- - -

* [How to Use tmpfs on RHEL / CentOS 7.0](http://linoxide.com/file-system/use-tmpfs-rhel-centos-7-0/)
* [Create a RAM disk in Linux](https://www.jamescoyle.net/how-to/943-create-a-ram-disk-in-linux)
* [tmpfs / archlinux](https://wiki.archlinux.org/index.php/Tmpfs)