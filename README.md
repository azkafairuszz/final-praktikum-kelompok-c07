# final-praktikum-kelompok-c07

# Panduan Praktikum Final Jaringan Komputer — Kelompok Prefix `192.199`

Dokumentasi lengkap perancangan jaringan, alokasi subnet VLSM, konfigurasi MikroTik RouterOS (`R1`, `R2`, `R3`), konfigurasi server Ubuntu (`SRV-Yan`), serta *checklist* pengujian untuk **Bagian A (Simulasi GNS3)** dan **Bagian B (Implementasi Fisik di Lab LP2)**.

> **Aturan Penting Sesi Offline:**
> - Pengerjaan Bagian B berdurasi **2 jam** + **30 menit** sesi penilaian oleh asisten penguji (tidak ada remedial).
> - Boleh membuka dokumentasi/catatan offline maupun referensi online, namun **DILARANG keras menggunakan AI Overview atau LLM** selama praktikum berlangsung.

---

## Pembagian Kerja: Setup dari Rumah vs On The Spot di Lab

| Tahap Pengerjaan | Dikerjakan dari Rumah (Persiapan & Bagian A) | Dikerjakan On The Spot di Lab (Bagian B — 2 Jam) |
| :--- | :--- | :--- |
| **Subnetting VLSM** | Hitung & kunci semua prefix, network, broadcast, dan pool DHCP dari `192.199.0.0/22`. | Langsung pakai tabel IP yang sudah final (tidak perlu hitung ulang). |
| **Router (`R1`, `R2`, `R3`)** | Simulasi penuh di GNS3 (IP, DHCP, OSPF, NAT, Firewall), lalu *export* file `.rsc` dan `.backup`. | Pasang kabel fisik, reset RouterBOARD, set IP `ether5`, lalu *import* `.rsc` via laptop manajemen di jaringan backbone. |
| **Server (`SRV-Yan`)** | Install & konfigurasi penuh `bind9`, `nginx`, dan `openssh-server` di VM Ubuntu pada satu laptop kelompok. | Colok kabel LAN laptop VM ke `R3 ether1` (mode **Bridged**), lalu sesuaikan MAC address VM pada *static lease* `R3`. |
| **Client Uji & WAN** | Simulasi menggunakan `netics-pc` dan node `NAT1` di GNS3. | Hubungkan PC LP2 ke port LAN masing-masing router dan kabel WAN ITS LP2 ke `R1 ether4`. |
| **Pengujian** | Uji seluruh skenario ping, OSPF, DNS, HTTP, dan firewall di GNS3 hingga 100% lolos. | Verifikasi ulang seluruh skenario di perangkat fisik sebelum sesi penilaian 30 menit dimulai. |

---

## Topologi GNS3

![Topologi GNS3](Topologi%20FP.png)

## 1. Perancangan Subnet VLSM (`192.199.0.0/22`)

<img width="1138" height="1479" alt="image" src="https://github.com/user-attachments/assets/53875bd2-f4fe-4534-ab42-41467db80e6f" />

Blok IP dasar kelompok adalah **`192.199.0.0/22`** (rentang `192.199.0.0` – `192.199.3.255`). Alokasi diurutkan dari kebutuhan host terbesar ke terkecil, dengan menyisihkan alamat awal pada segmen **Yan** agar IP *static lease* `SRV-Yan` (`192.199.2.130`) berada di luar pool DHCP.

