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

## Soal 11 — Magi-Casper Menolak Ping Masuk

### Maksud soal dan tugas

Casper tidak boleh menjawab **ICMP echo-request yang masuk** dari node mana pun, termasuk tetangga satu subnet. Pembatasan ini hanya menyangkut ping **ke Casper**, sehingga Casper tetap dapat mengirim ping **ke luar**. Layanan TCP port 5000 tetap hidup. Inti teknisnya adalah membedakan rantai `INPUT` (paket menuju Casper) dari `OUTPUT` (paket yang dikirim Casper).

### Script konfigurasi di Magi-Casper

**File:** `/root/magi-casper-firewall.sh`. file ini juga memuat perbaikan soal 12. Dengan demikian, script berikut menjaga larangan ping dan sekaligus hanya membuka koneksi baru TCP 5000 dari Unit-00.

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus root"; exit 1; }

iptables -F INPUT
iptables -F OUTPUT
iptables -P INPUT DROP
iptables -P OUTPUT ACCEPT

iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -p tcp -s 10.90.4.68 --dport 5000 \
  -m conntrack --ctstate NEW -j ACCEPT
iptables -A INPUT -p icmp --icmp-type echo-request -j DROP

echo "[Casper] Firewall berhasil diperbaiki"
iptables -S
```

**Menjalankan script:**

```sh
# Console Magi-Casper
sh /root/magi-casper-firewall.sh
iptables -S INPUT
iptables -vnL INPUT --line-numbers
ss -lntp | grep ':5000'
```
![alt text](<assets/Screenshot 2026-11-27 170726.png>)
![alt text](assets/image.png)

### Langkah pengujian 

1. **Di Magi-Balthasar**, coba ping Casper (harus gagal):

   ```sh
   ping -c 4 10.90.4.58
   ```
![alt text](<assets/Screenshot 2026-11-27 170841.png>)

2. **Di Lilith**, ulangi ping ke Casper (harus gagal):

   ```sh
   ping -c 4 10.90.4.58
   ```
![alt text](<assets/Screenshot 2026-11-27 170908.png>)

3. **Di Magi-Casper**, pastikan ping keluar tetap berjalan:

   ```sh
   ping -c 4 10.90.4.59
   ping -c 4 10.90.4.74
   ```
![alt text](<assets/Screenshot 2026-11-27 170802.png>)
![alt text](<assets/Screenshot 2026-11-27 170819.png>)

4. **Uji status layanan**, bukan hanya aksesnya. Di Casper periksa `LISTEN`, di Unit-00 uji port yang memang diizinkan (harus berhasil dan exit code:0):

   ```sh
   # Magi-Casper
   ss -lntp | grep ':5000'

   # Unit-00
   nc -z -v -w 2 10.90.4.58 5000
   echo "EXIT CODE: $?"
   ```
![alt text](<assets/Screenshot 2026-11-27 171204.png>)

5. **Di Magi-Balthasar**, jika menguji TCP 5000 ke Casper (harus gagal dan exit code:1):

   ```sh
   nc -z -v -w 3 10.90.4.58 5000
   echo "EXIT CODE: $?"
   ```
![alt text](<assets/Screenshot 2026-11-27 171719.png>)

6. **Di Casper**, periksa paket yang ditolak:

   ```sh
   iptables -vnL INPUT --line-numbers
   ```
![alt text](<assets/Screenshot 2026-11-27 171840.png>)

### Hasil yang diharapkan

| Pengujian | Hasil benar |
| --- | --- |
| Balthasar → Casper, ICMP | `100% packet loss`, Casper tidak menjawab |
| Lilith → Casper, ICMP | `100% packet loss` |
| Casper → Balthasar, ICMP | Empat balasan, `0% packet loss` |
| Casper → Lilith, ICMP | Empat balasan, `0% packet loss` |
| `ss` di Casper | Port `:5000` dalam status `LISTEN` |
| Unit-00 → Casper, TCP 5000 | Terhubung, `EXIT CODE: 0` |
| Balthasar → Casper, TCP 5000 | Gagal, `EXIT CODE: 1` karena **kebijakan tambahan nomor 12**, bukan karena ping diblokir |
| Counter `DROP icmptype 8` | Bertambah setelah ping masuk |

**Penjelasan:** `iptables -A INPUT -p icmp --icmp-type echo-request -j DROP` mencegah Casper menerima permintaan ping. Namun balasan ping untuk permintaan Casper sendiri tetap dapat masuk karena aturan `ESTABLISHED,RELATED` berada lebih dahulu. **Tidak tepat menyimpulkan layanan port 5000 mati hanya karena Balthasar ditolak:** sumber yang diizinkan adalah Unit-00.

---

## Soal 12 — Memperbaiki Firewall Casper yang Disabotase

### Maksud soal dan tugas

Script `break_fw.sh` sengaja merusak konfigurasi Casper. Pemulihan harus mengembalikan akses keluar ke internet/DNS untuk memperbarui paket, menjaga kebijakan **`INPUT DROP`**, mengizinkan koneksi baru TCP 5000 **hanya dari Unit-00 `10.90.4.68`**, dan tetap menolak ping dari luar (soal 11). Jadi, mengubah semua policy menjadi `ACCEPT` bukan penyelesaian yang memenuhi ketentuan.

### Script yang digunakan

- **Sabotase:** `/root/break_fw.sh`, script penguji yang sudah disediakan di Magi-Casper, dieksekusi dengan `sh /root/break_fw.sh`.
- **Pemulihan:** `/root/magi-casper-firewall.sh` yang tercantum lengkap pada **Soal 11**. Bagian penting:

  ```sh
  iptables -P INPUT DROP
  iptables -P OUTPUT ACCEPT
  iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
  iptables -A INPUT -p tcp -s 10.90.4.68 --dport 5000 \
    -m conntrack --ctstate NEW -j ACCEPT
  iptables -A INPUT -p icmp --icmp-type echo-request -j DROP
  ```

Pengaturan `OUTPUT ACCEPT` memungkinkan paket keluar, `ESTABLISHED,RELATED` mengizinkan paket balasan koneksi yang dibuka Casper sendiri. Rule TCP `NEW` hanya menerima Unit-00.

### Langkah pengujian

1. **Sabotase di Magi-Casper:**

   ```sh
   sh /root/break_fw.sh
   ```
![alt text](assets/image-1.png)

2. **Buktikan kondisi rusak** dari Casper dan Unit-00 (harus gagal karena dirusak):

   ```sh
   # Casper
   ping -c 4 8.8.8.8
   apk update

   # Unit-00
   nc -z -v -w 3 10.90.4.58 5000
   echo "EXIT CODE: $?"
   ```
![alt text](assets/image-2.png)
![alt text](<assets/Screenshot 2026-11-27 173649.png>)

3. **Perbaiki di Casper:**

   ```sh
   sh /root/magi-casper-firewall.sh
   iptables -S INPUT
   iptables -S OUTPUT
   ```
![alt text](<assets/Screenshot 2026-11-27 173818.png>)

4. **Uji koneksi internet dan DNS dari Casper:**

   ```sh
   ping -c 4 8.8.8.8
   nslookup dl-cdn.alpinelinux.org
   apk update
   ```
![alt text](<assets/Screenshot 2026-11-27 173850.png>)

5. **Periksa whitelist TCP 5000** dari dua node berbeda:

   ```sh
   # Unit-00 — harus berhasil
   nc -z -v -w 3 10.90.4.58 5000
   echo "EXIT CODE: $?"

   # Magi-Balthasar — harus gagal
   nc -z -v -w 3 10.90.4.58 5000
   echo "EXIT CODE: $?"
   ```
![alt text](<assets/Screenshot 2026-11-27 173958.png>)
![alt text](<assets/Screenshot 2026-11-27 174016.png>)


### Hasil yang diharapkan

- **Setelah sabotase:** ping internet, pembaruan paket, atau akses TCP Unit-00 terganggu. Pola persis kegagalannya bergantung isi `break_fw.sh` yang dijalankan.
- **Setelah pemulihan:** `-P INPUT DROP`, `-P OUTPUT ACCEPT`, ada aturan `ESTABLISHED,RELATED`, satu `ACCEPT` baru dari `10.90.4.68` ke TCP 5000, dan larangan `icmp --icmp-type 8`.
- Casper berhasil `ping 8.8.8.8` (`0% packet loss`), `nslookup` menghasilkan alamat IP, dan `apk update` berakhir sukses (misalnya `OK: ... distinct packages available`).
- Unit-00 dapat mengakses TCP 5000 (`EXIT CODE: 0`), Balthasar tidak (`EXIT CODE: 1`).

---

## Soal 13 — Daftar Akses TCP Magi-Balthasar

### Maksud soal dan tugas

Balthasar melayani port TCP 5000 dan 5001, tetapi hanya **Magi-Casper serta empat anggota Pilot** yang boleh membuat koneksi baru ke kedua port tersebut. Node lain harus langsung ditolak memakai `REJECT --reject-with tcp-reset`, bukan hanya dibiarkan hingga timeout. Aktivitas Balthasar lainnya (misalnya ping internet) tidak boleh terhambat.

**Pilot:** Unit-01 (`.66`), Unit-02 (`.67`), Unit-00 (`.68`), dan Sachiel (`10.90.3.130`).

### Script konfigurasi di Magi-Balthasar

**File:** `/root/magi-balthasar-firewall.sh`.

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || exit 1

CHAIN="BALTHASAR_GUARD"
iptables -N "$CHAIN" 2>/dev/null || true
iptables -F "$CHAIN"

# Casper boleh masuk ke kedua port.
iptables -A "$CHAIN" -s 10.90.4.58 -p tcp \
  -m multiport --dports 5000,5001 -j ACCEPT

# Semua anggota Pilot boleh masuk.
for IP in 10.90.4.66 10.90.4.67 10.90.4.68 10.90.3.130; do
  iptables -A "$CHAIN" -s "$IP" -p tcp \
    -m multiport --dports 5000,5001 -j ACCEPT
done

# Klien lainnya ditolak seketika pada dua port tersebut.
iptables -A "$CHAIN" -p tcp \
  -m multiport --dports 5000,5001 \
  -j REJECT --reject-with tcp-reset
iptables -A "$CHAIN" -j RETURN

iptables -C INPUT -j "$CHAIN" 2>/dev/null || \
  iptables -I INPUT 1 -j "$CHAIN"

echo "[Balthasar] Firewall nomor 13 aktif"
iptables -S
```

