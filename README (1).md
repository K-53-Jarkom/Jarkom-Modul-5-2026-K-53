# Laporan Resmi Praktikum Modul 5 — Operation Geofront

**Komunikasi Data & Jaringan Komputer 2026 — Departemen Teknologi Informasi ITS**

| | |
|---|---|
| Kelompok | K53 (Kelas C, server GNS3 `10.4.89.250`) |
| Prefix IP | `10.90.0.0/16` |
| Anggota 1 | Annabel Clarissa — NRP 5027251016 (mengerjakan soal 1–10) |
| Anggota 2 | *[isi nama dan NRP]* |
| Image docker | `ardhptr21/alpinet:latest` (semua node docker) |

## Daftar Isi
- [Topologi dan konvensi](#topologi-dan-konvensi)
- [Soal 1 — VLSM](#soal-1--markas-tanpa-peta-vlsm)
- [Soal 2 — IP router dan forwarding](#soal-2--geofront-gelap-gulita)
- [Soal 3 — Routing statis](#soal-3--pulau-pulau-yang-terpisah)
- [Soal 4 — NAT](#soal-4--haus-kabar-dari-dunia-luar)
- [Soal 5 — Firewall Gendo](#soal-5--pintu-depan-dikunci-rapat)
- [Soal 6 — IP statis node](#soal-6--alamat-para-pilot)
- [Soal 7 — MAGI](#soal-7--membangunkan-magi)
- [Soal 8 — Kondisi normal](#soal-8--mengenali-kondisi-normal)
- [Soal 9 — Sabotase routing](#soal-9--jalur-belakang-diutak-atik)
- [Soal 10 — Sabotase NAT](#soal-10--para-pilot-terkunci-di-dalam)

## Topologi dan konvensi

Topologi terdiri dari 17 router (Gendou sebagai pusat, terhubung ke NAT1), switch GNS3 bawaan, dan 25 node host. Pohon router: Gendou memiliki anak Hikari, Yui, Fuyutsuki, Misato, Shigeru, Asuka, dan Kaji. Hikari → Kaworu; Yui → Rei, Shinji, Mari; Fuyutsuki → Maya, Toji; Shigeru → Makoto; Asuka → Kensuke, Ritsuko. Jadi ada 16 link antar-router dan 17 LAN.

Aturan penomoran interface yang dipakai pada semua router: `eth0` ke router di atasnya (Gendou: ke NAT1), `eth1` ke switch LAN-nya, `eth2` dan seterusnya ke router anak.

| Router | Interface → tujuan |
|---|---|
| Gendou | eth0 → NAT1 (DHCP); eth1 → Switch-Cmd; eth2 → link ke Hikari; eth3 → link ke Yui; eth4 → link ke Fuyutsuki; eth5 → link ke Misato; eth6 → link ke Shigeru; eth7 → link ke Asuka; eth8 → link ke Kaji |
| Rei | eth0 → uplink ke Yui; eth1 → Switch-Quarters |
| Hikari | eth0 → uplink ke Gendou; eth1 → Switch-Comm; eth2 → link ke Kaworu |
| Yui | eth0 → uplink ke Gendou; eth1 → Switch-Hangar; eth2 → link ke Rei; eth3 → link ke Shinji; eth4 → link ke Mari |
| Kensuke | eth0 → uplink ke Asuka; eth1 → Switch-Bunker |
| Maya | eth0 → uplink ke Fuyutsuki; eth1 → Switch-Medic |
| Kaworu | eth0 → uplink ke Hikari; eth1 → Switch-Relay |
| Shinji | eth0 → uplink ke Yui; eth1 → Switch-Garden |
| Mari | eth0 → uplink ke Yui; eth1 → Switch-Dock |
| Ritsuko | eth0 → uplink ke Asuka; eth1 → Switch-Lab |
| Fuyutsuki | eth0 → uplink ke Gendou; eth1 → Switch-Terminal; eth2 → link ke Maya; eth3 → link ke Toji |
| Misato | eth0 → uplink ke Gendou; eth1 → Switch-Cage |
| Toji | eth0 → uplink ke Fuyutsuki; eth1 → Switch-Dogma |
| Shigeru | eth0 → uplink ke Gendou; eth1 → Switch-Monolith; eth2 → link ke Makoto |
| Makoto | eth0 → uplink ke Shigeru; eth1 → Switch-Radar |
| Asuka | eth0 → uplink ke Gendou; eth1 → Switch-Archive; eth2 → link ke Kensuke; eth3 → link ke Ritsuko |
| Kaji | eth0 → uplink ke Gendou; eth1 → Switch-Intel |

Semua script ditaruh di `/root` pada node masing-masing. Setiap script dapat dijalankan berulang (idempotent). Seluruh script didaftarkan ke `/root/boot.sh` sehingga setelah project dibuka kembali cukup menjalankan `sh /root/boot.sh` di tiap node.

## Soal 1 — Markas tanpa peta (VLSM)

**Yang diminta:** membagi prefix `10.90.0.0/16` dengan VLSM untuk 17 LAN dan 16 link router, memakai prefix terkecil yang muat, urut dari kebutuhan terbesar; menampilkan tabel, gambar pohon IP dengan jalur Dummy-Plug → Armisael dilingkari, dan menjelaskan hitungan satu subnet.

### Aturan hitung
- Kebutuhan alamat usable satu LAN = jumlah host + 1 alamat gateway (interface router).
- Link router–router butuh 2 alamat (kedua ujung) → `/30`.
- Jumlah alamat usable satu blok = 2^n − 2, dengan n = jumlah bit host (32 − prefix). Dipilih n terkecil yang memenuhi kebutuhan.
- Urutan alokasi: ukuran blok terbesar dulu; jika ukuran sama, LAN lebih dulu daripada link; jika masih sama, ikut urutan tabel soal. Link diurutkan mengikuti urutan tabel router anak di sisi bawah link.
- Alokasi dimulai dari `10.90.0.0` dan setiap blok disejajarkan pada kelipatan ukurannya.

### Contoh hitungan satu subnet: Switch-Quarters

1. Kebutuhan: 500 host + 1 gateway (Rei) = **501** alamat usable.
2. Cari n terkecil dengan 2^n − 2 ≥ 501: 2^8 − 2 = 254 (kurang); 2^9 − 2 = 510 (cukup). Jadi n = 9 bit host.
3. Prefix = 32 − 9 = **/23** (blok 512 alamat).
4. Karena paling besar, blok ini dialokasikan pertama dari awal prefix: network `10.90.0.0/23`.
5. Gateway = usable pertama = `10.90.0.1` (Rei). Node Quarters = `10.90.0.2`. Broadcast = alamat terakhir blok = `10.90.1.255`.
6. Terpakai 501 dari 510 usable → sisa **9**. Blok berikutnya mulai di `10.90.2.0`.

Catatan hitungan yang sering keliru: Switch-Garden butuh 14 host + 1 gateway = 15 alamat, padahal `/28` hanya punya 14 usable, sehingga harus `/27`. Switch-Lab butuh 3 + 2 + 1 = 6 alamat → `/29` pas (6 usable).

### Tabel VLSM

Keterangan kolom: **Usable** = 2^n − 2; **Kebutuhan** = host + 1 gateway (link = 2); **Sisa** = Usable − Kebutuhan; **IP terpakai** = alamat yang benar-benar dipasang di topologi (1 gateway + 1 IP per container, karena satu container mewakili satu grup host; link = 2). File CSV: [`vlsm-table.csv`](vlsm-table.csv).

| No | Subnet | Network | Prefix | Gateway | Broadcast | Usable | Kebutuhan | Sisa | IP terpakai |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Switch-Quarters | `10.90.0.0/23` | /23 | `10.90.0.1` | `10.90.1.255` | 510 | 501 | 9 | 2 |
| 2 | Switch-Comm | `10.90.2.0/24` | /24 | `10.90.2.1` | `10.90.2.255` | 254 | 201 | 53 | 2 |
| 3 | Switch-Hangar | `10.90.3.0/25` | /25 | `10.90.3.1` | `10.90.3.127` | 126 | 101 | 25 | 2 |
| 4 | Switch-Bunker | `10.90.3.128/26` | /26 | `10.90.3.129` | `10.90.3.191` | 62 | 56 | 6 | 2 |
| 5 | Switch-Medic | `10.90.3.192/27` | /27 | `10.90.3.193` | `10.90.3.223` | 30 | 27 | 3 | 3 |
| 6 | Switch-Relay | `10.90.3.224/27` | /27 | `10.90.3.225` | `10.90.3.255` | 30 | 26 | 4 | 2 |
| 7 | Switch-Garden | `10.90.4.0/27` | /27 | `10.90.4.1` | `10.90.4.31` | 30 | 15 | 15 | 2 |
| 8 | Switch-Dock | `10.90.4.32/28` | /28 | `10.90.4.33` | `10.90.4.47` | 14 | 13 | 1 | 2 |
| 9 | Switch-Lab | `10.90.4.48/29` | /29 | `10.90.4.49` | `10.90.4.55` | 6 | 6 | 0 | 3 |
| 10 | Switch-Terminal | `10.90.4.56/29` | /29 | `10.90.4.57` | `10.90.4.63` | 6 | 4 | 2 | 4 |
| 11 | Switch-Cage | `10.90.4.64/29` | /29 | `10.90.4.65` | `10.90.4.71` | 6 | 4 | 2 | 4 |
| 12 | Switch-Dogma | `10.90.4.72/29` | /29 | `10.90.4.73` | `10.90.4.79` | 6 | 3 | 3 | 3 |
| 13 | Switch-Monolith | `10.90.4.80/29` | /29 | `10.90.4.81` | `10.90.4.87` | 6 | 3 | 3 | 3 |
| 14 | Switch-Radar | `10.90.4.88/29` | /29 | `10.90.4.89` | `10.90.4.95` | 6 | 5 | 1 | 2 |
| 15 | Switch-Archive | `10.90.4.96/30` | /30 | `10.90.4.97` | `10.90.4.99` | 2 | 2 | 0 | 2 |
| 16 | Switch-Intel | `10.90.4.100/30` | /30 | `10.90.4.101` | `10.90.4.103` | 2 | 2 | 0 | 2 |
| 17 | Switch-Cmd | `10.90.4.104/30` | /30 | `10.90.4.105` | `10.90.4.107` | 2 | 2 | 0 | 2 |
| 18 | Yui-Rei | `10.90.4.108/30` | /30 | `10.90.4.109` | `10.90.4.111` | 2 | 2 | 0 | 2 |
| 19 | Gendou-Hikari | `10.90.4.112/30` | /30 | `10.90.4.113` | `10.90.4.115` | 2 | 2 | 0 | 2 |
| 20 | Gendou-Yui | `10.90.4.116/30` | /30 | `10.90.4.117` | `10.90.4.119` | 2 | 2 | 0 | 2 |
| 21 | Asuka-Kensuke | `10.90.4.120/30` | /30 | `10.90.4.121` | `10.90.4.123` | 2 | 2 | 0 | 2 |
| 22 | Fuyutsuki-Maya | `10.90.4.124/30` | /30 | `10.90.4.125` | `10.90.4.127` | 2 | 2 | 0 | 2 |
| 23 | Hikari-Kaworu | `10.90.4.128/30` | /30 | `10.90.4.129` | `10.90.4.131` | 2 | 2 | 0 | 2 |
| 24 | Yui-Shinji | `10.90.4.132/30` | /30 | `10.90.4.133` | `10.90.4.135` | 2 | 2 | 0 | 2 |
| 25 | Yui-Mari | `10.90.4.136/30` | /30 | `10.90.4.137` | `10.90.4.139` | 2 | 2 | 0 | 2 |
| 26 | Asuka-Ritsuko | `10.90.4.140/30` | /30 | `10.90.4.141` | `10.90.4.143` | 2 | 2 | 0 | 2 |
| 27 | Gendou-Fuyutsuki | `10.90.4.144/30` | /30 | `10.90.4.145` | `10.90.4.147` | 2 | 2 | 0 | 2 |
| 28 | Gendou-Misato | `10.90.4.148/30` | /30 | `10.90.4.149` | `10.90.4.151` | 2 | 2 | 0 | 2 |
| 29 | Fuyutsuki-Toji | `10.90.4.152/30` | /30 | `10.90.4.153` | `10.90.4.155` | 2 | 2 | 0 | 2 |
| 30 | Gendou-Shigeru | `10.90.4.156/30` | /30 | `10.90.4.157` | `10.90.4.159` | 2 | 2 | 0 | 2 |
| 31 | Shigeru-Makoto | `10.90.4.160/30` | /30 | `10.90.4.161` | `10.90.4.163` | 2 | 2 | 0 | 2 |
| 32 | Gendou-Asuka | `10.90.4.164/30` | /30 | `10.90.4.165` | `10.90.4.167` | 2 | 2 | 0 | 2 |
| 33 | Gendou-Kaji | `10.90.4.168/30` | /30 | `10.90.4.169` | `10.90.4.171` | 2 | 2 | 0 | 2 |

Seluruh alokasi berakhir di `10.90.4.171`; sisa ruang `10.90.4.172` hingga `10.90.255.255` tidak terpakai.

### Alamat node
Gateway = usable pertama. Node diberi usable berikutnya sesuai urutan nama node pada switch di gambar topologi (kiri ke kanan).

| Node | Switch | IP | Gateway |
|---|---|---|---|
| Quarters | Switch-Quarters | `10.90.0.2/23` | `10.90.0.1` |
| Comm-Net | Switch-Comm | `10.90.2.2/24` | `10.90.2.1` |
| Hangar-Crew | Switch-Hangar | `10.90.3.2/25` | `10.90.3.1` |
| Sachiel | Switch-Bunker | `10.90.3.130/26` | `10.90.3.129` |
| Medic-Bay | Switch-Medic | `10.90.3.194/27` | `10.90.3.193` |
| Pen-Pen | Switch-Medic | `10.90.3.195/27` | `10.90.3.193` |
| Relay-Node | Switch-Relay | `10.90.3.226/27` | `10.90.3.225` |
| Garden-Staff | Switch-Garden | `10.90.4.2/27` | `10.90.4.1` |
| Dock-Crew | Switch-Dock | `10.90.4.34/28` | `10.90.4.33` |
| Entry-Plug | Switch-Lab | `10.90.4.50/29` | `10.90.4.49` |
| Dummy-Plug | Switch-Lab | `10.90.4.51/29` | `10.90.4.49` |
| Magi-Casper | Switch-Terminal | `10.90.4.58/29` | `10.90.4.57` |
| Magi-Balthasar | Switch-Terminal | `10.90.4.59/29` | `10.90.4.57` |
| Magi-Melchior | Switch-Terminal | `10.90.4.60/29` | `10.90.4.57` |
| Unit-01 | Switch-Cage | `10.90.4.66/29` | `10.90.4.65` |
| Unit-02 | Switch-Cage | `10.90.4.67/29` | `10.90.4.65` |
| Unit-00 | Switch-Cage | `10.90.4.68/29` | `10.90.4.65` |
| Lilith | Switch-Dogma | `10.90.4.74/29` | `10.90.4.73` |
| Adam | Switch-Dogma | `10.90.4.75/29` | `10.90.4.73` |
| Zeruel | Switch-Monolith | `10.90.4.82/29` | `10.90.4.81` |
| Armisael | Switch-Monolith | `10.90.4.83/29` | `10.90.4.81` |
| Radar-Array | Switch-Radar | `10.90.4.90/29` | `10.90.4.89` |
| Archive-Vault | Switch-Archive | `10.90.4.98/30` | `10.90.4.97` |
| Spy | Switch-Intel | `10.90.4.102/30` | `10.90.4.101` |
| Tokyo3-Core | Switch-Cmd | `10.90.4.106/30` | `10.90.4.105` |

### Alamat interface router

| Router | Interface | IP | Keterangan |
|---|---|---|---|
| Gendou | eth0 | DHCP | NAT1 (DHCP) |
| Gendou | eth1 | `10.90.4.105/30` | Switch-Cmd |
| Gendou | eth2 | `10.90.4.113/30` | link ke Hikari |
| Gendou | eth3 | `10.90.4.117/30` | link ke Yui |
| Gendou | eth4 | `10.90.4.145/30` | link ke Fuyutsuki |
| Gendou | eth5 | `10.90.4.149/30` | link ke Misato |
| Gendou | eth6 | `10.90.4.157/30` | link ke Shigeru |
| Gendou | eth7 | `10.90.4.165/30` | link ke Asuka |
| Gendou | eth8 | `10.90.4.169/30` | link ke Kaji |
| Rei | eth0 | `10.90.4.110/30` | uplink ke Yui |
| Rei | eth1 | `10.90.0.1/23` | Switch-Quarters |
| Hikari | eth0 | `10.90.4.114/30` | uplink ke Gendou |
| Hikari | eth1 | `10.90.2.1/24` | Switch-Comm |
| Hikari | eth2 | `10.90.4.129/30` | link ke Kaworu |
| Yui | eth0 | `10.90.4.118/30` | uplink ke Gendou |
| Yui | eth1 | `10.90.3.1/25` | Switch-Hangar |
| Yui | eth2 | `10.90.4.109/30` | link ke Rei |
| Yui | eth3 | `10.90.4.133/30` | link ke Shinji |
| Yui | eth4 | `10.90.4.137/30` | link ke Mari |
| Kensuke | eth0 | `10.90.4.122/30` | uplink ke Asuka |
| Kensuke | eth1 | `10.90.3.129/26` | Switch-Bunker |
| Maya | eth0 | `10.90.4.126/30` | uplink ke Fuyutsuki |
| Maya | eth1 | `10.90.3.193/27` | Switch-Medic |
| Kaworu | eth0 | `10.90.4.130/30` | uplink ke Hikari |
| Kaworu | eth1 | `10.90.3.225/27` | Switch-Relay |
| Shinji | eth0 | `10.90.4.134/30` | uplink ke Yui |
| Shinji | eth1 | `10.90.4.1/27` | Switch-Garden |
| Mari | eth0 | `10.90.4.138/30` | uplink ke Yui |
| Mari | eth1 | `10.90.4.33/28` | Switch-Dock |
| Ritsuko | eth0 | `10.90.4.142/30` | uplink ke Asuka |
| Ritsuko | eth1 | `10.90.4.49/29` | Switch-Lab |
| Fuyutsuki | eth0 | `10.90.4.146/30` | uplink ke Gendou |
| Fuyutsuki | eth1 | `10.90.4.57/29` | Switch-Terminal |
| Fuyutsuki | eth2 | `10.90.4.125/30` | link ke Maya |
| Fuyutsuki | eth3 | `10.90.4.153/30` | link ke Toji |
| Misato | eth0 | `10.90.4.150/30` | uplink ke Gendou |
| Misato | eth1 | `10.90.4.65/29` | Switch-Cage |
| Toji | eth0 | `10.90.4.154/30` | uplink ke Fuyutsuki |
| Toji | eth1 | `10.90.4.73/29` | Switch-Dogma |
| Shigeru | eth0 | `10.90.4.158/30` | uplink ke Gendou |
| Shigeru | eth1 | `10.90.4.81/29` | Switch-Monolith |
| Shigeru | eth2 | `10.90.4.161/30` | link ke Makoto |
| Makoto | eth0 | `10.90.4.162/30` | uplink ke Shigeru |
| Makoto | eth1 | `10.90.4.89/29` | Switch-Radar |
| Asuka | eth0 | `10.90.4.166/30` | uplink ke Gendou |
| Asuka | eth1 | `10.90.4.97/30` | Switch-Archive |
| Asuka | eth2 | `10.90.4.121/30` | link ke Kensuke |
| Asuka | eth3 | `10.90.4.141/30` | link ke Ritsuko |
| Kaji | eth0 | `10.90.4.170/30` | uplink ke Gendou |
| Kaji | eth1 | `10.90.4.101/30` | Switch-Intel |

### Gambar pohon IP

Pohon dibuat dengan membelah `10.90.0.0/16` menjadi dua blok sama besar secara berulang sampai tiap subnet yang dialokasikan menjadi daun. Blok kosong digambar abu-abu putus-putus. Subnet pada jalur **Dummy-Plug → Armisael** dilingkari merah: Switch-Lab (`10.90.4.48/29`), link Asuka–Ritsuko (`10.90.4.140/30`), link Gendou–Asuka (`10.90.4.164/30`), link Gendou–Shigeru (`10.90.4.156/30`), dan Switch-Monolith (`10.90.4.80/29`).

![Pohon IP](assets/pohon-ip.png)

## Soal 2 — Geofront gelap gulita

**Yang diminta:** memasang semua node sesuai topologi, memberi IP ke tiap interface router sesuai soal 1, mengaktifkan IP forwarding di semua router, dan Gendo mendapat alamat dari NAT1 lewat DHCP. Bukti: `ip -br a` tiap router dan ping dua ujung tiap link.

**Penjelasan:** `ip addr add` memberi alamat pada interface sesuai tabel soal 1; `echo 1 > /proc/sys/net/ipv4/ip_forward` mengaktifkan forwarding sehingga router meneruskan paket antar-interface. Hanya `eth0` Gendou yang tidak diberi IP manual: ia mengambil alamat dari NAT1 dengan `udhcpc` (bagian dari `gendo.sh`, yang juga memuat soal 3–5).

<details>
<summary>Kode: <code>gendo.sh</code> (Gendou, soal 2–5)</summary>

**`/root/gendo.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Gendou - Soal 2, 3, 4, 5 (semua di gendo.sh, aman dijalankan berulang)
ip link set eth1 up
ip addr flush dev eth1
ip addr add 10.90.4.105/30 dev eth1   # Switch-Cmd
ip link set eth2 up
ip addr flush dev eth2
ip addr add 10.90.4.113/30 dev eth2   # link ke Hikari
ip link set eth3 up
ip addr flush dev eth3
ip addr add 10.90.4.117/30 dev eth3   # link ke Yui
ip link set eth4 up
ip addr flush dev eth4
ip addr add 10.90.4.145/30 dev eth4   # link ke Fuyutsuki
ip link set eth5 up
ip addr flush dev eth5
ip addr add 10.90.4.149/30 dev eth5   # link ke Misato
ip link set eth6 up
ip addr flush dev eth6
ip addr add 10.90.4.157/30 dev eth6   # link ke Shigeru
ip link set eth7 up
ip addr flush dev eth7
ip addr add 10.90.4.165/30 dev eth7   # link ke Asuka
ip link set eth8 up
ip addr flush dev eth8
ip addr add 10.90.4.169/30 dev eth8   # link ke Kaji
echo 1 > /proc/sys/net/ipv4/ip_forward
# --- Soal 2: eth0 ke NAT1 lewat DHCP
ip link set eth0 up
if [ -z "$(ip route show default)" ]; then
  dhclient -v eth0 2>/dev/null || udhcpc -i eth0 -q -n
fi
grep -q nameserver /etc/resolv.conf 2>/dev/null || echo "nameserver 8.8.8.8" > /etc/resolv.conf
# --- Soal 3: rute statis ke bawah (default route = hasil DHCP ke NAT1)
ip route replace 10.90.2.0/24 via 10.90.4.114 dev eth2   # via Hikari
ip route replace 10.90.3.224/27 via 10.90.4.114 dev eth2   # via Hikari
ip route replace 10.90.4.128/30 via 10.90.4.114 dev eth2   # via Hikari
ip route replace 10.90.0.0/23 via 10.90.4.118 dev eth3   # via Yui
ip route replace 10.90.3.0/25 via 10.90.4.118 dev eth3   # via Yui
ip route replace 10.90.4.0/27 via 10.90.4.118 dev eth3   # via Yui
ip route replace 10.90.4.32/28 via 10.90.4.118 dev eth3   # via Yui
ip route replace 10.90.4.108/30 via 10.90.4.118 dev eth3   # via Yui
ip route replace 10.90.4.132/30 via 10.90.4.118 dev eth3   # via Yui
ip route replace 10.90.4.136/30 via 10.90.4.118 dev eth3   # via Yui
ip route replace 10.90.3.192/27 via 10.90.4.146 dev eth4   # via Fuyutsuki
ip route replace 10.90.4.56/29 via 10.90.4.146 dev eth4   # via Fuyutsuki
ip route replace 10.90.4.72/29 via 10.90.4.146 dev eth4   # via Fuyutsuki
ip route replace 10.90.4.124/30 via 10.90.4.146 dev eth4   # via Fuyutsuki
ip route replace 10.90.4.152/30 via 10.90.4.146 dev eth4   # via Fuyutsuki
ip route replace 10.90.4.64/29 via 10.90.4.150 dev eth5   # via Misato
ip route replace 10.90.4.80/28 via 10.90.4.158 dev eth6   # via Shigeru
ip route replace 10.90.4.160/30 via 10.90.4.158 dev eth6   # via Shigeru
ip route replace 10.90.3.128/26 via 10.90.4.166 dev eth7   # via Asuka
ip route replace 10.90.4.48/29 via 10.90.4.166 dev eth7   # via Asuka
ip route replace 10.90.4.96/30 via 10.90.4.166 dev eth7   # via Asuka
ip route replace 10.90.4.120/30 via 10.90.4.166 dev eth7   # via Asuka
ip route replace 10.90.4.140/30 via 10.90.4.166 dev eth7   # via Asuka
ip route replace 10.90.4.100/30 via 10.90.4.170 dev eth8   # via Kaji
# --- pasang iptables kalau belum ada (internet sudah ada dari DHCP)
command -v iptables >/dev/null 2>&1 || {
  echo "iptables belum ada, memasang..."
  (apk add -q iptables >/dev/null 2>&1) || (apt-get update -qq && apt-get install -y -qq iptables) >/dev/null 2>&1
}
command -v iptables >/dev/null 2>&1 || { echo "iptables gagal dipasang"; exit 1; }
IN=10.90.0.0/16   # prefix internal
WAN=eth0          # sisi NAT1
# bersihkan dulu supaya script idempotent
iptables -P INPUT ACCEPT; iptables -P FORWARD ACCEPT; iptables -P OUTPUT ACCEPT
iptables -F; iptables -t nat -F; iptables -X
# --- Soal 4: NAT. MASQUERADE (bukan SNAT) -> tidak perlu diubah saat IP NAT1 berganti.
# Hanya sumber internal yang keluar lewat WAN; traffic antar-LAN tidak lewat sini.
iptables -t nat -A POSTROUTING -s $IN -o $WAN -j MASQUERADE
# --- Soal 5: kunci pintu depan
iptables -A INPUT   -i lo -j ACCEPT                                              # loopback
iptables -A INPUT   -i $WAN -p udp --sport 67 --dport 68 -j ACCEPT               # DHCP dari NAT1
iptables -A INPUT   -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT         # (a)
iptables -A INPUT   -s $IN ! -i $WAN -j ACCEPT                                   # (d) internal -> Gendou
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT         # (a)
iptables -A FORWARD -s $IN -o $WAN -j ACCEPT                                     # (b) internal -> internet
iptables -A FORWARD -s $IN -d $IN ! -i $WAN -j ACCEPT                            # (c) antar-LAN
iptables -P INPUT DROP
iptables -P FORWARD DROP
echo "[Gendou] selesai"; ip -br a; ip route; iptables -S; iptables -t nat -S
```

</details>

<details>
<summary>Kode: script IP + forwarding 16 router lain</summary>

**`/root/rei-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Rei - Soal 2: IP tiap interface + IP forwarding
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.110/30 dev eth0   # uplink ke Yui
ip link set eth1 up
ip addr flush dev eth1
ip addr add 10.90.0.1/23 dev eth1   # Switch-Quarters
echo 1 > /proc/sys/net/ipv4/ip_forward
ip -br a
```

**`/root/hikari-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Hikari - Soal 2: IP tiap interface + IP forwarding
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.114/30 dev eth0   # uplink ke Gendou
ip link set eth1 up
ip addr flush dev eth1
ip addr add 10.90.2.1/24 dev eth1   # Switch-Comm
ip link set eth2 up
ip addr flush dev eth2
ip addr add 10.90.4.129/30 dev eth2   # link ke Kaworu
echo 1 > /proc/sys/net/ipv4/ip_forward
ip -br a
```

**`/root/yui-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Yui - Soal 2: IP tiap interface + IP forwarding
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.118/30 dev eth0   # uplink ke Gendou
ip link set eth1 up
ip addr flush dev eth1
ip addr add 10.90.3.1/25 dev eth1   # Switch-Hangar
ip link set eth2 up
ip addr flush dev eth2
ip addr add 10.90.4.109/30 dev eth2   # link ke Rei
ip link set eth3 up
ip addr flush dev eth3
ip addr add 10.90.4.133/30 dev eth3   # link ke Shinji
ip link set eth4 up
ip addr flush dev eth4
ip addr add 10.90.4.137/30 dev eth4   # link ke Mari
echo 1 > /proc/sys/net/ipv4/ip_forward
ip -br a
```

**`/root/kensuke-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Kensuke - Soal 2: IP tiap interface + IP forwarding
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.122/30 dev eth0   # uplink ke Asuka
ip link set eth1 up
ip addr flush dev eth1
ip addr add 10.90.3.129/26 dev eth1   # Switch-Bunker
echo 1 > /proc/sys/net/ipv4/ip_forward
ip -br a
```

**`/root/maya-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Maya - Soal 2: IP tiap interface + IP forwarding
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.126/30 dev eth0   # uplink ke Fuyutsuki
ip link set eth1 up
ip addr flush dev eth1
ip addr add 10.90.3.193/27 dev eth1   # Switch-Medic
echo 1 > /proc/sys/net/ipv4/ip_forward
ip -br a
```

**`/root/kaworu-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Kaworu - Soal 2: IP tiap interface + IP forwarding
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.130/30 dev eth0   # uplink ke Hikari
ip link set eth1 up
ip addr flush dev eth1
ip addr add 10.90.3.225/27 dev eth1   # Switch-Relay
echo 1 > /proc/sys/net/ipv4/ip_forward
ip -br a
```

**`/root/shinji-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Shinji - Soal 2: IP tiap interface + IP forwarding
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.134/30 dev eth0   # uplink ke Yui
ip link set eth1 up
ip addr flush dev eth1
ip addr add 10.90.4.1/27 dev eth1   # Switch-Garden
echo 1 > /proc/sys/net/ipv4/ip_forward
ip -br a
```

**`/root/mari-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Mari - Soal 2: IP tiap interface + IP forwarding
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.138/30 dev eth0   # uplink ke Yui
ip link set eth1 up
ip addr flush dev eth1
ip addr add 10.90.4.33/28 dev eth1   # Switch-Dock
echo 1 > /proc/sys/net/ipv4/ip_forward
ip -br a
```

**`/root/ritsuko-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Ritsuko - Soal 2: IP tiap interface + IP forwarding
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.142/30 dev eth0   # uplink ke Asuka
ip link set eth1 up
ip addr flush dev eth1
ip addr add 10.90.4.49/29 dev eth1   # Switch-Lab
echo 1 > /proc/sys/net/ipv4/ip_forward
ip -br a
```

**`/root/fuyutsuki-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Fuyutsuki - Soal 2: IP tiap interface + IP forwarding
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.146/30 dev eth0   # uplink ke Gendou
ip link set eth1 up
ip addr flush dev eth1
ip addr add 10.90.4.57/29 dev eth1   # Switch-Terminal
ip link set eth2 up
ip addr flush dev eth2
ip addr add 10.90.4.125/30 dev eth2   # link ke Maya
ip link set eth3 up
ip addr flush dev eth3
ip addr add 10.90.4.153/30 dev eth3   # link ke Toji
echo 1 > /proc/sys/net/ipv4/ip_forward
ip -br a
```

**`/root/misato-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Misato - Soal 2: IP tiap interface + IP forwarding
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.150/30 dev eth0   # uplink ke Gendou
ip link set eth1 up
ip addr flush dev eth1
ip addr add 10.90.4.65/29 dev eth1   # Switch-Cage
echo 1 > /proc/sys/net/ipv4/ip_forward
ip -br a
```

**`/root/toji-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Toji - Soal 2: IP tiap interface + IP forwarding
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.154/30 dev eth0   # uplink ke Fuyutsuki
ip link set eth1 up
ip addr flush dev eth1
ip addr add 10.90.4.73/29 dev eth1   # Switch-Dogma
echo 1 > /proc/sys/net/ipv4/ip_forward
ip -br a
```

**`/root/shigeru-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Shigeru - Soal 2: IP tiap interface + IP forwarding
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.158/30 dev eth0   # uplink ke Gendou
ip link set eth1 up
ip addr flush dev eth1
ip addr add 10.90.4.81/29 dev eth1   # Switch-Monolith
ip link set eth2 up
ip addr flush dev eth2
ip addr add 10.90.4.161/30 dev eth2   # link ke Makoto
echo 1 > /proc/sys/net/ipv4/ip_forward
ip -br a
```

**`/root/makoto-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Makoto - Soal 2: IP tiap interface + IP forwarding
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.162/30 dev eth0   # uplink ke Shigeru
ip link set eth1 up
ip addr flush dev eth1
ip addr add 10.90.4.89/29 dev eth1   # Switch-Radar
echo 1 > /proc/sys/net/ipv4/ip_forward
ip -br a
```

**`/root/asuka-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Asuka - Soal 2: IP tiap interface + IP forwarding
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.166/30 dev eth0   # uplink ke Gendou
ip link set eth1 up
ip addr flush dev eth1
ip addr add 10.90.4.97/30 dev eth1   # Switch-Archive
ip link set eth2 up
ip addr flush dev eth2
ip addr add 10.90.4.121/30 dev eth2   # link ke Kensuke
ip link set eth3 up
ip addr flush dev eth3
ip addr add 10.90.4.141/30 dev eth3   # link ke Ritsuko
echo 1 > /proc/sys/net/ipv4/ip_forward
ip -br a
```

**`/root/kaji-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Kaji - Soal 2: IP tiap interface + IP forwarding
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.170/30 dev eth0   # uplink ke Gendou
ip link set eth1 up
ip addr flush dev eth1
ip addr add 10.90.4.101/30 dev eth1   # Switch-Intel
echo 1 > /proc/sys/net/ipv4/ip_forward
ip -br a
```


</details>

### Bukti `ip -br a` dan ping link

![Gendou — ip -br a (eth0 dari DHCP, eth1–eth8 sesuai plan)](assets/soal2-gendou-ip-br.png)

*Gendou — ip -br a (eth0 dari DHCP, eth1–eth8 sesuai plan)*

![Gendou — ping ke ujung seberang 7 link](assets/soal2-gendou-ping-link.png)

*Gendou — ping ke ujung seberang 7 link*

![Rei — ip -br a dan ping ke tetangga](assets/soal2-rei.png)

*Rei — ip -br a dan ping ke tetangga*

![Hikari — ip -br a dan ping ke tetangga](assets/soal2-hikari.png)

*Hikari — ip -br a dan ping ke tetangga*

![Yui — ip -br a dan ping ke tetangga](assets/soal2-yui.png)

*Yui — ip -br a dan ping ke tetangga*

![Kensuke — ip -br a dan ping ke tetangga](assets/soal2-kensuke.png)

*Kensuke — ip -br a dan ping ke tetangga*

![Maya — ip -br a dan ping ke tetangga](assets/soal2-maya.png)

*Maya — ip -br a dan ping ke tetangga*

![Kaworu — ip -br a dan ping ke tetangga](assets/soal2-kaworu.png)

*Kaworu — ip -br a dan ping ke tetangga*

![Shinji — ip -br a dan ping ke tetangga](assets/soal2-shinji.png)

*Shinji — ip -br a dan ping ke tetangga*

![Mari — ip -br a dan ping ke tetangga](assets/soal2-mari.png)

*Mari — ip -br a dan ping ke tetangga*

![Ritsuko — ip -br a dan ping ke tetangga](assets/soal2-ritsuko.png)

*Ritsuko — ip -br a dan ping ke tetangga*

![Fuyutsuki — ip -br a dan ping ke tetangga](assets/soal2-fuyutsuki.png)

*Fuyutsuki — ip -br a dan ping ke tetangga*

![Misato — ip -br a dan ping ke tetangga](assets/soal2-misato.png)

*Misato — ip -br a dan ping ke tetangga*

![Toji — ip -br a dan ping ke tetangga](assets/soal2-toji.png)

*Toji — ip -br a dan ping ke tetangga*

![Shigeru — ip -br a dan ping ke tetangga](assets/soal2-shigeru.png)

*Shigeru — ip -br a dan ping ke tetangga*

![Makoto — ip -br a dan ping ke tetangga](assets/soal2-makoto.png)

*Makoto — ip -br a dan ping ke tetangga*

![Asuka — ip -br a dan ping ke tetangga](assets/soal2-asuka.png)

*Asuka — ip -br a dan ping ke tetangga*

![Kaji — ip -br a dan ping ke tetangga](assets/soal2-kaji.png)

*Kaji — ip -br a dan ping ke tetangga*

## Soal 3 — Pulau-pulau yang terpisah

**Yang diminta:** menghubungkan semua subnet dengan routing statis dengan jumlah rute sesedikit mungkin. Router selain Gendo hanya punya satu default route ke atas dan rute subnet di bawahnya; Gendo default route ke NAT1. Subnet satu cabang yang bisa digabung tepat menjadi satu CIDR harus diringkas. Bukti: Armisael bisa ping Lilith, Sachiel, dan Comm-Net.

**Penjelasan:** untuk tiap router, semua subnet di bawah satu anak (LAN anak, LAN dan link para keturunannya) dikumpulkan lalu digabung bila tepat membentuk satu CIDR, kemudian diarahkan ke IP anak di link bersama. Link antara router dan induknya tidak perlu rute karena terhubung langsung.

Satu-satunya penggabungan yang eksak: Monolith `10.90.4.80/29` dan Radar `10.90.4.88/29` menjadi `10.90.4.80/28` (rute Gendou ke Shigeru), karena keduanya bersebelahan dan `10.90.4.80` kelipatan 16. Pada cabang lain tidak ada blok bertetangga yang menyatu tepat (misalnya Garden `.0/27` + Dock `.32/28` = 48 alamat bukan pangkat dua; link `.132/30` dan `.136/30` tidak sejajar ke `/29`).

Rute tiap router:

| Router | Default via | Rute ke bawah |
|---|---|---|
| Gendou | NAT1 (DHCP) | `10.90.2.0/24` via Hikari; `10.90.3.224/27` via Hikari; `10.90.4.128/30` via Hikari; `10.90.0.0/23` via Yui; `10.90.3.0/25` via Yui; `10.90.4.0/27` via Yui; `10.90.4.32/28` via Yui; `10.90.4.108/30` via Yui; `10.90.4.132/30` via Yui; `10.90.4.136/30` via Yui; `10.90.3.192/27` via Fuyutsuki; `10.90.4.56/29` via Fuyutsuki; `10.90.4.72/29` via Fuyutsuki; `10.90.4.124/30` via Fuyutsuki; `10.90.4.152/30` via Fuyutsuki; `10.90.4.64/29` via Misato; `10.90.4.80/28` via Shigeru; `10.90.4.160/30` via Shigeru; `10.90.3.128/26` via Asuka; `10.90.4.48/29` via Asuka; `10.90.4.96/30` via Asuka; `10.90.4.120/30` via Asuka; `10.90.4.140/30` via Asuka; `10.90.4.100/30` via Kaji |
| Rei | Yui (`10.90.4.109`) | — |
| Hikari | Gendou (`10.90.4.113`) | `10.90.3.224/27` via Kaworu |
| Yui | Gendou (`10.90.4.117`) | `10.90.0.0/23` via Rei; `10.90.4.0/27` via Shinji; `10.90.4.32/28` via Mari |
| Kensuke | Asuka (`10.90.4.121`) | — |
| Maya | Fuyutsuki (`10.90.4.125`) | — |
| Kaworu | Hikari (`10.90.4.129`) | — |
| Shinji | Yui (`10.90.4.133`) | — |
| Mari | Yui (`10.90.4.137`) | — |
| Ritsuko | Asuka (`10.90.4.141`) | — |
| Fuyutsuki | Gendou (`10.90.4.145`) | `10.90.3.192/27` via Maya; `10.90.4.72/29` via Toji |
| Misato | Gendou (`10.90.4.149`) | — |
| Toji | Fuyutsuki (`10.90.4.153`) | — |
| Shigeru | Gendou (`10.90.4.157`) | `10.90.4.88/29` via Makoto |
| Makoto | Shigeru (`10.90.4.161`) | — |
| Asuka | Gendou (`10.90.4.165`) | `10.90.3.128/26` via Kensuke; `10.90.4.48/29` via Ritsuko |
| Kaji | Gendou (`10.90.4.169`) | — |

<details>
<summary>Kode: script routing 16 router lain (Gendou ada di <code>gendo.sh</code>)</summary>

**`/root/rei-route.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Rei - Soal 3: default route ke atas + rute subnet di bawah (diringkas) + DNS untuk Soal 4
ip route replace default via 10.90.4.109 dev eth0   # ke Yui
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip route
```

**`/root/hikari-route.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Hikari - Soal 3: default route ke atas + rute subnet di bawah (diringkas) + DNS untuk Soal 4
ip route replace default via 10.90.4.113 dev eth0   # ke Gendou
ip route replace 10.90.3.224/27 via 10.90.4.130 dev eth2   # via Kaworu
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip route
```

**`/root/yui-route.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Yui - Soal 3: default route ke atas + rute subnet di bawah (diringkas) + DNS untuk Soal 4
ip route replace default via 10.90.4.117 dev eth0   # ke Gendou
ip route replace 10.90.0.0/23 via 10.90.4.110 dev eth2   # via Rei
ip route replace 10.90.4.0/27 via 10.90.4.134 dev eth3   # via Shinji
ip route replace 10.90.4.32/28 via 10.90.4.138 dev eth4   # via Mari
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip route
```

**`/root/kensuke-route.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Kensuke - Soal 3: default route ke atas + rute subnet di bawah (diringkas) + DNS untuk Soal 4
ip route replace default via 10.90.4.121 dev eth0   # ke Asuka
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip route
```

**`/root/maya-route.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Maya - Soal 3: default route ke atas + rute subnet di bawah (diringkas) + DNS untuk Soal 4
ip route replace default via 10.90.4.125 dev eth0   # ke Fuyutsuki
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip route
```

**`/root/kaworu-route.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Kaworu - Soal 3: default route ke atas + rute subnet di bawah (diringkas) + DNS untuk Soal 4
ip route replace default via 10.90.4.129 dev eth0   # ke Hikari
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip route
```

**`/root/shinji-route.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Shinji - Soal 3: default route ke atas + rute subnet di bawah (diringkas) + DNS untuk Soal 4
ip route replace default via 10.90.4.133 dev eth0   # ke Yui
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip route
```

**`/root/mari-route.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Mari - Soal 3: default route ke atas + rute subnet di bawah (diringkas) + DNS untuk Soal 4
ip route replace default via 10.90.4.137 dev eth0   # ke Yui
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip route
```

**`/root/ritsuko-route.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Ritsuko - Soal 3: default route ke atas + rute subnet di bawah (diringkas) + DNS untuk Soal 4
ip route replace default via 10.90.4.141 dev eth0   # ke Asuka
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip route
```

**`/root/fuyutsuki-route.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Fuyutsuki - Soal 3: default route ke atas + rute subnet di bawah (diringkas) + DNS untuk Soal 4
ip route replace default via 10.90.4.145 dev eth0   # ke Gendou
ip route replace 10.90.3.192/27 via 10.90.4.126 dev eth2   # via Maya
ip route replace 10.90.4.72/29 via 10.90.4.154 dev eth3   # via Toji
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip route
```

**`/root/misato-route.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Misato - Soal 3: default route ke atas + rute subnet di bawah (diringkas) + DNS untuk Soal 4
ip route replace default via 10.90.4.149 dev eth0   # ke Gendou
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip route
```

**`/root/toji-route.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Toji - Soal 3: default route ke atas + rute subnet di bawah (diringkas) + DNS untuk Soal 4
ip route replace default via 10.90.4.153 dev eth0   # ke Fuyutsuki
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip route
```

**`/root/shigeru-route.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Shigeru - Soal 3: default route ke atas + rute subnet di bawah (diringkas) + DNS untuk Soal 4
ip route replace default via 10.90.4.157 dev eth0   # ke Gendou
ip route replace 10.90.4.88/29 via 10.90.4.162 dev eth2   # via Makoto
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip route
```

**`/root/makoto-route.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Makoto - Soal 3: default route ke atas + rute subnet di bawah (diringkas) + DNS untuk Soal 4
ip route replace default via 10.90.4.161 dev eth0   # ke Shigeru
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip route
```

**`/root/asuka-route.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Asuka - Soal 3: default route ke atas + rute subnet di bawah (diringkas) + DNS untuk Soal 4
ip route replace default via 10.90.4.165 dev eth0   # ke Gendou
ip route replace 10.90.3.128/26 via 10.90.4.122 dev eth2   # via Kensuke
ip route replace 10.90.4.48/29 via 10.90.4.142 dev eth3   # via Ritsuko
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip route
```

**`/root/kaji-route.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Kaji - Soal 3: default route ke atas + rute subnet di bawah (diringkas) + DNS untuk Soal 4
ip route replace default via 10.90.4.169 dev eth0   # ke Gendou
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip route
```


</details>

<details>
<summary>Kode: IP sementara node uji (sama dengan IP permanen soal 6)</summary>

**`/root/armisael-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Armisael (Switch-Monolith) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.83/29 dev eth0
ip route replace default via 10.90.4.81 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/lilith-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Lilith (Switch-Dogma) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.74/29 dev eth0
ip route replace default via 10.90.4.73 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/sachiel-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Sachiel (Switch-Bunker) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.3.130/26 dev eth0
ip route replace default via 10.90.3.129 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/comm-net-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Comm-Net (Switch-Comm) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.2.2/24 dev eth0
ip route replace default via 10.90.2.1 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```


</details>

### Bukti

![Armisael berhasil ping Lilith, Sachiel, dan Comm-Net](assets/soal3-armisael-ping.png)

*Armisael berhasil ping Lilith, Sachiel, dan Comm-Net*

TTL 60 ke Lilith dan Sachiel (4 router dilewati) dan 61 ke Comm-Net (3 router) sesuai jalur pohon.

## Soal 4 — Haus kabar dari dunia luar

**Yang diminta:** akses internet lewat Gendo tanpa konfigurasi yang bergantung pada IP NAT1; hanya traffic internal yang keluar lewat NAT1 yang diterjemahkan; antar-LAN tetap membawa alamat asli; node bisa me-resolve nama domain. Bukti: ping `8.8.8.8` dan `deb.debian.org` dari Armisael dan Lilith, serta counter rule NAT.

**Penjelasan:** rule NAT di Gendou (bagian dari `gendo.sh`):

```sh
iptables -t nat -A POSTROUTING -s 10.90.0.0/16 -o eth0 -j MASQUERADE
```

- `MASQUERADE` memakai alamat `eth0` yang sedang aktif, sehingga **tidak perlu diubah ketika IP dari NAT1 berganti** (berbeda dengan `SNAT --to-source` yang menulis IP tetap).
- `-s 10.90.0.0/16` membatasi pada paket berasal dari jaringan internal; `-o eth0` membatasi pada paket yang keluar ke NAT1. Trafik antar-LAN tidak keluar lewat `eth0`, jadi tidak diterjemahkan dan tetap membawa alamat asli pengirim.
- Resolusi nama: seluruh script menulis `nameserver 8.8.8.8` ke `/etc/resolv.conf` (di router pada script `*-route.sh`, di host pada script `*-ip.sh`), dan Gendou memakai DNS dari DHCP.
- **Alamat sumber diterjemahkan hanya di router Gendou.**

### Bukti

![Armisael — ping 8.8.8.8 dan deb.debian.org](assets/soal4-armisael-internet.png)

*Armisael — ping 8.8.8.8 dan deb.debian.org*

![Lilith — ping 8.8.8.8 dan deb.debian.org](assets/soal4-lilith-internet.png)

*Lilith — ping 8.8.8.8 dan deb.debian.org*

![Gendou — counter rule MASQUERADE (iptables -t nat -L POSTROUTING -n -v)](assets/soal4-gendou-nat-counter.png)

*Gendou — counter rule MASQUERADE (iptables -t nat -L POSTROUTING -n -v)*

## Soal 5 — Pintu depan dikunci rapat

**Yang diminta:** di Gendo, policy INPUT dan FORWARD menjadi DROP, dengan izin (a) balasan koneksi yang sudah ada, (b) internal → internet, (c) antar-LAN, (d) internal → Gendo sendiri; loopback dan DHCP dari NAT1 tetap jalan; koneksi baru dari sisi NAT1 tidak boleh masuk; soal 2–4 tetap jalan dan semua ditulis di `gendo.sh`.

**Penjelasan:** rule-rule berikut sudah ada di `gendo.sh` (kode lengkap ada di soal 2):

| Rule | Tujuan |
|---|---|
| `-P INPUT DROP`, `-P FORWARD DROP` | default tolak; `OUTPUT` tetap ACCEPT |
| `INPUT -i lo -j ACCEPT` | loopback |
| `INPUT -i eth0 -p udp --sport 67 --dport 68 -j ACCEPT` | DHCP dari NAT1 |
| `INPUT/FORWARD -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT` | (a) balasan koneksi yang sudah ada |
| `FORWARD -s 10.90.0.0/16 -o eth0 -j ACCEPT` | (b) internal → internet |
| `FORWARD -s 10.90.0.0/16 -d 10.90.0.0/16 ! -i eth0 -j ACCEPT` | (c) antar-LAN |
| `INPUT -s 10.90.0.0/16 ! -i eth0 -j ACCEPT` | (d) internal → Gendo |

Koneksi baru dari sisi NAT1 tidak cocok dengan rule mana pun sehingga jatuh ke policy DROP. Klausa `! -i eth0` mencegah alamat internal palsu yang datang dari luar ikut diizinkan. Script diawali pembersihan (`iptables -F`, `-t nat -F`) agar dapat dijalankan berulang.

### Bukti

![Gendou — iptables -S](assets/soal5-gendou-iptables-S.png)

*Gendou — iptables -S*

![Armisael — ping 8.8.8.8 tetap berhasil](assets/soal5-armisael-ping-8888.png)

*Armisael — ping 8.8.8.8 tetap berhasil*

## Soal 6 — Alamat para pilot

**Yang diminta:** IP statis dan gateway untuk semua node non-router sesuai aturan glosarium, tersimpan agar bertahan setelah restart. Bukti: `ip -br` dan ping ke gateway di Unit-01.

**Penjelasan:** tiap host memakai script `/root/<nama>-ip.sh` yang memasang IP, default route ke gateway, dan DNS. Agar bertahan setelah restart, konfigurasi yang sama disimpan di *Edit config* node pada GNS3 (`/etc/network/interfaces`) dan script didaftarkan ke `/root/boot.sh`.

<details>
<summary>Kode: script IP semua host</summary>

**`/root/quarters-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Quarters (Switch-Quarters) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.0.2/23 dev eth0
ip route replace default via 10.90.0.1 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/comm-net-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Comm-Net (Switch-Comm) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.2.2/24 dev eth0
ip route replace default via 10.90.2.1 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/hangar-crew-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Hangar-Crew (Switch-Hangar) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.3.2/25 dev eth0
ip route replace default via 10.90.3.1 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/sachiel-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Sachiel (Switch-Bunker) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.3.130/26 dev eth0
ip route replace default via 10.90.3.129 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/medic-bay-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Medic-Bay (Switch-Medic) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.3.194/27 dev eth0
ip route replace default via 10.90.3.193 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/pen-pen-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Pen-Pen (Switch-Medic) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.3.195/27 dev eth0
ip route replace default via 10.90.3.193 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/relay-node-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Relay-Node (Switch-Relay) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.3.226/27 dev eth0
ip route replace default via 10.90.3.225 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/garden-staff-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Garden-Staff (Switch-Garden) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.2/27 dev eth0
ip route replace default via 10.90.4.1 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/dock-crew-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Dock-Crew (Switch-Dock) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.34/28 dev eth0
ip route replace default via 10.90.4.33 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/entry-plug-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Entry-Plug (Switch-Lab) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.50/29 dev eth0
ip route replace default via 10.90.4.49 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/dummy-plug-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Dummy-Plug (Switch-Lab) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.51/29 dev eth0
ip route replace default via 10.90.4.49 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/magi-casper-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Magi-Casper (Switch-Terminal) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.58/29 dev eth0
ip route replace default via 10.90.4.57 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/magi-balthasar-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Magi-Balthasar (Switch-Terminal) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.59/29 dev eth0
ip route replace default via 10.90.4.57 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/magi-melchior-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Magi-Melchior (Switch-Terminal) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.60/29 dev eth0
ip route replace default via 10.90.4.57 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/unit-01-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Unit-01 (Switch-Cage) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.66/29 dev eth0
ip route replace default via 10.90.4.65 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/unit-02-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Unit-02 (Switch-Cage) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.67/29 dev eth0
ip route replace default via 10.90.4.65 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/unit-00-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Unit-00 (Switch-Cage) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.68/29 dev eth0
ip route replace default via 10.90.4.65 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/lilith-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Lilith (Switch-Dogma) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.74/29 dev eth0
ip route replace default via 10.90.4.73 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/adam-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Adam (Switch-Dogma) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.75/29 dev eth0
ip route replace default via 10.90.4.73 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/zeruel-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Zeruel (Switch-Monolith) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.82/29 dev eth0
ip route replace default via 10.90.4.81 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/armisael-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Armisael (Switch-Monolith) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.83/29 dev eth0
ip route replace default via 10.90.4.81 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/radar-array-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Radar-Array (Switch-Radar) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.90/29 dev eth0
ip route replace default via 10.90.4.89 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/archive-vault-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Archive-Vault (Switch-Archive) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.98/30 dev eth0
ip route replace default via 10.90.4.97 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/spy-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Spy (Switch-Intel) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.102/30 dev eth0
ip route replace default via 10.90.4.101 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```

**`/root/tokyo3-core-ip.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Tokyo3-Core (Switch-Cmd) - Soal 6 (IP statis + gateway). Dipakai juga sebagai IP sementara Soal 3-5.
ip link set eth0 up
ip addr flush dev eth0
ip addr add 10.90.4.106/30 dev eth0
ip route replace default via 10.90.4.105 dev eth0
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip -br a; ip route
```


</details>

<details>
<summary>Konfigurasi persisten (Edit config) tiap host</summary>

**Quarters**

```
auto eth0
iface eth0 inet static
  address 10.90.0.2
  netmask 255.255.254.0
  gateway 10.90.0.1
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```

**Comm-Net**

```
auto eth0
iface eth0 inet static
  address 10.90.2.2
  netmask 255.255.255.0
  gateway 10.90.2.1
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```

**Hangar-Crew**

```
auto eth0
iface eth0 inet static
  address 10.90.3.2
  netmask 255.255.255.128
  gateway 10.90.3.1
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```

**Sachiel**

```
auto eth0
iface eth0 inet static
  address 10.90.3.130
  netmask 255.255.255.192
  gateway 10.90.3.129
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```

**Medic-Bay**

```
auto eth0
iface eth0 inet static
  address 10.90.3.194
  netmask 255.255.255.224
  gateway 10.90.3.193
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```

**Pen-Pen**

```
auto eth0
iface eth0 inet static
  address 10.90.3.195
  netmask 255.255.255.224
  gateway 10.90.3.193
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```

**Relay-Node**

```
auto eth0
iface eth0 inet static
  address 10.90.3.226
  netmask 255.255.255.224
  gateway 10.90.3.225
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```

**Garden-Staff**

```
auto eth0
iface eth0 inet static
  address 10.90.4.2
  netmask 255.255.255.224
  gateway 10.90.4.1
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```

**Dock-Crew**

```
auto eth0
iface eth0 inet static
  address 10.90.4.34
  netmask 255.255.255.240
  gateway 10.90.4.33
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```

**Entry-Plug**

```
auto eth0
iface eth0 inet static
  address 10.90.4.50
  netmask 255.255.255.248
  gateway 10.90.4.49
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```

**Dummy-Plug**

```
auto eth0
iface eth0 inet static
  address 10.90.4.51
  netmask 255.255.255.248
  gateway 10.90.4.49
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```

**Magi-Casper**

```
auto eth0
iface eth0 inet static
  address 10.90.4.58
  netmask 255.255.255.248
  gateway 10.90.4.57
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```

**Magi-Balthasar**

```
auto eth0
iface eth0 inet static
  address 10.90.4.59
  netmask 255.255.255.248
  gateway 10.90.4.57
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```

**Magi-Melchior**

```
auto eth0
iface eth0 inet static
  address 10.90.4.60
  netmask 255.255.255.248
  gateway 10.90.4.57
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```

**Unit-01**

```
auto eth0
iface eth0 inet static
  address 10.90.4.66
  netmask 255.255.255.248
  gateway 10.90.4.65
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```

**Unit-02**

```
auto eth0
iface eth0 inet static
  address 10.90.4.67
  netmask 255.255.255.248
  gateway 10.90.4.65
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```

**Unit-00**

```
auto eth0
iface eth0 inet static
  address 10.90.4.68
  netmask 255.255.255.248
  gateway 10.90.4.65
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```

**Lilith**

```
auto eth0
iface eth0 inet static
  address 10.90.4.74
  netmask 255.255.255.248
  gateway 10.90.4.73
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```

**Adam**

```
auto eth0
iface eth0 inet static
  address 10.90.4.75
  netmask 255.255.255.248
  gateway 10.90.4.73
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```

**Zeruel**

```
auto eth0
iface eth0 inet static
  address 10.90.4.82
  netmask 255.255.255.248
  gateway 10.90.4.81
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```

**Armisael**

```
auto eth0
iface eth0 inet static
  address 10.90.4.83
  netmask 255.255.255.248
  gateway 10.90.4.81
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```

**Radar-Array**

```
auto eth0
iface eth0 inet static
  address 10.90.4.90
  netmask 255.255.255.248
  gateway 10.90.4.89
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```

**Archive-Vault**

```
auto eth0
iface eth0 inet static
  address 10.90.4.98
  netmask 255.255.255.252
  gateway 10.90.4.97
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```

**Spy**

```
auto eth0
iface eth0 inet static
  address 10.90.4.102
  netmask 255.255.255.252
  gateway 10.90.4.101
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```

**Tokyo3-Core**

```
auto eth0
iface eth0 inet static
  address 10.90.4.106
  netmask 255.255.255.252
  gateway 10.90.4.105
  up echo nameserver 8.8.8.8 > /etc/resolv.conf
  post-up sh /root/boot.sh > /root/boot.log 2>&1 &
```


</details>

### Bukti

![Unit-01 — ip -br a, default route, dan ping ke gateway 10.90.4.65](assets/soal6-unit01-ip-gateway.png)

*Unit-01 — ip -br a, default route, dan ping ke gateway 10.90.4.65*

## Soal 7 — Membangunkan MAGI

**Yang diminta:** memasang iptables dan netcat lewat `/root/<nama>.sh` di Casper, Balthasar, dan Melchior; menyalakan listener sesuai port; dari Lilith mengirim pesan ke ketiganya dan ke port 5001 Balthasar; menampilkan pesan yang diterima di tiap node.

**Penjelasan:** setiap script memasang `iptables` dengan `apk add` (Alpine tidak punya paket `netcat-traditional`, sehingga dipakai `nc` bawaan busybox) lalu menjalankan listener `nc -l -p <port>` dalam loop di latar belakang. Isi yang diterima ditulis ke `/root/nc-<port>.log`. Listener diulang setelah tiap koneksi supaya tetap hidup.

<details>
<summary>Kode: script MAGI</summary>

**`/root/magi-casper.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Magi-Casper - Soal 7: pasang paket + nyalakan listener
if command -v apk >/dev/null 2>&1; then
  # Alpine (alpinet): nc = busybox, tidak ada paket netcat-traditional
  command -v iptables >/dev/null 2>&1 || { echo "memasang iptables..."; apk add -q iptables; }
else
  # Debian (debinet)
  command -v nc.traditional >/dev/null 2>&1 && command -v iptables >/dev/null 2>&1 || {
    echo "memasang iptables + netcat-traditional..."
    apt-get update -qq && apt-get install -y -qq iptables netcat-traditional
  }
fi
NC=$(command -v nc.traditional || command -v nc)
case "$NC" in *traditional) QOPT="-q 1";; *) QOPT="";; esac
export NC QOPT
pkill -f 'while true; do .*-l -p' 2>/dev/null; pkill -f 'nc[.a-z]* -l -p' 2>/dev/null; sleep 1
nohup sh -c 'while true; do $NC -l -p 5000 >> /root/nc-5000.log; sleep 0.2; done' >/dev/null 2>&1 &
sleep 1
echo "listener aktif di port: 5000"; netstat -tln 2>/dev/null || ss -tln
```

**`/root/magi-balthasar.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Magi-Balthasar - Soal 7: pasang paket + nyalakan listener
if command -v apk >/dev/null 2>&1; then
  # Alpine (alpinet): nc = busybox, tidak ada paket netcat-traditional
  command -v iptables >/dev/null 2>&1 || { echo "memasang iptables..."; apk add -q iptables; }
else
  # Debian (debinet)
  command -v nc.traditional >/dev/null 2>&1 && command -v iptables >/dev/null 2>&1 || {
    echo "memasang iptables + netcat-traditional..."
    apt-get update -qq && apt-get install -y -qq iptables netcat-traditional
  }
fi
NC=$(command -v nc.traditional || command -v nc)
case "$NC" in *traditional) QOPT="-q 1";; *) QOPT="";; esac
export NC QOPT
pkill -f 'while true; do .*-l -p' 2>/dev/null; pkill -f 'nc[.a-z]* -l -p' 2>/dev/null; sleep 1
nohup sh -c 'while true; do $NC -l -p 5000 >> /root/nc-5000.log; sleep 0.2; done' >/dev/null 2>&1 &
nohup sh -c 'while true; do $NC -l -p 5001 >> /root/nc-5001.log; sleep 0.2; done' >/dev/null 2>&1 &
sleep 1
echo "listener aktif di port: 5000 5001"; netstat -tln 2>/dev/null || ss -tln
```

**`/root/magi-melchior.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Magi-Melchior - Soal 7: pasang paket + nyalakan listener
if command -v apk >/dev/null 2>&1; then
  # Alpine (alpinet): nc = busybox, tidak ada paket netcat-traditional
  command -v iptables >/dev/null 2>&1 || { echo "memasang iptables..."; apk add -q iptables; }
else
  # Debian (debinet)
  command -v nc.traditional >/dev/null 2>&1 && command -v iptables >/dev/null 2>&1 || {
    echo "memasang iptables + netcat-traditional..."
    apt-get update -qq && apt-get install -y -qq iptables netcat-traditional
  }
fi
NC=$(command -v nc.traditional || command -v nc)
case "$NC" in *traditional) QOPT="-q 1";; *) QOPT="";; esac
export NC QOPT
pkill -f 'while true; do .*-l -p' 2>/dev/null; pkill -f 'nc[.a-z]* -l -p' 2>/dev/null; sleep 1
nohup sh -c 'while true; do $NC -l -p 5000 >> /root/nc-5000.log; sleep 0.2; done' >/dev/null 2>&1 &
sleep 1
echo "listener aktif di port: 5000"; netstat -tln 2>/dev/null || ss -tln
```


</details>

### Bukti

![Lilith — mengirim pesan ke Casper (5000), Balthasar (5000 dan 5001), dan Melchior (5000)](assets/soal7-lilith-kirim-pesan.png)

*Lilith — mengirim pesan ke Casper (5000), Balthasar (5000 dan 5001), dan Melchior (5000)*

![Casper — isi /root/nc-5000.log](assets/soal7-casper-log.png)

*Casper — isi /root/nc-5000.log*

![Balthasar — isi /root/nc-5000.log](assets/soal7-balthasar-log.png)

*Balthasar — isi /root/nc-5000.log*

![Melchior — isi /root/nc-5000.log](assets/soal7-melchior-log.png)

*Melchior — isi /root/nc-5000.log*

## Soal 8 — Mengenali kondisi normal

**Yang diminta:** port 80 Pen-Pen dan Tokyo3-Core menjawab `Welcome to {hostname}`; port 8080 Tokyo3-Core menjawab `syifa imutz`; tunjukkan `nc` dari Lilith ke ketiga port, dan port yang tidak dilayani (misalnya 22) langsung gagal, bukan menggantung.

**Penjelasan:** listener `nc` dengan jawaban `echo` dijalankan dalam loop. Port yang tidak dilayani langsung ditolak (RST) karena tidak ada proses yang listen dan belum ada firewall di node itu, sehingga `nc` keluar seketika dengan `exit=1`. Karena `nc` busybox tidak mencetak pesan error, buktinya adalah exit code dan durasi (`time`).

<details>
<summary>Kode: script Pen-Pen dan Tokyo3-Core</summary>

**`/root/pen-pen.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Pen-Pen - Soal 8: kondisi normal (banner)
if command -v apk >/dev/null 2>&1; then
  # Alpine (alpinet): nc = busybox, tidak ada paket netcat-traditional
  command -v iptables >/dev/null 2>&1 || { echo "memasang iptables..."; apk add -q iptables; }
else
  # Debian (debinet)
  command -v nc.traditional >/dev/null 2>&1 && command -v iptables >/dev/null 2>&1 || {
    echo "memasang iptables + netcat-traditional..."
    apt-get update -qq && apt-get install -y -qq iptables netcat-traditional
  }
fi
NC=$(command -v nc.traditional || command -v nc)
case "$NC" in *traditional) QOPT="-q 1";; *) QOPT="";; esac
export NC QOPT
pkill -f 'while true; do .*-l -p' 2>/dev/null; pkill -f 'nc[.a-z]* -l -p' 2>/dev/null; sleep 1
nohup sh -c 'while true; do echo "Welcome to $(hostname)" | $NC -l -p 80 $QOPT; sleep 0.2; done' >/dev/null 2>&1 &
sleep 1
ss -tln 2>/dev/null || netstat -tln
```

**`/root/tokyo3-core.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Tokyo3-Core - Soal 8: kondisi normal (banner)
if command -v apk >/dev/null 2>&1; then
  # Alpine (alpinet): nc = busybox, tidak ada paket netcat-traditional
  command -v iptables >/dev/null 2>&1 || { echo "memasang iptables..."; apk add -q iptables; }
else
  # Debian (debinet)
  command -v nc.traditional >/dev/null 2>&1 && command -v iptables >/dev/null 2>&1 || {
    echo "memasang iptables + netcat-traditional..."
    apt-get update -qq && apt-get install -y -qq iptables netcat-traditional
  }
fi
NC=$(command -v nc.traditional || command -v nc)
case "$NC" in *traditional) QOPT="-q 1";; *) QOPT="";; esac
export NC QOPT
pkill -f 'while true; do .*-l -p' 2>/dev/null; pkill -f 'nc[.a-z]* -l -p' 2>/dev/null; sleep 1
nohup sh -c 'while true; do echo "Welcome to $(hostname)" | $NC -l -p 80 $QOPT; sleep 0.2; done' >/dev/null 2>&1 &
nohup sh -c 'while true; do echo "syifa imutz" | $NC -l -p 8080 $QOPT; sleep 0.2; done' >/dev/null 2>&1 &
sleep 1
ss -tln 2>/dev/null || netstat -tln
```


</details>

### Bukti

![Lilith — nc ke Pen-Pen:80, Tokyo3-Core:80 dan :8080, dan port 22 gagal seketika (real 0m0.003s, exit=1)](assets/soal8-lilith-nc.png)

*Lilith — nc ke Pen-Pen:80, Tokyo3-Core:80 dan :8080, dan port 22 gagal seketika (real 0m0.003s, exit=1)*

## Soal 9 — Jalur belakang diutak-atik

**Yang diminta:** menjalankan `break_routing.sh` di Shigeru, menemukan semua penyebab, memperbaiki, menjelaskan gejalanya, dan membuktikan Lilith bisa ping Armisael kembali.

**Diagnosa** (dijalankan setelah script rusak):

```sh
cat /proc/sys/net/ipv4/ip_forward
ip route
ip rule
ip route show table 100
```

![Shigeru — keadaan setelah break_routing.sh](assets/soal9-shigeru-diagnosa.png)

*Shigeru — keadaan setelah break_routing.sh*

**Penyebab (4 buah):**

1. **`ip_forward` bernilai 0.** Shigeru berhenti meneruskan paket antar-interface, sehingga lalu lintas Lilith → Armisael yang harus lewat Shigeru mati.
2. **Default route dibelokkan ke Makoto (`10.90.4.162`), bukan Gendou.** Router anak itu sendiri default-nya kembali ke Shigeru, sehingga paket ke luar subnet bolak-balik (loop) atau hilang.
3. **Ada `blackhole 10.90.4.72/29`** (subnet Dogma, tempat Lilith). Paket yang menuju Lilith dari Shigeru dibuang diam-diam.
4. **Ada `ip rule` prioritas 90: `iif eth1 lookup 100`**, dan table 100 hanya berisi `unreachable default`. Semua paket yang masuk dari LAN Monolith (Armisael/Zeruel) dan perlu diteruskan dilempar ke "unreachable".

**Kenapa Armisael masih bisa ping gateway-nya?** Ping ke `10.90.4.81` adalah paket untuk alamat lokal Shigeru. Rule `local` (prioritas 0) diproses lebih dulu daripada rule 90, jadi paket itu dijawab sebelum sempat dilempar ke table 100. Gejala hanya muncul pada paket yang harus *diteruskan*.

<details>
<summary>Kode: perbaikan di Shigeru</summary>

**`/root/fix-shigeru.sh`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Soal 9 - perbaikan di Shigeru (setelah break_routing.sh)
# 4 penyebab: ip_forward=0, default route dibelokkan ke Makoto, blackhole subnet Dogma, ip rule iif LAN -> table 100 (unreachable)
echo 1 > /proc/sys/net/ipv4/ip_forward
ip route replace default via 10.90.4.157 dev eth0
ip route del blackhole 10.90.4.72/29 2>/dev/null
while ip rule del iif eth1 lookup 100 priority 90 2>/dev/null; do :; done
ip route flush table 100 2>/dev/null
ip rule; ip route; cat /proc/sys/net/ipv4/ip_forward
```

</details>

### Bukti

![Lilith — ping 10.90.4.83 (Armisael) berhasil setelah perbaikan](assets/soal9-lilith-ping-armisael.png)

*Lilith — ping 10.90.4.83 (Armisael) berhasil setelah perbaikan*

## Soal 10 — Para pilot terkunci di dalam

**Yang diminta:** menjalankan `break_nat.sh` di Misato dan Gendo, menjelaskan kenapa Cage terdampak sedangkan Intel tidak, membuktikan Unit-01 bisa ping `8.8.8.8` dan menyebut router tempat alamat sumber diterjemahkan.

**Diagnosa:** `iptables -t nat -S POSTROUTING` di kedua router.

![Misato — rule NAT setelah break_nat.sh (SNAT ke 172.31.99.1)](assets/soal10-misato-diagnosa.png)

*Misato — rule NAT setelah break_nat.sh (SNAT ke 172.31.99.1)*

![Gendou — rule NAT setelah break_nat.sh (RETURN untuk 10.90.4.64/29)](assets/soal10-gendou-diagnosa.png)

*Gendou — rule NAT setelah break_nat.sh (RETURN untuk 10.90.4.64/29)*

**Penyebab (2 buah):**

1. **Misato** memasang `-s 10.90.4.64/29 ! -d 10.90.0.0/16 -o eth0 -j SNAT --to-source 172.31.99.1`. Alamat sumber paket Cage yang menuju luar jaringan internal diganti menjadi `172.31.99.1`, alamat yang tidak dikenal NAT1 dan tidak ada jalur baliknya. Di Gendou paket itu juga tidak cocok dengan `-s 10.90.0.0/16` sehingga tidak di-MASQUERADE dan tidak lolos rule FORWARD (b).
2. **Gendo** memasang di posisi pertama `-s 10.90.4.64/29 -o eth0 -j RETURN`. Rule ini menghentikan pemrosesan chain sebelum sampai ke MASQUERADE untuk paket Cage yang berasal dari `10.90.4.64/29`, sehingga bila hanya penyebab pertama yang diperbaiki, alamat privat bocor ke NAT1 tanpa diterjemahkan dan balasannya tidak kembali.

**Kenapa Cage terdampak tetapi Intel tidak:** kedua rule hanya mencocokkan alamat sumber subnet Cage (`10.90.4.64/29`). Spy ada di Switch-Intel (`10.90.4.100/30`) dan lewat Kaji, tidak melewati Misato dan tidak cocok dengan rule `RETURN`, sehingga tetap terkena MASQUERADE normal. Ping Cage → Lilith normal karena tujuan di dalam `10.90.0.0/16` dan tidak melewati interface `eth0` ke NAT1 (rule SNAT memakai `! -d 10.90.0.0/16` dan `-o eth0`).

<details>
<summary>Kode: perbaikan di Misato dan Gendo</summary>

**`/root/fix-misato.sh (di Misato)`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Soal 10 - perbaikan di Misato (setelah break_nat.sh)
# Hapus SNAT liar ke 172.31.99.1
while iptables -t nat -D POSTROUTING -s 10.90.4.64/29 ! -d 10.90.0.0/16 -o eth0 -j SNAT --to-source 172.31.99.1 2>/dev/null; do :; done
iptables -t nat -S POSTROUTING
```

**`/root/fix-gendo.sh (di Gendou)`**

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }
# Soal 10 - perbaikan di Gendou (setelah break_nat.sh)
# Hapus rule RETURN yang melompati MASQUERADE untuk subnet Cage
while iptables -t nat -D POSTROUTING -s 10.90.4.64/29 -o eth0 -j RETURN 2>/dev/null; do :; done
iptables -t nat -S POSTROUTING
```

</details>

### Bukti

![Unit-01 — ping 8.8.8.8 berhasil setelah perbaikan](assets/soal10-unit01-ping-8888.png)

*Unit-01 — ping 8.8.8.8 berhasil setelah perbaikan*

![Gendou — tersisa satu rule MASQUERADE dan counter bertambah](assets/soal10-gendou-nat-counter.png)

*Gendou — tersisa satu rule MASQUERADE dan counter bertambah*

**Router tempat alamat sumber diterjemahkan:** setelah diperbaiki, hanya **Gendou** (rule `MASQUERADE` pada `eth0`). Misato tidak boleh menerjemahkan karena ia hanya meneruskan paket ke Gendou.
