<!-- # Clone Link Intall The Master OS Template -->
| IOS Download  | How to |
| ------------------------------------------------------------- | -----  |
| [Ubuntu Server](https://ubuntu.com/download/server#downloads) | [22.04.1 LTS](#ubuntu-server) |
| [CentOS](https://www.centos.org/download/)        | - | 
| [Debian](https://www.debian.org/)        | - | 

# Create VM Ubuntu
<details><summary>How to Create VM Step by Step</summary>

**Create VM in Oracle vm virtualbox**

1.1 กดปุ่ม New

![vm_setup1](./images/create_vm/vm_setup1.png)

1.2 กำหนดชื่อ VM และประเภท OS ที่ต้องการ

![vm_setup2](./images/create_vm/vm_setup2.png)

1.3 กำหนด RAM และ Hard Disk ที่ต้องการ

![vm_setup3](./images/create_vm/vm_setup3.png)

1.4 กำหนด Hard Disk ที่ต้องการ

![vm_setup4](./images/create_vm/vm_setup4.png)

1.5 กดปุ่ม Finish เพื่อสร้าง VM ใหม่

![vm_setup5](./images/create_vm/vm_setup5.png)


**ตั้งค่า VM ใหม่ หรือ เครื่องที่สร้าง**

2.1 กดเข้าตั้งค่า

![vm_setup6](./images/create_vm/vm_setup6.png)

2.2 กดเข้าไปที่ menu system

![vm_setup7](./images/create_vm/vm_setup7.png)

2.3 กดเข้าไปที่ menu processor

![vm_setup8](./images/create_vm/vm_setup8.png)

2.4 ไปที่หัวข้อ Extended Features และเลือก Enable PAE/NX ติดถูก

![vm_setup9](./images/create_vm/vm_setup9.png)

2.5 ไปที่ menu storage และไปที่หัวข้อ Strorage Devices Controller: SATA Ubuntu Server 22.04.1 LTS

![vm_setup10](./images/create_vm/vm_setup10.png)

2.6 ไปที่หัวข้อ Attributes ไปที่ Hard Disk เลือกติดถูก Solid State Drive (หากเครื่องเราเป็น SSD หรือไม่ก็ได้)

![vm_setup11](./images/create_vm/vm_setup11.png)

2.7 ไปที่ Menu Network และเลือก Adapter 1 และเลือก Bridged Adapter

![vm_setup12](./images/create_vm/vm_setup12.png)

2.8 ไปที่ Adapter 2 

![vm_setup13](./images/create_vm/vm_setup13.png)

2.9 ติด Enable Network Adapter และเลือก Host-only Adapter และกด OK

![vm_setup14](./images/create_vm/vm_setup14.png)

</details>

# Setting and Setup
เตรียมพร้อมเครื่องหลักเพราะหากเรา Clone เราจะได้ไม่ต้องทำใหม่ทุกครั้ง

> ไม่จำเป็นต้อง Setting ครบทุกอันก็ได้ เช่น Drive Mount อาจไม่ได้ใช้

## Ubuntu and Debian Server
- Ubuntu Server 22.04.1 LTS
### Package update
ก่อนอย่างน้อย 1 ครั้งเพื่อพอเครื่องที่ Cloen มาใช้งาน จะได้เป็นรุ่นล่าสุด ไม่ต้องพิมใหม่ทุกครั้ง

```bash
sudo apt update -y && sudo apt upgrade -y
```
### Setting Network
ตั้งค่า fixip เพื่อไม่ให้ DHCP แก้ไข IP ให้เราหรือสุ่มมั่วทุกคั้งที่เราเปิดเครื่อง

1. เช็กวง IP ก่อน ดูว่าชื่อ Interface ที่เราใช้งานอยู่ ส่วนมากจะพบว่าเป็น ETH0 และ ETH1 แต่ถ้าเป็น VM อาจจะเป็น enp0s3 และ enp0s8 หรือ enp0s9 ก็ได้ และดูว่า เราได้รับ IP อะไร จาก DHCP มา

```bash
ip a
```
2. เปิดแก้ไขไฟล์ `/etc/netplan/01-netcfg.yaml`
```bash
nano /etc/netplan/01-netcfg.yaml
```
3. แก้ไขไฟล์ `/etc/netplan/01-netcfg.yaml` แก้ไข config ตามต้องการ
* **Interface:** ปกติชื่อ eth0, eth1 หรือ VM อาจเป็น enp0s3 และ enp0s8 หรือ enp0s9 คือชื่อ Interface หรืออาจเป็นชื่ออื่นๆก็ได้
* **dhcp4:** หากเป็น `true` จะได้ IP จาก DHCP หากเป็น `false` จะได้ IP จาก addresses ที่เรากำหนด
* **addresses:** กำหนด IP และ Subnet ที่เราต้องการให้เครื่องนี้ใช้งาน
* **optional:** หากเป็น `true` จะไม่เกิด error หากเครื่องนี้ไม่มี Interface นี้ หากเป็น `false` จะเกิด error หากเครื่องนี้ไม่มี Interface นี้ (**หากต้องกาารให้เครื่องเปิดเร็ว ปรับเป็น true**)
```yaml
# This is the network config written by 'subiquity'
network:
  ethernets:
    enp0s3:
      dhcp4: true
      optional: true
    enp0s8:
      dhcp4: false
      optional: true
      addresses: [192.168.56.15/24]
    enp0s9:
      dhcp4: true
      optional: true
  version: 2

```

### Enable SSH Root Login
ตั้งค่าเพื่อให้สามารถเข้าใช้งานผ่าน SSH ด้วย Root ได้

1. แก้ไขไฟล์ `sshd_config`
```bash
sudo nano /etc/ssh/sshd_config
```
2. เพิ่มบรรทัดใหม่นี้ ที่ `/etc/ssh/sshd_config` ว่า `PermitRootLogin yes` ที่บรรทัดใหม่หรือสุดท้าย
```/etc/ssh/sshd_config
PermitRootLogin yes
```
### Drive Mount
หากเราต้องการ ให้ Linux มีการ Mount Drive ต่างๆ ให้เราใช้งาน สามารถทำได้โดยการแก้ไขไฟล์ `/etc/fstab` และเพิ่มบรรทัดต่างๆ ตามที่เราต้องการอย่างเช่น หากต้องให้เพิ่ม Shere Folder ของ Windows มาที่เครื่อง
1. แก้ไขไฟล์ `/etc/fstab`
```bash
nano /etc/fstab
```
2. เพิ่มบรรทัดใหม่นี้ ที่ `/etc/fstab` และแก้ Option ต่างๆ ตามที่เราต้องการ
```bash
```/etc/fstab
//192.168.56.1/server_docker /root/phawatv cifs username=administrator,password=IKUDBWicukwktygdukycts,uid=33,gid=33,rw,nounix,iocharset=utf8,file_mode=0777,dir_mode=0777 0 
```

## CentOS, Fedora and Red Hat
Ops! is not ready yet

# Clone Link VM Ubuntu

<details><summary>How to Clone Link</summary>

ตัวหนังสือแอบหนีเที่ยวเร็วๆ นี้จะมีเพิ่ม

</details>