### Langkah pengujian

1. **Aktifkan dan periksa server Balthasar:**

   ```sh
   sh /root/magi-balthasar-firewall.sh
   ```

 ```sh  
  echo "=== LISTENER ==="
ss -lntp | grep -E ':(5000|5001)([[:space:]]|$)'

echo "=== FIREWALL CHAIN ==="
iptables -vnL BALTHASAR_GUARD --line-numbers

echo "=== INPUT CHAIN ==="
iptables -vnL INPUT --line-numbers

   ```

![alt text](assets/image-3.png)
![alt text](<assets/Screenshot 2026-11-27 174551.png>)

2. **Dari Lilith (non-Pilot):**

   ```sh
   nc -z -v -w 3 10.90.4.59 5000
   echo "EXIT CODE: $?"
   nc -z -v -w 3 10.90.4.59 5001
   echo "EXIT CODE: $?"
   ```

  ![alt text](<assets/Screenshot 2026-11-27 174712.png>)

3. **Dari Magi-Melchior (non-Pilot):** ulangi dua perintah `nc` yang sama.
   
  ![alt text](<assets/Screenshot 2026-11-27 174732.png>)

4. **Dari Unit-01 (Pilot):** ulangi dua perintah `nc` yang sama.

![alt text](<assets/Screenshot 2026-11-27 174746.png>)

5. **Dari Magi-Casper (pengecualian khusus):** ulangi dua perintah `nc` yang sama.

![alt text](<assets/Screenshot 2026-11-27 175358.png>)

6. **Dari Balthasar**, periksa internet, lalu tampilkan counter:

   ```sh
   ping -c 4 8.8.8.8
   iptables -vnL BALTHASAR_GUARD --line-numbers
   ```
![alt text](<assets/Screenshot 2026-11-27 174805.png>)
![alt text](<assets/Screenshot 2026-11-27 174825.png>)

### Hasil yang diharapkan

| Sumber | TCP 5000 | TCP 5001 |
| --- | --- | --- |
| Lilith | `Connection refused`, exit 1 | `Connection refused`, exit 1 |
| Magi-Melchior | Ditolak cepat, exit 1 | Ditolak cepat, exit 1 |
| Unit-01 (Pilot) | Berhasil, exit 0 | Berhasil, exit 0 |
| Magi-Casper | Berhasil, exit 0 | Berhasil, exit 0 |

Kedua port berstatus `LISTEN`. Chain `BALTHASAR_GUARD` dipanggil dari `INPUT` dan mempunyai 5 aturan `ACCEPT` sumber, satu `REJECT --reject-with tcp-reset`, serta `RETURN`. Counter aturan yang sesuai meningkat. Ping Balthasar ke internet tetap berhasil. **Pesan tidak otomatis muncul di sisi klien saat memakai `nc -z`**, karena opsi tersebut hanya memeriksa keberhasilan koneksi.

---

## Soal 14 — Jadwal Akses Pen-Pen Berdasarkan Kelompok

### Maksud soal dan tugas

Pen-Pen (`10.90.3.195`) menerima ping dan koneksi TCP port 80 sesuai identitas dan jadwal kelompok:

| Kelompok | Anggota | Waktu diizinkan (WIB/UTC+7) | Ekuivalen UTC untuk `iptables -m time` |
| --- | --- | --- | --- |
| Pilot | Unit-01, Unit-02, Unit-00, Sachiel | Senin–Jumat, 08:00–16:00 | Senin–Jumat, **01:00–09:00 UTC** |
| Staf Geofront | Lilith, Adam | Setiap hari, 17:00–23:00 | Setiap hari, **10:00–16:00 UTC** |
| Dummy System | Entry-Plug, Dummy-Plug, Spy | Tidak pernah | Selalu `REJECT` |
| Node lain | Tidak termasuk kelompok di atas | Bebas menurut kebijakan awal | `RETURN` dari chain khusus |

**Hal penting:** Jadwal di script memakai **UTC**, sedangkan jadwal pada soal memakai **WIB**. Pengujian sementara dapat mengubah jam di script untuk memaksa kondisi “boleh” dan “tidak boleh”, tetapi sesudahnya **wajib mengembalikan jam resmi**.

### Script konfigurasi di Pen-Pen

**File:** `/root/pen-pen-firewall.sh`.

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus root"; exit 1; }

# Jadwal asli dalam UTC (WIB dikurangi 7 jam).
PILOT_START="01:00"
PILOT_STOP="09:00"
PILOT_DAYS="Mon,Tue,Wed,Thu,Fri"
STAF_START="10:00"
STAF_STOP="16:00"

CHAIN="PENPEN_SCHEDULE"
iptables -N "$CHAIN" 2>/dev/null || true
iptables -F "$CHAIN"

# Dummy System: selalu ditolak.
for IP in 10.90.4.50 10.90.4.51 10.90.4.102; do
  iptables -A "$CHAIN" -s "$IP" -p icmp \
    --icmp-type echo-request -j REJECT
  iptables -A "$CHAIN" -s "$IP" -p tcp --dport 80 \
    -j REJECT --reject-with tcp-reset
done

# Pilot: izin hanya saat jadwal hari kerja.
for IP in 10.90.4.66 10.90.4.67 10.90.4.68 10.90.3.130; do
  iptables -A "$CHAIN" -s "$IP" -p icmp --icmp-type echo-request \
    -m time --timestart "$PILOT_START" --timestop "$PILOT_STOP" \
    --weekdays "$PILOT_DAYS" -j ACCEPT
  iptables -A "$CHAIN" -s "$IP" -p icmp --icmp-type echo-request -j REJECT

  iptables -A "$CHAIN" -s "$IP" -p tcp --dport 80 \
    -m time --timestart "$PILOT_START" --timestop "$PILOT_STOP" \
    --weekdays "$PILOT_DAYS" -j ACCEPT
  iptables -A "$CHAIN" -s "$IP" -p tcp --dport 80 \
    -j REJECT --reject-with tcp-reset
done

# Staf: setiap hari, hanya saat jam staf.
for IP in 10.90.4.74 10.90.4.75; do
  iptables -A "$CHAIN" -s "$IP" -p icmp --icmp-type echo-request \
    -m time --timestart "$STAF_START" --timestop "$STAF_STOP" -j ACCEPT
  iptables -A "$CHAIN" -s "$IP" -p icmp --icmp-type echo-request -j REJECT

  iptables -A "$CHAIN" -s "$IP" -p tcp --dport 80 \
    -m time --timestart "$STAF_START" --timestop "$STAF_STOP" -j ACCEPT
  iptables -A "$CHAIN" -s "$IP" -p tcp --dport 80 \
    -j REJECT --reject-with tcp-reset
done

# Tidak menambah pembatasan untuk node lainnya.
iptables -A "$CHAIN" -j RETURN
iptables -C INPUT -j "$CHAIN" 2>/dev/null || \
  iptables -I INPUT 1 -j "$CHAIN"