| Segmen | Kebutuhan Host | Prefix | Network Address | Broadcast Address | Pool DHCP | IP Gateway / Interface |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **RhodesIsland** | 220 | `/24` | `192.199.0.0` | `192.199.0.255` | `192.199.0.11 - 192.199.0.254` | `192.199.0.1` (`R1 ether1`) |
| **Ursus** | 150 | `/24` | `192.199.1.0` | `192.199.1.255` | `192.199.1.11 - 192.199.1.254` | `192.199.1.1` (`R2 ether4`) |
| **Laterano** | 75 | `/25` | `192.199.2.0` | `192.199.2.127` | `192.199.2.11 - 192.199.2.126` | `192.199.2.1` (`R3 ether4`) |
| **Yan (`SRV-Yan`)** | 20 | `/27` | `192.199.2.128` | `192.199.2.159` | `192.199.2.136 - 192.199.2.158` | `192.199.2.129` (`R3 ether1`), Static `SRV-Yan`: `192.199.2.130` |
| **Backbone** | $\ge 2^{(3+1)} = 16$ interface | `/27` | `192.199.2.160` | `192.199.2.191` | `-` | `R1 ether5`: `.161`, `R2 ether5`: `.162`, `R3 ether5`: `.163` *(Laptop Manajemen: `.164`)* |
| **Link R1 - R2** | 2 | `/30` | `192.199.2.192` | `192.199.2.195` | `-` | `R1 ether2`: `.193`, `R2 ether2`: `.194` |
| **Link R1 - R3** | 2 | `/30` | `192.199.2.196` | `192.199.2.199` | `-` | `R1 ether3`: `.197`, `R3 ether3`: `.198` |
| **Link R2 - R3** | 2 | `/30` | `192.199.2.200` | `192.199.2.203` | `-` | `R2 ether3`: `.201`, `R3 ether2`: `.202` |

---

## 2. Pemetaan Node & Port Koneksi

| Link / Segmen | Ujung 1 | Ujung 2 | Keterangan Implementasi |
| :--- | :--- | :--- | :--- |
| **LAN RhodesIsland** | `R1 ether1` | `PC RhodesIsland` | `netics-pc` (GNS3) / PC LP2 (Fisik) |
| **Link R1 - R2** | `R1 ether2` | `R2 ether2` | Link Point-to-Point OSPF |
| **Link R1 - R3** | `R1 ether3` | `R3 ether3` | Link Point-to-Point OSPF |
| **Link R2 - R3** | `R2 ether3` | `R3 ether2` | Link Point-to-Point OSPF |
| **LAN Ursus** | `R2 ether4` | `PC Ursus` | `netics-pc` (GNS3) / PC LP2 (Fisik) |
| **LAN SRV-Yan** | `R3 ether1` | `SRV-Yan` | `netics-pc` (GNS3) / Laptop VM Ubuntu Bridged (Fisik) |
| **LAN Laterano** | `R3 ether4` | `PC Laterano` | `netics-pc` (GNS3) / PC LP2 (Fisik) |
| **Backbone** | `R1 ether5`, `R2 ether5`, `R3 ether5` | `SW-Backbone` (port bebas) | Ethernet Switch (GNS3) / Switch Mercusys + Laptop Manajemen (Fisik) |
| **NAT / WAN ITS** | `R1 ether4` | `NAT1` / Kabel WAN LP2 | Node `NAT1` (GNS3) / Ethernet WAN Ruang LP2 (Fisik) |

---

## FASE 1: Setup dari Rumah (Bagian A — GNS3 & VM Ubuntu)

### Langkah 1: Rakit Topologi di GNS3
1. Buat project GNS3 baru dan masukkan:
   - **3x MikroTik CHR** (`R1`, `R2`, `R3`)
   - **1x Ethernet Switch** (`SW-Backbone`)
   - **1x NAT** (`NAT1`)
   - **4x `netics-pc`** (`RhodesIsland`, `Ursus`, `Laterano`, `SRV-Yan`)
2. Hubungkan seluruh kabel sesuai **Tabel Pemetaan Node & Port Koneksi** di atas.

---

### Langkah 2: Konfigurasi Router MikroTik (`R1`, `R2`, `R3`)

Salin dan tempel skrip konfigurasi RouterOS v7 berikut pada masing-masing terminal router.

#### A. Skrip Konfigurasi `R1`
Mencakup IP addressing, DHCP Client & NAT Masquerade pada `ether4`, DHCP Server RhodesIsland dengan DNS `192.199.2.130`, OSPF (`originate-default=if-installed`, tanpa mengikutkan `ether4`), serta baseline stateful firewall.

