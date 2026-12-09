# Two-Site Network: Multilayer Switching, VLSM, Classic STP, STP Toolkit & Static Routing

Simulasi jaringan dua kantor (kantor pusat dan cabang) menggunakan Cisco Packet Tracer. Studi kasus ini mencakup VLSM dengan summary per site, inter-VLAN routing di multilayer switch (SVI) dan router-on-a-stick, Spanning Tree klasik (PVST+) dengan pengaturan jalur menggunakan port cost dan port-priority, STP Toolkit (PortFast, BPDU Guard, BPDU Filter, Root Guard), serta static routing antar-site melalui WAN serial dan menuju internet.

## Studi Kasus: PT Bugis Logistik

| Site | Lokasi | Divisi |
|---|---|---|
| HQ | Makassar | STAFF, KEUANGAN, SERVER, MGMT |
| Cabang | Soppeng | PRODUKSI, ADMIN, MGMT |

Kedua site terhubung melalui WAN serial, dan akses internet melalui router HQ.

## Topologi

![Topologi Jaringan](topology/topology.png)

| Site | Perangkat | Model | Peran |
|---|---|---|---|
| Internet | R-ISP | 2911 | Simulasi internet, Loopback0 8.8.8.8/32 |
| HQ | R-HQ | 2911 + HWIC-2T | Router edge HQ, ke internet dan WAN |
| HQ | DSW1 | 3560 | Multilayer switch, gateway semua VLAN HQ, root bridge |
| HQ | ASW1, ASW2 | 2960 | Switch akses |
| Cabang | R-SPG | 2911 + HWIC-2T | Router cabang, router-on-a-stick |
| Cabang | CSW1, CSW2 | 2960 | Switch cabang, terhubung dua kabel paralel |

## VLAN & IP Addressing Plan

Base network: `172.20.0.0/22`, dibagi per site agar setiap site bisa diringkas menjadi satu summary.

**HQ Makassar** (summary `172.20.0.0/24`)

| VLAN | Nama | Subnet | Gateway (DSW1) |
|---|---|---|---|
| 10 | STAFF | 172.20.0.0/25 | 172.20.0.1 |
| 20 | KEUANGAN | 172.20.0.128/26 | 172.20.0.129 |
| 30 | SERVER | 172.20.0.192/28 | 172.20.0.193 |
| 99 | MGMT-HQ | 172.20.0.208/29 | 172.20.0.209 |
| - | Link R-HQ ↔ DSW1 | 172.20.0.216/30 | R-HQ .217, DSW1 .218 |

**Cabang Soppeng** (summary `172.20.1.0/24`)

| VLAN | Nama | Subnet | Gateway (R-SPG) |
|---|---|---|---|
| 40 | PRODUKSI | 172.20.1.0/25 | 172.20.1.1 |
| 50 | ADMIN | 172.20.1.128/27 | 172.20.1.129 |
| 99 | MGMT-SPG | 172.20.1.160/29 | 172.20.1.161 |

**WAN** (summary `172.20.2.0/29`)

| Link | Subnet | IP |
|---|---|---|
| WAN utama (serial) | 172.20.2.0/30 | R-HQ .1 (DCE), R-SPG .2 |
| WAN cadangan | 172.20.2.4/30 | R-HQ .5, R-SPG .6 (disiapkan untuk pengembangan) |

**Link internet**: `203.0.113.0/30` (R-HQ .1, R-ISP .2)

## Inter-VLAN Routing

- **HQ:** multilayer switch DSW1 dengan `ip routing`, SVI untuk VLAN 10, 20, 30, 99, dan routed port (`no switchport`) ke R-HQ.
- **Cabang:** router-on-a-stick di R-SPG dengan subinterface G0/0.40, .50, .99.
- Semua trunk memakai 802.1Q mode statis, `switchport nonegotiate`, native VLAN 999, dan allowed VLAN seminimal mungkin.
- Setiap switch layer 2 memiliki IP management di VLAN 99 dan `ip default-gateway`.

## Spanning Tree (Classic PVST+)

| Site | Root bridge | Secondary |
|---|---|---|
| HQ | DSW1 (priority 4096) | ASW1 (priority 8192) |
| Cabang | CSW1 (priority 4096) | - |

**Tantangan A (HQ, port cost):** khusus VLAN 10, port blocking di segmen ASW1-ASW2 dipindah ke ASW1, sementara ASW1 tetap ke root lewat jalur langsung. Caranya dengan menaikkan cost root port ASW1 (Fa0/1) khusus VLAN 10, sehingga root path cost yang diiklankan ASW1 lebih besar dari ASW2, tetapi masih lebih kecil dari jalur alternatif lewat ASW2.

**Tantangan B (Cabang, port-priority):** CSW1 dan CSW2 terhubung dua kabel paralel. VLAN 40 lewat Fa0/1 dan VLAN 50 lewat Fa0/2, dengan menurunkan port-priority Fa0/2 di CSW1 khusus VLAN 50:

```
CSW1(config)# interface f0/2
CSW1(config-if)# spanning-tree vlan 50 port-priority 64
```

Port-priority harus dipasang di switch upstream (root), karena switch downstream memilih root port berdasarkan port ID milik tetangganya.

## STP Toolkit

