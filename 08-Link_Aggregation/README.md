# Spanning Tree Protocol (PVST+) & EtherChannel (LACP / PAgP)

## Objective
ออกแบบและตั้งค่าเครือข่าย Layer 2 แบบมีเส้นทางสำรองด้วย Per-VLAN Spanning Tree (PVST+) ร่วมกับ Link Aggregation (LACP และ PAgP) บน Cisco Catalyst 2960 เพื่อควบคุมตำแหน่ง Root Bridge แยกตาม VLAN และตรวจสอบการเชื่อมต่อระหว่างโฮสต์ใน VLAN 1 และ VLAN `1<XX>`

## Topology
![Topology](LA.jpg)

## Concepts
- **PVST+ (Per-VLAN Spanning Tree Plus):** รันอินสแตนซ์ของ STP แยกตามแต่ละ VLAN ทำให้กำหนด Root Bridge แตกต่างกันได้ เพื่อกระจายโหลด (Load Balancing) ไปยังลิงก์ที่ปกติจะถูก Block
- **EtherChannel (LACP & PAgP):** รวมลิงก์ทางกายภาพหลายเส้นให้ทำงานเป็น Logical Interface เดียว (Port-Channel) ช่วยเพิ่ม Bandwidth, ทำ Redundancy และลดการคำนวณ STP ซ้ำเมื่อสายเส้นใดเส้นหนึ่งขาด
  - **LACP (IEEE 802.3ad):** มาตรฐานเปิด ใช้โหมด `active` / `passive`
  - **PAgP (Cisco Proprietary):** โปรโตคอลเฉพาะของ Cisco ใช้โหมด `desirable` / `auto`
- **VTP (VLAN Trunking Protocol):** โปรโตคอลช่วยซิงค์ฐานข้อมูล VLAN ระหว่างสวิตช์ผ่านลิงก์ Trunk (ในแลปนี้ตั้งค่าเป็นทางเลือก)

## Addressing Table / VLAN Plan

### VLAN & STP Priority Plan
| VLAN ID | VLAN Name | S2 Priority | S3 Priority | S4 Priority | Root Bridge (คาดหวัง) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `1` | default | `32768` (Default) | `24576` | `40960` | **S3** |
| `1<XX>` | Employee | `28672` | `49152` | `root primary` (`24576`) | **S4** |

### Port & EtherChannel Plan
| Device | Interface | Connected To | Mode / Protocol | Channel-Group | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **S2** | `Fa0/1` | PC1 | Access (`VLAN 1` / `1<XX>`) | - | End-device port |
| **S2** | `Gig0/1` | S4 (`Gig0/1`) | Trunk | - | 1 Gbps Inter-switch link |
| **S2** | `Fa0/3-4` | S3 (`Fa0/3-4`) | Trunk / LACP (`active`) | `Po1` | Aggregated link (200 Mbps) |
| **S3** | `Fa0/1` | PC2 | Access (`VLAN 1` / `1<XX>`) | - | End-device port |
| **S3** | `Fa0/3-4` | S2 (`Fa0/3-4`) | Trunk / LACP (`active`) | `Po1` | Aggregated link (200 Mbps) |
| **S3** | `Fa0/11-12` | S4 (`Fa0/11-12`) | Trunk / PAgP (`desirable`) | `Po2` | Aggregated link (200 Mbps) |
| **S4** | `Gig0/1` | S2 (`Gig0/1`) | Trunk | - | 1 Gbps Inter-switch link |
| **S4** | `Fa0/11-12` | S3 (`Fa0/11-12`) | Trunk / PAgP (`desirable`) | `Po2` | Aggregated link (200 Mbps) |

### End Devices (Placeholder)
| Device | IP Address | Subnet Mask | Connected Port |
| :--- | :--- | :--- | :--- |
| **PC1** | `<PC1_IP>` | `<SUBNET_MASK>` | S2 (`Fa0/1`) |
| **PC2** | `<PC2_IP>` | `<SUBNET_MASK>` | S3 (`Fa0/1`) |

