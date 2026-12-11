# Panduan Praktikum Final Jaringan Komputer — Kelompok Prefix `192.199`

Dokumentasi lengkap perancangan jaringan, alokasi subnet VLSM, skrip bersih MikroTik RouterOS (`R1`, `R2`, `R3`) siap *import*, panduan eksekusi **FASE 1 & FASE 2** untuk **Pemegang Laptop Manajemen MikroTik** maupun **Pemegang Laptop Server `SRV-Yan`**, serta *checklist* verifikasi wajib.

> **Aturan Penting Sesi Offline:**
> - Pengerjaan Bagian B berdurasi **2 jam** + **30 menit** sesi penilaian oleh asisten penguji (tidak ada remedial).
> - Boleh membuka dokumentasi/catatan offline maupun referensi online, namun **DILARANG keras menggunakan AI Overview atau LLM** selama praktikum berlangsung.

---

## Pembagian Kerja: Laptop Manajemen vs Laptop Server vs PC Client

| Peran / Perangkat | Persiapan dari Rumah (FASE 1) | Eksekusi On The Spot di Lab (FASE 2 — 2 Jam) |
| :--- | :--- | :--- |
| **Laptop Manajemen MikroTik** *(Kamu)* | Rancang VLSM `192.199.0.0/22`, uji topologi di GNS3, dan siapkan 3 file skrip bersih (`config-R1.rsc`, `config-R2.rsc`, `config-R3.rsc`) serta **WinBox 4.5**. | Colok ke **Switch Mercusys** (`192.199.2.164/27`), reset ketiga RouterBOARD, set IP `ether5`, *import* file `.rsc`, sinkronisasi MAC address `SRV-Yan` di `R3`, dan pantau verifikasi. |
| **Laptop Server `SRV-Yan`** *(Teman)* | Install & konfigurasi `bind9` (zona `netics.org`), `nginx` (`www.netics.org`), dan `openssh-server` di VM Ubuntu; atur adapter ke **Bridged**. | Colok kabel LAN ke **`R3 ether1`**, berikan MAC address VM ke pemegang MikroTik, perbarui DHCP lease hingga dapat `192.199.2.130/27`, pasang `index.html` dari asisten, dan verifikasi layanan. |
| **PC Client LP2** *(Teman)* | Tidak ada persiapan khusus. | Colok ke masing-masing port LAN (`R1 ether1`, `R2 ether4`, `R3 ether4`), jalankan skenario uji ping, `nslookup`, web, SSH, dan cek log firewall. |

---

## 1. Perancangan Subnet VLSM (`192.199.0.0/22`)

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

## 2. Pemetaan Node & Port Koneksi Fisik (Lab LP2)

| Link / Segmen | Ujung 1 | Ujung 2 | Perangkat Fisik di Lab |
| :--- | :--- | :--- | :--- |
| **LAN RhodesIsland** | `R1 ether1` | `PC RhodesIsland` | PC Lab LP2 |
| **Link R1 - R2** | `R1 ether2` | `R2 ether2` | Kabel UTP antar-RouterBOARD |
| **Link R1 - R3** | `R1 ether3` | `R3 ether3` | Kabel UTP antar-RouterBOARD |
| **Link R2 - R3** | `R2 ether3` | `R3 ether2` | Kabel UTP antar-RouterBOARD |
| **LAN Ursus** | `R2 ether4` | `PC Ursus` | PC Lab LP2 |
| **LAN SRV-Yan** | `R3 ether1` | `SRV-Yan` | **Laptop Server Kelompok (VM Ubuntu Bridged)** |
| **LAN Laterano** | `R3 ether4` | `PC Laterano` | PC Lab LP2 |
| **Backbone** | `R1 ether5`, `R2 ether5`, `R3 ether5` | `SW-Backbone` (port bebas) | Switch Mercusys + **Laptop Manajemen MikroTik** |
| **NAT / WAN ITS** | `R1 ether4` | Kabel WAN Ruang LP2 | Jalur Internet Ethernet Ruang LP2 |

---

## 3. File Skrip `.rsc` Bersih (Siap Import ke RouterBOARD Fisik)

Ketiga skrip di bawah ini sudah dibersihkan dari perintah bawaan virtual CHR (`disable-running-check=no`) dan dilengkapi penghapusan IP `ether5` sementara agar perintah `/import` di RouterBOARD fisik berjalan mulus dari awal sampai akhir tanpa error.

### A. File `config-R1.rsc`