echo "[Pen-Pen] Firewall nomor 14 aktif"
iptables -S "$CHAIN"
```

### Langkah pengujian: tiga kondisi

**Persiapan — console Pen-Pen:**

```sh
date -u
grep -nE 'PILOT_START|PILOT_STOP|PILOT_DAYS|STAF_START|STAF_STOP|CHAIN=' /root/pen-pen-firewall.sh
ss -lntp | grep ':80'
sh /root/pen-pen-firewall.sh
iptables -C INPUT -j PENPEN_SCHEDULE && echo 'CHAIN TERPASANG'
```
![alt text](<assets/Screenshot 2026-11-27 180019.png>)

**Perintah uji yang sama untuk setiap kondisi:** jalankan masing-masing dari **Unit-01**, **Lilith**, dan **Spy** (tiap node memakai console sendiri):

```sh
ping -c 4 10.90.3.195
nc -w 3 10.90.3.195 80 </dev/null
echo "TCP EXIT CODE: $?"
```

1. **Kondisi A — jadwal resmi.** Periksa `date -u`, lalu jalankan uji pada tiga node. Hasil Unit-01/Lilith mengikuti jam dan hari nyata: di luar jendela masing-masing akan ditolak. Spy **selalu** ditolak. (jam sesuai soal dan pengujian dilakukan jam 17.00 WIB)

![alt text](<assets/Screenshot 2026-11-27 181340.png>)
![alt text](<assets/Screenshot 2026-11-27 181409.png>)
![alt text](<assets/Screenshot 2026-11-27 181356.png>)

2. **Kondisi B — simulasi jam diizinkan.** Dalam uji coba, interval sementara diatur ke **10:00–12:00 UTC** untuk Pilot dan Staf. Interval itu hanya sah dipakai **jika waktu UTC uji memang berada dalam jendela tersebut dan harinya sesuai**. Jika tidak, sesuaikan angka jam sementara agar mencakup waktu UTC saat pengujian. Contoh persis dari catatan (ini dilakukan jam 17.00 WIB):

   ```sh
   sed -i \
     -e 's/^PILOT_START=.*/PILOT_START="010:00"/' \
     -e 's/^PILOT_STOP=.*/PILOT_STOP="12:00"/' \
     -e 's/^PILOT_DAYS=.*/PILOT_DAYS="Mon,Tue,Wed,Thu,Fri"/' \
     -e 's/^STAF_START=.*/STAF_START="10:00"/' \
     -e 's/^STAF_STOP=.*/STAF_STOP="12:00"/' \
     /root/pen-pen-firewall.sh
   sh /root/pen-pen-firewall.sh
   ```
![alt text](<assets/Screenshot 2026-11-27 180419.png>)

   Ulangi uji dari Unit-01/Lilith/Spy. **Target:** Unit-01 dan Lilith berhasil ping dan membaca banner `Welcome to Pen-Pen`, Spy tetap ditolak.
   ![alt text](<assets/Screenshot 2026-11-27 180541.png>)
   ![alt text](<assets/Screenshot 2026-11-27 180603.png>)
   ![alt text](<assets/Screenshot 2026-11-27 180626.png>)

1. **Kondisi C — simulasi di luar jam.** Ubah ke jendela waktu yang **tidak mencakup** jam UTC aktual. Contoh 00:00–00:01 UTC:

   ```sh
   sed -i \
     -e 's/^PILOT_START=.*/PILOT_START="00:00"/' \
     -e 's/^PILOT_STOP=.*/PILOT_STOP="00:01"/' \
     -e 's/^PILOT_DAYS=.*/PILOT_DAYS="Mon,Tue,Wed,Thu,Fri"/' \
     -e 's/^STAF_START=.*/STAF_START="00:00"/' \
     -e 's/^STAF_STOP=.*/STAF_STOP="00:01"/' \
     /root/pen-pen-firewall.sh
   sh /root/pen-pen-firewall.sh
   ```
![alt text](<assets/Screenshot 2026-11-27 180908.png>)

   Ulangi tes. **Target:** Unit-01, Lilith, dan Spy semuanya ditolak (ping gagal, TCP `Connection refused`/exit bukan 0).
![alt text](<assets/Screenshot 2026-11-27 181021.png>)
![alt text](<assets/Screenshot 2026-11-27 181037.png>)
![alt text](<assets/Screenshot 2026-11-27 181055.png>)

**Wajib: kembalikan jadwal resmi:**

```sh
# Console Pen-Pen
sed -i \
  -e 's/^PILOT_START=.*/PILOT_START="01:00"/' \
  -e 's/^PILOT_STOP=.*/PILOT_STOP="09:00"/' \
  -e 's/^PILOT_DAYS=.*/PILOT_DAYS="Mon,Tue,Wed,Thu,Fri"/' \
  -e 's/^STAF_START=.*/STAF_START="10:00"/' \
  -e 's/^STAF_STOP=.*/STAF_STOP="16:00"/' \
  /root/pen-pen-firewall.sh
sh /root/pen-pen-firewall.sh
iptables -vnL PENPEN_SCHEDULE --line-numbers
```
![alt text](<assets/Screenshot 2026-11-27 181311.png>)
![alt text](<assets/Screenshot 2026-11-27 181325.png>)

### Hasil yang diharapkan

| Sumber | Dalam jadwal yang diizinkan | Di luar jadwal | Alasan |
| --- | --- | --- | --- |
| Unit-01 | Ping dan TCP80 berhasil | Keduanya ditolak | Anggota Pilot |
| Lilith | Ping dan TCP80 berhasil | Keduanya ditolak | Staf Geofront |
| Spy | Keduanya ditolak | Keduanya ditolak | Dummy System, larangan permanen |

`REJECT` terhadap ICMP dapat terlihat sebagai `Destination Port Unreachable`, dan TCP ditolak dengan `Connection refused`. Pastikan waktu diinterpretasikan dalam **UTC** oleh `iptables -m time` dan tanggal/hari sistem benar. Aturan jadwal **tidak perlu mengubah jam mesin**.

---

## Soal 15 — Membatasi Ping Masuk Tokyo3-Core

### Maksud soal dan tugas

Tokyo3-Core perlu menghadapi banjir ping. Maksimal rata-rata **lima ICMP echo-request per detik** diperbolehkan masuk. Ping yang melebihi kapasitas dibuang, tetapi ping normal yang tidak berlebihan tetap bisa dijawab. Ping **yang dikirim keluar dari Tokyo3-Core** tidak terpengaruh. Implementasi menggunakan modul `limit` pada chain khusus yang dipanggil dari `INPUT`.

### Script konfigurasi di Tokyo3-Core

**File:** `/root/tokyo3-core.sh`. Server banner TCP 80 dan 8080 berasal dari konfigurasi layanan yang sudah disiapkan sebelumnya, pastikan kedua listener tetap berjalan saat menguji soal 16.

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || exit 1

CHAIN="TOKYO_PING_LIMIT"
iptables -N "$CHAIN" 2>/dev/null || true
iptables -F "$CHAIN"

# Token bucket: 5 paket per detik, burst awal 5.
iptables -A "$CHAIN" -m limit \
  --limit 5/second --limit-burst 5 -j ACCEPT

# Ping masuk yang melebihi batas dibuang.
iptables -A "$CHAIN" -j DROP

# Hanya mengatur echo-request yang masuk, bukan OUTPUT.
iptables -C INPUT -p icmp --icmp-type echo-request \
  -j "$CHAIN" 2>/dev/null || \
iptables -I INPUT 1 -p icmp --icmp-type echo-request \
  -j "$CHAIN"

echo "[Tokyo3-Core] Pembatasan ping aktif"
iptables -S
```

### Langkah pengujian 

1. **Aktifkan di Tokyo3-Core** dan cek aturan:

   ```sh
   sh /root/tokyo3-core.sh
   iptables -S INPUT
   iptables -vnL TOKYO_PING_LIMIT --line-numbers
   ```
![alt text](<assets/Screenshot 2026-11-27 182004.png>)

2. **Uji banjir ping.** Atur ulang penghitung di Tokyo3-Core, lalu dari Lilith kirim 50 ping rapat:

   ```sh
   # Tokyo3-Core
   iptables -Z TOKYO_PING_LIMIT

   # Lilith
   ping -i 0.1 -c 50 10.90.4.106

   # Tokyo3-Core setelah flood
   iptables -vnL TOKYO_PING_LIMIT --line-numbers
   ```
![alt text](assets/image-4.png)
![alt text](<assets/Screenshot 2026-11-27 182219.png>)
![alt text](assets/image-5.png)

3. **Uji ping normal** setelah mereset counter:

   ```sh
   # Tokyo3-Core
   iptables -Z TOKYO_PING_LIMIT

   # Lilith: jeda 3 detik per ping
   ping -i 3 -c 4 10.90.4.106

   # Tokyo3-Core
   iptables -vnL TOKYO_PING_LIMIT --line-numbers
   ```
![alt text](assets/image-6.png)
![alt text](<assets/Screenshot 2026-11-27 182342.png>)
![alt text](assets/image-7.png)


4. **Uji arah keluar:**

   ```sh
   # Tokyo3-Core
   iptables -Z TOKYO_PING_LIMIT
   ping -c 4 10.90.4.74
   iptables -vnL TOKYO_PING_LIMIT --line-numbers
   ```
![alt text](<assets/Screenshot 2026-11-27 182608.png>)

### Hasil yang diharapkan

| Pengujian | Hasil benar |
| --- | --- |
| Lilith, `ping -i 0.1 -c 50` | Sebagian ping tidak mendapat balasan, **tidak harus tepat 5 balasan** karena limit adalah token bucket (ada burst dan pengisian ulang) |
| Counter setelah flood | Rule `ACCEPT` **dan** `DROP` sama-sama bertambah |
| Lilith, `ping -i 3 -c 4` | Empat balasan, `0% packet loss`, setelah reset, counter `ACCEPT≈4`, `DROP=0` |
| Tokyo3-Core → Lilith | Ping keluar tetap berhasil, biasanya `0% packet loss` |
| Counter setelah hanya ping keluar | Tetap `0` pada kedua rule karena `INPUT` hanya memeriksa **echo-request masuk** |


---

## Soal 16 — Mencatat dan Menolak Scan Dummy-Plug

### Maksud soal dan tugas

Dummy-Plug (`10.90.4.51`) mencoba menghubungi port sensitif TCP **22, 23, dan 3306** di Tokyo3-Core (`10.90.4.106`). Setiap upaya harus:

1. Tercatat melalui target `LOG` dengan prefix kapital **`SCAN-NERV:`**.
2. Langsung ditolak dengan **TCP reset**, bukan dibiarkan timeout.
3. Tidak mengganggu akses Dummy-Plug ke port **80** dan **8080**, maupun klien lain yang tidak termasuk sumber terlarang.

Dalam container, isi log kernel sering tidak terbaca, sehingga **counter rule LOG** menjadi bukti utama pencatatan.

### Script konfigurasi di Tokyo3-Core

**File:** `/root/tokyo3-scan.sh`.

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || exit 1

CHAIN="TOKYO_SCAN_GUARD"
DUMMY_IP="10.90.4.51"

iptables -N "$CHAIN" 2>/dev/null || true
iptables -F "$CHAIN"

# Catat setiap upaya koneksi BARU yang cocok dengan chain.
iptables -A "$CHAIN" -m conntrack --ctstate NEW \
  -p tcp -j LOG --log-prefix "SCAN-NERV: " --log-level 4

