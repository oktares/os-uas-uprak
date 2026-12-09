# Bab 9 — File dan Direktori

## `file`
Menentukan jenis *file* berdasarkan **isi/header (*magic bytes*)**, bukan dari ekstensinya.

```bash
file [OPTION] FILE...
```

Tanda `...` berarti bisa menerima satu atau banyak argumen sekaligus:

```bash
file index.html                     # Satu file -> index.html: HTML document, ASCII text
file index.html foto.png /bin/ls    # Banyak file sekaligus
file *                              # Semua isi direktori saat ini (wildcard)
file public_html                    # Direktori -> public_html: directory
```

| Opsi / Bentuk | Fungsi | Contoh |
| :--- | :--- | :--- |
| `-b` (*brief*) | Tampilkan jenisnya saja tanpa nama file | `file -b index.html` |
| `-i` (*mime*) | Tampilkan tipe MIME & *charset* | `file -i index.html` |
| `-L` (*dereference*) | Ikuti *symbolic link*, cek jenis file targetnya | `file -L shortcut` |
| `-z` | Cek isi file terkompresi (mis. `.gz`) tanpa ekstrak | `file -z arsip.gz` |
| `-f <file>` | Baca daftar nama file yang akan dicek dari `<file>` | `file -f list.txt` |
| `-` (*stdin*) | Deteksi tipe data dari *pipe* | `cat sesuatu \| file -` |

## `pwd`
Mencetak *absolute path* (dimulai dari `/`) dari direktori kerja saat ini.

```bash
pwd [OPTION]
```

```bash
$ pwd
/home/mahasiswa/public_html
```

| Opsi / Alternatif | Fungsi | Contoh Output *(jika masuk lewat symlink `~/shortcut` → `/var/www/html`)* |
| :--- | :--- | :--- |
| `-L` (*logical*, default di bash) | Tampilkan path sesuai *symlink* yang dilewati | `/home/mahasiswa/shortcut` |
| `-P` (*physical*) | Tampilkan path fisik asli (*symlink* di-*resolve*) | `/var/www/html` |
| `echo $PWD` | Cetak direktori saat ini dari variabel lingkungan (setara `pwd -L`) | `/home/mahasiswa/shortcut` |
| `echo $OLDPWD` | Cetak direktori sebelumnya (sebelum `cd` terakhir) | `/home/mahasiswa` |

## `cd`
Mengganti direktori (*default* ke direktori *home* jika tanpa argumen).

```bash
cd [OPTION] [DIR]
```

```bash
cd                  # Pindah ke home (/home/$USER)
cd ~                # Sama dengan `cd` (ke home sendiri)
cd ~budi            # Pindah ke home user lain (budi)
cd /                # Pindah ke direktori root
cd /var/log         # Pindah dengan absolute path
cd public_html      # Pindah dengan relative path
cd ..               # Naik 1 level ke direktori parent
cd ../..            # Naik 2 level
cd ../etc           # Naik 1 level lalu masuk folder etc
cd -                # Balik ke direktori sebelumnya ($OLDPWD) & cetak lokasinya
cd "Folder Baru"    # Folder berspasi wajib pakai kutip atau backslash (cd Folder\ Baru)
```

| Opsi / Alternatif | Fungsi |
| :--- | :--- |
| `-L` (*logical*, default) | Masuk mengikuti path *symlink* |
| `-P` (*physical*) | Langsung melompat ke path fisik asli target *symlink* |
| `pushd DIR` / `popd` | Pindah sambil menyimpan posisi direktori lama ke *stack*, lalu kembali lagi |

**Catatan:**
- `cd` hanya bisa masuk ke **direktori**, bukan file (`Not a directory`).
- Membutuhkan izin **execute (`x`)** pada direktori target.

## `ls`
Menampilkan daftar isi direktori.

```bash
ls [OPTION] [FILE]
```

- `-a`: *all*; tampilkan semua (termasuk *dotfile*, `.`, dan `..`)
- `-l`: *long*; format panjang
- `-h`: *human-readable*; format ukuran (`K`, `M`, `G`) — perlu digabung `-l`
- `-i`: *inode*; cetak nomor inode *file*

