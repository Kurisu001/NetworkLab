# Lab: NAT, PAT and Static PAT (Cisco Packet Tracer)

## Objective
ตั้งค่า PAT และ Static PAT เพื่อให้ PC ใน office เข้าเว็บ HTTPS ของ server ใน data center ได้ โดยทั้งสองฝั่งใช้ private subnet ซ้ำกัน (192.168.1.0/26)

## Topology
![Topology](nat.jpg)

อุปกรณ์: Router 1941, Switch 2960 โดยแบ่ง OSPF เป็น Area 100 (rA–rB) และ Backbone Area (rB–rC)

## Addressing Table
| Device | Interface | IP Address | NAT Role |
|---|---|---|---|
| rA | Gig0/0 | 192.168.1.1/26 | Inside |
| rA | Gig0/0/0 | 210.1.1.1/30 | Outside |
| rA | Loopback0 | 1.1.1.1/32 | - |
| rB | Gig0/0/0 | 210.1.1.2/30 | - |
| rB | Gig0/1/0 | 210.1.1.5/30 | - |
| rB | Loopback0 | 1.1.1.2/32 | - |
| rC | Gig0/0 | 192.168.1.1/26 | Inside |
| rC | Gig0/0/0 | 210.1.1.6/30 | Outside |
| rC | Loopback0 | 1.1.1.3/32 | - |
| PC2 | NIC | 192.168.1.2/26 | - |
| PC3 | NIC | 192.168.1.3/26 | - |
| Server1 | NIC | 192.168.1.2/26 | - |

## Configuration

### rA: PAT ด้วย address pool
```
interface g0/0
 ip nat inside
interface g0/0/0
 ip nat outside
exit
ip nat pool mynat 210.1.1.1 210.1.1.1 netmask 255.255.255.252
access-list 71 permit 192.168.1.0 0.0.0.63
ip nat inside source list 71 pool mynat overload
```

### rC: PAT ด้วย outside interface และ Static PAT
```
interface g0/0
 ip nat inside
interface g0/0/0
 ip nat outside
exit
access-list 73 permit 192.168.1.0 0.0.0.63
ip nat inside source list 73 interface g0/0/0 overload
ip nat inside source static tcp 192.168.1.2 443 210.1.1.6 443
```

บันทึกค่าบน router ทุกตัว
```
copy running-config startup-config
```

## Verification
| Test | วิธีทดสอบ |
|---|---|
| เข้าเว็บ server ผ่าน Static PAT | จาก PC2 และ PC3 เปิด `https://210.1.1.6` |
| ดูตารางการแปลง address | `show ip nat translations` |
| ดูสถิติ NAT | `show ip nat statistics` |

<!-- แปะรูปหน้าเว็บ และผล show ip nat translations ของ rA กับ rC ตรงนี้ -->

## How It Works
1. PC ส่ง request ไปที่ `210.1.1.6:443`
2. rA แปลง source IP ของ PC เป็น `210.1.1.1` และแยกแต่ละ connection ด้วย port
3. rC แปลง destination `210.1.1.6:443` เป็น `192.168.1.2:443` (Server1)
4. ขากลับ router ทั้งสองแปลงค่ากลับตาม NAT table

## Troubleshooting
- **ปัญหา:** IP ถูกจองเพราะตั้งค่าผิด (Override)
- **การ Debug:** ได้เรียนรู้วิธีตรวจหาสาเหตุโดยใช้ debug mode

## What I Learned
- PAT ให้หลายเครื่องใช้ public IP เดียวร่วมกันได้
- PAT ทำได้ทั้งแบบใช้ pool และใช้ IP ของ outside interface
- Static PAT เปิดให้ภายนอกเข้าถึงบริการเฉพาะ port ของ server ภายใน