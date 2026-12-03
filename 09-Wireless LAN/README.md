# Lab 1: Standalone APs (Static IPs) & Router-on-a-Stick

## Objective
ออกแบบและตั้งค่าเครือข่ายไร้สายด้วย Standalone Access Points (AP1, AP2) ร่วมกับการแบ่ง VLAN และ Inter-VLAN Routing แบบ Router-on-a-Stick เพื่อเชื่อมโยงอุปกรณ์ในกลุ่ม `office`, `wireless` และ `server` โดยใช้ Static IP

## Topology
![alt text](image.png)

## Concepts
- **Standalone (Autonomous) AP:** Access Point ที่ตั้งค่าและบริหารจัดการแยกทีละตัว (SSID, Security, Channel) เหมาะกับเครือข่ายขนาดเล็ก และทำหน้าที่เป็น Bridge เชื่อม Wireless Client เข้าสู่เครือข่าย Wired ของ VLAN ที่เชื่อมต่ออยู่
- **Router-on-a-Stick:** ใช้ Physical Interface เดียวของ Router แบ่งเป็น Subinterface ตามจำนวน VLAN พร้อมทำ 802.1Q Encapsulation เพื่อทำหน้าที่เป็น Default Gateway และส่งต่อทราฟฟิกระหว่าง VLAN
- **Non-Overlapping Channels & WPA2-PSK:** การกำหนด Channel บนย่าน 2.4 GHz และ 5 GHz ให้ไม่ชนกันระหว่าง AP ช่วยลดสัญญาณรบกวน (Co-channel Interference) และใช้ WPA2-PSK เพื่อยืนยันตัวตนก่อนเชื่อมต่อ

## Addressing Table / VLAN Plan

### VLAN & Subnet Plan
| VLAN Name | VLAN ID | Switch Ports (S1) | Network / Subnet | Subnet Mask | Default Gateway (R1) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `server` | `<SERVER_VLAN>` | `Fa0/1 - 10` | `172.30.1<XX>.0/24` | `255.255.255.0` | `172.30.1<XX>.<GW_HOST>` |
| `office` | `<OFFICE_VLAN>` | `Fa0/11 - 20` | `172.10.1<XX>.0/24` | `255.255.255.0` | `172.10.1<XX>.<GW_HOST>` |
| `wireless` | `<WIRELESS_VLAN>` | `Fa0/21 - 24` | `172.20.1<XX>.0/24` | `255.255.255.0` | `172.20.1<XX>.<GW_HOST>` |

### Addressing Table
| Device | Interface / Type | IP Address | Subnet Mask | Default Gateway | VLAN |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R1 (1941)** | `<R1_INT>.<SERVER_VLAN>` | `172.30.1<XX>.<GW_HOST>` | `255.255.255.0` | - | `server` |
| **R1 (1941)** | `<R1_INT>.<OFFICE_VLAN>` | `172.10.1<XX>.<GW_HOST>` | `255.255.255.0` | - | `office` |
| **R1 (1941)** | `<R1_INT>.<WIRELESS_VLAN>` | `172.20.1<XX>.<GW_HOST>` | `255.255.255.0` | - | `wireless` |
| **PC1** | Wired | `172.10.1<XX>.<PC1_HOST>` | `255.255.255.0` | `172.10.1<XX>.<GW_HOST>` | `office` |
| **PC2** | Wired | `172.10.1<XX>.<PC2_HOST>` | `255.255.255.0` | `172.10.1<XX>.<GW_HOST>` | `office` |
| **SRV1 (Web)** | Wired | `172.30.1<XX>.<SRV1_HOST>` | `255.255.255.0` | `172.30.1<XX>.<GW_HOST>` | `server` |
| **AP1 (AC)** | Standalone AP | `172.20.1<XX>.<AP1_HOST>` | `255.255.255.0` | `172.20.1<XX>.<GW_HOST>` | `wireless` |
| **AP2 (N)** | Standalone AP | `172.20.1<XX>.<AP2_HOST>` | `255.255.255.0` | `172.20.1<XX>.<GW_HOST>` | `wireless` |
| **Laptop3, Laptop4, Tablet PC0, Smartphone0** | Wireless | `172.20.1<XX>.<CLIENT_HOST>` | `255.255.255.0` | `172.20.1<XX>.<GW_HOST>` | `wireless` |

### Wireless AP Plan
| Device | Model | SSID | Security / PSK | 2.4 GHz Channel | 5 GHz Channel |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **AP1** | AccessPoint-PT-AC | `<AP1_SSID>` | WPA2-PSK (`<AP1_PSK>`) | `<CH_24_AP1>` | `<CH_5_AP1>` |
| **AP2** | AccessPoint-PT-N | `<AP2_SSID>` | WPA2-PSK (`<AP2_PSK>`) | `<CH_24_AP2>` | `<CH_5_AP2>` |

