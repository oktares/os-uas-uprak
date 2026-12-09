# Bab 8 — UNIX Command Line

## `ssh`
Login ke komputer *remote*.

```bash
ssh [OPTION] USER@HOST
```

- `-X`: *X11 forwarding*, aplikasi GUI yang berjalan di server *remote* tampil di layar lokal.

| Opsi | Fungsi | Contoh |
| :--- | :--- | :--- |
| `-p <port>` | Menentukan port SSH (default `22`) | `ssh -p 2222 user@host` |
| `-i <file>` | Login menggunakan *private key* (*identity file*) | `ssh -i ~/.ssh/id_ed25519 user@host` |
| `-l <user>` | Menentukan username (alternatif format `USER@HOST`) | `ssh -l budi host` |
| `-v` (`-vv`, `-vvv`) | Mode *verbose* untuk debugging masalah koneksi | `ssh -v user@host` |
| `-q` | Mode *quiet* (menyembunyikan pesan *warning*) | `ssh -q user@host` |
| `-Y` | *Trusted X11 forwarding* (mirip `-X`, pembatasan keamanan lebih longgar) | `ssh -Y user@host` |
| `-C` | Mengaktifkan kompresi data (membantu di jaringan lambat) | `ssh -C user@host` |
| `-L <lport>:<host>:<rport>` | *Local port forwarding* (tunneling) | `ssh -L 8080:localhost:80 user@host` |
| `-N` | Tidak menjalankan shell/perintah *remote* (biasa dipakai bareng `-L`) | `ssh -N -L 8080:localhost:80 user@host` |
| `-f` | Menjalankan `ssh` di *background* setelah login | `ssh -f -N -L 8080:localhost:80 user@host` |
| `-o <Key=Val>` | Mengatur konfigurasi SSH langsung di perintah | `ssh -o ConnectTimeout=5 user@host` |
| `-4` / `-6` | Memaksa koneksi hanya lewat IPv4 atau IPv6 | `ssh -4 user@host` |

## `echo`
Mencetak satu baris teks.

```bash
echo [OPTION] [STRING]
```

- `-n`: cetak teks tanpa *newline* di akhir.

```bash
$ echo -n "Halo " ; echo "IPB"
Halo IPB
```

| Opsi | Fungsi | Contoh | Output |
| :--- | :--- | :--- | :--- |
| `-e` | Mengaktifkan interpretasi karakter *escape* (`\n`, `\t`, `\\`, `\b`, `\r`, `\c`) | `echo -e "A\nB\tC"` | `A` *(baris baru)* `B   C` |
| `-E` | Menonaktifkan interpretasi karakter *escape* (default di bash/GNU `echo`) | `echo -E "A\nB"` | `A\nB` |

**Karakter *escape* yang sering dipakai bersama `-e`:**
- `\n`: baris baru (*newline*)
- `\t`: tab horizontal
- `\\`: tanda backslash literal `\`
- `\b`: *backspace* (hapus 1 karakter sebelumnya)
- `\c`: hentikan output setelah titik ini (efek mirip `-n`)

## `hostname`
Menampilkan nama *host* sistem.

```bash
hostname [OPTION]
```

- `-I` (`--all-ip-addresses`): menampilkan semua alamat IP host.

| Opsi | Versi Panjang | Fungsi | Contoh Output |
| :--- | :--- | :--- | :--- |
| `-i` | `--ip-address` | Alamat IP hasil lookup DNS / `/etc/hosts` (sering keluar `127.0.1.1` di lokal) | `127.0.1.1` |
| `-s` | `--short` | Nama host pendek (sebelum titik pertama) | `s1` |
| `-f` | `--fqdn` / `--long` | *Fully Qualified Domain Name* (host + domain lengkap) | `s1.apps.cs.ipb.ac.id` |
| `-d` | `--domain` | Nama domain DNS saja | `apps.cs.ipb.ac.id` |
| `-a` | `--alias` | Nama alias host (jika ada) | *(kosong jika tidak ada)* |
| `-A` | `--all-fqdns` | Semua FQDN yang dimiliki mesin | `s1.apps.cs.ipb.ac.id` |
| `-F <file>` | `--file` | Mengubah hostname berdasarkan isi file (butuh `sudo`) | — |

## `uname`
Menampilkan informasi kernel sistem.

```bash
uname [OPTION]
```

- `-a`: menampilkan semua informasi kernel dan sistem sekaligus.

```text
Linux raspi 5.15.0-76-generic #83-Ubuntu SMP x86_64 GNU/Linux
```

| Opsi | Versi Panjang | Fungsi | Contoh Output |
| :--- | :--- | :--- | :--- |
| `-s` | `--kernel-name` | Nama kernel (default jika tanpa opsi) | `Linux` |
| `-n` | `--nodename` | Nama host jaringan (mirip `hostname`) | `raspi` |
| `-r` | `--kernel-release` | Nomor rilis kernel | `5.15.0-76-generic` |
| `-v` | `--kernel-version` | Info *build* / tanggal kompilasi kernel | `#83-Ubuntu SMP ...` |
| `-m` | `--machine` | Arsitektur perangkat keras mesin | `x86_64` / `aarch64` |
| `-p` | `--processor` | Tipe prosesor | `x86_64` / `unknown` |
| `-i` | `--hardware-platform` | Platform perangkat keras | `x86_64` / `unknown` |
| `-o` | `--operating-system` | Nama sistem operasi | `GNU/Linux` |

