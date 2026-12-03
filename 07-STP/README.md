# Lab: Spanning Tree Protocol (PVST+) (Cisco Packet Tracer)

## Objective
กำหนด STP priority ให้ VLAN 1 และ VLAN 1xx ต่างกัน แล้วเปรียบเทียบ root bridge, alternate port และโครงสร้าง tree

## Topology
![Topology](STP.jpg)

Catalyst 2960 จำนวน 3 ตัว (S2, S3, S4) และ PC 2 เครื่อง
- S2–S4: G0/1
- S2–S3: F0/3-4 (2 เส้น)
- S3–S4: F0/11-12 (2 เส้น)
- PC1 ต่อ S2 F0/1, PC2 ต่อ S3 F0/1

## Concepts
- **ทำไมต้องมี STP:** ลิงก์สำรองทำให้เกิด loop และ broadcast storm ได้ STP จึง block บาง port ไว้ และเปิดใช้เมื่อเส้นทางหลักเสีย
- **Root Bridge:** switch ที่มี Bridge ID ต่ำสุด (priority + VLAN ID แล้วจึง MAC address)
- **Root Port:** port ที่มี cost ไปยัง root ต่ำสุดของ switch ที่ไม่ใช่ root
- **Designated Port:** port ที่ทำหน้าที่ส่งข้อมูลของแต่ละลิงก์
- **Alternate Port:** เส้นทางสำรองที่ถูก block
- **Path Cost:** FastEthernet = 19, GigabitEthernet = 4
- **PVST+:** แต่ละ VLAN มี tree ของตัวเอง จึงเลือก root ต่างกันได้

## Configuration

### Trunk
```
! S2
interface range f0/3-4, g0/1
 switchport mode trunk

! S3
interface range f0/3-4, f0/11-12
 switchport mode trunk

! S4
interface range f0/11-12, g0/1
 switchport mode trunk
```

### VLAN (ทุก switch)
```
vlan 1xx
 name Employee
```

### STP Priority
| Switch | VLAN 1 | VLAN 1xx |
|---|---|---|
| S2 | 32768 (default) | 28672 |
| S3 | 24576 | 49152 |
| S4 | 40960 | root primary |

```
! S2
spanning-tree vlan 1xx priority 28672

! S3
spanning-tree vlan 1 priority 24576
spanning-tree vlan 1xx priority 49152

! S4
spanning-tree vlan 1 priority 40960
spanning-tree vlan 1xx root primary
```

## Analysis (ผลที่คาดหวัง)
สมมติว่าลิงก์คู่ต่อพอร์ตเลขเดียวกัน

| รายการ | VLAN 1 | VLAN 1xx |
|---|---|---|
| Root Bridge | S3 | S4 |
| Root Port | S2: F0/3, S4: F0/11 | S2: G0/1, S3: F0/11 |
| Alternate Port | S2: F0/4, S4: F0/12, G0/1 | S3: F0/3, F0/4, F0/12 |
| เส้นทางที่ใช้ | S3–S2 (F0/3), S3–S4 (F0/11), S2–S4 ฝั่ง S2 เป็น designated แต่ S4 block | S4–S2 (G0/1), S4–S3 (F0/11) |

**เหตุผล**
- **VLAN 1:** S2 ไป S3 ตรง cost 19 น้อยกว่าอ้อมผ่าน S4 (4 + 19 = 23) ส่วนลิงก์ S2–S4 ทั้งสองฝั่งมี cost ถึง root เท่ากัน S2 มี priority ต่ำกว่าจึงได้เป็น designated
- **VLAN 1xx:** S2 ใช้ G0/1 ไป S4 (cost 4) ส่วน S3 ใช้ลิงก์ตรง (19) แทนการอ้อมผ่าน S2 (23)
- **ลิงก์คู่:** เมื่อ cost เท่ากัน จะเลือกจาก port ID ของฝั่งต้นทางที่ต่ำกว่า

## Verification
| Test | Command / วิธีทดสอบ |
|---|---|
| ดู tree ของแต่ละ VLAN | `show spanning-tree vlan 1`, `show spanning-tree vlan 1xx` |
| ตรวจ trunk | `show interfaces trunk` |
| PC1 ไป PC2 ใน VLAN 1 | ใช้ VLAN 1 ทั้งสองฝั่ง แล้ว `ping` |
| PC1 ไป PC2 ใน VLAN 1xx | ตั้ง `switchport access vlan 1xx` ที่ F0/1 ของ S2 และ S3 แล้ว `ping` |

<!-- แปะรูปผล show spanning-tree และ ping ตรงนี้ -->

## What I Learned
- Priority กำหนดได้ว่าจะให้ switch ใดเป็น root ของแต่ละ VLAN
- การตั้ง root ต่างกันในแต่ละ VLAN ช่วยกระจายการใช้ลิงก์
- STP ป้องกัน loop โดยยังเก็บลิงก์สำรองไว้