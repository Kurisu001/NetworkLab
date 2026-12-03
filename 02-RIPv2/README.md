# Lab: Dynamic Routing with RIPv2 (Cisco Packet Tracer)

## Objective
ตั้งค่า RIPv2 บน router 3 ตัว (rW, rX, rY) เพื่อแลกเปลี่ยนเส้นทางกันอัตโนมัติแทนการใช้ static route

## Topology
![Topology](RIPv2.jpg)

## Addressing Table
| Device | Interface | IP Address | Default Gateway |
|---|---|---|---|
| rW | Gig0/0 | 200.1.1.1/26 | - |
| rW | Gig0/1/0 | 199.1.1.1/30 | - |
| rW | Loopback0 | 1.1.1.1/32 | - |
| rX | LAN (ฝั่ง PCD) | 200.1.1.65/26 | - |
| rX | Gig0/0/0 | 199.1.1.2/30 | - |
| rX | Gig0/1/0 | 199.1.1.5/30 | - |
| rX | Loopback0 | 1.1.1.2/32 | - |
| rY | Gig0/0 | 200.1.1.129/26 | - |
| rY | Gig0/1/0 | 199.1.1.6/30 | - |
| rY | Loopback0 | 150.1.1.3/32 | - |
| PCA | NIC | 200.1.1.2/26 | 200.1.1.1 |
| HostB (switch ทำหน้าที่เป็น host) | Management interface | 200.1.1.3/26 | 200.1.1.1 |
| PCD | NIC | 200.1.1.66/26 | 200.1.1.65 |
| ServerC | NIC | 200.1.1.130/26 | 200.1.1.129 |

## Configuration
ลบ static route เดิมออกก่อน แล้วตั้งค่า RIPv2 โดยคำสั่ง `network` ใช้ classful network ของแต่ละ interface

### Config Username & Password
1.สร้าง username และ password ข้อมูลจะถูกเก้บไว้ที่ loacl database  
 ```
 username username secret password
 ```

`
Username : netlab / Password : 261269336
`

2.สร้าง line console สำหรับบอก router ให้ใช้ local database สำหรับการ login เพื่อให้สามารถ remote เข้ามาตั้งค่าได้ 
```
line console 0
    login local
!
```
3.สร้าง password สำหรับ privilage mode 
```
enable secret password
``` 
``
password : 1234
``

### rW
```
router rip
 version 2
 no auto-summary
 network 1.0.0.0
 network 199.1.1.0
 network 200.1.1.0
```

### rX
```
router rip
 version 2
 no auto-summary
 network 1.0.0.0
 network 199.1.1.0
 network 200.1.1.0
```

### rY
```
router rip
 version 2
 no auto-summary
 network 150.1.0.0
 network 199.1.1.0
 network 200.1.1.0
```

รีเฟรช routing table (รออย่างน้อย 60 วินาที) และบันทึกค่า
```
clear ip route *
copy running-config startup-config
```

## Verification
| Test | Command |
|---|---|
| ดูเส้นทางที่เรียนรู้จาก RIP (ขึ้นต้นด้วย `R`) | `show ip route` |
| ตรวจการตั้งค่า RIP | `show ip protocols` |
| rW ไป loopback ของ rY | `ping 150.1.1.3` |
| ดูเส้นทางจาก rW ไป rY | `traceroute 150.1.1.3` |
| PCA เปิดเว็บบน ServerC | `https://200.1.1.130` |

## What I Learned
- RIPv2 เลือกเส้นทางจาก hop count
- `no auto-summary` สำคัญเมื่อ subnet ของ classful network เดียวกันกระจายอยู่หลาย router
- Dynamic routing ลดการเพิ่มเส้นทางเองเมื่อเทียบกับ static route