Opsi satu huruf dapat digabung bebas (mis. `-lah`, `-lahi`):

```bash
ls                      # Isi direktori saat ini (tanpa dotfile)
ls /etc                 # Isi direktori /etc tanpa perlu cd dulu
ls -a                   # Tampilkan semua termasuk dotfile, . dan ..
ls -lh                  # Format panjang + ukuran mudah dibaca
ls -i                   # Tampilkan nomor inode di depan tiap file
ls -lahi public_html    # Gabungan opsi untuk direktori tertentu
ls *.txt                # Filter dengan wildcard
```

**Cara membaca output `ls -lh`:**

```text
-rw-r--r--  1  budi  mhs  2.4K  Dec 8 12:00  index.html
│└───────┘  │   │     │    │         │           └─ nama file
│  izin     │ owner group ukuran  waktu modif
└─ tipe (- = file biasa, d = direktori, l = symlink)
            └─ jumlah hard link
```

| Opsi | Fungsi | Contoh |
| :--- | :--- | :--- |
| `-A` | *Almost-all*; tampilkan *dotfile* tanpa `.` dan `..` | `ls -A` |
| `-d` | Tampilkan info direktorinya sendiri, bukan isinya | `ls -ld public_html` |
| `-R` | *Recursive*; tampilkan isi beserta seluruh subdirektori | `ls -R` |
| `-t` / `-S` / `-r` | Urutkan berdasarkan waktu (`-t`), ukuran (`-S`), atau balik urutan (`-r`) | `ls -ltr` |
| `-F` | Tambah penanda tipe di akhir nama (`/` dir, `*` exec, `@` symlink) | `ls -F` |

## `touch`
Meng-*update* waktu akses dan modifikasi suatu `FILE`. Jika `FILE` belum ada, maka `touch` membuat `FILE` kosong (`0 byte`). Jika sudah ada, **isi file tetap aman**.

```bash
touch [OPTION] FILE...
```

```bash
touch index.html                # Buat 1 file kosong / update timestamp-nya
touch a.txt b.txt c.txt         # Buat banyak file sekaligus
touch tugas{1..5}.txt           # Brace expansion (bash): buat tugas1.txt s.d. tugas5.txt
touch public_html/index.html    # Buat file di folder lain (folder harus sudah ada)
```

| Opsi | Fungsi | Contoh |
| :--- | :--- | :--- |
| `-c` | *No-create*; hanya update timestamp jika sudah ada, jangan buat file baru | `touch -c file.txt` |
| `-a` / `-m` | Hanya ubah *access time* (`-a`) atau *modification time* (`-m`) | `touch -m file.txt` |
| `-t YYYYMMDDhhmm` | Atur timestamp ke tanggal/jam tertentu | `touch -t 202612080930 laporan.txt` |
| `-d "STRING"` | Atur timestamp dengan format teks fleksibel | `touch -d "yesterday" laporan.txt` |
| `-r <ref>` | Samakan timestamp dengan file referensi `<ref>` | `touch -r ref.txt target.txt` |

**Catatan:**
- Hati-hati dengan alternatif `> baru.txt`: jika file sudah ada isinya, `>` akan **mengosongkan seluruh isi file**, sedangkan `touch` tidak merusak isi file.
- Gunakan `stat FILE` untuk mengecek detail `atime`, `mtime`, dan `ctime`.

## `mkdir`
Membuat direktori.

```bash
mkdir [OPTION] DIR...
```

- `-p`: *parent*; buat direktori *parent* jika diperlukan, dan **tidak error** jika direktori sudah ada.

```bash
mkdir public_html                       # Buat 1 direktori
mkdir dir1 dir2 dir3                    # Buat beberapa direktori sekaligus
mkdir -p a/b/c                          # Buat direktori bersarang beserta parent-nya
mkdir -p tugas/{bab1,bab2,lampiran}     # Brace expansion: buat 3 subfolder sekaligus
mkdir "Praktikum OS"                    # Nama berspasi wajib pakai kutip / backslash
```

