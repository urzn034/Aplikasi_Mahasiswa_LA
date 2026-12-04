# Activity Pertemuan 7 – Git

| | |
|---|---|
| **Nama** | Setagalih Gendewa Akbar |
| **NPM** | 51423379 |
| **Kelas** | 4IA14 |
| **Materi** | Git |
| **Mata Praktikum** | RPL |

---

## Tujuan

Mengelola source code proyek **AplikasiMahasiswa** (NetBeans, Java + Maven + Hibernate) dengan **Git**, mulai dari membuat repository lokal di Git Bash hingga menyiapkan repository remote di **GitHub** agar kode bisa di-push dan disimpan secara online.

---

## 1. Git Bash (Repository Lokal)

Semua perintah dijalankan di Git Bash pada folder proyek:
`C:/Users/ggend/Documents/NetBeansProjects/AplikasiMahasiswa`

### Langkah-langkah

| No | Perintah | Penjelasan |
|----|----------|------------|
| 1 | `git config --global user.name "urzn034"` | Mengatur **nama pengguna** Git yang akan tercatat di setiap commit. |
| 2 | `git config --global user.email "ggendewaakbar@gmail.com"` | Mengatur **email** pengguna Git. (Pada screenshot sempat terjadi salah ketik, dibatalkan dengan `Ctrl+C`, lalu diulang hingga benar.) |
| 3 | `git init` | Membuat repository Git kosong di folder proyek. Muncul pesan *Initialized empty Git repository*, dan terbentuk folder tersembunyi `.git`. |
| 4 | `git add` | Tanpa argumen → Git menampilkan *"Nothing specified, nothing added"* beserta hint agar memakai `git add .`. |
| 5 | `git add .` | Menambahkan **seluruh file** proyek ke *staging area*. |
| 6 | `git status` | Mengecek status repository. |

### Hasil yang muncul

- **Warning LF → CRLF**
  Muncul pada file seperti `.gitignore`, `pom.xml`, `MahasiswaView.java`, `applicationContext.xml`, dan `hibernate.cfg.xml`.
  Ini hanya peringatan karena Windows memakai akhir baris CRLF sedangkan Git memakai LF. **Bukan error**, proses tetap berjalan.

- **Output `git status`**
  - `On branch master` → saat ini berada di branch `master`.
  - `No commits yet` → belum ada commit.
  - `Changes to be committed` → file sudah di-*stage* dan berstatus **new file**, antara lain:
    - `.gitignore`
    - `pom.xml`
    - `src/main/java/app/main.java`
    - `src/main/java/aspect/LoggingAspect.java`
    - `src/main/java/com/mycompany/pertemuan5_npm/Pertemuan5_NPM.java`
    - `src/main/java/config/HibernateUtil.java`
    - `src/main/java/controller/MahasiswaController.java`
    - `src/main/java/dao/MahasiswaDAO.java`

> Pada tahap ini file baru berada di **staging area**, belum di-commit.

---

## 2. GitHub (Browser)

Pada sisi GitHub dibuat repository baru bernama **ApplikasiMahasiswa** (akun `urzn034`) dengan tampilan halaman **Quick setup**.

### Isi halaman

- **Quick setup** menyediakan URL repository (HTTPS/SSH):
  `https://github.com/urzn034/ApplikasiMahasiswa.git`
- **…or create a new repository on the command line** (untuk repo yang belum ada isinya):

  ```bash
  echo "# ApplikasiMahasiswa" >> README.md
  git init
  git add README.md
  git commit -m "first commit"
  git branch -M main
  git remote add origin https://github.com/urzn034/ApplikasiMahasiswa.git
  git push -u origin main
  ```

- Baris yang **di-highlight** pada screenshot adalah:

  ```bash
  git remote add origin https://github.com/urzn034/ApplikasiMahasiswa.git
  ```

  Perintah ini menghubungkan repository lokal dengan repository GitHub (remote bernama `origin`).

---

## Alur Kerja Keseluruhan

```
Git Bash (lokal)                         GitHub (remote)
────────────────                         ───────────────
git config  → set identitas
git init    → buat repo lokal
git add .   → staging file
git status  → cek status
git commit  → simpan snapshot   (langkah berikutnya)
git remote add origin <URL>  ─────────►  Repo ApplikasiMahasiswa
git push -u origin main      ─────────►  Kode tampil di GitHub
```

## Langkah Lanjutan (Setelah Screenshot)

```bash
git commit -m "first commit"
git branch -M main          # ubah nama branch master → main
git remote add origin https://github.com/urzn034/ApplikasiMahasiswa.git
git push -u origin main
```

---

## Kesimpulan

Pada activity ini telah dipraktikkan dasar penggunaan Git: konfigurasi identitas, inisialisasi repository (`git init`), staging file (`git add .`), pengecekan status (`git status`), serta persiapan repository remote di GitHub dan perintah `git remote add origin` untuk menghubungkan keduanya. Tahap commit dan push merupakan langkah selanjutnya untuk mengunggah kode ke GitHub.