```rsc
/system identity set name=R1

# 1. IP Addressing
/ip address
add address=192.199.0.1/24 interface=ether1 comment="LAN RhodesIsland"
add address=192.199.2.193/30 interface=ether2 comment="Link R1-R2"
add address=192.199.2.197/30 interface=ether3 comment="Link R1-R3"
add address=192.199.2.161/27 interface=ether5 comment="Backbone"

# 2. WAN & NAT Masquerade
/ip dhcp-client add interface=ether4 disabled=no
/ip firewall nat add chain=srcnat out-interface=ether4 action=masquerade

# 3. DHCP Server RhodesIsland (DNS menunjuk ke SRV-Yan)
/ip pool add name=pool-rhodes ranges=192.199.0.11-192.199.0.254
/ip dhcp-server add name=dhcp-rhodes interface=ether1 address-pool=pool-rhodes disabled=no
/ip dhcp-server network add address=192.199.0.0/24 gateway=192.199.0.1 dns-server=192.199.2.130

# 4. OSPF Dynamic Routing (ether4 uplink tidak diikutkan)
/routing ospf instance add name=default-v2 version=2 router-id=1.1.1.1 originate-default=if-installed
/routing ospf area add name=backbone area-id=0.0.0.0 instance=default-v2
/routing ospf interface-template
add area=backbone interfaces=ether2,ether3 type=ptp
add area=backbone interfaces=ether1,ether5 passive

# 5. Firewall Baseline Stateful
/ip firewall filter
add chain=forward connection-state=established,related action=accept comment="Allow Established/Related"
add chain=forward connection-state=invalid action=drop comment="Drop Invalid"
```

#### B. Skrip Konfigurasi `R2`
Mencakup IP addressing, DHCP Server Ursus, OSPF, serta Firewall **Policy Access Rule 4 & Rule 5** (mengizinkan trafik dari `RhodesIsland` dan `Laterano` masuk ke `Ursus`, serta memblokir trafik keluar dari `Ursus` ke tujuan mana pun selain `SRV-Yan` dengan logging).

```rsc
/system identity set name=R2

# 1. IP Addressing
/ip address
add address=192.199.2.194/30 interface=ether2 comment="Link R1-R2"
add address=192.199.2.201/30 interface=ether3 comment="Link R2-R3"
add address=192.199.1.1/24 interface=ether4 comment="LAN Ursus"
add address=192.199.2.162/27 interface=ether5 comment="Backbone"

# 2. DHCP Server Ursus
/ip pool add name=pool-ursus ranges=192.199.1.11-192.199.1.254
/ip dhcp-server add name=dhcp-ursus interface=ether4 address-pool=pool-ursus disabled=no
/ip dhcp-server network add address=192.199.1.0/24 gateway=192.199.1.1 dns-server=192.199.2.130

# 3. OSPF Dynamic Routing
/routing ospf instance add name=default-v2 version=2 router-id=2.2.2.2
/routing ospf area add name=backbone area-id=0.0.0.0 instance=default-v2
/routing ospf interface-template
add area=backbone interfaces=ether2,ether3 type=ptp
add area=backbone interfaces=ether4,ether5 passive

# 4. Firewall Policy Access (Rule 4 & Rule 5)
/ip firewall address-list
add list=allowed-to-ursus address=192.199.0.0/24 comment="RhodesIsland"
add list=allowed-to-ursus address=192.199.2.0/25 comment="Laterano"

/ip firewall filter
add chain=forward connection-state=established,related action=accept comment="Allow Established/Related"
add chain=forward connection-state=invalid action=drop comment="Drop Invalid"
add chain=forward src-address-list=allowed-to-ursus dst-address=192.199.1.0/24 action=accept comment="Rule 5: RhodesIsland & Laterano -> Ursus"
add chain=forward src-address=192.199.1.0/24 dst-address=!192.199.2.130 action=drop log=yes log-prefix="DROP-URSUS-OUT: " comment="Rule 4: Ursus -> Selain SRV-Yan"
```

#### C. Skrip Konfigurasi `R3`
Mencakup IP addressing, DHCP Server Yan (beserta *static lease* `192.199.2.130` untuk `SRV-Yan`), DHCP Server Laterano, OSPF, serta Firewall **Policy Access Rule 1, 2, & 3** (mengizinkan DNS/HTTP/ICMP dari seluruh ruang ke `SRV-Yan`, mengizinkan SSH khusus dari `RhodesIsland` ke `SRV-Yan`, dan memblokir layanan lainnya ke `SRV-Yan` dengan logging).