```rsc
/system identity set name=R1

# Hapus IP ether5 lama jika sudah dipasang manual saat setup Backbone
/ip address remove [find interface=ether5]

/ip address
add address=192.199.0.1/24 comment="LAN RhodesIsland" interface=ether1
add address=192.199.2.193/30 comment="Link R1-R2" interface=ether2
add address=192.199.2.197/30 comment="Link R1-R3" interface=ether3
add address=192.199.2.161/27 comment="Backbone" interface=ether5

/ip dhcp-client
add disabled=no interface=ether4 name=wan-its

/ip pool
add name=pool-rhodes ranges=192.199.0.11-192.199.0.254

/ip dhcp-server
add address-pool=pool-rhodes disabled=no interface=ether1 name=dhcp-rhodes

/ip dhcp-server network
add address=192.199.0.0/24 dns-server=192.199.2.130 gateway=192.199.0.1

/routing ospf instance
add name=default-v2 originate-default=if-installed router-id=1.1.1.1

/routing ospf area
add instance=default-v2 name=backbone

/routing ospf interface-template
add area=backbone interfaces=ether2,ether3 type=ptp
add area=backbone interfaces=ether1,ether5 passive

/ip firewall filter
add action=accept chain=forward comment="Allow Established/Related" connection-state=established,related
add action=drop chain=forward comment="Drop Invalid" connection-state=invalid

/ip firewall nat
add action=masquerade chain=srcnat out-interface=ether4
```

### B. File `config-R2.rsc`

```rsc
/system identity set name=R2

# Hapus IP ether5 lama jika sudah dipasang manual saat setup Backbone
/ip address remove [find interface=ether5]

/ip address
add address=192.199.2.194/30 comment="Link R1-R2" interface=ether2
add address=192.199.2.201/30 comment="Link R2-R3" interface=ether3
add address=192.199.1.1/24 comment="LAN Ursus" interface=ether4
add address=192.199.2.162/27 comment="Backbone" interface=ether5

/ip pool
add name=pool-ursus ranges=192.199.1.11-192.199.1.254

/ip dhcp-server
add address-pool=pool-ursus disabled=no interface=ether4 name=dhcp-ursus

/ip dhcp-server network
add address=192.199.1.0/24 dns-server=192.199.2.130 gateway=192.199.1.1

/routing ospf instance
add name=default-v2 router-id=2.2.2.2

/routing ospf area
add instance=default-v2 name=backbone

/routing ospf interface-template
add area=backbone interfaces=ether2,ether3 type=ptp
add area=backbone interfaces=ether4,ether5 passive

/ip firewall address-list
add address=192.199.0.0/24 comment=RhodesIsland list=allowed-to-ursus
add address=192.199.2.0/25 comment=Laterano list=allowed-to-ursus

/ip firewall filter
add action=accept chain=forward comment="Allow Established/Related" connection-state=established,related
add action=drop chain=forward comment="Drop Invalid" connection-state=invalid
add action=accept chain=forward comment="Rule 5: RhodesIsland & Laterano -> Ursus" dst-address=192.199.1.0/24 src-address-list=allowed-to-ursus
add action=drop chain=forward comment="Rule 4: Ursus -> Selain SRV-Yan" dst-address=!192.199.2.130 log=yes log-prefix="DROP-URSUS-OUT: " src-address=192.199.1.0/24
```

### C. File `config-R3.rsc`