| Opsi | Fungsi | Contoh |
| :--- | :--- | :--- |
| `-v` | *Verbose*; tampilkan pesan setiap direktori yang dibuat | `mkdir -pv a/b/c` |
| `-m MODE` | Langsung atur *permission* saat direktori dibuat | `mkdir -m 755 public_html` |

**Catatan:**
- Tanpa tanda kutip, `mkdir Praktikum OS` diam-diam membuat **2 direktori terpisah** (`Praktikum` dan `OS`).
- Pada `mkdir -pm 700 a/b/c`, izin `700` hanya diterapkan pada direktori terakhir (`c`).

## `cp`
Menyalin *file* dan direktori.

```bash
cp [OPTION] SOURCE DEST
cp [OPTION] SOURCES... DIR
```

- `-r`: *recursive*; salin direktori seisinya (sama dengan `-R`)
- `-f`: *force*; tanpa konfirmasi jika *overwrite*
- `-i`: *interactive*; konfirmasi sebelum *overwrite*

```bash
cp index.html backup.html         # Salin file ke nama baru
cp index.html public_html/        # Salin file ke dalam folder
cp /etc/hosts .                   # Salin file ke direktori saat ini (.)
cp a.txt b.txt folder_tujuan/     # Salin banyak file ke 1 direktori (DIR harus sudah ada)
cp *.html backup/                 # Salin semua file .html ke folder backup
cp -r folderA folderB             # Salin direktori beserta seluruh isinya
cp -i a.txt b.txt                 # Tanya konfirmasi sebelum menimpa
cp -f a.txt b.txt                 # Paksa timpa tanpa konfirmasi
```

| Opsi | Fungsi | Contoh |
| :--- | :--- | :--- |
| `-a` | *Archive*; salin rekursif + pertahankan semua atribut (standar *backup*) | `cp -a dirA dirB` |
| `-p` | *Preserve*; pertahankan *permission*, kepemilikan, dan *timestamp* | `cp -p a.txt b.txt` |
| `-v` | *Verbose*; tampilkan file yang sedang disalin | `cp -rv dirA dirB` |
| `-n` | *No-clobber*; jangan timpa jika file tujuan sudah ada | `cp -n a.txt b.txt` |
| `-u` | *Update*; salin hanya jika sumber lebih baru dari tujuan | `cp -u a.txt b.txt` |
| `-t DIR` | *Target-directory*; tulis direktori tujuan di depan | `cp -t backup/ a.txt b.txt` |

**Catatan:**
- **Perilaku `cp -r dirA dirB`:** jika `dirB` belum ada → `dirB` menjadi salinan `dirA`; jika `dirB` sudah ada → `dirA` masuk ke dalam `dirB` (`dirB/dirA`).
- Tanpa `-r`, `cp` menolak menyalin direktori. Secara default `cp` langsung menimpa file tujuan tanpa bertanya.

## `mv`
Memindahkan sekaligus mengganti nama (*rename*) *file* atau direktori. Tidak membutuhkan `-r` untuk direktori.

```bash
mv [OPTION] SOURCE DEST
mv [OPTION] SOURCES... DIR
```

- `-f`: *force*; tanpa konfirmasi jika *overwrite*
- `-i`: *interactive*; konfirmasi sebelum *overwrite*

```bash
mv lama.txt baru.txt                    # Ganti nama (rename) file
mv folderA folderB                      # Rename folder (jika folderB belum ada)
mv index.html public_html/              # Pindahkan file ke dalam folder
mv index.html public_html/home.html     # Pindah sekaligus ganti nama
mv a.txt b.txt folder_tujuan/           # Pindahkan banyak file ke 1 direktori
mv public_html/index.html .             # Pindahkan file ke direktori saat ini
mv -i a.txt b.txt                       # Konfirmasi sebelum menimpa
mv -f a.txt b.txt                       # Paksa timpa tanpa konfirmasi
```

| Opsi / Bentuk | Fungsi | Contoh |
| :--- | :--- | :--- |
| `-n` | *No-clobber*; jangan timpa jika tujuan sudah ada | `mv -n a.txt b.txt` |
| `-u` | *Update*; pindahkan hanya jika sumber lebih baru dari tujuan | `mv -u a.txt b.txt` |
| `-v` | *Verbose*; tampilkan proses pemindahan/rename | `mv -v lama.txt baru.txt` |
| `-t DIR` | *Target-directory*; tulis direktori tujuan di depan | `mv -t tujuan/ a.txt b.txt` |
| `--` | Pisahkan opsi dari nama file yang diawali `-` | `mv -- -file.txt file.txt` |