> **Catatan:** Ganti nilai `mac-address=00:00:00:00:00:01` pada bagian static lease sesuai dengan MAC address node `SRV-Yan` (di GNS3) maupun VM Ubuntu (saat praktikum fisik).

```rsc
/system identity set name=R3

# 1. IP Addressing
/ip address
add address=192.199.2.129/27 interface=ether1 comment="LAN SRV-Yan"
add address=192.199.2.202/30 interface=ether2 comment="Link R2-R3"
add address=192.199.2.198/30 interface=ether3 comment="Link R1-R3"
add address=192.199.2.1/25 interface=ether4 comment="LAN Laterano"
add address=192.199.2.163/27 interface=ether5 comment="Backbone"

# 2. DHCP Server Yan + Static Lease SRV-Yan (sesuaikan MAC address!)
/ip pool add name=pool-yan ranges=192.199.2.136-192.199.2.158
/ip dhcp-server add name=dhcp-yan interface=ether1 address-pool=pool-yan disabled=no
/ip dhcp-server network add address=192.199.2.128/27 gateway=192.199.2.129 dns-server=192.199.2.130
/ip dhcp-server lease add server=dhcp-yan address=192.199.2.130 mac-address=00:00:00:00:00:01 comment="SRV-Yan"

# 3. DHCP Server Laterano
/ip pool add name=pool-laterano ranges=192.199.2.11-192.199.2.126
/ip dhcp-server add name=dhcp-laterano interface=ether4 address-pool=pool-laterano disabled=no
/ip dhcp-server network add address=192.199.2.0/25 gateway=192.199.2.1 dns-server=192.199.2.130

# 4. OSPF Dynamic Routing
/routing ospf instance add name=default-v2 version=2 router-id=3.3.3.3
/routing ospf area add name=backbone area-id=0.0.0.0 instance=default-v2
/routing ospf interface-template
add area=backbone interfaces=ether2,ether3 type=ptp
add area=backbone interfaces=ether1,ether4,ether5 passive

# 5. Firewall Policy Access (Rule 1, 2, & 3)
/ip firewall filter
add chain=forward connection-state=established,related action=accept comment="Allow Established/Related"
add chain=forward connection-state=invalid action=drop comment="Drop Invalid"
add chain=forward dst-address=192.199.2.130 protocol=udp dst-port=53 action=accept comment="Rule 1: DNS UDP -> SRV-Yan"
add chain=forward dst-address=192.199.2.130 protocol=tcp dst-port=53,80 action=accept comment="Rule 1: DNS TCP & HTTP -> SRV-Yan"
add chain=forward dst-address=192.199.2.130 protocol=icmp action=accept comment="Rule 1: ICMP -> SRV-Yan"
add chain=forward src-address=192.199.0.0/24 dst-address=192.199.2.130 protocol=tcp dst-port=22 action=accept comment="Rule 2: RhodesIsland SSH -> SRV-Yan"
add chain=forward dst-address=192.199.2.130 action=drop log=yes log-prefix="DROP-SRVYAN: " comment="Rule 3: Ruang Lain -> SRV-Yan Selain Layanan Diatas"
```

---

### Langkah 3: Setup Server `SRV-Yan` (BIND9 DNS & NGINX)

Lakukan konfigurasi ini baik pada node `SRV-Yan` di GNS3 maupun pada **VM Ubuntu** di salah satu laptop kelompok (pastikan **berbeda** dengan laptop yang digunakan untuk mengelola MikroTik saat praktikum).

1. **Install paket DNS, Web Server, dan SSH Server:**
   ```bash
   sudo apt update && sudo apt install -y bind9 bind9utils nginx openssh-server
   ```

2. **Edit `/etc/bind/named.conf.options`:**
   Tambahkan `forwarders` (`1.1.1.1` dan `8.8.8.8`) serta `allow-query { any; };` agar seluruh segmen jaringan (`RhodesIsland`, `Ursus`, `Laterano`) dapat melakukan query DNS.
   ```bind
   options {
       directory "/var/cache/bind";
       recursion yes;
       allow-query { any; };

       forwarders {
           1.1.1.1;
           8.8.8.8;
       };

       dnssec-validation auto;
       listen-on-v6 { any; };
   };
   ```