> หมายเหตุ: ใบแลปไม่ได้กำหนดค่า IP ของ PC1 และ PC2 จึงต้องกำหนดให้อยู่ใน Subnet เดียวกันเพื่อทดสอบ Reachability

## Configuration

### S2 (2960-24TT)
```ios
enable
configure terminal
hostname S2

! สร้าง VLAN (หรือใช้ VTP domain network<XX> แบบทางเลือก)
vlan 1<XX>
 name Employee
exit

! ตั้งค่า STP Priority (VLAN 1 ใช้ค่า Default 32768)
spanning-tree vlan 1<XX> priority 28672

! ตั้งค่า Trunk ไปยัง S4
interface GigabitEthernet0/1
 switchport mode trunk
exit

! ตั้งค่า LACP EtherChannel ไปยัง S3
interface range FastEthernet0/3 - 4
 channel-group 1 mode active
exit
interface Port-channel1
 switchport mode trunk
exit

! ตั้งค่า Access Port สำหรับ PC1 (สลับระหว่าง VLAN 1 และ 1<XX> ตอนทดสอบ)
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 1<XX>
exit
```

### S3 (2960-24TT)
```ios
enable
configure terminal
hostname S3

vlan 1<XX>
 name Employee
exit

! ตั้งค่า STP Priority
spanning-tree vlan 1 priority 24576
spanning-tree vlan 1<XX> priority 49152

! ตั้งค่า LACP EtherChannel ไปยัง S2
interface range FastEthernet0/3 - 4
 channel-group 1 mode active
exit
interface Port-channel1
 switchport mode trunk
exit

! ตั้งค่า PAgP EtherChannel ไปยัง S4
interface range FastEthernet0/11 - 12
 channel-group 2 mode desirable
exit
interface Port-channel2
 switchport mode trunk
exit

! ตั้งค่า Access Port สำหรับ PC2 (สลับระหว่าง VLAN 1 และ 1<XX> ตอนทดสอบ)
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 1<XX>
exit
```

### S4 (2960-24TT)
```ios
enable
configure terminal
hostname S4

vlan 1<XX>
 name Employee
exit

! ตั้งค่า STP Priority
spanning-tree vlan 1 priority 40960
spanning-tree vlan 1<XX> root primary

! ตั้งค่า Trunk ไปยัง S2
interface GigabitEthernet0/1
 switchport mode trunk
exit

! ตั้งค่า PAgP EtherChannel ไปยัง S3
interface range FastEthernet0/11 - 12
 channel-group 2 mode desirable
exit
interface Port-channel2
 switchport mode trunk
exit
```

*(ทางเลือก)* หากใช้งาน VTP สามารถเพิ่มคำสั่งนี้บนสวิตช์ที่ต้องการซิงค์ VLAN:
```ios
vtp mode <server|client>
vtp domain network<XX>
vtp password <VTP_PASSWORD>
```

## Analysis (ผลที่คาดหวัง)

อ้างอิงค่า STP Path Cost มาตรฐานบน Cisco 2960:
- `GigabitEthernet` (1 Gbps) = **4**
- `Port-channel` แบบ 2 × `FastEthernet` (200 Mbps) = **9**

| หัวข้อเปรียบเทียบ | VLAN 1 (ผลที่คาดหวัง) | VLAN `1<XX>` (ผลที่คาดหวัง) |
| :--- | :--- | :--- |
| **Root Bridge** | **S3** (`Priority 24576`) | **S4** (`root primary` → `24576`) |
| **Root Ports (RP)** | S2: `Po1` (Cost 9)<br>S4: `Po2` (Cost 9) | S2: `Gig0/1` (Cost 4)<br>S3: `Po2` (Cost 9) |
| **Alternate Port (Blocked)** | **S4: `Gig0/1`** | **S3: `Po1`** |
| **Tree Structure (Active Path)** | `S2 ──(Po1/LACP)── S3 ──(Po2/PAgP)── S4` | `S2 ──(Gig0/1)── S4 ──(Po2/PAgP)── S3` |
| **เส้นทาง PC1 ↔ PC2** | `PC1 → S2 → Po1 → S3 → PC2` | `PC1 → S2 → Gig0/1 → S4 → Po2 → S3 → PC2` |