| Perangkat | Fitur |
|---|---|
| ASW1, ASW2 | PortFast dan BPDU Guard global (`spanning-tree portfast default`, `spanning-tree portfast bpduguard default`) |
| ASW1 (port printer) | BPDU Filter per interface |
| DSW1 Fa0/10 (server) | PortFast dan BPDU Guard per interface |
| DSW1 Fa0/1, Fa0/2 | Root Guard ke switch akses |
| CSW1, CSW2 (port PC) | PortFast dan BPDU Guard per interface |
| CSW1 G0/1 | `spanning-tree portfast trunk` ke router |

## Static Routing

```
R-ISP(config)# ip route 172.20.0.0 255.255.254.0 203.0.113.1      ! summary HQ + Cabang

R-HQ(config)#  ip route 0.0.0.0 0.0.0.0 203.0.113.2               ! ke internet
R-HQ(config)#  ip route 172.20.0.0 255.255.255.0 172.20.0.218     ! summary HQ lewat DSW1
R-HQ(config)#  ip route 172.20.1.0 255.255.255.0 172.20.2.2       ! summary Cabang lewat WAN

DSW1(config)#  ip route 0.0.0.0 0.0.0.0 172.20.0.217              ! default ke R-HQ

R-SPG(config)# ip route 172.20.0.0 255.255.255.0 172.20.2.1       ! summary HQ lewat WAN
R-SPG(config)# ip route 0.0.0.0 0.0.0.0 172.20.2.1                ! default ke HQ lewat WAN
```

R-ISP hanya butuh satu route `/23` untuk mencakup HQ (`172.20.0.0/24`) dan cabang (`172.20.1.0/24`).

## Pengujian

| Uji | Hasil | Bukti |
|---|---|---|
| PC HQ (VLAN 10) ke gateway VLAN 20 | Berhasil, 4/4 | [03](screenshot/03-hq-ipconfig-ping-antar-vlan.png) |
| PC HQ (VLAN 10) ke server HQ (VLAN 30) | Berhasil, 4/4 | [04](screenshot/04-hq-ping-server-dan-cabang.png) |
| PC HQ ke PC cabang (lewat WAN) | Berhasil, 4/4 | [04](screenshot/04-hq-ping-server-dan-cabang.png) |
| PC cabang (VLAN 40) ke server HQ (lewat WAN) | Berhasil | [01](screenshot/01-cabang-ipconfig-ping-server-hq.png) |
| PC cabang ke 8.8.8.8 | Berhasil, 4/4 | [02](screenshot/02-cabang-tracert-server-dan-internet.png) |
| STP cabang: VLAN 40 lewat Fa0/1, VLAN 50 lewat Fa0/2 | Sesuai | [05](screenshot/05-csw2-stp-vlan40-lewat-fa0-1.png), [06](screenshot/06-csw2-stp-vlan50-lewat-fa0-2.png) |
| STP HQ: VLAN 10 blocking di ASW1 Fa0/2 | Sesuai | [07](screenshot/07-asw1-stp-vlan10-tantangan-a.png) |
| Routing table R-HQ | Sesuai | [08](screenshot/08-r-hq-routing-table.png) |

### Ping dan tracert dari PC cabang

Paket dari cabang lewat R-SPG (172.20.1.1), WAN serial ke R-HQ (172.20.2.1), lalu ke DSW1 (172.20.0.218) atau langsung ke internet.

![PC cabang ke server HQ](screenshot/01-cabang-ipconfig-ping-server-hq.png)

![Tracert dan ping internet dari cabang](screenshot/02-cabang-tracert-server-dan-internet.png)

### Ping dari PC HQ

![PC HQ ke gateway VLAN 20](screenshot/03-hq-ipconfig-ping-antar-vlan.png)

![PC HQ ke server dan PC cabang](screenshot/04-hq-ping-server-dan-cabang.png)

### Spanning Tree

| CSW2 VLAN 40 (root port Fa0/1) | CSW2 VLAN 50 (root port Fa0/2) |
|---|---|
| ![STP VLAN 40](screenshot/05-csw2-stp-vlan40-lewat-fa0-1.png) | ![STP VLAN 50](screenshot/06-csw2-stp-vlan50-lewat-fa0-2.png) |

ASW1 VLAN 10: root port Fa0/1 (langsung ke DSW1), Fa0/2 blocking (Tantangan A).

![STP ASW1 VLAN 10](screenshot/07-asw1-stp-vlan10-tantangan-a.png)

### Routing Table R-HQ

![Routing table R-HQ](screenshot/08-r-hq-routing-table.png)

## Pelajaran dari Troubleshooting

- **Port-priority hanya berpengaruh dari switch upstream.** Saat CSW1 belum menjadi root, nilai port-priority di CSW1 tidak dibaca siapa pun. Selalu cek "This bridge is the root" sebelum menganalisis tabel port.
- **Root path cost yang diiklankan berasal dari root port.** Untuk memindahkan port blocking di segmen antar-switch akses, yang diubah adalah cost root port, bukan port di segmen tersebut.
- **Saat IP link point-to-point diubah, next-hop static route juga harus diubah.** Route dengan next-hop berupa IP milik router sendiri membuat traffic tidak bisa keluar.
- **`ip default-gateway` harus berada di subnet yang sama dengan IP management switch.**
- **Summary yang lebih besar berarti prefix yang lebih kecil:** HQ `/24`, HQ + Cabang `/23`.

## Struktur Folder

```
├── config/          # running-config tiap perangkat
├── screenshot/      # bukti pengujian (ping, tracert, STP, routing table)
├── topology/        # gambar topologi
├── topology.pkt     # file Cisco Packet Tracer
└── README.md
```

## Tools

- Cisco Packet Tracer 9.0