## Configuration

### S1 (2960-24TT)
```ios
enable
configure terminal
hostname S1

! สร้าง VLAN ทั้ง 3 กลุ่ม
vlan <SERVER_VLAN>
 name server
vlan <OFFICE_VLAN>
 name office
vlan <WIRELESS_VLAN>
 name wireless
exit

! กำหนด Access Ports ตามช่วงพอร์ต
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan <SERVER_VLAN>
interface range FastEthernet0/11 - 20
 switchport mode access
 switchport access vlan <OFFICE_VLAN>
interface range FastEthernet0/21 - 24
 switchport mode access
 switchport access vlan <WIRELESS_VLAN>
exit

! กำหนด Trunk Port ไปยัง R1
interface <S1_TRUNK_PORT>
 switchport mode trunk
exit
```

### R1 (1941 — Router-on-a-Stick)
```ios
enable
configure terminal
hostname R1

interface <R1_INT>
 no shutdown
exit

interface <R1_INT>.<SERVER_VLAN>
 encapsulation dot1Q <SERVER_VLAN>
 ip address 172.30.1<XX>.<GW_HOST> 255.255.255.0
exit

interface <R1_INT>.<OFFICE_VLAN>
 encapsulation dot1Q <OFFICE_VLAN>
 ip address 172.10.1<XX>.<GW_HOST> 255.255.255.0
exit

interface <R1_INT>.<WIRELESS_VLAN>
 encapsulation dot1Q <WIRELESS_VLAN>
 ip address 172.20.1<XX>.<GW_HOST> 255.255.255.0
exit
```

### AP1, AP2 & End Devices (GUI)
- **AP1 & AP2:** ตั้งค่า `SSID`, `WPA2-PSK` (`<AP1_PSK>`, `<AP2_PSK>`), เลือก `2.4GHz` และ `5GHz Channel` ไม่ให้ซ้ำกัน
- **Wireless Clients & PCs & SRV1:** ตั้งค่า Static IP, Subnet Mask (`255.255.255.0`) และ Default Gateway ให้ตรงกับ VLAN ที่เชื่อมต่อ พร้อมเชื่อมต่อ Wi-Fi ตาม SSID/PSK ที่กำหนด และเปิดบริการ HTTP บน `SRV1 (Web)`

## Verification

| Device | Command / Action | ผลที่คาดหวัง |
| :--- | :--- | :--- |
| S1 | `show vlan brief` | พอร์ต `Fa0/1-10`, `Fa0/11-20`, `Fa0/21-24` อยู่ใน VLAN `server`, `office`, `wireless` ตามลำดับ |
| S1 | `show interfaces trunk` | พอร์ต `<S1_TRUNK_PORT>` มีสถานะ `trunking` และอนุญาตทั้ง 3 VLAN |
| R1 | `show ip interface brief` / `show ip route` | Subinterface ทั้ง 3 มีสถานะ `up/up` และมี Connected Routes ครบทั้ง 3 Subnet |
| Wireless Clients / PC1-2 | `ping 172.30.1<XX>.<SRV1_HOST>` และเปิด Web Browser | สามารถ `ping` ข้าม VLAN ไปยัง `PC` และเข้าหน้าเว็บของ `SRV1 (Web)` ได้สำเร็จ |

<!-- แปะรูปผลลัพธ์ show vlan brief / show ip route ตรงนี้ -->
<!-- แปะรูปผลลัพธ์การเชื่อมต่อ Wi-Fi และการเข้าเว็บ SRV1 ตรงนี้ -->

## What I Learned
- การเชื่อม Standalone AP เข้ากับ Access Port ของ Switch จะผูก Wireless Client ทั้งหมดของ AP นั้นให้อยู่ใน Broadcast Domain และ Subnet ของ VLAN เดียวกัน
- Router-on-a-Stick ช่วยให้เครือข่ายหลาย VLAN (`office`, `wireless`, `server`) สื่อสารข้ามกันได้โดยใช้สายเชื่อมต่อระหว่าง Switch กับ Router เพียงเส้นเดียวผ่าน 802.1Q Trunk
- เมื่อใช้ Standalone AP หลายตัวต้องวางแผน Channel และตั้งค่าความปลอดภัยแยกทีละอุปกรณ์ ซึ่งดูแลจัดการได้ยากขึ้นเมื่อจำนวน AP เพิ่มขึ้น