```rsc
/system identity set name=R3

# Hapus IP ether5 lama jika sudah dipasang manual saat setup Backbone
/ip address remove [find interface=ether5]

/ip address
add address=192.199.2.129/27 comment="LAN SRV-Yan" interface=ether1
add address=192.199.2.202/30 comment="Link R2-R3" interface=ether2
add address=192.199.2.198/30 comment="Link R1-R3" interface=ether3
add address=192.199.2.1/25 comment="LAN Laterano" interface=ether4
add address=192.199.2.163/27 comment="Backbone" interface=ether5

/ip pool
add name=pool-yan ranges=192.199.2.136-192.199.2.158
add name=pool-laterano ranges=192.199.2.11-192.199.2.126

/ip dhcp-server
add address-pool=pool-yan disabled=no interface=ether1 name=dhcp-yan
add address-pool=pool-laterano disabled=no interface=ether4 name=dhcp-laterano

/ip dhcp-server lease
add address=192.199.2.130 comment=SRV-Yan mac-address=02:42:17:09:DC:00 server=dhcp-yan

/ip dhcp-server network
add address=192.199.2.0/25 dns-server=192.199.2.130 gateway=192.199.2.1
add address=192.199.2.128/27 dns-server=192.199.2.130 gateway=192.199.2.129

/routing ospf instance
add name=default-v2 router-id=3.3.3.3

/routing ospf area
add instance=default-v2 name=backbone

/routing ospf interface-template
add area=backbone interfaces=ether2,ether3 type=ptp
add area=backbone interfaces=ether1,ether4,ether5 passive

/ip firewall filter
add action=accept chain=forward comment="Allow Established/Related" connection-state=established,related
add action=drop chain=forward comment="Drop Invalid" connection-state=invalid
add action=accept chain=forward comment="Rule 1: DNS UDP -> SRV-Yan" dst-address=192.199.2.130 dst-port=53 protocol=udp
add action=accept chain=forward comment="Rule 1: DNS TCP & HTTP -> SRV-Yan" dst-address=192.199.2.130 dst-port=53,80 protocol=tcp
add action=accept chain=forward comment="Rule 1: ICMP -> SRV-Yan" dst-address=192.199.2.130 protocol=icmp
add action=accept chain=forward comment="Rule 2: RhodesIsland SSH -> SRV-Yan" dst-address=192.199.2.130 dst-port=22 protocol=tcp src-address=192.199.0.0/24
add action=drop chain=forward comment="Rule 3: Ruang Lain -> SRV-Yan Selain Layanan Diatas" dst-address=192.199.2.130 log=yes log-prefix="DROP-SRVYAN: "
```

---

## 4. Panduan Lengkap Laptop Server `SRV-Yan` (Untuk Rekan Pemegang VM Ubuntu)

> **Syarat Wajib:** VM Ubuntu harus berjalan di laptop anggota kelompok yang **berbeda** dari laptop manajemen MikroTik. Jika laptop server tidak memiliki port Ethernet bawaan, wajib membawa converter **USB-to-LAN**.

### FASE 1: Setup VM Ubuntu dari Rumah (Sebelum Masuk Lab)

#### Langkah 1: Install Paket Layanan (`bind9`, `nginx`, `openssh-server`)
Buka terminal di dalam VM Ubuntu, pastikan VM masih tersambung internet (NAT), lalu install seluruh paket yang dibutuhkan:
```bash
sudo apt update && sudo apt install -y bind9 bind9utils nginx openssh-server dnsutils curl
```

#### Langkah 2: Konfigurasi DNS Server Otoritatif (`netics.org`)
1. **Edit file `/etc/bind/named.conf.options`:**
   ```bash
   sudo nano /etc/bind/named.conf.options
   ```
   Ganti seluruh isinya menjadi konfigurasi berikut agar server menerima query DNS dari seluruh ruang (`RhodesIsland`, `Ursus`, `Laterano`) dan meneruskan query internet ke `1.1.1.1` / `8.8.8.8`:
   ```bind
   options {
       directory "/var/cache/bind";
       recursion yes;
       allow-query { any; };
       listen-on { any; };

       forwarders {
           1.1.1.1;
           8.8.8.8;
       };

       dnssec-validation auto;
       listen-on-v6 { any; };
   };
   ```

2. **Edit file `/etc/bind/named.conf.local`:**
   ```bash
   sudo nano /etc/bind/named.conf.local
   ```
   Tambahkan deklarasi zona master `netics.org`:
   ```bind
   zone "netics.org" {
       type master;
       file "/etc/bind/db.netics.org";
   };
   ```

3. **Buat file zona `/etc/bind/db.netics.org`:**
   ```bash
   sudo nano /etc/bind/db.netics.org
   ```
   Isi dengan record DNS yang mengarahkan `ns1.netics.org` dan `www.netics.org` ke IP `SRV-Yan` (`192.199.2.130`):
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

4. **Validasi sintaks dan restart BIND9:**
   ```bash
   sudo named-checkconf
   sudo named-checkzone netics.org /etc/bind/db.netics.org
   sudo systemctl enable --now bind9
   sudo systemctl restart bind9
   ```
   *Verifikasi:* Pastikan `named-checkzone` menampilkan **`OK`** dan `dig @127.0.0.1 www.netics.org +short` mengeluarkan **`192.199.2.130`**.

#### Langkah 3: Konfigurasi Web Server NGINX (`www.netics.org`)
1. **Edit konfigurasi virtual host default:**
   ```bash
   sudo nano /etc/nginx/sites-available/default
   ```
   Pastikan blok `server` memuat `server_name www.netics.org netics.org;`:
   ```nginx
   server {
       listen 80 default_server;
       listen [::]:80 default_server;

       root /var/www/html;
       index index.html index.htm;

       server_name www.netics.org netics.org;

       location / {
           try_files $uri $uri/ =404;
       }
   }
   ```
