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
echo 