---

# Lab 2: Lightweight APs + WLC (DHCP & AAA)

## Objective
ออกแบบและตั้งค่าระบบเครือข่ายไร้สายแบบรวมศูนย์ด้วย Wireless LAN Controller (WLC) และ Lightweight APs (`LW AP1`–`LW AP3`) โดยจ่าย IP อัตโนมัติผ่าน DHCP Server และแยกการยืนยันตัวตนระหว่าง Guest (WPA2-PSK) กับ Staff (WPA2-Enterprise ร่วมกับ RADIUS/AAA Server)

## Topology
![alt text](image-1.png)

## Concepts
- **Split-MAC Architecture (WLC + Lightweight AP):** แยกหน้าที่การทำงานโดยให้ Lightweight AP จัดการงานระดับ Real-time (รับ-ส่งสัญญาณวิทยุ) และให้ WLC บริหารจัดการนโยบาย, SSID, Security และการตั้งค่าทั้งหมดแบบรวมศูนย์ผ่านอุโมงค์ **CAPWAP**
- **DHCP & WLC Discovery (Option 43):** `SRV2 (DHCP-DNS)` แจกจ่าย IP Address ให้ทั้ง Lightweight AP และ Wireless Clients พร้อมระบุ `WLC Address` ใน DHCP Pool เพื่อให้ AP ค้นหาและลงทะเบียน (Join) กับ WLC ได้อัตโนมัติ
- **WPA2-PSK vs. WPA2-Enterprise (802.1X / RADIUS):**
  - **Guest (`guest1<XX>-wifi`):** ใช้รหัสผ่านร่วมชุดเดียว (Pre-Shared Key) เพื่อความสะดวกในการเชื่อมต่อ
  - **Staff (`staff1<XX>-wifi`):** ใช้การยืนยันตัวตนรายบุคคลผ่าน `SRV3 (AAA)` ด้วยโปรโตคอล RADIUS เพิ่มความปลอดภัยและควบคุมสิทธิ์ผู้ใช้ได้ละเอียดกว่า

## Addressing Table / Wireless Plan

### Addressing Table (Subnet: `10.10.1<XX>.0/24`)
| Device | Role / Service | IP Address | Subnet Mask | Default Gateway | Assignment |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Gateway (1941)** | Gateway to Internet | `10.10.1<XX>.1` | `255.255.255.0` | - | Static |
| **SRV2** | DHCP-DNS Server | `10.10.1<XX>.<SRV2_HOST>` | `255.255.255.0` | `10.10.1<XX>.1` | Static |
| **WLC** | Wireless LAN Controller | `10.10.1<XX>.<WLC_HOST>` | `255.255.255.0` | `10.10.1<XX>.1` | Static (Mgnt) |
| **SRV3** | AAA (RADIUS) Server | `10.10.1<XX>.<SRV3_HOST>` | `255.255.255.0` | `10.10.1<XX>.1` | Static |
| **admin** | Management PC | `10.10.1<XX>.<ADMIN_HOST>` | `255.255.255.0` | `10.10.1<XX>.1` | Static / DHCP |
| **LW AP1–3, guest, employee1–2** | Lightweight APs & Clients | `10.10.1<XX>.101 - 200` | `255.255.255.0` | `10.10.1<XX>.1` | DHCP (`SRV2`) |

### WLAN (SSID) Plan on WLC
| WLAN | SSID | Security Mode | Authentication Details | Target Clients |
| :--- | :--- | :--- | :--- | :--- |
| **SSID1** | `guest1<XX>-wifi` | WPA2-PSK | Pre-Shared Key: `<PSK1>` | `guest` (Smartphone) |
| **SSID2** | `staff1<XX>-wifi` | WPA2-Enterprise (802.1X) | RADIUS Server: `10.10.1<XX>.<SRV3_HOST>` (`<RADIUS_SECRET>`) | `employee1`, `employee2` (Tablets) |

## Configuration

### Gateway (1941)
```ios
enable
configure terminal
hostname Gateway

interface <GW_INT>
 ip address 10.10.1<XX>.1 255.255.255.0
 no shutdown
exit
```

### SRV2 (DHCP-DNS) — GUI
- ตั้งค่า Static IP (`10.10.1<XX>.<SRV2_HOST>/24`) และ Gateway (`10.10.1<XX>.1`)
- เปิด **DHCP Service** สร้าง Pool:
  - Default Gateway: `10.10.1<XX>.1`
  - DNS Server: `10.10.1<XX>.<SRV2_HOST>`
  - Start IP: `10.10.1<XX>.101`, Subnet Mask: `255.255.255.0`, Maximum Users: `100` (ครอบคลุม `.101`–`.200`)
  - **WLC Address:** `10.10.1<XX>.<WLC_HOST>` (เพื่อให้ `LW AP1`–`LW AP3` ค้นหา WLC ได้)