2. **Uji konfigurasi dan aktifkan autostart NGINX & SSH:**
   ```bash
   sudo nginx -t
   sudo systemctl enable --now nginx ssh
   sudo systemctl restart nginx
   ```
   *Verifikasi:* Pastikan `nginx -t` menampilkan `syntax is ok` dan `test is successful`.

#### Langkah 4: Ubah Network Adapter VM ke Bridged Adapter
1. Matikan sementara VM Ubuntu (`sudo poweroff`).
2. Colokkan converter **USB-to-LAN** (jika pakai) terlebih dahulu agar terdeteksi oleh sistem operasi host.
3. Buka pengaturan VM di **VirtualBox / VMware** $\rightarrow$ **Network**:
   - Ubah **Attached to** dari `NAT` menjadi **Bridged Adapter**.
   - Pada kolom **Name**, pilih nama kartu jaringan kabel fisik (**Ethernet** / **Realtek USB GbE**), **JANGAN** memilih adapter Wi-Fi.
   - Pastikan status **Cable Connected** tercentang.
4. Catat **MAC Address** virtual adapter VM dan pastikan kamu hafal **username & password** login Ubuntu (akan dipakai saat uji koneksi SSH dari `RhodesIsland`).

---

### FASE 2: Eksekusi On The Spot di Lab LP2 (Khusus Pemegang Laptop Server)

#### Langkah 1: Koneksi Fisik & Matikan Wi-Fi Host
1. Matikan **Wi-Fi** pada laptop host agar tidak terjadi konflik routing.
2. Sambungkan kabel UTP dari port **`R3 ether1`** ke port Ethernet (atau USB-to-LAN) laptop server.
3. Nyalakan VM Ubuntu.

#### Langkah 2: Sinkronisasi MAC Address & DHCP Static Lease dengan `R3`
1. Buka terminal di VM Ubuntu, lalu cek nama interface dan MAC address-nya:
   ```bash
   ip -br link
   ```
   Sebutkan kode **MAC Address** pada interface Ethernet VM (misal `enp0s3` atau `ens33`) kepada rekan pemegang laptop MikroTik agar didaftarkan pada *static lease* `192.199.2.130` di `R3`.
2. Setelah rekanmu mengonfirmasi MAC address sudah dipasang di `R3`, perbarui IP DHCP di VM Ubuntu:
   ```bash
   sudo dhclient -r && sudo dhclient
   ```
   *(Catatan: Jika pada Ubuntu versi terbaru perintah `dhclient` tidak ditemukan, jalankan `sudo netplan apply` atau matikan-nyalakan toggle Wired Connection di pojok kanan atas desktop Ubuntu).*
3. **Verifikasi IP:** Jalankan perintah:
   ```bash
   ip -br a
   ```
   Pastikan interface Ethernet VM sudah mendapatkan IP **`192.199.2.130/27`**.

#### Langkah 3: Pasang File `index.html` Resmi dari Asisten
1. Unduh atau salin file `index.html` yang diberikan asisten praktikum ke dalam direktori `/var/www/html/index.html` di VM Ubuntu:
   ```bash
   sudo cp /path/ke/index.html /var/www/html/index.html
   sudo chmod 644 /var/www/html/index.html
   sudo systemctl restart nginx
   ```
   *(Ganti `/path/ke/index.html` dengan lokasi folder tempat kamu menyimpan file tersebut, misalnya `~/Downloads/index.html`).*

#### Langkah 4: Verifikasi Layanan Lokal di `SRV-Yan` Sebelum Tes Lintas Ruang
Jalankan rangkaian pengecekan cepat ini di terminal VM Ubuntu untuk memastikan seluruh layanan siap diakses oleh `RhodesIsland`, `Ursus`, dan `Laterano`:
```bash
# 1. Pastikan ketiga service aktif (active/running)
systemctl is-active bind9 nginx ssh

# 2. Pastikan gateway R3 dan internet bisa di-ping
ping -c 3 192.199.2.129
ping -c 3 8.8.8.8

# 3. Pastikan resolusi DNS lokal dan halaman web merespons
dig @192.199.2.130 www.netics.org +short
curl -I [http://www.netics.org](http://www.netics.org)
```
*Verifikasi:* Ketiga service berstatus `active`, ping ke `192.199.2.129` dan `8.8.8.8` berhasil `0% packet loss`, `dig` mengembalikan `192.199.2.130`, dan `curl` mengembalikan `HTTP/1.1 200 OK`.