**Catatan:**
- **Perilaku `mv dirA dirB`:** jika `dirB` belum ada → `dirA` di-*rename* jadi `dirB`; jika `dirB` sudah ada → `dirA` pindah ke dalam `dirB` (`dirB/dirA`).
- Dalam *filesystem* yang sama, `mv` hanya mengubah pointer nama sehingga **nomor inode tetap sama** (beda dengan `cp` yang membuat inode baru).

## `rm`
Menghapus *file* atau direktori **secara permanen** (tidak masuk *Trash* / tidak bisa di-*undo*).

```bash
rm [OPTION] FILE...
```

- `-r`: *recursive*; hapus direktori seisinya (sama dengan `-R`)
- `-f`: *force*; tanpa konfirmasi & tanpa error jika file tidak ada
- `-i`: *interactive*; konfirmasi satu per satu sebelum menghapus

```bash
rm file.txt                 # Hapus 1 file
rm a.txt b.txt c.txt        # Hapus beberapa file sekaligus
rm *.log                    # Hapus semua file .log (wildcard)
rm -i a.txt b.txt           # Konfirmasi tiap file sebelum hapus
rm -r folder                # Hapus direktori beserta seluruh isinya
rm -f tidak_ada.txt         # Paksa hapus tanpa error walau file tidak ada
rm -rf folder               # Hapus direktori seisinya secara paksa tanpa tanya
```

| Opsi / Bentuk | Fungsi | Contoh |
| :--- | :--- | :--- |
| `-d` | Hapus direktori **kosong** saja (mirip `rmdir`) | `rm -d folder_kosong` |
| `-I` | Konfirmasi **sekali di awal** jika menghapus >3 file atau pakai `-r` | `rm -I *.txt` |
| `-v` | *Verbose*; tampilkan daftar file yang dihapus | `rm -rv folder` |
| `--` / `./` | Hapus file yang namanya diawali `-` | `rm -- -file.txt` |

**Catatan:**
- Direktori kosong tetap tidak bisa dihapus dengan `rm folder` biasa (harus `-r` atau `-d`).
- Menghapus *symbolic link* (`rm link`) hanya menghapus link-nya, bukan file/folder aslinya.
- Hati-hati spasi pada *wildcard* (mis. `rm -rf folder/ *.txt` akan menghapus seluruh `folder/` sekaligus semua `.txt` di lokasi saat ini).

## `rmdir`
Menghapus direktori **kosong** saja (lebih aman dari `rm -r` karena menolak menghapus direktori yang masih berisi).

```bash
rmdir [OPTION] DIR...
```

- `-p`: *parent*; hapus beserta direktori *parent*-nya selama ikut kosong (kebalikan dari `mkdir -p`).

```bash
rmdir folder_kosong         # Hapus 1 direktori kosong
rmdir dir1 dir2 dir3        # Hapus beberapa direktori kosong sekaligus
rmdir -p a/b/c              # Hapus c, lalu b, lalu a jika semuanya kosong
```

| Opsi / Alternatif | Fungsi | Contoh |
| :--- | :--- | :--- |
| `-v` | *Verbose*; tampilkan tiap direktori yang dihapus | `rmdir -pv a/b/c` |
| `--ignore-fail-on-non-empty` | Abaikan error jika direktori tidak kosong | `rmdir --ignore-fail-on-non-empty *` |
| `rm -d DIR` | Alternatif setara untuk menghapus direktori kosong | `rm -d folder_kosong` |

**Catatan:**
- Jika folder tampak kosong di `ls` tetapi `rmdir` gagal (`Directory not empty`), cek apakah ada **dotfile** tersembunyi dengan `ls -a`.
- `rmdir` tidak bisa dipakai untuk menghapus file biasa (`Not a directory`).