### SRV3 (AAA / RADIUS) — GUI
- ตั้งค่า Static IP (`10.10.1<XX>.<SRV3_HOST>/24`) และ Gateway (`10.10.1<XX>.1`)
- เปิด **AAA Service (RADIUS)**:
  - เพิ่ม Network Client: Client Name `WLC`, Client IP `10.10.1<XX>.<WLC_HOST>`, Secret `<RADIUS_SECRET>`, Server Type `RADIUS`
  - สร้าง User Accounts สำหรับ `employee1` และ `employee2` (`<STAFF_USER>` / `<STAFF_PASS>`)

### WLC (WLC-PT) — GUI ผ่าน PC `admin`
1. เข้าหน้าจัดการ WLC ผ่าน Web Browser จากเครื่อง `admin` ไปที่ `https://10.10.1<XX>.<WLC_HOST>`
2. **Security → AAA → RADIUS → Authentication:** เพิ่ม RADIUS Server IP `10.10.1<XX>.<SRV3_HOST>` และ Shared Secret `<RADIUS_SECRET>` (Port `1812`)
3. **WLANs → Create New (`SSID1`):** ตั้งชื่อ `guest1<XX>-wifi`, เปิดสถานะ `Enabled`, เลือก Security `WPA+WPA2` → `WPA2 Policy` → `PSK` ใส่ `<PSK1>`
4. **WLANs → Create New (`SSID2`):** ตั้งชื่อ `staff1<XX>-wifi`, เปิดสถานะ `Enabled`, เลือก Security `WPA+WPA2` → `WPA2 Policy` → `802.1X` และเลือก RADIUS Server ที่เพิ่มไว้

### Wireless Clients — GUI
- **guest:** เชื่อมต่อ `guest1<XX>-wifi` ด้วย WPA2-PSK (`<PSK1>`) และรับ IP แบบ DHCP
- **employee1, employee2:** เชื่อมต่อ `staff1<XX>-wifi` ด้วย WPA2-Enterprise ใส่ `<STAFF_USER>` / `<STAFF_PASS>` และรับ IP แบบ DHCP

## Verification

| Device | Check / Command | ผลที่คาดหวัง |
| :--- | :--- | :--- |
| WLC (GUI) | `Wireless → Access Points → All APs` | `LW AP1`, `LW AP2`, `LW AP3` ลงทะเบียน (Joined) ครบทั้ง 3 ตัวและได้รับ IP ในช่วง `.101`–`.200` |
| WLC (GUI) | `Monitor → Clients` | แสดงรายชื่อ `guest`, `employee1`, `employee2` เชื่อมต่อตรงตาม SSID ของแต่ละกลุ่ม |
| Wireless Clients | `ipconfig` / Wireless Status | ได้รับ IP จาก DHCP ในช่วง `10.10.1<XX>.101`–`.200` และ Gateway `10.10.1<XX>.1` |
| Wireless Clients | `ping 10.10.1<XX>.1` | Reply สำเร็จ สามารถเข้าถึง Gateway และอุปกรณ์ในเครือข่ายได้ |

<!-- แปะรูปผลลัพธ์หน้า WLC All APs และ Clients ตรงนี้ -->
<!-- แปะรูปผลลัพธ์การเชื่อมต่อ Wi-Fi และ ping ของ guest / employee ตรงนี้ -->

## What I Learned
- การใช้ WLC ร่วมกับ Lightweight AP ช่วยลดภาระการตั้งค่าทีละตัว เมื่อสร้างหรือแก้ไข SSID บน WLC ระบบจะกระจายการตั้งค่าไปยัง AP ทุกตัวที่ Join อยู่โดยอัตโนมัติ
- การแจกจ่าย IP ผ่าน DHCP พร้อมกำหนดค่า WLC Address (Option 43) เป็นหัวใจสำคัญที่ทำให้ Lightweight AP สามารถค้นหาและเชื่อมต่อกับ WLC ได้โดยไม่ต้องตั้งค่า Static IP ให้ AP ทุกตัว
- การแยก WLAN ออกเป็น WPA2-PSK สำหรับ Guest และ WPA2-Enterprise (RADIUS) สำหรับ Staff ช่วยยกระดับความปลอดภัยในองค์กร เพราะสามารถจัดการและเพิกถอนสิทธิ์ผู้ใช้รายบุคคลจากศูนย์กลางได้