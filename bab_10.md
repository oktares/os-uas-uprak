# Bab 10 — Permission, Link, dan Stream

## *Ownership* & *Permission*

Setiap *file* dan direktori di Linux memiliki **kepemilikan** (*user owner* dan *group owner*) serta **hak akses** (*permission*). Hanya *superuser* (`root` / `sudo`) yang dapat mengubah kepemilikan *file*.

### Kategori *User* & Hak Akses
- Tiga kategori *user*:
  - `u`: *user owner* (pemilik *file*)
  - `g`: *group owner* (kelompok pemilik *file*)
  - `o`: *others* (semua *user* lain di luar `u` dan `g`)
  - *(Khusus di `chmod`, ada `a` = all = `u` + `g` + `o`.)*

| *Permission* | Nilai Oktal | Pada *File* | Pada *Directory* |
| :--- | :---: | :--- | :--- |
| `r` | `4` | *read* — membaca isi *file* (`cat`) | *list files* — melihat daftar isi folder (`ls`) |
| `w` | `2` | *write* — mengubah isi *file* | *add or remove files* — membuat, menghapus, atau *rename file* di dalam folder |
| `x` | `1` | *execute* — menjalankan *file* sebagai program/script | *enter the directory* — masuk ke folder (`cd`) dan mengakses *file* di dalamnya |

**Kombinasi *permission* pada direktori:**
- Hanya `r` tanpa `x` (`r--`): bisa `ls` nama *file*, tapi tidak bisa `cd` atau membaca isi *file* di dalamnya.
- Hanya `x` tanpa `r` (`--x`): bisa `cd` dan membuka *file* jika tahu persis namanya, tapi tidak bisa `ls` daftar isi folder.
- `w` tanpa `x` (`-w-`): tidak bisa menambah/menghapus *file* karena tidak bisa masuk ke direktori; untuk modifikasi isi folder minimal butuh **`wx`**.
- Menghapus *file* membutuhkan izin `w` (dan `x`) pada **direktorinya**, bukan pada *file*-nya.

### Membaca String *Permission*
String *permission* terdiri dari **9 karakter tanpa pemisah**, dibagi menjadi 3 blok kategori *user* (`u`, `g`, `o`). Di setiap blok terdapat **3 slot tetap** dengan urutan selalu **`r` `w` `x`**:

```text
Slot tetap:   [ r w x ] [ r w x ] [ r w x ]
Kategori:     [   u   ] [   g   ] [   o   ]
Nilai oktal:    4 2 1     4 2 1     4 2 1
```

- Tanda **`-` bukan pemisah**, melainkan penanda bahwa izin di posisi tersebut **mati (`0`)**.
- Posisi slot tidak pernah bergeser (misalnya jika hanya `x` yang aktif, ditulis `--x`, bukan `x--`).
- **Catatan `ls -l` (10 karakter):** karakter ke-1 paling depan adalah **tipe *file*** (`-` = *file* biasa, `d` = direktori, `l` = *symlink*). Abaikan karakter pertama tersebut, lalu potong 9 karakter sisanya per 3 karakter (`3-3-3`).

Contoh pemecahan `3-3-3`:
- `r--r--r--` → `u`: `r--` (`4`), `g`: `r--` (`4`), `o`: `r--` (`4`) → **`444`**
- `rw-rw----` → `u`: `rw-` (`6`), `g`: `rw-` (`6`), `o`: `---` (`0`) → **`660`** *(strip pertama dari `----` adalah slot `x` milik `g`, 3 strip sisanya milik `o`)*
- `rwxr-xr-x` → `u`: `rwx` (`7`), `g`: `r-x` (`5`), `o`: `r-x` (`5`) → **`755`**

## `chown`
Mengubah kepemilikan suatu *file* atau direktori (butuh `sudo` / *superuser*).

```bash
chown [OPTION] OWNER[:GROUP] FILE
```

- `-R`: *recursive*; ubah kepemilikan direktori beserta seluruh isinya.