**เหตุผลของการเลือก Alternate Port:**
- **VLAN 1:** ทั้ง S2 และ S4 มี Root Path Cost ไปยัง S3 เท่ากันที่ `9` จึงตัดสินกันที่ Bridge ID บนลิงก์ `S2–S4` เนื่องจาก S2 มี Priority ต่ำกว่า (`32768 < 40960`) พอร์ต `S2 Gig0/1` จึงเป็น Designated Port และ `S4 Gig0/1` ถูก Block เป็น Alternate Port
- **VLAN `1<XX>`:** บนลิงก์ `S2–S3` ฝั่ง S2 มี Root Path Cost ไปยัง S4 ต่ำกว่า S3 (`4 < 9`) ทำให้ `S2 Po1` เป็น Designated Port และ `S3 Po1` ถูก Block เป็น Alternate Port
- **Reachability (ผลที่คาดหวัง):** `PC1` และ `PC2` สามารถ `ping` หากันสำเร็จเมื่ออยู่ VLAN เดียวกัน (ทั้งคู่ใน `VLAN 1` หรือทั้งคู่ใน `VLAN 1<XX>`) แต่จะสื่อสารกันไม่ได้หากอยู่คนละ VLAN เนื่องจากไม่มีอุปกรณ์ Layer 3 ทำ Inter-VLAN Routing

## Verification

| Device | Command | ผลที่คาดหวัง |
| :--- | :--- | :--- |
| S2, S3, S4 | `show etherchannel summary` | `Po1` (LACP) และ `Po2` (PAgP) แสดงสถานะ `(SU)` และพอร์ตสมาชิกเป็น `(P)` |
| S2, S3, S4 | `show interfaces trunk` | ลิงก์ `Gig0/1`, `Po1`, `Po2` มีสถานะ `trunking` และอนุญาต VLAN `1`, `1<XX>` |
| S2, S3, S4 | `show spanning-tree vlan 1` | S3 เป็น Root Bridge และ `S4 Gig0/1` มีสถานะ `Altn BLK` |
| S2, S3, S4 | `show spanning-tree vlan 1<XX>` | S4 เป็น Root Bridge และ `S3 Po1` มีสถานะ `Altn BLK` |
| PC1 / PC2 | `ping <DEST_IP>` | Reply สำเร็จเมื่อทั้งสองเครื่องอยู่ใน VLAN เดียวกัน (`VLAN 1` หรือ `VLAN 1<XX>`) |

<!-- แปะรูปผลลัพธ์ show etherchannel summary ตรงนี้ -->
<!-- แปะรูปผลลัพธ์ show spanning-tree vlan 1 และ vlan 1<XX> ตรงนี้ -->
<!-- แปะรูปผลลัพธ์ ping ระหว่าง PC1 และ PC2 ตรงนี้ -->

## What I Learned
- การปรับค่า STP Priority แยกตาม VLAN บน PVST+ ช่วยทำ Load Balancing โดยแบ่งเส้นทางการส่งข้อมูลของแต่ละ VLAN ไปใช้คนละลิงก์แทนที่จะปล่อยให้ลิงก์สำรองถูก Block ทิ้งไว้ทั้งหมด
- การทำ EtherChannel (LACP/PAgP) ทำให้ STP มองกลุ่มพอร์ตเป็น Logical Port เดียวและลดค่า Path Cost ลงจากพอร์ตเดี่ยว ช่วยเพิ่มทั้งความเร็วและความเสถียรของลิงก์
- การตั้งค่า EtherChannel ต้องตรวจสอบให้พอร์ตสมาชิกทั้งสองฝั่งใช้โปรโตคอลและพารามิเตอร์ (เช่น Trunk, Speed/Duplex) ตรงกันก่อน จึงจะรวมกลุ่มเป็นสถานะ `SU/P` ได้สำเร็จ
- การไล่โครงสร้าง Spanning Tree ต้องพิจารณาตามลำดับ: Root Bridge (BID ต่ำสุด) → Root Path Cost → Sender BID → Port ID