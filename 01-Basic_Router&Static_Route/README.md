# Lab: IPv4 Static Routing (Cisco Packet Tracer)

## Objective
ตั้งค่า static route บน router 3 ตัว (rW, rX, rY) เพื่อให้เครือข่ายฝั่ง PCA/HostB สื่อสารกับ ServerC ได้

## Topology
![Topology](Topology.jpg)

## Addressing Table
| Device | Interface | IP Address | Default Gateway |
|---|---|---|---|
| rW | Gig0/0 | 200.1.1.1/26 | - |
| rW | Gig0/1/0 | 199.1.1.1/30 | - |
| rX | Gig0/0/0 | 199.1.1.2/30 | - |
| rX | Gig0/1/0 | 199.1.1.5/30 | - |
| rY | Gig0/1/0 | 199.1.1.6/30 | - |
| rY | Gig0/0 | 200.1.1.129/26 | - |
| PCA | NIC | 200.1.1.2/26 | 200.1.1.1 |
| HostB | NIC | 200.1.1.3/26 | 200.1.1.1 |
| ServerC | NIC | 200.1.1.130/26 | 200.1.1.129 |

## Routing Plan
| Router | Connected Networks | Static Routes (Next Hop) |
|---|---|---|
| rW | 200.1.1.0/26, 199.1.1.0/30 | 199.1.1.4/30, 200.1.1.128/26 (199.1.1.2) |
| rX | 199.1.1.0/30, 199.1.1.4/30 | 200.1.1.0/26 (199.1.1.1), 200.1.1.128/26 (199.1.1.6) |
| rY | 199.1.1.4/30, 200.1.1.128/26 | 199.1.1.0/30, 200.1.1.0/26 (199.1.1.5) |

## Configuration

### rW
```
ip route 199.1.1.4 255.255.255.252 199.1.1.2
ip route 200.1.1.128 255.255.255.192 199.1.1.2
```

### rX
```
ip route 200.1.1.0 255.255.255.192 199.1.1.1
ip route 200.1.1.128 255.255.255.192 199.1.1.6
```

### rY
```
ip route 199.1.1.0 255.255.255.252 199.1.1.5
ip route 200.1.1.0 255.255.255.192 199.1.1.5
```

บันทึกค่าบน router ทุกตัว
```
copy running-config startup-config
```

## Verification
| Test | Command |
|---|---|
| ตรวจ routing table บน router | `show ip route` |
| HostB ไป ServerC | `ping 200.1.1.130` |
| ดูเส้นทางจาก PCA ไป ServerC | `tracert 200.1.1.130` |

<!-- แปะรูปผล show ip route, ping และ tracert ตรงนี้ -->

## What I Learned
- ความแตกต่างระหว่าง connected route และ static route
- การกำหนด next hop ให้ router แต่ละตัว
- ต้องมีเส้นทางทั้งขาไปและขากลับ การสื่อสารจึงจะสำเร็จ