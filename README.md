# 🌐 Network Lab Portfolio

รวมแลปด้าน Computer Network ที่ได้ลงมือสร้าง ตั้งค่า และแก้ปัญหาด้วยตัวเอง  
แต่ละแลปประกอบด้วย Topology, คำสั่ง Config, ไฟล์โปรเจกต์ (`.pkt`), ผลการตรวจสอบ (Verification) และบันทึกสิ่งที่ได้เรียนรู้

> 👤 **ผู้จัดทำ:** กิตติพงศ์ ไชยายอง  
> 🎯 **เป้าหมาย:** Network Engineer / สอบ CCNA / CCNP Enterprise  
> 📫 **ติดต่อ:** kp.chaiyayong@gmail.com

---

## 📖 เกี่ยวกับ Repository นี้

Repository นี้ใช้บันทึกแลปที่ทำในรายวิชา Computer Network เพื่อเก็บเป็นประวัติการเรียนรู้และใช้เป็นโน้ตสำหรับทบทวนเนื้อหาทั้งภาคทฤษฎีและปฏิบัติ

---

## 🛠️ เครื่องมือที่ใช้

| หมวด | เครื่องมือ |
|---|---|
| Simulator | Cisco Packet Tracer |
| อุปกรณ์ / OS | Cisco IOS, Linux |
| อื่นๆ | PuTTY, Git & GitHub |

---

## 📚 สารบัญแลป

> สถานะ: ✅ เสร็จแล้ว · 🚧 กำลังทำ · 📝 วางแผนไว้

| # | แลป | แนวคิดหลัก | เครื่องมือ | สถานะ |
|---|---|---|---|---|
| 01 | [Basic Router & Static Route](./01-Basic_Router&Static_Route) | Basic Router Setup, Static Routing | Packet Tracer | ✅ |
| 02 | [RIPv2](./02-RIPv2) | Distance Vector Routing, RIPv2 | Packet Tracer | ✅ |
| 03 | [OSPF](./03-OSPF) | Link-State Routing, Single/Multi-Area OSPF | Packet Tracer | ✅ |
| 04 | [NAT](./04-NAT) | Static NAT, Dynamic NAT, PAT (Overload) | Packet Tracer | ✅ |
| 05 | [Switch & VLAN](./05-Internet_Switch&VLAN) | Basic Switch Setup, VLAN, Access/Trunk | Packet Tracer | ✅ |
| 06 | [VTP & Inter-VLAN Routing](./06-VTP%20&%20Inter-VLAN%20Routing) | VTP, Router-on-a-Stick, Inter-VLAN | Packet Tracer | ✅ |
| 07 | [STP](./07-STP) | Spanning Tree Protocol, Root Bridge, Port Roles | Packet Tracer | ✅ |
| 08 | [Link Aggregation](./08-Link_Arggregation) | EtherChannel (LACP, PAgP), PVST+ | Packet Tracer | ✅ |
| 09 | [Wireless LAN](./09-Wireless%20LAN) | Standalone AP, Lightweight AP, WLC, DHCP, RADIUS | Packet Tracer | ✅ |
| 10 | [ApplyLab](./ApplyLab) | แลปประยุกต์รวมเนื้อหาเครือข่าย | Packet Tracer | ✅ |

---

## 📂 โครงสร้างโฟลเดอร์

```text
network-lab-portfolio/
├── README.md
├── 01-Basic_Router&Static_Route/
│   ├── Basic_Route.pkt
│   ├── README.md          # วัตถุประสงค์, topology, config, verification
│   └── Topology.jpg
├── 02-RIPv2/
├── 03-OSPF/
├── 04-NAT/
├── 05-Internet_Switch&VLAN/
├── 06-VTP & Inter-VLAN Routing/
├── 07-STP/
├── 08-Link_Arggregation/
├── 09-Wireless LAN/
└── ApplyLab/
```

---

## 🧪 วิธีทำแลปซ้ำ

1. เปิดโฟลเดอร์ของแลปที่สนใจ แล้วอ่าน `README.md` (วัตถุประสงค์, Topology, ตาราง Addressing / VLAN)
2. เปิดไฟล์ `.pkt` ด้วย Cisco Packet Tracer **หรือ** สร้าง Topology ใหม่ตามรูปภาพ (`Topology.jpg`)
3. ตั้งค่าอุปกรณ์ตามคำสั่งในส่วน **Configuration** ของแต่ละแลป
4. รันคำสั่งในส่วน **Verification** เพื่อตรวจสอบและเทียบกับผลที่คาดหวัง

---