## `uptime`
Menampilkan berapa lama sistem sudah berjalan.

```bash
uptime
```

## `date`
Mencetak tanggal dan waktu sistem.

```bash
date [+FORMAT]
```

- `date` (tanpa argumen): mencetak tanggal, jam, dan zona waktu lengkap sistem.
- Format kustom **wajib diawali tanda `+`**. Jika ada spasi di dalamnya, bungkus dengan tanda kutip:

```bash
date +%Y-%m-%d
date "+%A, %d %B %Y %H:%M:%S"
```

### 1. Tanggal & Hari
| Kode | Arti | Contoh (`2026-12-07`) |
| :--- | :--- | :--- |
| `%Y` | Tahun 4 digit | `2026` |
| `%y` | Tahun 2 digit | `26` |
| `%m` | Bulan (`01`–`12`) | `12` |
| `%B` / `%b` | Nama bulan penuh / singkat | `December` / `Dec` |
| `%d` | Tanggal (`01`–`31`) | `07` |
| `%A` / `%a` | Nama hari penuh / singkat | `Monday` / `Mon` |
| `%j` | Hari ke-berapa dalam setahun (`001`–`366`) | `341` |

### 2. Jam, Menit, Detik & Zona Waktu
| Kode | Arti | Contoh (`22:57:57 WIB`) |
| :--- | :--- | :--- |
| `%H` | Jam format 24 jam (`00`–`23`) | `22` |
| `%I` | Jam format 12 jam (`01`–`12`) | `10` |
| `%M` | Menit (`00`–`59`) | `57` |
| `%S` | Detik (`00`–`59`) | `57` |
| `%p` | Penanda `AM` / `PM` | `PM` |
| `%Z` | Nama zona waktu | `WIB` |
| `%s` | UNIX *epoch timestamp* (detik sejak 1 Jan 1970) | `1796659077` |

### 3. Singkatan Gabungan
| Kode | Setara Dengan | Contoh |
| :--- | :--- | :--- |
| `%F` | `%Y-%m-%d` (ISO) | `2026-12-07` |
| `%T` | `%H:%M:%S` | `22:57:57` |
| `%D` | `%m/%d/%y` (format US) | `12/07/26` |
| `%R` | `%H:%M` | `22:57` |
| `%n` / `%t` | Baris baru (*newline*) / Tab | — |

## `cal`
Menampilkan kalender.

```bash
cal [[MONTH] YEAR]
```

Kurung siku `[...]` berarti **opsional**, dan `[MONTH]` hanya bisa ditulis **jika `YEAR` ikut ditulis**:

| Pemanggilan | Arti | Contoh |
| :--- | :--- | :--- |
| `cal` | Kalender bulan & tahun sekarang | `cal` |
| `cal YEAR` | Kalender 1 tahun penuh (Jan–Des) | `cal 2026` |
| `cal MONTH YEAR` | Kalender bulan & tahun tertentu (bulan dulu, baru tahun) | `cal 12 2026` |