# Tolak langsung dengan TCP RST.
iptables -A "$CHAIN" -m conntrack --ctstate NEW \
  -p tcp -j REJECT --reject-with tcp-reset

# Chain dipasang hanya untuk Dummy-Plug ke tiga port sensitif.
iptables -C INPUT -p tcp -s "$DUMMY_IP" \
  -m multiport --dports 22,23,3306 -j "$CHAIN" 2>/dev/null || \
iptables -I INPUT 1 -p tcp -s "$DUMMY_IP" \
  -m multiport --dports 22,23,3306 -j "$CHAIN"

echo "[Tokyo3-Core] Firewall nomor 16 aktif"
iptables -S
```

### Langkah pengujian

1. **Tokyo3-Core:**

   ```sh
   sh /root/tokyo3-scan.sh
   iptables -vnL TOKYO_SCAN_GUARD --line-numbers
   iptables -S INPUT
   ```
![alt text](<assets/Screenshot 2026-11-27 183411.png>)

2. **Dummy-Plug — scan tiga port sensitif:**

   ```sh
   nc -w 2 10.90.4.106 22 </dev/null
   echo "EXIT CODE: $?"
   nc -w 2 10.90.4.106 23 </dev/null
   echo "EXIT CODE: $?"
   nc -w 2 10.90.4.106 3306 </dev/null
   echo "EXIT CODE: $?"
   ```
![alt text](assets/image-8.png)

3. **Dummy-Plug — pastikan layanan biasa tidak terblokir:**

   ```sh
   nc -w 3 10.90.4.106 80
   nc -w 3 10.90.4.106 8080
   ```
   ![alt text](assets/image-9.png)

4. **Tokyo3-Core — lihat counter setelah scan:**

   ```sh
   iptables -vnL TOKYO_SCAN_GUARD --line-numbers
   ```

   ![alt text](<assets/Screenshot 2026-11-27 183630.png>)

### Hasil yang diharapkan

- Ketiga koneksi ke port 22, 23, 3306 **gagal cepat** dengan exit code bukan nol, lazimnya `1`, bila memakai `nc -v` dapat terlihat `Connection refused`.
- Akses ke port 80 menampilkan **`Welcome to Tokyo3-Core`** dan port 8080 menampilkan **`Tokyo3-Core Service 8080`** (sesuai banner yang sebelumnya dikonfigurasi di topologi ini).
- Counter `LOG` dan `REJECT` bertambah setelah tiga percobaan koneksi baru. Keduanya semestinya menghitung upaya yang sama, meskipun angka total dapat berubah karena retransmisi atau lalu lintas tambahan.
- Prefiks tertulis `SCAN-NERV: ` di rule (`iptables -S TOKYO_SCAN_GUARD`). Tidak munculnya keluaran `dmesg`/log kernel **tidak berarti logging gagal** jika rule `LOG` ada dan counternya meningkat.

---

## Soal 17 — Pengalihan TCP Casper–Zeruel ke Pen-Pen (DNAT + SNAT)

### Maksud soal dan tugas

Fuyutsuki harus “mencegat” **semua koneksi TCP** dari Magi-Casper (`10.90.4.58`) yang ditujukan ke Zeruel (`10.90.4.82`), lalu mengarahkannya ke Pen-Pen (`10.90.3.195`). Dari sudut pandang Casper, ia tetap menghubungi alamat Zeruel. Di belakang layar, router Fuyutsuki:

- Melakukan **DNAT** pada `PREROUTING`: mengubah IP tujuan Zeruel menjadi IP Pen-Pen.
- Melakukan **SNAT** pada `POSTROUTING`: mengubah sumber menjadi alamat Fuyutsuki `10.90.4.125`, sehingga balasan dapat kembali dan dipetakan balik oleh connection tracking.
- Mengizinkan paket maju dan paket balasannya lewat `FORWARD`.

Pengecualian penting: **ICMP/ping ke Zeruel tidak dialihkan**, karena rule hanya cocok pada protokol TCP. Aturannya tidak dibatasi port 9000, port 9001 juga harus ikut dialihkan.

### Script konfigurasi di Fuyutsuki

**File:** `/root/fuyutsuki-17.sh`. Berikut logika script sesuai screenshot konfigurasi yang dipakai. Blok `while` menghapus rule lama yang terbatas khusus port 9000, agar tidak bertabrakan dengan aturan baru yang mencakup **semua port TCP**.

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || exit 1

CASPER="10.90.4.58"
ZERUEL="10.90.4.82"
PENPEN="10.90.3.195"
FUYUTSUKI="10.90.4.125"

# Bersihkan versi lama yang hanya membelokkan port 9000.
while iptables -t nat -D PREROUTING -i eth1 \
  -s "$CASPER" -d "$ZERUEL" -p tcp --dport 9000 \
  -j DNAT --to-destination "$PENPEN":9000 2>/dev/null; do :; done

while iptables -t nat -D POSTROUTING -o eth2 \
  -s "$CASPER" -d "$PENPEN" -p tcp --dport 9000 \
  -j SNAT --to-source "$FUYUTSUKI" 2>/dev/null; do :; done

while iptables -D FORWARD -i eth1 -o eth2 \
  -s "$CASPER" -d "$PENPEN" -p tcp --dport 9000 \
  -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT 2>/dev/null; do :; done

# Seluruh TCP dari Casper ke Zeruel dialihkan ke Pen-Pen.
iptables -t nat -C PREROUTING -i eth1 \
  -s "$CASPER" -d "$ZERUEL" -p tcp \
  -j DNAT --to-destination "$PENPEN" 2>/dev/null || \
iptables -t nat -A PREROUTING -i eth1 \
  -s "$CASPER" -d "$ZERUEL" -p tcp \
  -j DNAT --to-destination "$PENPEN"

# SNAT memastikan jalur balasan kembali melalui Fuyutsuki.
iptables -t nat -C POSTROUTING -o eth2 \
  -s "$CASPER" -d "$PENPEN" -p tcp \
  -j SNAT --to-source "$FUYUTSUKI" 2>/dev/null || \
iptables -t nat -A POSTROUTING -o eth2 \
  -s "$CASPER" -d "$PENPEN" -p tcp \
  -j SNAT --to-source "$FUYUTSUKI"

# Teruskan koneksi baru/aktif ke arah Pen-Pen.
iptables -C FORWARD -i eth1 -o eth2 \
  -s "$CASPER" -d "$PENPEN" -p tcp \
  -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT 2>/dev/null || \
iptables -I FORWARD 1 -i eth1 -o eth2 \
  -s "$CASPER" -d "$PENPEN" -p tcp \
  -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT

# Izinkan balasan koneksi dari Pen-Pen ke Terminal.
iptables -C FORWARD -i eth2 -o eth1 \
  -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT 2>/dev/null || \
iptables -I FORWARD 1 -i eth2 -o eth1 \
  -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

echo "[Fuyutsuki] Pengalihan seluruh TCP Casper ke Pen-Pen aktif"
iptables -t nat -L PREROUTING -n -v --line-numbers
iptables -t nat -L POSTROUTING -n -v --line-numbers
iptables -L FORWARD -n -v --line-numbers
```

### Langkah pengujian

1. **Di Fuyutsuki:**

   ```sh
   sh /root/fuyutsuki-17.sh
   iptables -t nat -vnL PREROUTING --line-numbers
   iptables -t nat -vnL POSTROUTING --line-numbers
   iptables -vnL FORWARD --line-numbers
   ```

   ![alt text](<assets/Screenshot 2026-11-27 185718.png>)

2. **Buat penerima port 9000 di Pen-Pen dan Zeruel.** Buka dua console terpisah. `nc -l` menangani satu koneksi, jalankan ulang jika listener sudah selesai.

   ```sh
   # Console Pen-Pen
   nc -l -p 9000 | tee /tmp/no17-penpen-9000.log

   # Console Zeruel
   nc -l -p 9000 | tee /tmp/no17-zeruel-9000.log
   ```

3. **Dari Magi-Casper**, hubungi **Zeruel** padahal pesan semestinya masuk ke **Pen-Pen**:

   ```sh
   printf 'NERV-NO17-TEST\n' | nc -v -w 3 10.90.4.82 9000
   echo "EXIT CODE: $?"
   ```
![alt text](<assets/Screenshot 2026-11-27 185936.png>)
![alt text](<assets/Screenshot 2026-11-27 185906.png>)
![alt text](<assets/Screenshot 2026-11-27 185921.png>)
4. **Ulangi dengan port 9001** untuk membuktikan aturan memang mencakup semua port TCP. Buka listener baru di Pen-Pen dan Zeruel pada port 9001, kemudian dari Casper:

   ```sh
   printf 'NERV-NO17-PORT9001\n' | nc -v -w 3 10.90.4.82 9001
   echo "EXIT CODE: $?"
   ```
![alt text](<assets/Screenshot 2026-11-27 190141.png>)

5. **Periksa isi penerima** (setelah listener selesai):

   ```sh
   # Pen-Pen
   cat /tmp/no17-penpen-9000.log
   cat /tmp/no17-penpen-9001.log

   # Zeruel
   cat /tmp/no17-zeruel-9000.log
   cat /tmp/no17-zeruel-9001.log
   ```
![alt text](<assets/Screenshot 2026-11-27 190154.png>)
![alt text](<assets/Screenshot 2026-11-27 190201.png>)