| Contoh | Fungsi |
| :--- | :--- |
| `sudo chown andi tugas.txt` | Ubah *owner* menjadi `andi` (*group* tetap) |
| `sudo chown andi:kelasA tugas.txt` | Ubah *owner* menjadi `andi` dan *group* menjadi `kelasA` |
| `sudo chown :kelasA tugas.txt` | Ubah *group* saja menjadi `kelasA` (*owner* tetap) |
| `sudo chown -R andi:kelasA proyek/` | Ubah *owner* dan *group* folder `proyek/` beserta seluruh isinya |

## `chmod`
Mengubah mode *permission* suatu *file* atau direktori.

```bash
chmod [OPTION] MODE FILE...
```

- `-R`: *recursive*; ubah *permission* direktori beserta seluruh isinya.

### 1. Mode Oktal
Menjumlahkan nilai `r=4`, `w=2`, `x=1` (`-=0`) untuk masing-masing blok `[u][g][o]`:

| Angka | Kombinasi | *Permission* |
| :---: | :---: | :--- |
| `7` | `4 + 2 + 1` | `rwx` |
| `6` | `4 + 2 + 0` | `rw-` |
| `5` | `4 + 0 + 1` | `r-x` |
| `4` | `4 + 0 + 0` | `r--` |
| `0` | `0 + 0 + 0` | `---` |

### 2. Mode Simbolis
Format: `[ugoa][+-=][rwx]`

| Operator | Fungsi | Contoh |
| :---: | :--- | :--- |
| `+` | Menambah izin tanpa mengubah izin lain yang sudah ada | `chmod u+x script.sh` |
| `-` | Mencabut izin tanpa mengubah izin lain | `chmod go-w data.txt` |
| `=` | Menimpa persis izin yang disebut (izin lain dicabut; jika kosong seperti `o=`, semua izin dicabut menjadi `---`) | `chmod ug=rw,o= rahasia.txt` |

*(Beberapa aturan simbolis dapat digabung dalam satu perintah dengan koma tanpa spasi.)*

### Contoh Konversi `chmod`
| *Permission* | Mode Oktal | Mode Simbolis |
| :--- | :--- | :--- |
| `r--r--r--` | `chmod 444 FILE` | `chmod a=r FILE` |
| `rw-rw----` | `chmod 660 FILE` | `chmod ug=rw,o= FILE` |
| `rwxr-xr-x` | `chmod 755 FILE` | `chmod u=rwx,go=rx FILE` |

*(Catatan: `su [OPTION] [USERNAME]` digunakan untuk berpindah menjadi user lain atau superuser; `-l` untuk login dengan environment penuh, `-c CMD` untuk menjalankan satu perintah lalu keluar.)*

---

## *Link* (`ln`)

Di *filesystem* Linux, isi data dan metadata *file* disimpan di sebuah **inode** (ID unik). Nama *file* hanyalah label yang menunjuk ke inode tersebut.

```text
HARD LINK (ln asli.txt hard.txt):
  asli.txt ──┐
             ├──► [ Inode #101: isi data "Halo" ]   (inode SAMA)
  hard.txt ──┘

SYMBOLIC LINK (ln -s asli.txt sym.txt):
  sym.txt  ──► [ Inode #202: teks "asli.txt" ] ──► asli.txt ──► [ Inode #101: isi data "Halo" ]
```

### *Hard Link* vs *Symbolic Link* (*SymLink*)

| Aspek | *Hard Link* (`ln`) | *Symbolic Link* (`ln -s`) |
| :--- | :--- | :--- |
| **Mengacu ke** | ID *file* (**inode**) langsung | **Nama/path** *file* (seperti *shortcut*) |
| **File asli di-*rename* / dihapus** | **Tetap bisa dibaca** (data baru hilang jika semua *hard link* dihapus) | Menjadi ***broken link*** (rusak/error) |
| **Lintas partisi** | Tidak bisa (nomor inode hanya unik per partisi) | **Bisa** |
| ***Link* ke direktori** | Tidak bisa | **Bisa** |
| **Isi diedit lewat *link*** | *File* asli ikut berubah | *File* asli ikut berubah |

### Perintah `ln`
Membuat *link* antar-*file* (urutan argumen sama seperti `cp`: **target dulu, baru nama *link***).