## `tree`
Menampilkan isi direktori dalam format pohon (*tree*).

```bash
tree [OPTION] [DIR...]
```

- `-L N`: level kedalaman direktori maksimal
- `-d`: *directory*; tampilkan direktori saja
- `-h`: *human-readable*; tampilkan ukuran *file*

```bash
tree                    # Tampilkan struktur direktori saat ini
tree public_html        # Tampilkan struktur direktori tertentu
tree -L 2               # Batasi kedalaman maksimal 2 level
tree -d                 # Tampilkan direktori saja
tree -h                 # Tampilkan ukuran file (K, M, G)
tree -dhL 2 /var/log    # Gabungan opsi (angka N harus langsung setelah -L)
```

```text
.
├── [4.0K]  public_html
│   └── [ 120]  index.html
└── [ 2.1K]  catatan.txt

1 directory, 2 files
```

| Opsi | Fungsi | Contoh |
| :--- | :--- | :--- |
| `-a` | Ikut tampilkan *dotfile* (*hidden files*) | `tree -a` |
| `-f` | Tampilkan *path* lengkap untuk setiap baris | `tree -f` |
| `-p` | Tampilkan *permission* tiap file/folder | `tree -p` |
| `-I "pola"` | Abaikan folder/file yang cocok pola | `tree -I ".git\|node_modules"` |
| `-P "pola"` | Hanya tampilkan file yang cocok pola | `tree -P "*.html"` |
| `--du -h` | Hitung ukuran total isi direktori (bukan cuma metadata `4.0K`) | `tree --du -h` |
| `--dirsfirst` | Urutkan direktori di atas file | `tree --dirsfirst` |

## `du`
Menampilkan estimasi penggunaan ruang penyimpanan (*Disk Usage*) per file/direktori secara rekursif.

```bash
du [OPTION] [DIRECTORY]
```

- `-d N`: *depth*; kedalaman direktori maksimal
- `-h`: *human-readable*; format ukuran
- `-s`: *summary*; tampilkan ukuran totalnya saja (setara `-d 0`)

```bash
du                      # Ukuran semua subdirektori (satuan blok 1K)
du -h                   # Format human-readable
du -sh public_html      # Total ukuran folder public_html saja
du -sh *                # Total ukuran tiap file & folder di direktori saat ini
du -hd 1 /var/log       # Ukuran sampai kedalaman 1 level saja
du -hd 1 | sort -hr     # Urutkan folder dari ukuran terbesar ke terkecil
```

| Opsi | Fungsi | Contoh |
| :--- | :--- | :--- |
| `--max-depth=N` | Bentuk panjang dari `-d N` | `du -h --max-depth=1` |
| `-a` | *All*; ikut tampilkan semua file (default hanya direktori) | `du -ah` |
| `-c` | Tambahkan baris `total` di bagian bawah | `du -sch dir1 dir2` |
| `--apparent-size` | Tampilkan ukuran data asli, bukan alokasi blok disk | `du --apparent-size -h` |

**Catatan:**
- `-s` **tidak bisa digabung** dengan `-d` (`du -sd 1` akan error).
- Angka `du` bisa lebih besar dari `ls -l` (mis. file 10 byte terbaca `4.0K`) karena `du` menghitung **alokasi blok disk**.

## `df`
Menampilkan kapasitas dan ruang penyimpanan yang masih tersedia (*Disk Free*) pada setiap *filesystem*/partisi.

```bash
df [OPTION] [FILE...]
```

- `-h`: *human-readable*; format ukuran kelipatan **1024**
- `-i`: *inode*; tampilkan informasi penggunaan inode
- `-T`: *type*; tampilkan jenis *filesystem* (`ext4`, `tmpfs`, `xfs`, dll.)

```bash
df                  # Semua filesystem ter-mount (satuan blok 1K)
df -h               # Ukuran human-readable (kelipatan 1024)
df -i               # Pemakaian inode (Inodes, IUsed, IFree, IUse%)
df -T               # Tampilkan jenis filesystem
df -hT              # Ukuran readable + jenis filesystem
df -h .             # Info partisi tempat direktori saat ini berada
```