6. **Periksa conntrack/counter** saat koneksi aktif dan sesudah mengirim pesan:

   ```sh
   # Fuyutsuki
   conntrack -L -p tcp 2>/dev/null | grep 9000
   iptables -t nat -vnL PREROUTING --line-numbers
   iptables -t nat -vnL POSTROUTING --line-numbers
   iptables -vnL FORWARD --line-numbers

   # Magi-Casper
   ping -c 4 10.90.4.82
   ```
![alt text](<assets/Screenshot 2026-11-27 192058.png>)
![alt text](<assets/Screenshot 2026-11-27 192121.png>)

### Hasil yang diharapkan

| Pengujian | Hasil benar |
| --- | --- |
| Casper TCP ke `10.90.4.82:9000` | Koneksi sukses (`EXIT CODE: 0`), teks `NERV-NO17-TEST` tiba di Pen-Pen |
| Casper TCP ke `10.90.4.82:9001` | Koneksi sukses, teks `NERV-NO17-PORT9001` tiba di Pen-Pen |
| Log listener Zeruel | Tidak berisi kedua pesan TCP Casper (listener Zeruel tidak menerima koneksi yang dialihkan) |
| Rule NAT di Fuyutsuki | DNAT `10.90.4.82 → 10.90.3.195`, SNAT sumber ke `10.90.4.125`, counter bertambah |
| Rule `FORWARD` | Ada aturan untuk arah baru dan balasan, counter dapat bertambah |
| Casper `ping 10.90.4.82` | Berhasil, tidak dibelokkan karena ICMP bukan TCP |


---

## Soal 18 — Pengamanan Zona Monolith dan Radar di Shigeru

### Maksud soal dan tugas

Shigeru adalah router menuju dua zona terlindungi: **Monolith `10.90.4.80/29`** (Zeruel dan Armisael) dan **Radar `10.90.4.88/29`**. Lalu lintas dari luar yang melewati interface hulu `eth0` menuju zona tersebut harus diblokir, **kecuali** ping dari subnet Terminal `10.90.4.56/29`. Balasan koneksi yang sudah terbentuk tetap boleh lewat, dan lalu lintas zona ke luar tidak ikut dibatasi oleh rule ini.

### Script konfigurasi di Shigeru

**File:** `/root/shigeru-18.sh`.

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || exit 1

CHAIN="SHIGERU_ZONE_GUARD"
MONOLITH="10.90.4.80/29"
RADAR="10.90.4.88/29"
TERMINAL="10.90.4.56/29"

sysctl -w net.ipv4.ip_forward=1

iptables -N "$CHAIN" 2>/dev/null || true
iptables -F "$CHAIN"

# Balasan koneksi yang sudah berjalan tidak diganggu.
iptables -A "$CHAIN" -m conntrack \
  --ctstate ESTABLISHED,RELATED -j ACCEPT

# Terminal boleh ping dua zona sensitif.
iptables -A "$CHAIN" -i eth0 -s "$TERMINAL" \
  -d "$MONOLITH" -p icmp --icmp-type echo-request -j ACCEPT
iptables -A "$CHAIN" -i eth0 -s "$TERMINAL" \
  -d "$RADAR" -p icmp --icmp-type echo-request -j ACCEPT

# Akses dari jalur hulu ke zona sensitif lainnya dibuang.
iptables -A "$CHAIN" -i eth0 -d "$MONOLITH" -j DROP
iptables -A "$CHAIN" -i eth0 -d "$RADAR" -j DROP

# Trafik lainnya mengikuti kebijakan dasar router.
iptables -A "$CHAIN" -j RETURN
iptables -C FORWARD -j "$CHAIN" 2>/dev/null || \
  iptables -I FORWARD 1 -j "$CHAIN"

echo "[Shigeru] Firewall nomor 18 aktif"
iptables -L FORWARD -n -v --line-numbers
iptables -L "$CHAIN" -n -v --line-numbers
```

### Langkah pengujian

1. **Di Shigeru**, aktifkan dan cek chain:

   ```sh
   sh /root/shigeru-18.sh
   iptables -C FORWARD -j SHIGERU_ZONE_GUARD && echo 'CHAIN TERPASANG'
   iptables -vnL SHIGERU_ZONE_GUARD --line-numbers
   ```
![alt text](<assets/Screenshot 2026-11-27 193203.png>)

2. **Di Magi-Casper** (termasuk subnet Terminal), ping Zeruel:

   ```sh
   ping -c 4 10.90.4.82
   ```
![alt text](<assets/Screenshot 2026-11-27 193224.png>)

3. **Di Lilith** (bukan subnet Terminal), ping Zeruel:

   ```sh
   ping -c 4 10.90.4.82
   ```
![alt text](<assets/Screenshot 2026-11-27 193257.png>)

4. **Di Zeruel**, ping Lilith (arah keluar dari zona):

   ```sh
   ping -c 4 10.90.4.74
   ```
![alt text](<assets/Screenshot 2026-11-27 193312.png>)

5. **Kembali ke Shigeru**, tunjukkan counter rule:

   ```sh
   iptables -vnL SHIGERU_ZONE_GUARD --line-numbers
   ```
![alt text](<assets/Screenshot 2026-11-27 193338.png>)

### Hasil yang diharapkan

| Arah | Hasil benar | Rule utama |
| --- | --- | --- |
| Casper → Zeruel (ICMP) | Berhasil, `0% packet loss` | `ACCEPT` Terminal → Monolith |
| Lilith → Zeruel (ICMP) | Gagal, `100% packet loss` | `DROP` menuju Monolith dari `eth0` |
| Zeruel → Lilith (ICMP) | Berhasil, `0% packet loss` | `RETURN` untuk permintaan keluar, `ESTABLISHED,RELATED` untuk balasan |

Counter rule `ACCEPT Terminal→Monolith` dan `DROP eth0→Monolith` bertambah. Counter Radar boleh tetap nol jika tidak ada paket uji ke subnet Radar. 

---

## Soal 19 — Mengisolasi Armisael Secara Dua Arah

### Maksud soal dan tugas

Armisael (`10.90.4.83`) harus sepenuhnya terisolasi, **tanpa mengubah konfigurasi firewall di Armisael**. Pemblokiran harus meliputi:

- Armisael → internet/Seele `8.8.8.8`.
- Armisael ↔ jaringan lain melalui router Shigeru.
- Armisael ↔ gateway Shigeru `10.90.4.81`.
- Armisael ↔ Zeruel `10.90.4.82` yang **satu subnet/segmen** sehingga paketnya tidak selalu melewati router Shigeru.

Itulah sebabnya aturan harus dipasang pada **dua node**: Shigeru untuk trafik terarah/routing dan Zeruel untuk komunikasi satu segmen. Node yang lain seperti Zeruel tidak boleh ikut terputus dari internet atau Lilith.

### Script A — Shigeru

**File:** `/root/shigeru-19.sh`.

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || exit 1

ARMISAEL="10.90.4.83"
MONOLITH_IF="eth1"

# Armisael -> gateway Shigeru.
iptables -C INPUT -i "$MONOLITH_IF" -s "$ARMISAEL" -j DROP 2>/dev/null || \
  iptables -I INPUT 1 -i "$MONOLITH_IF" -s "$ARMISAEL" -j DROP

# Shigeru -> Armisael.
iptables -C OUTPUT -o "$MONOLITH_IF" -d "$ARMISAEL" -j DROP 2>/dev/null || \
  iptables -I OUTPUT 1 -o "$MONOLITH_IF" -d "$ARMISAEL" -j DROP

# Armisael -> jaringan lain.
iptables -C FORWARD -i "$MONOLITH_IF" -s "$ARMISAEL" -j DROP 2>/dev/null || \
  iptables -I FORWARD 1 -i "$MONOLITH_IF" -s "$ARMISAEL" -j DROP

# Jaringan lain -> Armisael.
iptables -C FORWARD -o "$MONOLITH_IF" -d "$ARMISAEL" -j DROP 2>/dev/null || \
  iptables -I FORWARD 1 -o "$MONOLITH_IF" -d "$ARMISAEL" -j DROP

echo "[Shigeru] Isolasi Armisael aktif"
iptables -L INPUT -n -v --line-numbers
iptables -L OUTPUT -n -v --line-numbers
iptables -L FORWARD -n -v --line-numbers
```

### Script B — Zeruel

**File:** `/root/zeruel-19.sh`.

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || exit 1

ARMISAEL="10.90.4.83"
MONOLITH_IF="eth0"

# Paket Armisael -> Zeruel di segmen lokal.
iptables -C INPUT -i "$MONOLITH_IF" -s "$ARMISAEL" -j DROP 2>/dev/null || \
  iptables -I INPUT 1 -i "$MONOLITH_IF" -s "$ARMISAEL" -j DROP

# Paket Zeruel -> Armisael di segmen lokal.
iptables -C OUTPUT -o "$MONOLITH_IF" -d "$ARMISAEL" -j DROP 2>/dev/null || \
  iptables -I OUTPUT 1 -o "$MONOLITH_IF" -d "$ARMISAEL" -j DROP

echo "[Zeruel] Komunikasi dengan Armisael diblokir"
iptables -L INPUT -n -v --line-numbers
iptables -L OUTPUT -n -v --line-numbers
```

### Langkah pengujian 

**A. Pasang aturan dan periksa counter awal.**

```sh
# Shigeru
sh /root/shigeru-19.sh
iptables -vnL INPUT --line-numbers
iptables -vnL OUTPUT --line-numbers
iptables -vnL FORWARD --line-numbers