3. **Edit `/etc/bind/named.conf.local`:**
   Daftarkan zona otoritatif `netics.org`.
   ```bind
   zone "netics.org" {
       type master;
       file "/etc/bind/db.netics.org";
   };
   ```

4. **Buat file zona `/etc/bind/db.netics.org`:**
   Arahkan `ns1.netics.org` dan `www.netics.org` ke IP `SRV-Yan` (`192.199.2.130`).
   ```bind
   $TTL    604800
   @       IN      SOA     ns1.netics.org. admin.netics.org. (
                                 2         ; Serial
                            604800         ; Refresh
                             86400         ; Retry
                           2419200         ; Expire
                            604800 )       ; Negative Cache TTL
   ;
   @       IN      NS      ns1.netics.org.
   @       IN      A       192.199.2.130
   ns1     IN      A       192.199.2.130
   www     IN      A       192.199.2.130
   ```

5. **Validasi konfigurasi BIND9 & restart layanan:**
   ```bash
   sudo named-checkconf
   sudo named-checkzone netics.org /etc/bind/db.netics.org
   sudo systemctl restart bind9
   ```

6. **Konfigurasi Web Server NGINX (`www.netics.org`):**
   - Salin file `index.html` yang disediakan asisten ke `/var/www/html/index.html`.
   - Sesuaikan `/etc/nginx/sites-available/default`:
     ```nginx
     server {
         listen 80 default_server;
         root /var/www/html;
         index index.html;
         server_name www.netics.org netics.org;

         location / {
             try_files $uri $uri/ =404;
         }
     }
     ```
   - Uji konfigurasi dan restart NGINX:
     ```bash
     sudo nginx -t && sudo systemctl restart nginx
     ```

7. **Pengaturan Network Adapter VM Ubuntu (Untuk Praktikum Fisik):**
   - Di VirtualBox / VMware, ubah pengaturan network VM menjadi **Bridged Adapter** yang diarahkan ke port Ethernet fisik (atau USB-to-LAN adapter) laptop tersebut.
   - Catat **MAC Address** interface VM tersebut.

---

### Langkah 4: Export Konfigurasi & Backup Biner di GNS3

Setelah seluruh pengujian di GNS3 berjalan sukses, simpan konfigurasi pada masing-masing router (`R1`, `R2`, `R3`) untuk memenuhi Bagian A nomor 11 sekaligus sebagai bahan eksekusi cepat di lab:

```rsc
# Jalankan di R1 (ganti R1 dengan R2 dan R3 pada router masing-masing)
/system backup save name=backup-R1
/export file=config-R1

/system backup save name=backup-R2
/export file=config-R2

/system backup save name=backup-R3
/export file=config-R3
```

Unduh file `config-R1.rsc`, `config-R2.rsc`, dan `config-R3.rsc` dari GNS3 ke **Laptop Manajemen**.

---

## FASE 2: Eksekusi On The Spot Saat Praktikum (Bagian B — 2 Jam)

### Langkah 1: Pemasangan Kabel & Reset RouterBOARD
1. Pasang seluruh kabel UTP pada **RouterBOARD `R1`, `R2`, `R3`**, **Switch Mercusys (`SW-Backbone`)**, **PC LP2** (`RhodesIsland`, `Ursus`, `Laterano`), **kabel Ethernet WAN ITS LP2** (`R1 ether4`), **Laptop Manajemen** (ke `SW-Backbone`), dan **Laptop VM Ubuntu** (ke `R3 ether1`).
2. Hubungkan ke masing-masing RouterBOARD melalui WinBox (tab *Neighbors* / MAC address) atau kabel console, lalu reset konfigurasi bawaan dan atur identitas router:
   ```rsc
   /system reset-configuration no-defaults=yes skip-backup=yes
   ```
   Setelah router *reboot*, masuk kembali dan set identitas (`R1`, `R2`, atau `R3`):
   ```rsc
   /system identity set name=R1
   ```