---

## 5. Panduan Lengkap FASE 2: Eksekusi On The Spot (Khusus Pemegang Laptop MikroTik)

### Persiapan Sebelum Masuk Ruang LP2
- Simpan ketiga file bersih `config-R1.rsc`, `config-R2.rsc`, dan `config-R3.rsc` di satu folder khusus di laptopmu.
- Pastikan aplikasi **WinBox 4.5** sudah siap dibuka tanpa internet, dan bawa converter **USB-to-LAN** jika laptopmu tidak memiliki port Ethernet bawaan.
- Matikan Wi-Fi laptop saat mulai menyambungkan kabel LAN di lab agar Windows tidak memprioritaskan jalur nirkabel.

### Langkah 1: Pasang Kabel Fisik Bareng Kelompok
- **Link antar-router:** hubungkan `R1 ether2` $\leftrightarrow$ `R2 ether2`, `R1 ether3` $\leftrightarrow$ `R3 ether3`, dan `R2 ether3` $\leftrightarrow$ `R3 ether2`.
- **Jalur Backbone:** colokkan `R1 ether5`, `R2 ether5`, `R3 ether5`, dan kabel LAN dari **laptopmu** ke port kosong di **Switch Mercusys**.
- **Client, Server, dan WAN:** hubungkan `R1 ether1` $\leftrightarrow$ PC RhodesIsland, `R1 ether4` $\leftrightarrow$ kabel WAN ruang LP2, `R2 ether4` $\leftrightarrow$ PC Ursus, `R3 ether4` $\leftrightarrow$ PC Laterano, dan `R3 ether1` $\leftrightarrow$ laptop temanmu yang menjalankan VM Ubuntu `SRV-Yan`.

### Langkah 2: Atur IP Statis di Laptop Manajemen
1. Tekan `Win + R`, ketik `ncpa.cpl`, lalu tekan **Enter**.
2. Klik kanan adapter **Ethernet** / **USB Ethernet** yang terhubung ke Switch Mercusys $\rightarrow$ **Properties** $\rightarrow$ klik dua kali **Internet Protocol Version 4 (TCP/IPv4)**.
3. Pilih **Use the following IP address**, isi:
   - **IP address:** `192.199.2.164`
   - **Subnet mask:** `255.255.255.224` (`/27`)
   - Kosongkan kolom lainnya, lalu klik **OK**.

### Langkah 3: Reset Ketiga RouterBOARD dan Pasang Identitas
1. Buka **WinBox 4.5**, masuk ke tab **Neighbors**, klik kolom **MAC Address** salah satu router, lalu klik **Connect**.
2. Buka **New Terminal** dan jalankan reset bersih tanpa konfigurasi bawaan:
   ```rsc
   /system reset-configuration no-defaults=yes skip-backup=yes
   ```
3. Tunggu router *reboot* sebentar, masuk kembali lewat MAC Address di tab **Neighbors**, lalu beri identitas sesuai colokan kabel fisiknya agar tidak tertukar:
   ```rsc
   /system identity set name=R1
   ```
4. Ulangi langkah reset dan penamaan yang sama untuk **R2** dan **R3**.

### Langkah 4: Pasang IP Backbone `ether5` dan Masuk Lewat IP
1. Di masing-masing terminal router yang baru di-reset, pasang IP `ether5` sesuai rancangan:
   - **Di `R1`:** `/ip address add address=192.199.2.161/27 interface=ether5`
   - **Di `R2`:** `/ip address add address=192.199.2.162/27 interface=ether5`
   - **Di `R3`:** `/ip address add address=192.199.2.163/27 interface=ether5`
2. Tutup jendela login MAC tadi, lalu buka 3 jendela WinBox baru melalui **IP Address** masing-masing router: `192.199.2.161`, `192.199.2.162`, dan `192.199.2.163`. *(Catatan: jika koneksi IP sempat tertahan Windows Firewall, kamu tetap aman masuk menggunakan MAC Address dari tab Neighbors).*

### Langkah 5: Upload dan Import File `.rsc` ke R1, R2, dan R3
1. Di WinBox **R1**, buka menu **Files**, lalu seret (*drag & drop*) file `config-R1.rsc` dari folder laptopmu ke dalam jendela **Files**.
2. Buka **New Terminal** di **R1**, lalu jalankan:
   ```rsc
   /import file-name=config-R1.rsc
   ```