# Zeruel
sh /root/zeruel-19.sh
iptables -vnL INPUT --line-numbers
iptables -vnL OUTPUT --line-numbers
```
![alt text](<assets/Screenshot 2026-11-27 194337.png>)
![alt text](<assets/Screenshot 2026-11-27 194321.png>)


**B. Dari Armisael — semua harus gagal.**

```sh
ping -c 4 8.8.8.8
nc -v -w 3 8.8.8.8 53 </dev/null
echo "EXIT CODE: $?"

ping -c 4 10.90.4.82
printf 'ARMISAEL-TO-ZERUEL-NO19\n' | nc -v -w 3 10.90.4.82 9000
echo "EXIT CODE: $?"

ping -c 4 10.90.4.74
printf 'ARMISAEL-TO-LILITH-NO19\n' | nc -v -w 3 10.90.4.74 9000
echo "EXIT CODE: $?"

ping -c 4 10.90.4.81
```
![alt text](<assets/Screenshot 2026-11-27 194918.png>)

**C. Dari Zeruel — uji bahwa klien sehat tidak ikut terisolasi.**

```sh
ping -c 4 8.8.8.8
nc -v -w 3 8.8.8.8 53 </dev/null
echo "EXIT CODE: $?"

ping -c 4 10.90.4.74
```
![alt text](assets/image-10.png)

**D. Uji pesan TCP Zeruel ke Lilith.** **Pastikan listener Lilith aktif** sebelum perintah kirim. Jika `Connection refused` tetapi ping berhasil, penyebabnya sering **belum ada proses `nc -l`** di Lilith atau listener satu-shot sudah berakhir, bukan isolasi nomor 19.

![alt text](assets/image-11.png)

```sh
# Lilith (jalankan/ulang jika listener sebelumnya selesai)
nc -l -p 9000 >> /tmp/no19-lilith.log

# Zeruel (di console terpisah)
printf 'ZERUEL-TO-LILITH-NO19\n' | nc -v -w 3 10.90.4.74 9000
echo "EXIT CODE: $?"

# Lilith setelah koneksi selesai
cat /tmp/no19-lilith.log
```

**PAS DEMO  GAGAL, UJI COBA ULANG ADA DIBAWAH BAGIAN REVISI**

E. Arah menuju Armisael — harus gagal.**

```sh
# Zeruel
ping -c 4 10.90.4.83
printf 'ZERUEL-TO-ARMISAEL-NO19\n' | nc -v -w 3 10.90.4.83 9000
echo "EXIT CODE: $?"

# Lilith
ping -c 4 10.90.4.83
printf 'LILITH-TO-ARMISAEL-NO19\n' | nc -v -w 3 10.90.4.83 9000
echo "EXIT CODE: $?"
```
![alt text](<assets/Screenshot 2026-11-27 195320.png>)
![alt text](<assets/Screenshot 2026-11-27 195401.png>)

**F. Buktikan counter dan isi log.**

```sh
# Shigeru
iptables -vnL INPUT --line-numbers
iptables -vnL OUTPUT --line-numbers
iptables -vnL FORWARD --line-numbers

# Zeruel
iptables -vnL INPUT --line-numbers
iptables -vnL OUTPUT --line-numbers
```
![alt text](<assets/Screenshot 2026-11-27 195556.png>)
![alt text](<assets/Screenshot 2026-11-27 195623.png>)

### Hasil yang diharapkan

| Pengujian | Hasil benar |
| --- | --- |
| Armisael → `8.8.8.8` ICMP/TCP53 | Gagal, ping `100% packet loss`, TCP timeout/nonzero |
| Armisael → Zeruel ICMP/TCP9000 | Gagal, log Zeruel tidak mendapat pesan Armisael |
| Armisael → Lilith ICMP/TCP9000 | Gagal, log Lilith tidak mendapat pesan Armisael |
| Armisael → gateway `10.90.4.81` | Gagal (`100% packet loss`) |
| Zeruel → internet ICMP/TCP53 | Berhasil, TCP53 bergantung layanan internet saat pengujian |
| Zeruel → Lilith ICMP | Berhasil, `0% packet loss` |
| Zeruel → Lilith TCP9000 | Berhasil (`EXIT CODE: 0`) ketika listener Lilith aktif, pesan muncul di Lilith |
| Zeruel → Armisael ICMP/TCP | Gagal |
| Lilith → Armisael ICMP/TCP | Gagal |
| Counter `DROP` Shigeru dan Zeruel | Bertambah pada rule yang dilewati paket uji |

**Analisis:** Dua rule di Zeruel menutup celah komunikasi lokal yang tidak melalui router. Empat rule di Shigeru menutup trafik menuju/keluar jaringan lain serta gateway. Aturan memakai `-C` sebelum `-I` sehingga **tidak dobel** saat script diulang.

---

## Soal 20 — Uji Kebakaran Geofront: Hapus dan Pulihkan Konfigurasi Dua Kali

### Maksud soal dan tugas

Soal terakhir menguji apakah konfigurasi **dapat dipulihkan secara konsisten** setelah dianggap hilang. Pilih tiga node (minimal satu router), kemudian lakukan pada **setiap node**:

1. Simpan rule firewall dengan `iptables-save` ke file `/root/<nama>.rules`, termasuk tabel **`filter` dan `nat`**.
2. Catat tabel routing dan jumlah baris aturan sebelum kerusakan.
3. Hapus semua aturan `filter`, chain khusus, aturan `nat`, dan **rute statis yang ditambahkan manual**. Jangan menghapus connected route/kernel atau default route WAN dari DHCP Gendou.
4. Pulihkan firewall memakai `iptables-restore` dan rute memakai script `.sh` yang menggunakan `ip route replace`.
5. **Ulangi pemulihan langsung untuk kedua kalinya tanpa menghapus lagi di antaranya.** Rule dan rute seharusnya **tidak berlipat ganda**.
6. Buktikan jumlah baris `iptables -S` serta `iptables -t nat -S` konsisten pada pemulihan 1 dan 2, isi output `diff` identik, dan fungsi jaringan kembali sesuai firewall nomor sebelumnya.

**Tiga node yang benar-benar dipilih dalam konfigurasi ini:** **Gendou, Fuyutsuki, dan Shigeru** (semuanya router). Menguji tiga router memenuhi syarat minimal satu router.



### Script/file yang digunakan untuk soal 20

Terdapat **enam file utama**, bukan satu script nomor 20:

| Router | Backup firewall hasil `iptables-save` | Script pemulihan routing |
| --- | --- | --- |
| Gendou | `/root/gendou.rules` | `/root/gendo-route.sh` |
| Fuyutsuki | `/root/fuyutsuki.rules` | `/root/fuyutsuki-route.sh` |
| Shigeru | `/root/shigeru.rules` | `/root/shigeru-route.sh` |

File `.rules` merupakan **snapshot konfigurasi `iptables-save`** (bukan shell script). Isi pentingnya sesuai screenshot script pengguna:

| Node | Rule `filter` yang harus kembali | Rule `nat` yang harus kembali |
| --- | --- | --- |
| Gendou | `INPUT DROP`, `FORWARD DROP`, mengizinkan koneksi terkait dan trafik lokal NERV sesuai rule | `POSTROUTING -s 10.90.0.0/16 -o eth0 -j MASQUERADE` |
| Fuyutsuki | Dua `FORWARD ACCEPT` untuk pengalihan Casper → Pen-Pen dan balasannya | DNAT Casper→Zeruel menjadi Pen-Pen, SNAT sumber menjadi Fuyutsuki `10.90.4.125` |
| Shigeru | Empat isolasi Armisael (`INPUT`, `OUTPUT`, `FORWARD` dua arah) dan chain `SHIGERU_ZONE_GUARD` | Tabel NAT kosong dari rule tambahan, tetapi **tetap harus tercakup dalam backup dan restore** |

#### Script routing A — `/root/gendo-route.sh`

```sh
#!/bin/sh
set -e

# Ke Hikari
ip route replace 10.90.2.0/24 via 10.90.4.114 dev eth2
ip route replace 10.90.3.224/27 via 10.90.4.114 dev eth2
ip route replace 10.90.4.128/30 via 10.90.4.114 dev eth2

# Ke Yui
ip route replace 10.90.0.0/23 via 10.90.4.118 dev eth3
ip route replace 10.90.3.0/25 via 10.90.4.118 dev eth3
ip route replace 10.90.4.0/27 via 10.90.4.118 dev eth3
ip route replace 10.90.4.32/28 via 10.90.4.118 dev eth3
ip route replace 10.90.4.108/30 via 10.90.4.118 dev eth3
ip route replace 10.90.4.132/30 via 10.90.4.118 dev eth3
ip route replace 10.90.4.136/30 via 10.90.4.118 dev eth3

# Ke Fuyutsuki
ip route replace 10.90.3.192/27 via 10.90.4.146 dev eth4
ip route replace 10.90.4.56/29 via 10.90.4.146 dev eth4
ip route replace 10.90.4.72/29 via 10.90.4.146 dev eth4
ip route replace 10.90.4.124/30 via 10.90.4.146 dev eth4
ip route replace 10.90.4.152/30 via 10.90.4.146 dev eth4

# Ke Misato
ip route replace 10.90.4.64/29 via 10.90.4.150 dev eth5

# Ke Shigeru
ip route replace 10.90.4.80/28 via 10.90.4.158 dev eth6
ip route replace 10.90.4.160/30 via 10.90.4.158 dev eth6

# Ke Asuka
ip route replace 10.90.3.128/26 via 10.90.4.166 dev eth7
ip route replace 10.90.4.48/29 via 10.90.4.166 dev eth7
ip route replace 10.90.4.96/30 via 10.90.4.166 dev eth7
ip route replace 10.90.4.120/30 via 10.90.4.166 dev eth7
ip route replace 10.90.4.140/30 via 10.90.4.166 dev eth7

