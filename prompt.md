# Template Prompt Gambar AI Konsisten

Template ini dipakai untuk membuat gambar AI yang **subjeknya selalu sama** di setiap hasil.
Subjeknya bisa apa saja: karakter, hewan, maskot, produk, atau mobil.

Caranya sama seperti di video:
1. Buat **satu gambar referensi**.
2. Tulis **ciri tetap** yang tidak boleh berubah.
3. Saat membuat gambar baru, **ubah pose atau adegannya saja**.
4. **Bandingkan** hasilnya dengan referensi.

Cara pakai: ganti setiap `[diisi: ...]` dengan isi Anda, lalu hapus kurung siku. Bagian yang tidak perlu boleh dihapus.

---

## Langkah 1 — Kartu Identitas Subjek

Isi bagian ini **sekali saja**, lalu salin isinya ke setiap prompt di langkah 2 dan 3, **kata per kata, tanpa diubah**.

```
NAMA SUBJEK: [diisi: nama panggilan, contoh "Oren"]
JENIS: [diisi: karakter / hewan / maskot / produk / kendaraan / benda]
GAYA GAMBAR: [diisi: contoh "ilustrasi 3D kartun, bentuk membulat, pencahayaan studio lembut"]

CIRI TETAP (tidak boleh berubah):
- Bentuk tubuh / bentuk dasar: [diisi: contoh "kucing gemuk, kepala besar, kaki pendek"]
- Warna utama: [diisi: contoh "bulu oranye #FFA733"]
- Warna kedua: [diisi: contoh "moncong dan perut putih krem"]
- Wajah / bagian depan: [diisi: contoh "mata hitam bulat, hidung pink kecil"]
- Pakaian / aksesori: [diisi: contoh "syal biru #2F8FE0 dengan dua garis putih"]
- Tanda khusus: [diisi: contoh "tiga garis loreng di dahi, ekor melingkar"]
- Proporsi: [diisi: contoh "tinggi kepala sepertiga tinggi badan"]

YANG TIDAK BOLEH ADA:
[diisi: contoh "tanpa kumis panjang, tanpa topi, tanpa warna ungu, tanpa teks"]
```

> Tips: tulis 4–7 ciri tetap. Terlalu sedikit membuat hasil melenceng, terlalu banyak membuat AI bingung. Kalau warnanya penting, tulis kode warnanya.

---

## Langkah 2 — Prompt Gambar Referensi

Pakai prompt ini untuk membuat **gambar pertama** yang nanti jadi patokan. Ulangi sampai hasilnya benar-benar sesuai, lalu simpan gambar terbaik.

```
Buat gambar [diisi: NAMA SUBJEK], [diisi: JENIS], dengan gaya [diisi: GAYA GAMBAR].

Ciri tetap:
[tempel seluruh CIRI TETAP dari Kartu Identitas]

Pose: berdiri tegak menghadap depan, seluruh badan terlihat, posisi di tengah.
Latar: polos [diisi: warna latar, contoh "abu-abu muda"], tanpa benda lain.
Format: [diisi: rasio, contoh "persegi 1:1" atau "vertikal 9:16"].

Hindari: [tempel YANG TIDAK BOLEH ADA].
```

### (Opsional) Lembar karakter lengkap

Kalau alat AI Anda bisa membuat satu gambar berisi banyak tampilan, pakai prompt ini sebagai referensi yang lebih kuat:

```
Buat lembar karakter (character sheet) untuk [diisi: NAMA SUBJEK] dengan gaya [diisi: GAYA GAMBAR].

Ciri tetap:
[tempel seluruh CIRI TETAP]

Isi lembar:
- Baris 1: tampak depan, tampak 3/4, tampak samping, tampak belakang
- Baris 2: ekspresi [diisi: contoh "netral, senang, bingung, kaget, tenang"]
- Baris 3: pose [diisi: contoh "melambai, menunjuk, duduk, berjalan, berlari"]

Semua tampilan memakai ciri yang persis sama. Latar polos [diisi: warna], label kecil di bawah tiap tampilan.
Hindari: [tempel YANG TIDAK BOLEH ADA].
```

---

## Langkah 3 — Prompt Variasi (pose atau adegan baru)

Pakai prompt ini untuk **setiap gambar baru**. **Lampirkan gambar referensi** dari langkah 2 setiap kali membuat gambar.