```bash
ln [OPTION] TARGET LINK-NAME
```

- `-s`: *symbolic*; membuat *symlink*.

```bash
ln asli.txt hard.txt              # buat hard link ke asli.txt
ln -s asli.txt sym.txt            # buat symlink ke asli.txt
ln -s /home/budi/dokumen docs     # buat symlink ke direktori
ls -li                            # cek nomor inode (-i) dan target symlink
```

**Ciri pada `ls -li`:**
- *Hard link* memiliki **nomor inode sama persis** dengan *file* asli dan nilai *link count* bertambah.
- *Symlink* memiliki **nomor inode berbeda**, karakter tipe diawali **`l`** (`lrwxrwxrwx`), dan menampilkan panah `sym.txt -> asli.txt`.

---

## *File Stream*, *Pipe*, dan *Redirect*

### *Stream* Standar
Setiap proses memiliki 3 *stream* standar I/O beserta nomor *file descriptor* (FD)-nya:

| FD | Nama | Arti | Default |
| :---: | :--- | :--- | :--- |
| `0` | `stdin` | *standard input* (masukan proses) | Keyboard |
| `1` | `stdout` | *standard output* (keluaran normal proses) | Layar terminal |
| `2` | `stderr` | *standard error* (keluaran pesan *error*) | Layar terminal |

```text
            +------------+
            |            |
stdin  ---> |   PROSES   | --->  stdout (1)
 (0)        |            |
            +-----+------+
                  |
                  \--->  stderr (2)
```

`stdout` dan `stderr` dipisahkan agar ketika output normal diarahkan ke *file* (`>`) atau proses lain (`|`), pesan *error* tidak ikut mencemari data tersebut.

### *Pipe* (`|`)
Menyalurkan `stdout` proses di sebelah kiri langsung menjadi `stdin` proses di sebelah kanan (**proses → proses**), tanpa membuat *file* perantara.

```text
                     pipe
+------------+         |        +------------+
|            |         |        |            |
|  PROCESS1  +---------|------->|  PROCESS2  |
|            | stdout  |  stdin |            |
+------------+         |        +------------+
```

| Contoh | Alur Kerja | Output |
| :--- | :--- | :--- |
| `echo "halo" \| rev` | `echo` mencetak `"halo"` → dibalik per karakter oleh `rev` | `olah` |
| `echo "2 + 5" \| bc` | `echo` mengirim ekspresi `"2 + 5"` → dihitung kalkulator `bc` | `7` |
| `who \| wc -l` | `who` mencetak daftar sesi login → dihitung jumlah barisnya oleh `wc -l` | Jumlah user yang login |

### *Redirect*
Mengarahkan *stream* standar proses ke/dari suatu *file* (**proses ↔ *file***).

| Karakter | *Stream* | Efek ke *File* |
| :---: | :--- | :--- |
| `<` | `stdin` (`0`) | Mengambil isi *file* sebagai input perintah |
| `>` | `stdout` (`1`) | Menyimpan output normal ke *file*; membuat baru atau **menimpa (*overwrite*)** isi lama |
| `>>` | `stdout` (`1`) | Menyimpan output normal ke *file*; membuat baru atau **menambahkan di akhir (*append*)** |
| `2>` | `stderr` (`2`) | Menyimpan pesan *error* ke *file* (angka `2` merujuk ke FD `stderr`) |

**Contoh penggunaan:**

```bash
date > now.txt 2> err.txt   # output normal -> now.txt, jika ada error -> err.txt
date >> now.txt             # tambahkan hasil date ke baris terakhir now.txt
rev < now.txt               # rev membaca input dari now.txt, hasil tampil di layar
rev < now.txt > rev.txt     # baca dari now.txt, hasil langsung disimpan ke rev.txt
```

**Catatan penting:**
- `>` hanya menangkap `stdout` (`1`), sehingga pesan *error* tetap muncul di layar kecuali diarahkan dengan `2>`.
- Hindari mengarahkan input dan output ke *file* yang sama sekaligus (mis. `rev < now.txt > now.txt`), karena `>` akan mengosongkan *file* sebelum perintah sempat membacanya.