### Langkah 2: Setup `ether5` (Backbone) & Manajemen Terpusat
1. Pasang alamat IP pada interface `ether5` masing-masing RouterBOARD:
   - **Di `R1`:** `/ip address add address=192.199.2.161/27 interface=ether5`
   - **Di `R2`:** `/ip address add address=192.199.2.162/27 interface=ether5`
   - **Di `R3`:** `/ip address add address=192.199.2.163/27 interface=ether5`
2. Pada **Laptop Manajemen** yang terhubung ke Switch Mercusys, atur IP static adapter Ethernet:
   - **IP Address:** `192.199.2.164`
   - **Subnet Mask:** `255.255.255.224` (`/27`)
3. Buka 3 jendela WinBox/SSH dari Laptop Manajemen menuju `192.199.2.161`, `192.199.2.162`, dan `192.199.2.163`.

### Langkah 3: Import `.rsc` & Sinkronisasi MAC Address `SRV-Yan`
1. Unggah file `config-R1.rsc`, `config-R2.rsc`, dan `config-R3.rsc` ke masing-masing router via menu **Files** di WinBox, lalu jalankan perintah `/import file-name=config-R1.rsc` (atau *paste* langsung skrip dari Bagian A ke terminal masing-masing router).
2. Pastikan kabel LAN dari `R3 ether1` sudah terhubung ke **Laptop VM Ubuntu** (mode Bridged). Di dalam VM Ubuntu, minta DHCP lease baru:
   ```bash
   sudo dhclient -r && sudo dhclient
   ```
3. Cek di `R3` melalui menu **IP -> DHCP Server -> Leases** (atau `/ip dhcp-server lease print`), salin **MAC Address** VM Ubuntu yang terdeteksi, lalu tempelkan ke entri *static lease* `192.199.2.130` (`SRV-Yan`) dan hapus lease dinamis lamanya.
4. Jalankan kembali `sudo dhclient -r && sudo dhclient` di VM Ubuntu dan pastikan `ip a` menampilkan IP **`192.199.2.130/27`**.

---

## Checklist Verifikasi Wajib Sebelum Penilaian Asdos

Pastikan seluruh item berikut sudah diuji dan sesuai sebelum waktu 2 jam berakhir:

- [ ] **Konektivitas Backbone:** Dari `R1` dapat melakukan `ping 192.199.2.162` (`R2`) dan `ping 192.199.2.163` (`R3`).
- [ ] **OSPF Neighbor & Routing Table:** Perintah `/routing ospf neighbor print` menampilkan status `Full` pada ketiga router; `/ip route print` pada `R2` dan `R3` memuat rute OSPF (`DAo`) termasuk default route `0.0.0.0/0` menuju `R1`.
- [ ] **DHCP & Static Lease:** Client `RhodesIsland`, `Ursus`, dan `Laterano` memperoleh IP sesuai pool DHCP dengan DNS `192.199.2.130`; `SRV-Yan` selalu mendapatkan `192.199.2.130`.
- [ ] **DNS & HTTP (`SRV-Yan`):** Dari seluruh ruang (`RhodesIsland`, `Ursus`, `Laterano`), perintah `nslookup www.netics.org` mengarah ke `192.199.2.130` dan akses browser/curl ke `http://www.netics.org` menampilkan halaman `index.html`.
- [ ] **Firewall Rule 1 & 2 (Akses ke `SRV-Yan`):**
  - `RhodesIsland` berhasil melakukan SSH (`ssh user@192.199.2.130`) ke `SRV-Yan`.
  - `Laterano` dan `Ursus` gagal/timeout saat mencoba SSH ke `SRV-Yan`, dan log `DROP-SRVYAN` tercatat di `R3`.
- [ ] **Firewall Rule 4 & 5 (Isolasi `Ursus`):**
  - `RhodesIsland` dan `Laterano` dapat melakukan ping ke client di `Ursus`.
  - `Ursus` gagal melakukan ping ke `RhodesIsland`, `Laterano`, maupun `8.8.8.8`, dan log `DROP-URSUS-OUT` tercatat di `R2`.
  - `Ursus` tetap dapat melakukan ping dan membuka `http://www.netics.org` pada `SRV-Yan`.
