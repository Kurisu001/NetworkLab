# Lab: Multi-Area OSPF (Cisco Packet Tracer)

## Objective
ตั้งค่าและตรวจสอบ OSPF แบบ 2 area บน router 3 ตัว โดยต่อยอดจากแลป RIPv2

## Topology
![topology](ospf.jpg)


## Addressing & Area Table
| Router | Interface | IP Address | OSPF Area |
|---|---|---|---|
| rW | Gig0/0 | 200.1.1.1/26 | 10 |
| rW | Gig0/1/0 | 199.1.1.1/30 | 10 |
| rW | Loopback0 | 1.1.1.1/32 | 10 |
| rX | Gig0/0 | 200.1.1.65/26 | 10 |
| rX | Gig0/0/0 | 199.1.1.2/30 | 10 |
| rX | Gig0/1/0 | 199.1.1.5/30 | 0 |
| rX | Loopback0 | 1.1.1.2/32 | 0 |
| rY | Gig0/0 | 200.1.1.129/26 | 0 |
| rY | Gig0/1/0 | 199.1.1.6/30 | 0 |
| rY | Loopback0 | 150.1.1.3/32 | 0 |

**End devices:** PCA 200.1.1.2, HostB 200.1.1.3, PCD 200.1.1.66, ServerC 200.1.1.130 (ทั้งหมด /26)

rX เชื่อมระหว่าง Area 10 และ Area 0 จึงทำหน้าที่เป็น **ABR (Area Border Router)**

## Configuration
ใช้ OSPF process 1 และฝึกเขียน wildcard mask 3 แบบ โดยยังคงค่า RIPv2 เดิมไว้

### rW: ครอบคลุมทุก interface ด้วยคำสั่งเดียว
```
router ospf 1
 network 0.0.0.0 255.255.255.255 area 10
```

### rX: ระบุ IP ของแต่ละ interface
```
router ospf 1
 network 1.1.1.2 0.0.0.0 area 0
 network 199.1.1.5 0.0.0.0 area 0
 network 199.1.1.2 0.0.0.0 area 10
 network 200.1.1.65 0.0.0.0 area 10
```

### rY: ใช้ inverse ของ subnet mask
```
router ospf 1
 network 150.1.1.3 0.0.0.0 area 0
 network 199.1.1.4 0.0.0.3 area 0
 network 200.1.1.128 0.0.0.63 area 0
```

บันทึกค่าบน router ทุกตัว
```
copy running-config startup-config
```

## Verification
| Test | Command |
|---|---|
| ดู OSPF neighbor | `show ip ospf neighbor` |
| ดูเส้นทาง OSPF (`O`, `O IA`) | `show ip route` |
| ดู area ของแต่ละ interface | `show ip ospf interface brief` หรือ `show ip ospf interface` |
| PCA เปิดเว็บบน ServerC | `https://200.1.1.130` |


## Note
หากรอ 1 นาทีแล้วไม่พบเส้นทาง OSPF ให้บันทึก config และไฟล์ ปิดแล้วเปิด Packet Tracer ใหม่ จากนั้นรัน `clear ip route *`

## What I Learned
- OSPF เป็น link-state protocol และเลือกเส้นทางจาก cost
- เมื่อมีทั้ง OSPF (AD 110) และ RIP (AD 120) สำหรับ prefix เดียวกัน router จะเลือก OSPF
- Wildcard mask เขียนได้หลายแบบ ขึ้นกับว่าต้องการจับคู่กว้างหรือเจาะจงแค่ไหน
- `O IA` คือเส้นทางที่มาจากคนละ area