```
Gunakan gambar terlampir sebagai referensi utama. Pertahankan subjek yang SAMA PERSIS.

Subjek: [diisi: NAMA SUBJEK], [diisi: JENIS], gaya [diisi: GAYA GAMBAR].

Ciri yang WAJIB tetap sama dengan referensi:
[tempel seluruh CIRI TETAP]

Yang BOLEH berubah hanya:
- Pose / gerakan: [diisi: contoh "melambaikan tangan kanan"]
- Ekspresi: [diisi: contoh "tersenyum lebar"]
- Sudut kamera: [diisi: contoh "sedikit dari bawah, setinggi pinggang"]
- Latar / adegan: [diisi: contoh "latar polos abu-abu" atau "di taman sore hari"]
- Benda yang dipegang: [diisi: contoh "buku terbuka" atau "tidak ada"]

Format: [diisi: rasio].
Jangan mengubah warna, bentuk wajah, proporsi, pakaian, atau aksesori.
Hindari: [tempel YANG TIDAK BOLEH ADA].
```

> Tips: ubah **satu atau dua hal saja** per gambar. Kalau pose, latar, dan sudut kamera diubah sekaligus, peluang subjek berubah jadi lebih besar.

---

## Langkah 4 — Checklist Perbandingan

Setelah gambar jadi, letakkan berdampingan dengan referensi lalu cek:

- [ ] Warna utama sama? ([diisi: warna utama])
- [ ] Warna kedua sama? ([diisi: warna kedua])
- [ ] Wajah / bagian depan sama?
- [ ] Pakaian / aksesori sama, termasuk detail kecilnya?
- [ ] Tanda khusus masih ada?
- [ ] Proporsi tubuh sama?
- [ ] Gaya gambar sama?
- [ ] Tidak ada hal dari daftar "Yang tidak boleh ada"?

Kalau ada yang salah, **jangan tulis ulang seluruh prompt**. Ulangi prompt yang sama, lalu tambahkan satu kalimat perbaikan di akhir, contohnya:

```
Perbaikan: [diisi: contoh "syal harus biru #2F8FE0, bukan merah; ekor tetap melingkar"].
```

---

## Contoh Terisi — Kucing "Oren"

**Kartu Identitas**

```
NAMA SUBJEK: Oren
JENIS: karakter hewan (kucing)
GAYA GAMBAR: ilustrasi 3D kartun, bentuk membulat, pencahayaan studio lembut

CIRI TETAP:
- Bentuk tubuh: kucing gemuk, kepala besar, kaki pendek
- Warna utama: bulu oranye #FFA733
- Warna kedua: moncong dan perut putih krem
- Wajah: mata hitam bulat, hidung pink kecil
- Aksesori: syal biru #2F8FE0 dengan dua garis putih
- Tanda khusus: tiga garis loreng di dahi, ekor melingkar

YANG TIDAK BOLEH ADA: topi, kacamata, warna ungu, teks
```

**Prompt Variasi (membaca buku)**

```
Gunakan gambar terlampir sebagai referensi utama. Pertahankan subjek yang SAMA PERSIS.

Subjek: Oren, karakter hewan (kucing), gaya ilustrasi 3D kartun, bentuk membulat, pencahayaan studio lembut.

Ciri yang WAJIB tetap sama dengan referensi:
- Bentuk tubuh: kucing gemuk, kepala besar, kaki pendek
- Warna utama: bulu oranye #FFA733
- Warna kedua: moncong dan perut putih krem
- Wajah: mata hitam bulat, hidung pink kecil
- Aksesori: syal biru #2F8FE0 dengan dua garis putih
- Tanda khusus: tiga garis loreng di dahi, ekor melingkar

Yang BOLEH berubah hanya:
- Pose: duduk sambil memegang buku terbuka dengan dua tangan
- Ekspresi: fokus, sedikit tersenyum
- Latar: polos abu-abu muda

Format: persegi 1:1.
Jangan mengubah warna, bentuk wajah, proporsi, pakaian, atau aksesori.
Hindari: topi, kacamata, warna ungu, teks.
```

---

## Contoh Singkat untuk Subjek Lain

| Jenis | Contoh ciri tetap | Contoh yang boleh berubah |
|---|---|---|
| Maskot usaha | Kaos hijau berlogo di dada, rambut cokelat bergelombang, sepatu hijau-putih | Pose menunjuk, latar kelas, memegang brosur |
| Produk | Botol kaca bening 250 ml, tutup bambu, label krem bertulisan hitam | Diletakkan di meja kayu, dipegang tangan, latar dapur |
| Mobil | MPV putih, velg 5 palang perak, stiker hijau di pintu | Tampak samping, di jalan kota, sore hari |
| Ikon / stiker | Garis tebal hitam, 3 warna saja, sudut membulat | Ekspresi berbeda, benda berbeda di tangan |

---

## Aturan Emas

1. **Satu referensi, dipakai terus.** Jangan ganti gambar referensi di tengah jalan.
2. **Ciri tetap disalin kata per kata.** Mengubah kata, misalnya "oranye" jadi "jingga", bisa mengubah hasil.
3. **Ubah sedikit-sedikit.** Satu sampai dua perubahan per gambar.
4. **Selalu bandingkan.** Detail kecil seperti aksesori, garis, dan warna paling sering berubah.
