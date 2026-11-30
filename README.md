# Lembar Kerja Praktikum (LKP) - Pertemuan 09 (Git & GitHub)

**Nomor Regu / Kelas    :** Regu 06 / S1 TI - Pagi
**Tautan Repositori Tim :** `https://github.com/ryanthaaa/pemweb-lab09-regu-06.git`

| Peran | Nama Lengkap | NIM |
| :--- | :--- | :--- |
| **Anggota 1 (Tech Lead)** | Friendly Riantha Dwi Pratama | 42530033 |
| **Anggota 2 (Dev Buku)** | I Made Dandi Prayata Ardana | 42530009 |
| **Anggota 3 (Dev Anggota)** | Komang Bayu Trias Gautama | 42530029 |

---

## I. Bukti Output Audit Log & Kontribusi Tim

*(Tempelkan salinan keluaran terminal dari perintah `git shortlog -sn --no-merges` dan `git log --oneline --graph --all --decorate` di dalam blok kode di bawah ini)*

### 1. Output `git shortlog -sn --no-merges`
```text
$ git shortlog -sn --no-merges
     3  ryanthaaa
     1  Bayu Still Learn
     1  dandiPryta
```

### 2. Output `git log --oneline --graph --all --decorate`
```text
$ git log --oneline --graph --all --decorate
*   033d532 (origin/main, origin/HEAD) Merge pull request #5 from ryanthaaa/fix/revert-bug-produksi
|\
| * f1d94f2 (origin/fix/revert-bug-produksi, fix/revert-bug-produksi) Revert "test(bug): simulasi bug produksi di rute utama"
|/
*   a8a29b6 (HEAD -> main) Merge pull request #4 from ryanthaaa/fix/simulasi-bug
|\
| * 66442a5 (origin/fix/simulasi-bug, fix/simulasi-bug) test(bug): simulasi bug produksi di rute utama
|/
*   344a5cf Merge pull request #3 from ryanthaaa/feature/modul-anggota
|\
| *   560068d (origin/feature/modul-anggota) fix(merge): gabungkan pendaftaran rute buku dan anggota pada app.js
| |\
| |/
|/|
* |   3a06f05 Merge pull request #1 from ryanthaaa/feature/modul-buku
|\ \
| * | b8acf94 (origin/feature/modul-buku) feat(buku): tambah endpoint katalog buku pada rute /api/buku
|/ /
| * 95f28dd feat(anggota): tambah endpoint direktori anggota pada rute /api/anggota
|/
* 6cab465 chore(init): inisialisasi kerangka server express dan higiene gitignore
* e200590 Initial commit
```

---

## II. Analisis Penyelesaian Merge Conflict & Tantangan Lab

### 1. Jelaskan fungsi masing-masing penanda konflik (`<<<<<<< HEAD`, `=======`, dan `>>>>>>>`):
* **`<<<<<<< HEAD`**: Menandai awal blok perubahan kode dari cabang aktif saat ini (*current change* / posisi `HEAD` lokal) sebelum proses penggabungan dilakukan.
* **`=======`**: Berfungsi sebagai garis pemisah antara blok kode yang berasal dari cabang lokal (`HEAD`) dengan blok kode dari cabang yang akan digabungkan (*incoming change*).
* **`>>>>>>> [nama-cabang/commit]`**: Menandai batas akhir dari blok perubahan kode yang berasal dari cabang lain yang masuk (*incoming change*).

### 2. Tuliskan perintah pembersihan indeks Git jika berkas `.env` terlanjur ter-commit:
Langkah pertama adalah mendaftarkan `.env` ke dalam berkas `.gitignore`, kemudian menjalankan perintah berikut di terminal:

```bash
git rm --cached .env
git add .gitignore
git commit -m "chore: hapus .env dari pelacakan git dan perbarui .gitignore"
git push origin <nama-cabang>
```

> **Catatan:** Opsi `--cached` digunakan untuk menghapus `.env` dari pelacakan/staging indeks Git tanpa menghapus berkas fisik `.env` yang ada di direktori lokal.

### 3. Mengapa `git revert` lebih direkomendasikan daripada `git reset --hard` pada cabang bersama yang sudah dipublikasikan ke GitHub?
Karena `git reset --hard` menghapus riwayat komit (*commit history*) secara permanen dan memaksa penggunaan `git push --force`, yang dapat merusak sinkronisasi serta menimpa pekerjaan anggota tim lain yang sudah menarik (*pull*) cabang tersebut. 

Sebaliknya, `git revert` membatalkan efek dari komit yang bermasalah dengan cara **membuat komit baru** yang berisi kebalikan dari perubahan tersebut, sehingga riwayat proyek tetap utuh, transparan, dan aman bagi kolaborasi tim.

---

## III. Rubrik Verifikasi Asisten Laboratorium (Skala 1 - 4)

- [ 1 ] **Higiene Repositori & Conventional Commits (Bobot 25%)** : Skor `[ 1 / 2 / 3 / 4 ]`
- [ 2 ] **Feature Branching & Pull Request Review (Bobot 30%)** : Skor `[ 1 / 2 / 3 / 4 ]`
- [ 3 ] **Resolusi Merge Conflict & Git Revert (Bobot 30%)** : Skor `[ 1 / 2 / 3 / 4 ]`
- [ 4 ] **Pemerataan Kontribusi Log & Oral Check-off (Bobot 15%)** : Skor `[ 1 / 2 / 3 / 4 ]`

$$\text{Nilai Akhir Praktikum} = \frac{(K_1 \times 0.25) + (K_2 \times 0.30) + (K_3 \times 0.30) + (K_4 \times 0.15)}{4} \times 100$$

**Nilai Akhir Regu:** `.......... / 100`  
**Nama & Paraf Asisten Lab:** .....................................................