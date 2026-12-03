# Labs: VTP และ Inter-VLAN Routing (Cisco Packet Tracer)

> `xx` / `XXX` คือเลขประจำชุดแลป

---

## Lab 1: VTP (VLAN Trunking Protocol)

### Objective
ศึกษาการกระจายข้อมูล VLAN ระหว่าง switch ด้วย VTP version 2 และความต่างของโหมด Server, Client, Transparent

### Topology
![Topology](VTP.jpg)

### VTP Plan
| Switch | VTP Mode | Trunk Ports |
|---|---|---|
| S1 | Server | Fa0/1-2 |
| S2 | Transparent | Fa0/1-4 |
| S3 | Client | Fa0/1-2 |
| S4 | Server | Fa0/1, Fa0/3 |

### Configuration
เริ่มจาก switch ที่มีเฉพาะ VLAN 1 (ในช่วง 1-1001) ตัวอย่างบน S1
```
interface range fa0/1-2
 switchport mode trunk
exit
vtp domain networkXXX
vtp password <password>
vtp version 2
vtp mode server
```
S2 ใช้ `vtp mode transparent` และ S3 ใช้ `vtp mode client`

### การทดลองและผลที่คาดหวัง
| การทดลอง | ผลที่คาดหวัง |
|---|---|
| สร้าง VLAN 1xx, 2xx บน S1 | S3 และ S4 ได้รับ VLAN แต่ S2 ไม่นำไปใช้ |
| สร้าง VLAN xx1-xx5 บน S2 | มีเฉพาะบน S2 |
| สร้าง VLAN 3xx บน S3 | สร้างไม่ได้ เพราะเป็น Client |
| สร้าง VLAN 4xx บน S4 | S1 และ S3 ได้รับ VLAN |
| ลบ VLAN 2xx บน S1 | VLAN หายจาก S1, S3 และ S4 |

### Verification
`show vtp status`, `show vlan brief`, `show interfaces trunk`

<!-- แปะรูปผลทดสอบ VTP ตรงนี้ -->

### What I Learned
- Server สร้างและลบ VLAN ได้ ส่วน Client รับข้อมูลจาก VTP
- Transparent ส่งต่อ VTP advertisement แต่จัดการ VLAN ของตัวเองแยกต่างหาก
- การเปลี่ยน VLAN บน Server มีผลทั้ง domain จึงต้องระวัง

---

## Lab 2: Inter-VLAN Routing (Router-on-a-Stick)

### Objective
ใช้ router ตัวเดียวผ่าน subinterface เพื่อให้ VLAN ต่างกันสื่อสารกันได้

### Topology
![Topology](RouteOnStick.jpg)

### VLAN & IP Plan
| VLAN | ชื่อ | Subnet | Gateway (usable IP สุดท้าย) | Ports บน S1, S2 |
|---|---|---|---|---|
| 1xx | IT | 10.10.1xx.96/27 | 10.10.1xx.126 | F0/1-5 |
| 3xx | HR | 10.10.1xx.64/28 | 10.10.1xx.78 | F0/11-15 |
| 5xx | Management | 192.168.1xx.0/24 | 192.168.1xx.254 | SVI |

### Configuration

#### S1 และ S2
```
vlan 1xx
 name IT
vlan 3xx
 name HR
vlan 5xx
 name Management
interface range f0/1-5
 switchport mode access
 switchport access vlan 1xx
interface range f0/11-15
 switchport mode access
 switchport access vlan 3xx
interface g0/1
 switchport mode trunk
interface vlan 5xx
 ip address 192.168.1xx.<host> 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.1xx.254
```

#### S2: trunk ไปยัง router
```
interface g0/2
 switchport mode trunk
```

#### R1
```
interface g0/0
 no shutdown
interface g0/0.1
 encapsulation dot1Q 1xx
 ip address 10.10.1xx.126 255.255.255.224
interface g0/0.3
 encapsulation dot1Q 3xx
 ip address 10.10.1xx.78 255.255.255.240
interface g0/0.5
 encapsulation dot1Q 5xx
 ip address 192.168.1xx.254 255.255.255.0
```

### Verification
| Test | Command |
|---|---|
| PC1 ไป PC4 (ข้าม VLAN) | `ping <IP ของ PC4>` |
| PC ไป switch | `ping <IP ของ SVI>` |
| Routing table ของ R1 | `show ip route` |
| MAC address table ของ S1 | `show mac address-table` |

<!-- แปะรูปผลทดสอบ Router-on-a-Stick ตรงนี้ -->

### What I Learned
- Subinterface แต่ละตัวทำหน้าที่เป็น gateway ของหนึ่ง VLAN
- ลิงก์ระหว่าง switch กับ router ต้องเป็น trunk และใช้ 802.1Q
- Switch ต้องมี default gateway เพื่อสื่อสารกับ subnet อื่น