# Ke Kaji
ip route replace 10.90.4.100/30 via 10.90.4.170 dev eth8

echo "[Gendou] Routing berhasil dipulihkan"
ip route
```

#### Script routing B — `/root/fuyutsuki-route.sh`

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }

ip route replace default via 10.90.4.145 dev eth0
ip route replace 10.90.3.192/27 via 10.90.4.126 dev eth2
ip route replace 10.90.4.72/29 via 10.90.4.154 dev eth3

echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip route
```

#### Script routing C — `/root/shigeru-route.sh`

```sh
#!/bin/sh
[ "$(id -u)" = 0 ] || { echo "Harus dijalankan sebagai root"; exit 1; }

ip route replace default via 10.90.4.157 dev eth0
ip route replace 10.90.4.88/29 via 10.90.4.162 dev eth2

echo "nameserver 8.8.8.8" > /etc/resolv.conf
ip route
```

Perintah `ip route replace` membuat pemulihan **idempoten**: jalankan dua kali akan **memperbarui** rute dengan prefix yang sama, bukan menambah entri duplikat.

### Langkah pengujian lengkap

#### 1. Buktikan kondisi awal (sebelum “kebakaran”)

Contoh di **Shigeru**:

```sh
ip route get 10.90.4.157
ping -c 4 10.90.4.157
ip route get 10.90.4.146
ping -c 4 10.90.4.146
```
![alt text](<assets/Screenshot 2026-11-27 200747.png>)


#### 2. Backup file firewall dan keadaan awal

Di **masing-masing router**, jalankan perintah berikut dengan nama file yang **sesuai routernya**. Contoh Gendou:

```sh
cp -p /root/gendou.rules /root/gendou.rules.sebelum-ujiulang
iptables-save > /root/gendou.rules
grep -E '^\*|^COMMIT$' /root/gendou.rules
iptables-restore --test < /root/gendou.rules
echo "EXIT CODE: $?"

iptables -S > /root/no20-filter-before.txt
iptables -t nat -S > /root/no20-nat-before.txt
ip -4 route show > /root/no20-route-before.txt
wc -l /root/no20-filter-before.txt /root/no20-nat-before.txt /root/no20-route-before.txt
```
![alt text](<assets/Screenshot 2026-11-27 201207.png>)
![alt text](<assets/Screenshot 2026-11-27 201242.png>)
![alt text](<assets/Screenshot 2026-11-27 201307.png>)
Di **Fuyutsuki**, ganti `gendou.rules` menjadi `fuyutsuki.rules`, di **Shigeru**, ganti menjadi `shigeru.rules`. File pembanding `no20-*.txt` memang mempunyai nama sama, tetapi tersimpan pada **node berbeda**, sehingga tidak saling menimpa.


#### 3. Catat jumlah sebelum penghapusan

Angka pembanding yang memang muncul pada hasil praktikum sebelumnya:

| Router | `iptables -S` (FILTER) | `iptables -t nat -S` | `ip -4 route show` |
| --- | ---: | ---: | ---: |
| Gendou | **10** baris | **5** baris | **34** rute |
| Fuyutsuki | **5** baris | **6** baris | **7** rute |
| Shigeru | **15** baris | **4** baris | **5** rute |


#### 4. Hapus semua rule `filter` dan `nat`

**Jalankan pada Gendou, Fuyutsuki, dan Shigeru, satu per satu:**

```sh
iptables -F
iptables -X
iptables -t nat -F
iptables -t nat -X
iptables -P INPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -P OUTPUT ACCEPT

iptables -S
iptables -t nat -S
iptables -S | wc -l
iptables -t nat -S | wc -l
```

**Target keadaan kosong di setiap router:** FILTER **3 baris** (policy INPUT/FORWARD/OUTPUT), NAT **4 baris** (policy PREROUTING/INPUT/OUTPUT/POSTROUTING). Ini membuktikan rule custom serta isi NAT benar-benar bersih, bukan cuma traffic sedang tidak berjalan.

#### 5. Hapus rute statis buatan sendiri

**Gendou — 24 rute tambahan, jangan hapus 10 rute yang berasal dari interface/kernel/DHCP:**

```sh
ip route del 10.90.2.0/24 via 10.90.4.114 dev eth2
ip route del 10.90.3.224/27 via 10.90.4.114 dev eth2
ip route del 10.90.4.128/30 via 10.90.4.114 dev eth2
ip route del 10.90.0.0/23 via 10.90.4.118 dev eth3
ip route del 10.90.3.0/25 via 10.90.4.118 dev eth3
ip route del 10.90.4.0/27 via 10.90.4.118 dev eth3
ip route del 10.90.4.32/28 via 10.90.4.118 dev eth3
ip route del 10.90.4.108/30 via 10.90.4.118 dev eth3
ip route del 10.90.4.132/30 via 10.90.4.118 dev eth3
ip route del 10.90.4.136/30 via 10.90.4.118 dev eth3
ip route del 10.90.3.192/27 via 10.90.4.146 dev eth4
ip route del 10.90.4.56/29 via 10.90.4.146 dev eth4
ip route del 10.90.4.72/29 via 10.90.4.146 dev eth4
ip route del 10.90.4.124/30 via 10.90.4.146 dev eth4
ip route del 10.90.4.152/30 via 10.90.4.146 dev eth4
ip route del 10.90.4.64/29 via 10.90.4.150 dev eth5
ip route del 10.90.4.80/28 via 10.90.4.158 dev eth6
ip route del 10.90.4.160/30 via 10.90.4.158 dev eth6
ip route del 10.90.3.128/26 via 10.90.4.166 dev eth7
ip route del 10.90.4.48/29 via 10.90.4.166 dev eth7
ip route del 10.90.4.96/30 via 10.90.4.166 dev eth7
ip route del 10.90.4.120/30 via 10.90.4.166 dev eth7
ip route del 10.90.4.140/30 via 10.90.4.166 dev eth7
ip route del 10.90.4.100/30 via 10.90.4.170 dev eth8

ip -4 route show
ip -4 route show | wc -l
```

**Fuyutsuki — 3 rute tambahan:**

```sh
ip route del default via 10.90.4.145 dev eth0
ip route del 10.90.3.192/27 via 10.90.4.126 dev eth2
ip route del 10.90.4.72/29 via 10.90.4.154 dev eth3
ip -4 route show
ip -4 route show | wc -l
```

**Shigeru — 2 rute tambahan** (langkah ini **wajib**, jika dilewatkan maka hasil tetap 5, bukan 3):

```sh
ip route del default via 10.90.4.157 dev eth0
ip route del 10.90.4.88/29 via 10.90.4.162 dev eth2
ip -4 route show
ip -4 route show | wc -l
```

**Target rute tersisa setelah penghapusan:**

| Router | Sebelum | Sesudah hapus rute manual |
| --- | ---: | ---: |
| Gendou | 34 | **10** |
| Fuyutsuki | 7 | **4** |
| Shigeru | 5 | **3** |

Jika Shigeru masih menampilkan `default via 10.90.4.157` serta `10.90.4.88/29 via 10.90.4.162`, maka rute manual **belum dihapus**. Jangan menghapus tiga connected route yang memakai `proto kernel scope link`.

#### 6. Pemulihan pertama (RESTORE 1)

Di **Gendou**:

```sh
iptables-restore < /root/gendou.rules
echo "FIREWALL RESTORE EXIT: $?"
sh /root/gendo-route.sh

iptables -S > /root/no20-filter-r1.txt
iptables -t nat -S > /root/no20-nat-r1.txt
ip -4 route show > /root/no20-route-r1.txt
wc -l /root/no20-filter-r1.txt /root/no20-nat-r1.txt /root/no20-route-r1.txt
```

Di **Fuyutsuki**:

```sh
iptables-restore < /root/fuyutsuki.rules
echo "FIREWALL RESTORE EXIT: $?"
sh /root/fuyutsuki-route.sh

iptables -S > /root/no20-filter-r1.txt
iptables -t nat -S > /root/no20-nat-r1.txt
ip -4 route show > /root/no20-route-r1.txt
wc -l /root/no20-filter-r1.txt /root/no20-nat-r1.txt /root/no20-route-r1.txt
```

Di **Shigeru**:

```sh
iptables-restore < /root/shigeru.rules
echo "FIREWALL RESTORE EXIT: $?"
sh /root/shigeru-route.sh

iptables -S > /root/no20-filter-r1.txt
iptables -t nat -S > /root/no20-nat-r1.txt
ip -4 route show > /root/no20-route-r1.txt
wc -l /root/no20-filter-r1.txt /root/no20-nat-r1.txt /root/no20-route-r1.txt
```

Setiap restore harus `EXIT: 0`, jumlah rule/rute kembali menjadi angka sebelum penghapusan. Untuk memastikan identik dengan kondisi sebelum “kebakaran”, pada **masing-masing router**:

```sh
diff -u /root/no20-filter-before.txt /root/no20-filter-r1.txt
echo "FILTER BEFORE-R1: $?"
diff -u /root/no20-nat-before.txt /root/no20-nat-r1.txt
echo "NAT BEFORE-R1: $?"
diff -u /root/no20-route-before.txt /root/no20-route-r1.txt
echo "ROUTE BEFORE-R1: $?"
```

Hasil ideal ketiganya adalah **0** (tidak ada beda). Perbedaan *metric* default DHCP Gendou setelah DHCP renew bisa menyebabkan beda rute walaupun jalur berfungsi, pada kasus demikian jelaskan sumber perubahan dan tetap buktikan rute statis buatan sendiri sama.