| Opsi | Fungsi | Contoh |
| :--- | :--- | :--- |
| `-y` | Tampilkan kalender tahun ini penuh (12 bulan) | `cal -y` |
| `-3` | Tampilkan 3 bulan (bulan lalu, sekarang, depan) | `cal -3` |
| `-1` | Tampilkan 1 bulan saja (default) | `cal -1` |
| `-m` | Awal minggu dimulai hari Senin (*Monday*) | `cal -m` |
| `-s` | Awal minggu dimulai hari Minggu (*Sunday*, default) | `cal -s` |
| `-j` | Format tanggal Julian (hari ke-1 s.d. 365/366 dalam setahun) | `cal -j` |
| `-w` | Menampilkan nomor minggu (*week number*) | `cal -w` |
| `-A <n>` / `-B <n>` | Menampilkan `<n>` bulan sesudah (*After*) / sebelum (*Before*) | `cal -A 2` |

## `whoami`
Menampilkan nama user efektif yang sedang aktif.

```bash
whoami
```

## `who`
Menampilkan siapa yang sedang login.

```bash
who [OPTION]
```

- `-q`: jumlah user yang sedang login.
- `-w`: *write status* untuk pesan (`+`, `-`, `?`).

| Opsi | Versi Panjang | Fungsi |
| :--- | :--- | :--- |
| `-H` | `--heading` | Menampilkan baris judul/header kolom (`NAME`, `LINE`, `TIME`, `COMMENT`) |
| `-b` | `--boot` | Menampilkan waktu terakhir sistem booting |
| `-u` | `--users` | Menampilkan user login beserta waktu *idle* dan PID-nya |
| `-m` | — | Hanya menampilkan info user di terminal saat ini (sama dengan `who am i`) |
| `-r` | `--runlevel` | Menampilkan *runlevel* sistem saat ini |
| `-a` | `--all` | Menampilkan semua informasi sekaligus (gabungan `-b -d -l -p -r -t -T -u`) |
| `-d` | `--dead` | Menampilkan proses yang sudah mati (*dead processes*) |
| `-l` | `--login` | Menampilkan proses login sistem yang menunggu input |

## `w`
Menampilkan siapa yang sedang login beserta aktivitas yang sedang dijalankannya.

```bash
w [USER]
```

## `last`
Menampilkan daftar waktu user terakhir kali login.

```bash
last
```

## `passwd`
Mengganti password login.

```bash
passwd
```

## `adduser`
Menambahkan user baru, atau menambahkan user ke grup tertentu.

```bash
sudo adduser USER
sudo adduser USER GROUP
```

## `deluser`
Menghapus user dari sistem.

```bash
sudo deluser USER
```

- `--remove-home`: hapus juga direktori *home* user.

Contoh menghapus user `budi` beserta folder `/home/budi`:

```bash
sudo deluser --remove-home budi
```

## `logout`
Keluar dari sistem.

```bash
logout
```

## `write`
Mengirim pesan langsung ke user lain yang sedang login.

```bash
write USER [TTY]
```

Jika user login di lebih dari 1 terminal, gunakan argumen `TTY` (dapat dicek lewat `who -w`):

```text
$ who -w
budi     + pts/0        2026-12-08 08:50 (172.18.1.10)
budi     + pts/1        2026-12-08 09:05 (172.18.1.12)
```

### Cara Pakai `write USER [TTY]`
Karena `[TTY]` di dalam kurung siku, argumennya **opsional**:

- **Jika user hanya login di 1 terminal** → tidak perlu tulis `TTY`:

```bash
write budi
```

- **Jika user login di lebih dari 1 terminal** → tulis `TTY` agar pesan masuk ke terminal yang spesifik:

```bash
write budi pts/1
```

Contoh sesi pengiriman pesan:

```text
$ write budi pts/1
Halo budi, cek terminal ini!
[Ctrl+D]
```

## `mesg`
Mengontrol akses masuk pesan `write` ke terminal Anda (diizinkan atau tidak).

```bash
mesg [y|n]
```

## `mail`
Membaca atau mengirim email ke *user* lain.

```bash
mail [USER...]
```