```text
Filesystem     Type   Size  Used Avail Use% Mounted on
/dev/sda1      ext4    50G   18G   30G  38% /
```

| Opsi | Fungsi | Contoh |
| :--- | :--- | :--- |
| `-H` (`--si`) | *Human-readable* kelipatan **1000** (SI), beda dengan `-h` (1024) | `df -H` |
| `-t TYPE` | Hanya tampilkan *filesystem* bertipe tertentu | `df -h -t ext4` |
| `-x TYPE` | Sembunyikan *filesystem* bertipe tertentu | `df -hT -x tmpfs` |
| `--total` | Tambahkan baris `total` di paling bawah | `df -h --total` |
| `-l` | Hanya tampilkan *filesystem* lokal | `df -hl` |

**Catatan:**
- **Beda `du` vs `df`:** `du` menghitung pemakaian ruang per **file/folder**, sedangkan `df` menampilkan kapasitas **filesystem/partisi** (`df -h file.txt` menampilkan info partisi tempat `file.txt` berada, bukan ukuran `file.txt`).
- Error `No space left on device` bisa terjadi walau `df -h` masih lega jika **inode habis (100%)** — cek lewat `df -i`.
- Pada `ext4`, `Used + Avail < Size` karena sekitar 5% blok dicadangkan (*reserved*) untuk `root`.

## `lsblk`
Menampilkan daftar *block device* (disk dan partisi) beserta ukuran dan *mount point*-nya dalam format pohon.

```bash
lsblk
```

## *Dotfile*
- *File* atau direktori yang namanya diawali dengan titik (`.`).
- Tidak terlihat (*hidden*) pada tampilan default `ls` — bukan fitur enkripsi/keamanan, hanya agar direktori rapi.
- Biasa dipakai untuk *file* konfigurasi (mis. `~/.bashrc`, `~/.bash_history`, `~/.ssh/`, `.gitignore`).

```bash
touch .rahasia.txt              # Membuat dotfile
mv catatan.txt .catatan.txt     # Menyembunyikan file yang sudah ada
mv .catatan.txt catatan.txt     # Memunculkan kembali
ls -a                           # Melihat semua file termasuk dotfile, . dan ..
ls -A                           # Melihat dotfile tanpa . dan ..
```

**Catatan:**
- *Wildcard* `*` **tidak mencocokkan** *dotfile* (`cp * tujuan/` akan melewati *dotfile*).
- Jangan jalankan `rm -rf .*` karena pola `.*` ikut mencocokkan `..` (direktori *parent*).

## Simbol Direktori

| Simbol | Arti | Contoh |
| :--- | :--- | :--- |
| `~` | Direktori *home* pengguna (`/home/$USER`, atau `/root` untuk user `root`) | `cd ~`, `ls ~/public_html`, `ls ~budi` |
| `.` | Direktori saat ini (*current working directory*) | `cp /etc/hosts .`, `./script.sh` |
| `..` | Direktori *parent* (1 tingkat di atas) | `cd ..`, `cd ../..`, `mv file.txt ..` |
| `/` | Direktori *root* (paling atas) sekaligus pemisah path | `cd /`, `ls /etc` |

**Catatan:**
- *Parent* dari `/` adalah `/` itu sendiri (`cd /` lalu `cd ..` tetap di `/`).
- `~` di dalam tanda kutip (`"~/public_html"`) **tidak** di-*expand* oleh shell; gunakan `~/public_html` atau `"$HOME/public_html"`.

## *Path*

| Jenis | Ciri Utama | Contoh *(jika `pwd` = `/home/budi/tugas`)* |
| :--- | :--- | :--- |
| ***Absolute Path*** | **Selalu diawali `/`** (ditulis lengkap dari *root*; hasilnya sama dari lokasi mana pun) | `/home/budi/public_html/index.html`, `/etc` |
| ***Relative Path*** | **Tidak diawali `/`** (dihitung relatif terhadap posisi `pwd` saat ini) | `../public_html/index.html`, `../etc`, `./catatan.txt` |

*(Penulisan dengan `~` seperti `~/public_html/index.html` otomatis di-expand shell menjadi absolute path `/home/$USER/public_html/index.html`.)*
