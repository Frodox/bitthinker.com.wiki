## x86_64, ppc64

```bash
virt-install --name=VMNAME --boot cdrom,hd --network=bridge:br0,model=virtio \
    --disk path=/var/lib/libvirt/images/mydistro-VMNAME.qcow2,size=10,format=qcow2,bus=virtio,cache=none \
    --memory=2048 --vcpu=2 --nographics --extra-args='console=tty0 console=ttyS0,115200n8 serial' \
    --location=/isos/CentOS-7.2-x86_64-DVD.iso
```
