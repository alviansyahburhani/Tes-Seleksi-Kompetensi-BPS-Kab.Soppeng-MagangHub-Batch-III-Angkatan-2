<div align="center">

# 🤖 Bot MatchaPro BPS

### Ekstensi Chrome Asisten Matching Manual SBR

**Alat bantu berbasis browser extension yang cepat, konsisten, dan sesuai panduan teknis**
untuk operator matching pada aplikasi **MatchaPro** — **Sensus Ekonomi 2026**, Badan Pusat Statistik (BPS)

<br/>

![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-Popup_UI-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Chrome Extension](https://img.shields.io/badge/Chrome_Extension-Manifest_V3-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-MatchaPro_BPS-34A853?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Aktif-success?style=for-the-badge)

[✨ Fitur](#-fitur-utama) •
[🏗️ Arsitektur](#️-arsitektur-ekstensi) •
[📋 Panduan Matching](#-panduan-keputusan-matching) •
[🚀 Instalasi](#-panduan-instalasi-cepat) •
[🕹️ Penggunaan](#️-cara-penggunaan) •
[❓ FAQ](#-faq--pemecahan-masalah)

</div>

---

## 📖 Tentang Proyek

**Bot MatchaPro BPS** adalah ekstensi Google Chrome yang membantu operator pada kegiatan **Matching Manual SBR (Statistical Business Register)**. Pada kegiatan ini, operator harus mencocokkan satu data usaha (nama + alamat) dengan **10 kandidat** usaha, lalu menentukan apakah pasangan tersebut **Match**, **Unmatch**, **Ignore**, atau **Skip**.

Pekerjaan tersebut repetitif dan menuntut ketelitian tinggi. Bot ini dibuat untuk mempermudahnya dengan mengacu pada **panduan teknis Matching Manual SBR** (briefing 19 Oktober 2026), dengan tiga prinsip utama:

| Prinsip | Penjelasan |
|---|---|
| 🎯 **Sesuai Panduan** | Penilaian pasangan usaha mengikuti kaidah resmi pada panduan teknis matching manual. |
| ⚡ **Cepat & Efisien** | Mengurangi pekerjaan manual berulang sehingga operator dapat fokus pada kasus yang butuh kejelian. |
| 🧑‍💻 **Operator Tetap Pengendali** | Bot adalah alat bantu; keputusan akhir dan verifikasi tetap di tangan operator. |

> 💡 **Mengapa berbentuk browser extension?**
> Tidak perlu mengubah atau mengakses sistem MatchaPro. Ekstensi berjalan langsung di halaman yang sudah dibuka operator, ringan, dan mudah dipasang tanpa server tambahan.

---

## ✨ Fitur Utama

### 🧩 1. Modul Bot di Halaman Matching

| Komponen | Berkas | Fungsi |
|---|---|---|
| 🧠 **Content Script** | `content.js` | Berjalan di halaman MatchaPro; membaca data usaha dan 10 kandidat, lalu membantu penilaian sesuai kaidah panduan. |
| 🎛️ **Popup Kontrol** | `popup.html` + `popup.js` | Panel untuk mengaktifkan/menonaktifkan bot dan mengatur opsi. |
| ⚙️ **Konfigurasi** | `manifest.json` | Deklarasi izin, domain target, dan komponen ekstensi (Manifest V3). |

<!-- TODO: sesuaikan daftar fitur di bawah dengan kemampuan bot yang sebenarnya -->

- 🔍 **Analisis kandidat** — membandingkan nama usaha, nama pengusaha, alamat, dan kode wilayah.
- ✅ **Dukungan 4 aksi** — Match, Unmatch, Ignore, dan Skip.
- 🗺️ **Selaras dengan fitur "Search on Google"** untuk memastikan lokasi dua usaha sama atau berbeda.
- 🔌 **Aktif/nonaktif kapan saja** melalui popup tanpa perlu memuat ulang ekstensi.

### 📋 2. Panduan Keputusan Terintegrasi

Bot mengacu pada **5 pola kasus** dari panduan teknis (lihat [Panduan Keputusan Matching](#-panduan-keputusan-matching)), mulai dari nama usaha yang terlalu umum hingga usaha dengan nama pengusaha yang sama namun jenis usaha berbeda.

---

## 🏗️ Arsitektur Ekstensi

```mermaid
flowchart LR
    subgraph Browser["🖥️ Google Chrome"]
        POP["🎛️ Popup<br/>popup.html · popup.js"]
        CS["🧠 Content Script<br/>content.js"]
        MF["⚙️ manifest.json"]
    end

    subgraph MP["🌐 MatchaPro BPS"]
        PAGE["📄 Halaman Matching<br/>Data usaha + 10 kandidat"]
    end

    OP["👨‍💻 Operator"]

    OP --> POP
    POP -- "aktif / nonaktif" --> CS
    MF -. "mendaftarkan" .-> CS
    CS <--> PAGE
    OP -- "keputusan akhir" --> PAGE
```

### 🔄 Alur Kerja Operator

```mermaid
sequenceDiagram
    autonumber
    actor Op as Operator
    participant Ext as Bot (Extension)
    participant MP as MatchaPro

    Op->>MP: Login & pilih kegiatan → "Mulai Matching"
    Op->>Ext: Aktifkan bot melalui popup
    MP-->>Ext: Data usaha + 10 kandidat tampil di halaman
    Ext->>Ext: Analisis nama, alamat, kode wilayah
    Ext-->>Op: Bantuan penilaian sesuai panduan
    Op->>MP: (Opsional) Search on Google untuk cek lokasi
    Op->>MP: Pilih Match / Unmatch / Ignore / Skip
    MP-->>Op: Rekap di "Riwayat Hasil Matching Saya"
```

---

## 📋 Panduan Keputusan Matching

Ringkasan kaidah dari panduan teknis yang menjadi acuan bot:

| No | Kasus | Rekomendasi |
|:--:|---|:--:|
| 1 | Nama usaha **terlalu umum**, tanpa nama pengusaha, alamat umum (mis. *Isi Ulang Air Minum*, *Ojek Online*). Nama dan alamat sama persis pun belum tentu usaha yang sama. | 🔴 **Unmatch** |
| 2 | Nama usaha memuat **nama pengusaha yang sama persis**, dan alamat lengkap hingga RT/RW serta nomor rumah sama. | 🟢 **Match** |
| 3 | Nama pengusaha sama persis & unik (atau ≥ 2 kata), kode wilayah sama hingga desa, **alamat sedikit berbeda** (mis. jalan kecil vs jalan raya di sekitar lokasi yang sama). | 🟢 **Match** *(cek lokasi Google dahulu)* |
| 4 | Nama pengusaha sama persis & unik, kode wilayah sama hingga desa, **tetapi jenis usaha berbeda**. | 🔴 **Unmatch** |
| 5 | Nama usaha dibandingkan **gudang / koperasi / kantin** (jenis usaha berbeda). | 🔴 **Unmatch** |

> 🧭 **Prinsip umum:** pencocokan mesin hanya melihat kemiripan teks. Usaha yang sebenarnya sama namun penulisannya berbeda tetap harus **ditinjau manual dengan teliti**.

---

## 🧰 Teknologi yang Digunakan

| Kategori | Teknologi | Kegunaan |
|---|---|---|
| 💻 Bahasa | **JavaScript (ES6+)** ≈ 91% | Logika bot dan interaksi dengan halaman MatchaPro |
| 🎨 Antarmuka | **HTML5** ≈ 9% | Tampilan popup ekstensi |
| 🧱 Platform | **Chrome Extension – Manifest V3** | Kerangka, izin akses, dan konfigurasi ekstensi |
| 🔌 Chrome APIs | `runtime`, `tabs`, `storage` *(sesuaikan)* | Komunikasi popup ↔ content script dan penyimpanan pengaturan |
| 🌐 Browser | Google Chrome / Chromium (Edge, Brave) | Lingkungan menjalankan ekstensi |
| 🗂️ Version Control | **Git & GitHub** | Pengelolaan kode sumber |

> 🪶 Tanpa *framework* dan *build tool* — ditulis dengan **vanilla JavaScript** sehingga ringan dan langsung bisa dimuat lewat *Load unpacked*.

---

## 📂 Struktur Direktori

```text
Bot-MatchaPro-Bps/
├── manifest.json                              # Konfigurasi ekstensi (Manifest V3)
├── content.js                                 # Bot utama yang berjalan di halaman MatchaPro
├── popup.html                                 # Tampilan popup kontrol
├── popup.js                                   # Logika popup (aktif/nonaktif, pengaturan)
├── 20261019 Teknis Matching Manual SBR.pdf    # Panduan teknis matching (referensi)
└── README.md                                  # Dokumentasi proyek
```

---

## 🚀 Panduan Instalasi Cepat

### ✅ Prasyarat

- [ ] Browser **Google Chrome** (atau Chromium: Edge, Brave)
- [ ] Akun **operator matching** MatchaPro yang sudah terdaftar
- [ ] *(Opsional)* **Git** untuk mengkloning repositori

### 1️⃣ Unduh Repositori

```bash
git clone https://github.com/alviansyahburhani/Bot-MatchaPro-Bps.git
```

Atau klik **Code → Download ZIP**, lalu ekstrak.

### 2️⃣ Muat Ekstensi ke Chrome

1. Buka `chrome://extensions/`.
2. Aktifkan **Developer mode** (pojok kanan atas).
3. Klik **Load unpacked**, lalu pilih folder `Bot-MatchaPro-Bps`.
4. *(Opsional)* **Pin** ekstensi pada toolbar agar mudah diakses.

### 3️⃣ Verifikasi

Ikon ekstensi muncul di toolbar dan tidak ada pesan error pada kartu ekstensi di `chrome://extensions/`.

---

## 🕹️ Cara Penggunaan

1. 🔑 Login ke [MatchaPro](https://matchapro.web.bps.go.id/login) dengan akun operator matching.
2. 🔀 Buka menu **Matching**, pilih kegiatan, lalu klik **Mulai Matching**.
3. 🎛️ Klik ikon ekstensi dan pastikan bot dalam keadaan **aktif**.
4. 🔍 Tinjau bantuan penilaian pada halaman; gunakan **Search on Google** bila lokasi perlu dipastikan.
5. ✅ Tentukan aksi akhir: **Match**, **Unmatch**, **Ignore**, atau **Skip**.
6. 📊 Pantau progres pada rekap **Riwayat Hasil Matching Saya** (hasil per pasangan dapat dibatalkan lewat tombol **Batalkan**).

<!-- TODO: tambahkan screenshot popup & halaman matching di folder /docs, lalu tautkan di sini -->

---

## 🔐 Catatan Keamanan & Etika

- ✅ Bot **tidak menyimpan** kredensial login pengguna.
- ✅ Ekstensi hanya berjalan pada domain **MatchaPro BPS** *(pastikan `matches` pada `manifest.json` dibatasi)*.
- ✅ Keputusan akhir **selalu ditinjau operator**; bot tidak menggantikan ketelitian manual.
- ⚠️ Proyek ini adalah alat bantu mandiri dan **bukan produk resmi BPS**.
- ⚠️ Jangan meng-commit kredensial, token, atau data usaha ke repositori publik.

---

## 🧪 Checklist Sebelum Mulai Matching

- [ ] Ekstensi sudah dimuat dan tidak menampilkan error
- [ ] Sudah login dan kegiatan matching berstatus **Siap Matching**
- [ ] Bot dalam kondisi **aktif** pada popup
- [ ] Sudah membaca panduan teknis matching manual
- [ ] Koneksi internet stabil (untuk fitur *Search on Google*)

---

## ❓ FAQ & Pemecahan Masalah

<details>
<summary><b>🔸 Ekstensi tidak muncul / gagal dimuat</b></summary>

Pastikan **Developer mode** aktif dan folder yang dipilih adalah folder yang berisi `manifest.json` langsung (bukan folder induknya).
</details>

<details>
<summary><b>🔸 Bot tidak bereaksi di halaman matching</b></summary>

Muat ulang (refresh) halaman MatchaPro setelah memasang atau mengaktifkan ekstensi, lalu pastikan bot berstatus aktif pada popup.
</details>

<details>
<summary><b>🔸 Bot berhenti bekerja setelah MatchaPro diperbarui</b></summary>

Perubahan tampilan atau struktur halaman dapat memengaruhi *selector* pada `content.js`. Silakan buka **Issue** agar penyesuaian dapat dilakukan.
</details>

<details>
<summary><b>🔸 Hasil rekomendasi bot terlihat keliru</b></summary>

Bot hanyalah alat bantu. Selalu verifikasi dengan panduan teknis dan fitur *Search on Google*; gunakan **Unmatch** atau **Skip** bila ragu.
</details>

---

## 🗺️ Rencana Pengembangan (Roadmap)

- [ ] 🎨 Penandaan visual (highlight) kandidat paling relevan
- [ ] ⌨️ Dukungan *keyboard shortcut* tambahan
- [ ] 📈 Statistik ringkas progres harian pada popup
- [ ] ⚙️ Halaman pengaturan aturan penilaian
- [ ] 🧪 Pengujian otomatis untuk kaidah penilaian

---

## 🤝 Kontribusi

Saran dan perbaikan sangat diterima.

1. 🍴 Fork repositori ini
2. 🌿 Buat branch fitur: `git checkout -b fitur/nama-fitur`
3. 💾 Commit perubahan: `git commit -m "feat: deskripsi singkat"`
4. 📤 Push ke branch: `git push origin fitur/nama-fitur`
5. 🔃 Buka **Pull Request**

---

## 📜 Lisensi & Hak Cipta

Dikembangkan sebagai alat bantu pelaksanaan **Matching Manual SBR — Sensus Ekonomi 2026**.

<!-- TODO: pilih lisensi (mis. MIT) dan tambahkan berkas LICENSE -->

<div align="center">

<br/>

Dibuat dan dikembangkan oleh [**Alviansyah**](https://github.com/alviansyahburhani)

⭐ Jika proyek ini bermanfaat, jangan lupa beri bintang pada repositori!

</div>
