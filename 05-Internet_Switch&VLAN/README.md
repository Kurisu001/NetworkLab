# Lab: VLAN and Trunking (Cisco Packet Tracer)

## Objective
แบ่งเครือข่ายบน switch 3 ตัวเป็น VLAN สำหรับ Staff, Student และ Management เชื่อมกันด้วย trunk และปิด port ที่ไม่ใช้

## Topology
![Topology](vlan.jpg)

อุปกรณ์: Catalyst 2960 จำนวน 3 ตัว และ PC 6 เครื่อง

## VLAN & IP Plan
> `xx` คือเลขประจำชุดแลป

| VLAN | ชื่อ | Subnet | PC |
|---|---|---|---|
| 1xx | Staff | 192.168.1xx.48/28 | PC1, PC3 |
| 2xx | Student | 192.168.1xx.96/28 | PC2, PC5 |
| 3xx | Management | 10.10.1xx.0/24 | PC4, PC6, SVI ของ S1–S3 |

## Port Assignment
| Switch | Staff | Student | Management | Trunk |
|---|---|---|---|---|
| S1 | F0/11-15 | F0/21-23 | SVI | G0/1 |
| S2 | F0/12-16 | - | F0/21-23, SVI | G0/1, G0/2 |
| S3 | - | F0/13-17 | F0/21-23, SVI | G0/2 |

## Configuration
ตัวอย่างบน S1 (switch ตัวอื่นเปลี่ยน port ตามตาราง)

```
vlan 1xx
 name Staff
vlan 2xx
 name Student
vlan 3xx
 name Management

interface range f0/11-15
 switchport mode access
 switchport access vlan 1xx
interface range f0/21-23
 switchport mode access
 switchport access vlan 2xx

interface g0/1
 switchport mode trunk
 switchport trunk allowed vlan 1xx,2xx,3xx

interface vlan 3xx
 ip address 10.10.1xx.<host> 255.255.255.0
 no shutdown
```

### ปิด port ที่ไม่ใช้
```
! S1
interface range f0/1-10, f0/16-20, f0/24, g0/2
 shutdown

! S2
interface range f0/1-11, f0/17-20, f0/24
 shutdown

! S3
interface range f0/1-12, f0/18-20, f0/24, g0/1
 shutdown
```

## Verification
ตรวจการตั้งค่าด้วย `show vlan brief`, `show interfaces trunk` และ `show ip interface brief`

ผลที่คาดหวังจากการ ping (แลปนี้ไม่มี inter-VLAN routing)

| ต้นทาง | ping สำเร็จ (VLAN เดียวกัน) | ping ไม่สำเร็จ (คนละ VLAN) |
|---|---|---|
| PC1 | PC3 | PC2, PC4, PC5 |
| PC2 | - | PC3, PC4 |
| PC4 | PC6, S1, S2, S3 | PC3, PC5 |

<!-- แปะรูปผล show vlan brief, show interfaces trunk และ ping ตรงนี้ -->

## What I Learned
- VLAN แยก broadcast domain บน switch เดียวกัน
- Trunk (802.1Q) ส่งหลาย VLAN ผ่านลิงก์เดียวได้
- การสื่อสารข้าม VLAN ต้องใช้ router หรือ Layer 3 switch
- การปิด port ที่ไม่ใช้ช่วยเพิ่มความปลอดภัย