3. Pastikan muncul pesan **`Script file loaded and executed successfully`** tanpa baris error merah.
4. Ulangi langkah *upload* dan `/import` yang sama untuk `config-R2.rsc` di **R2** dan `config-R3.rsc` di **R3**.

### Langkah 6: Cocokkan MAC Address VM Ubuntu `SRV-Yan` di R3
1. Pastikan laptop temanmu sudah terhubung ke `R3 ether1` dengan adapter VM di mode **Bridged** dan sudah menjalankan `sudo dhclient -r && sudo dhclient`.
2. Di WinBox **R3**, buka menu **IP $\rightarrow$ DHCP Server $\rightarrow$ Leases**.
3. Salin **MAC Address** dinamis milik VM Ubuntu yang baru muncul di interface `ether1`, tempelkan ke entri *static lease* `192.199.2.130` yang berkomentar `SRV-Yan`, lalu hapus lease dinamis lamanya.
4. Minta temanmu menjalankan ulang `sudo dhclient -r && sudo dhclient` di Ubuntu dan pastikan perintah `ip -br a` menampilkan IP **`192.199.2.130/27`**.

### Langkah 7: Verifikasi Dari Laptop Manajemen & Simpan Backup Akhir
1. **Cek Backbone dan OSPF:** jalankan `/routing ospf neighbor print` di R1, R2, dan R3 untuk memastikan semua tetangga berstatus `Full`, lalu cek `/ip route print` di R2 dan R3 untuk memastikan rute `0.0.0.0/0` dari R1 sudah terdistribusi.
2. **Cek WAN di R1:** jalankan `/ip dhcp-client print` di R1 hingga `ether4` berstatus `bound`, lalu tes `ping 8.8.8.8` dari terminal R1.
3. **Pantau Log Firewall:** minta temanmu di PC Laterano atau Ursus mencoba SSH ke `192.199.2.130` lalu pastikan muncul log `DROP-SRVYAN` di menu **Log** WinBox **R3**; minta temanmu di PC Ursus mencoba ping ke RhodesIsland atau `8.8.8.8` lalu pastikan muncul log `DROP-URSUS-OUT` di menu **Log** WinBox **R2**.
4. **Simpan Backup Akhir:** setelah semua tes lolos, jalankan `/system backup save name=final-R1` dan `/export file=final-R1` di tiap router (sesuaikan R1/R2/R3) sebagai arsip akhir saat dinilai asisten.

---

## 6. Checklist Verifikasi Wajib Sebelum Penilaian Asdos

- [ ] **Konektivitas Backbone:** Dari `R1` dapat melakukan `ping 192.199.2.162` (`R2`) dan `ping 192.199.2.163` (`R3`).
- [ ] **OSPF Neighbor & Routing Table:** `/routing ospf neighbor print` menampilkan status `Full` pada ketiga router; `/ip route print` pada `R2` dan `R3` memuat rute OSPF (`DAo`) termasuk default route `0.0.0.0/0` menuju `R1`.
- [ ] **DHCP & Static Lease:** Client `RhodesIsland`, `Ursus`, dan `Laterano` memperoleh IP sesuai pool DHCP dengan DNS `192.199.2.130`; `SRV-Yan` selalu mendapatkan `192.199.2.130`.
- [ ] **DNS & HTTP (`SRV-Yan`):** Dari seluruh ruang (`RhodesIsland`, `Ursus`, `Laterano`), perintah `nslookup www.netics.org` mengarah ke `192.199.2.130` dan akses browser/curl ke `http://www.netics.org` menampilkan halaman `index.html`.
- [ ] **Firewall Rule 1, 2, & 3 (Akses ke `SRV-Yan`):**
  - `RhodesIsland` berhasil melakukan SSH (`ssh user@192.199.2.130`) ke `SRV-Yan`.
  - `Laterano` dan `Ursus` gagal/timeout saat mencoba SSH ke `SRV-Yan`, dan log `DROP-SRVYAN` tercatat di `R3`.
- [ ] **Firewall Rule 4 & 5 (Isolasi `Ursus`):**
  - `RhodesIsland` dan `Laterano` dapat melakukan ping ke client di `Ursus`.
  - `Ursus` gagal melakukan ping ke `RhodesIsland`, `Laterano`, maupun `8.8.8.8`, dan log `DROP-URSUS-OUT` tercatat di `R2`.
  - `Ursus` tetap dapat melakukan ping dan membuka `http://www.netics.org` pada `SRV-Yan`.
