# Skills Media Sosial

Kumpulan panduan, template, contoh, prompt, dan checklist kualitas untuk merencanakan konten TikTok, Instagram, dan Facebook secara rapi, jujur, dan aman.

Repo ini membantu kreator, pemilik usaha kecil, admin komunitas, dan agent AI menyusun:

- ide konten dari masalah nyata audiens
- hook yang jelas tanpa clickbait menyesatkan
- caption dan hashtag yang relevan
- kalender konten mingguan dan bulanan
- CTA yang sopan dan tidak memaksa
- analisa performa berbasis data
- pencegahan spam dan pelanggaran kebijakan platform
- penghormatan hak cipta musik, gambar, video, dan teks
- pelabelan konten AI dan iklan sesuai aturan platform
- penerapan lima teknik SEO yang relevan untuk konten sosial

## Prinsip utama

1. **Manfaat dulu, promosi kemudian.** Setiap konten harus menjawab satu kebutuhan, pertanyaan, atau rasa ingin tahu audiens.
2. **Jujur dan dapat dibuktikan.** Jangan mengarang testimoni, angka penjualan, penghasilan, jumlah pengikut, atau hasil yang belum terjadi.
3. **Orisinal.** Ambil inspirasi dari tren, tetapi tulis naskah, visual, dan sudut pandang sendiri.
4. **Konsisten lebih penting daripada viral sesaat.** Jadwal yang sanggup dijalankan lebih baik daripada jadwal padat yang berhenti di tengah jalan.
5. **Aman untuk akun.** Hindari spam, otomatisasi agresif, membeli pengikut, dan taktik yang melanggar kebijakan platform.
6. **Persetujuan pemilik wajib untuk tindakan berisiko.** Biaya, iklan berbayar, publikasi atas nama pemilik, perubahan akun, dan pemberian akses tidak boleh dilakukan tanpa persetujuan jelas.

## Struktur repo

```text
.
├── README.md
├── SKILL.md
├── LICENSE
├── .gitignore
├── panduan/
│   ├── 01-ide-konten.md
│   ├── 02-hook-dan-cta.md
│   ├── 03-caption-dan-hashtag.md
│   ├── 04-kalender-konten.md
│   ├── 05-platform-tiktok-instagram-facebook.md
│   ├── 06-analisa-dan-eksperimen.md
│   ├── 07-anti-spam-dan-keamanan-akun.md
│   └── 08-hak-cipta-label-ai-iklan.md
├── template/
│   ├── brief-konten.md
│   ├── caption-bank.md
│   └── kalender-seminggu.csv
├── contoh/
│   ├── paket-seminggu.md
│   └── contoh-caption-hook-cta.md
├── prompt/
│   └── prompt-agent.md
├── qc/
│   └── checklist-qc.md
└── seo/
    └── lima-teknik-seo-sosial.md
```

## Cara memakai

### Untuk manusia

1. Tentukan satu tujuan utama selama 30 hari, misalnya edukasi, kepercayaan, kunjungan profil, atau penjualan yang jujur.
2. Kenali audiens: masalah, bahasa, jam aktif, dan format yang mereka sukai.
3. Buat bank ide dengan panduan di `panduan/01-ide-konten.md`.
4. Susun kalender memakai `template/kalender-seminggu.csv`.
5. Tulis brief tiap konten memakai `template/brief-konten.md`.
6. Periksa naskah dengan `qc/checklist-qc.md` sebelum produksi dan sebelum publikasi.
7. Catat hasil 24 jam, 72 jam, dan 7 hari setelah tayang.
8. Ulangi format yang terbukti membantu audiens, lalu perbaiki satu variabel setiap eksperimen.

### Untuk agent AI

Tempel isi `SKILL.md` ke instruksi agent, atau arahkan agent membaca file tersebut. Agent harus mengikuti gerbang persetujuan, aturan anti spam, aturan hak cipta, dan kewajiban melaporkan status secara jujur.

Prompt siap pakai tersedia di `prompt/prompt-agent.md`.

## Alur kerja ringkas

```text
Tujuan -> Audiens -> Ide -> Brief -> Naskah -> Produksi -> QC -> Persetujuan -> Publikasi -> Analisa -> Perbaikan
```

Tidak ada tahap yang boleh dilompati untuk konten berbayar, konten atas nama pemilik akun, konten yang memakai wajah atau suara orang lain, dan konten yang memuat klaim hasil.

## Contoh cepat

Topik: warung kopi kecil ingin dikenal warga sekitar.

- Pilar konten: proses seduh, menu musiman, cerita pelanggan dengan izin, tips menyimpan biji kopi.
- Hook: "Kopi terasa pahit berlebihan? Cek tiga hal ini sebelum menyalahkan bijinya."
- Isi: suhu air, ukuran gilingan, dan rasio kopi terhadap air.
- CTA: "Simpan video ini untuk seduhan besok pagi. Tulis metode seduh favoritmu di komentar."
- Caption: ringkasan tiga poin, kata kunci alami, hashtag relevan, dan label iklan bila konten dibayar atau ada hubungan afiliasi.
- Analisa: simpan, bagikan, komentar bermakna, kunjungan profil, dan pertanyaan yang berulang.

Contoh lengkap satu minggu ada di `contoh/paket-seminggu.md`.

## Batasan

Repo ini adalah panduan perencanaan dan kualitas. Repo ini bukan jaminan viral, bukan jaminan penjualan, dan bukan pengganti membaca kebijakan resmi TikTok, Instagram, dan Facebook yang dapat berubah. Selalu periksa aturan terbaru di pusat bantuan masing-masing platform sebelum kampanye besar.

## Lisensi

Lihat `LICENSE`.

## Pendukung animasi visual dan produksi video 3D

Repo ini sekarang punya `panduan/pendukung-animasi-visual-3d.md`.
Panduan itu adaptasi metode anime.js dan react-spring dan PixiJS dan p5.js dan D3 untuk konten visual bergerak untuk feed story dan reel.
Panduan membantu agent memilih library untuk gerakan halus dan partikel dan simulasi dan visual data dan lapisan kedalaman pseudo 3D.
Kode repo asing tidak dijalankan dan tidak disalin.
Lisensi tiap library wajib dicek ulang sebelum dipakai.