#### 7. Pemulihan kedua (RESTORE 2) — tanpa penghapusan ulang

**Gendou:**

```sh
iptables-restore < /root/gendou.rules
echo "RESTORE 2 EXIT: $?"
sh /root/gendo-route.sh
iptables -S > /root/no20-filter-r2.txt
iptables -t nat -S > /root/no20-nat-r2.txt
ip -4 route show > /root/no20-route-r2.txt
wc -l /root/no20-filter-r2.txt /root/no20-nat-r2.txt /root/no20-route-r2.txt
```

**Fuyutsuki:**

```sh
iptables-restore < /root/fuyutsuki.rules
echo "RESTORE 2 EXIT: $?"
sh /root/fuyutsuki-route.sh
iptables -S > /root/no20-filter-r2.txt
iptables -t nat -S > /root/no20-nat-r2.txt
ip -4 route show > /root/no20-route-r2.txt
wc -l /root/no20-filter-r2.txt /root/no20-nat-r2.txt /root/no20-route-r2.txt
```

**Shigeru:**

```sh
iptables-restore < /root/shigeru.rules
echo "RESTORE 2 EXIT: $?"
sh /root/shigeru-route.sh
iptables -S > /root/no20-filter-r2.txt
iptables -t nat -S > /root/no20-nat-r2.txt
ip -4 route show > /root/no20-route-r2.txt
wc -l /root/no20-filter-r2.txt /root/no20-nat-r2.txt /root/no20-route-r2.txt
```

**Pada masing-masing router, bandingkan RESTORE 1 dan RESTORE 2:**

```sh
diff -u /root/no20-filter-r1.txt /root/no20-filter-r2.txt
echo "FILTER R1-R2: $?"
diff -u /root/no20-nat-r1.txt /root/no20-nat-r2.txt
echo "NAT R1-R2: $?"
diff -u /root/no20-route-r1.txt /root/no20-route-r2.txt
echo "ROUTE R1-R2: $?"
```

**Target ketiga hasil `diff`: `0`**, dan tidak ada baris tambahan/duplikat sesudah restore kedua.

| Router | Filter R1/R2 | NAT R1/R2 | Route R1/R2 | `diff` ketiganya |
| --- | ---: | ---: | ---: | --- |
| Gendou | 10 / 10 | 5 / 5 | 34 / 34 | `0`, `0`, `0` |
| Fuyutsuki | 5 / 5 | 6 / 6 | 7 / 7 | `0`, `0`, `0` |
| Shigeru | 15 / 15 | 4 / 4 | 5 / 5 | `0`, `0`, `0` |

#### 8. Buktikan masing-masing node kembali berfungsi

**Gendou** — jalur ke router bawah dan arah subnet tujuan:

```sh
ping -c 4 10.90.4.146
ping -c 4 10.90.4.158
ip route get 10.90.3.195
ip route get 10.90.4.82
ping -c 4 10.90.3.195
ping -c 4 10.90.4.82
```

**Fuyutsuki** — tiga tetangga dan Pen-Pen:

```sh
ping -c 4 10.90.4.145
ping -c 4 10.90.4.126
ping -c 4 10.90.4.154
ip route get 10.90.3.195
ping -c 4 10.90.3.195
```

**Shigeru** — next-hop dan end-to-end:

```sh
ping -c 4 10.90.4.157
ping -c 4 10.90.4.162
ip route get 10.90.4.88
ping -c 4 10.90.3.195
iptables -vnL SHIGERU_ZONE_GUARD --line-numbers
```

### Hasil yang diharapkan

- **Gendou:** dapat ping Fuyutsuki, Shigeru, dan Pen-Pen, NAT `MASQUERADE` kembali pada `iptables -t nat -S`. Ping Gendou → Zeruel (`.82`) **boleh gagal** karena memang diblokir sesuai kebijakan zona Shigeru pada **soal 18**. Itu bukan kegagalan pemulihan.
- **Fuyutsuki:** dapat ping Gendou `.145`, Maya `.126`, Toji `.154`, dan Pen-Pen `.195`, DNAT/SNAT nomor 17 kembali terbaca.
- **Shigeru:** dapat ping Gendou `.157`, Makoto `.162`, dan tujuan Pen-Pen, chain `SHIGERU_ZONE_GUARD` serta isolasi Armisael masih terpasang. Counter `DROP` zona dapat bertambah setelah Gendou menguji ping ke Zeruel.
- **Ketiga router:** hasil R1 dan R2 identik, tidak ada duplikasi rule/rute, dan fungsi pengamanan yang memang sengaja memblokir trafik tetap berlaku.

**Analisis:** `iptables-restore` secara default memulihkan konfigurasi tabel dari snapshot, sementara `ip route replace` tidak menduplikasi rute. Itulah dasar sifat *idempotent* yang diminta soal. Membandingkan hanya jumlah baris **belum cukup** untuk membuktikan identik, `diff -u` dan pengujian konektivitas menutup kekurangan itu.

### Dokumentasi no 20 (semua dimasukin...banyak...)
![alt text](<assets/Screenshot 2026-11-27 201213.png>)
![alt text](<assets/Screenshot 2026-11-27 201242-1.png>)
![alt text](<assets/Screenshot 2026-11-27 201307-1.png>)
![alt text](<assets/Screenshot 2026-11-27 201517-1.png>)
![alt text](<assets/Screenshot 2026-11-27 201722.png>)
![alt text](<assets/Screenshot 2026-11-27 201736.png>)
![alt text](<assets/Screenshot 2026-11-27 201754.png>)
![alt text](<assets/Screenshot 2026-11-27 201927.png>)
![alt text](<assets/Screenshot 2026-11-27 201951.png>)
![alt text](<assets/Screenshot 2026-11-27 202013.png>)
![alt text](<assets/Screenshot 2026-11-27 202208.png>)
![alt text](<assets/Screenshot 2026-11-27 202221.png>)
![alt text](<assets/Screenshot 2026-11-27 202240.png>)
![alt text](<assets/Screenshot 2026-11-27 202459.png>)
![alt text](<assets/Screenshot 2026-11-27 202509.png>)
![alt text](<assets/Screenshot 2026-11-27 202519.png>)
![alt text](<assets/Screenshot 2026-11-27 202550.png>)
![alt text](<assets/Screenshot 2026-11-27 202618.png>)
![alt text](<assets/Screenshot 2026-11-27 202647.png>)
![alt text](<assets/Screenshot 2026-11-27 202813.png>)
![alt text](<assets/Screenshot 2026-11-27 202826.png>)
![alt text](<assets/Screenshot 2026-11-27 202836.png>)
![alt text](<assets/Screenshot 2026-11-27 202908.png>)
![alt text](<assets/Screenshot 2026-11-27 202930.png>)
![alt text](<assets/Screenshot 2026-11-27 202947.png>)
![alt text](<assets/Screenshot 2026-11-27 203059.png>)
![alt text](<assets/Screenshot 2026-11-27 203136.png>)
![alt text](<assets/Screenshot 2026-11-27 203214.png>)
![alt text](<assets/Screenshot 2026-11-27 203405.png>)
![alt text](<assets/Screenshot 2026-11-27 203416.png>)
![alt text](<assets/Screenshot 2026-11-27 203427.png>)
![alt text](<assets/Screenshot 2026-11-27 203620.png>)
![alt text](<assets/Screenshot 2026-11-27 203636.png>)
![alt text](<assets/Screenshot 2026-11-27 203653.png>)
![alt text](<assets/Screenshot 2026-11-27 203753.png>)
![alt text](<assets/Screenshot 2026-11-27 203814.png>)
![alt text](<assets/Screenshot 2026-11-27 203827.png>)
![alt text](<assets/Screenshot 2026-11-27 204115.png>)
![alt text](<assets/Screenshot 2026-11-27 204123.png>)
![alt text](<assets/Screenshot 2026-11-27 204132.png>)
![alt text](<assets/Screenshot 2026-11-27 204452.png>)
![alt text](<assets/Screenshot 2026-11-27 204500.png>)
![alt text](<assets/Screenshot 2026-11-27 204508.png>)
![alt text](<assets/Screenshot 2026-11-27 204713.png>)


---
---

## REVISI DEMO YANG GAGAL

### 19. Tadi no 19 gagal zeruel ke lilith lewat nc
Gagal dikarenakan listener di lilith belum aktif.
jadi caranya, aktifin dulu listener dililit
![alt text](<assets/Screenshot 2026-11-30 174953.png>)
``` bash
nc -l -p 9000 >> /tmp/no19-lilith.log
```
![alt text](<assets/Screenshot 2026-11-30 175311.png>)

buka kembali terminal zeruel
```bash
printf 'ZERUEL-TO-LILITH-NO19\n' | nc -v -w 3 10.90.4.74 9000
echo "EXIT CODE: $?"
```
![alt text](<assets/Screenshot 2026-11-30 175323.png>)

balik ke lilith, ctrl+c terus cek lagi dililith
```bash
cat /tmp/no19-lilith.log
```
![alt text](<assets/Screenshot 2026-11-30 175330.png>)


### 20. Tadi no 20 gagal hapus di shigeru..harusnya setelah dihapus jadi 3 tapi masih 5
![alt text](<assets/Screenshot 2026-11-30 175705.png>)

lupa jalanin ini dishigeru 
```bash
ip route del default via 10.90.4.157 dev eth0
ip route del 10.90.4.88/29 via 10.90.4.162 dev eth2
```
periksa lagi
```bash
ip -4 route show
ip -4 route show | wc -l
```
![alt text](<assets/Screenshot 2026-11-30 175813.png>)