| Format | Contoh | Keterangan |
| :--- | :--- | :--- |
| Username lokal saja | `mail auriza` | Paling umum di praktikum; otomatis dikirim ke user lokal di server yang sama (`/var/mail/auriza`) |
| `user@host` (host lokal/jaringan) | `mail auriza@raspi` | Menyebutkan nama host secara eksplisit |
| Alamat email penuh (`user@domain`) | `mail budi@apps.cs.ipb.ac.id` | Bisa dipakai jika server sudah punya mail server (MTA) yang terhubung ke jaringan/internet |
| Campuran banyak penerima | `mail auriza budi@raspi` | Dipisah dengan spasi |

### Mengirim Email
```text
pi@raspi:~ $ mail user   ← (1)
Cc:                      ← (2)
Subject: Test            ← (3)
Hello world!             ← (4)
[Ctrl+D]                 ← (5)
```

- **`pi@raspi:~ $ mail user`**
  - `pi@raspi:~ $` adalah prompt shell (`pi` = pengirim, `raspi` = nama host, `~` = folder home, `$` = user biasa).
  - `mail user` = mulai mengirim email ke penerima bernama `user`.
- **`Cc:`**
  - *Carbon Copy* (penerima tembusan). Di contoh ini **dikosongkan lalu tekan `Enter`** karena tidak mengirim tembusan ke siapa-siapa.
- **`Subject: Test`**
  - Judul email diisi `Test`, lalu tekan `Enter`.
- **`Hello world!`**
  - **Isi pesan (*body*)** email. Bisa lebih dari satu baris dengan menekan `Enter`.
- **`[Ctrl+D]`**
  - Menekan tombol **`Ctrl` + `D`** (bukan mengetik tulisannya) untuk mengirim sinyal **EOF (*End of File*)**, yang menandakan penulisan selesai dan **email langsung dikirim** ke `/var/mail/user`.
  - *(Kalau malah tekan `Ctrl+C`, proses batal dan email tidak terkirim.)*

### Membaca, Membalas, dan Menghapus Email
```text
user@raspi:~ $ mail
"/var/mail/user": 1 message 1 new
>N   1 pi@raspi   Tue Nov  6 14:54  15/422   Test
? print 1
Subject: Test
From: pi@raspi
Hello world!
? reply 1
Hello too.
[Ctrl+D]
? delete 1
? quit
```

**Arti kolom pada baris inbox:**
- `>`: penanda pesan yang sedang aktif/dipilih
- `N`: ***New*** (pesan baru, belum pernah dibuka)
- `1`: **nomor urut pesan** (angka ini yang dipakai di perintah selanjutnya)
- `pi@raspi`: alamat pengirim
- `Tue Nov 6 14:54`: waktu pesan diterima
- `15/422`: ukuran pesan (**15 baris / 422 byte**, termasuk header)
- `Test`: subjek/judul email

Tanda `?` menandakan kamu sedang berada di dalam program `mail` (bukan prompt bash `$`):

| Perintah | Singkatan | Fungsi di Contoh |
| :--- | :--- | :--- |
| `print 1` | `p 1` atau `1` | Menampilkan isi pesan nomor `1` (`Subject`, `From`, dan `Hello world!`) |
| `reply 1` | `r 1` | Membalas pesan nomor `1` ke pengirim (`pi@raspi`), ketik `Hello too.`, lalu tekan `Ctrl+D` untuk mengirim |
| `delete 1` | `d 1` | Menandai pesan nomor `1` untuk dihapus |
| `quit` | `q` | Keluar dari `mail` sekaligus menerapkan penghapusan (pesan nomor `1` benar-benar dihapus dari `/var/mail/user`) |

*(Catatan kecil: kalau keluar pakai `exit` / `x` alih-alih `quit`, penghapusan dibatalkan dan pesan tetap ada di inbox.)*

## `poweroff`
Mematikan (*shutdown*) sistem.

```bash
sudo poweroff
```

## `reboot`
Me-*restart* sistem.

```bash
sudo reboot
```

## *Shortcut* Terminal

| Shortcut | Fungsi |
| :--- | :--- |
| `Tab` | *Auto-completion* (melengkapi perintah/nama file/direktori) |
| `Up` / `Down` | Mengakses riwayat perintah |
| `Ctrl+D` | Mengakhiri teks (*EOF*) |
| `Ctrl+C` | Mengakhiri proses |
| `Ctrl+L` | Membersihkan layar |
| `Ctrl+W` | Menghapus satu kata ke belakang |
