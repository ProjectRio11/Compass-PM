# Compass PM

Aplikasi manajemen project pribadi yang sederhana. Seluruhnya berjalan di browser dalam **satu file** (`index.html`), tanpa server, tanpa akun, dan tanpa biaya.

## Fitur

- **Dashboard**: tugas jatuh tempo hari ini, terlambat, sedang dikerjakan, dan selesai, plus progres tiap project dan tenggat terdekat.
- **Client**: kelompokkan project per client di sidebar (daftar bisa dibuka dan ditutup). Nama client bisa diubah, ditambah, dan dihapus, dan project bisa dipindahkan antar client.
- **Board**: papan Kanban (To Do, Doing, Review, Done). Kartu bisa digeser antar kolom.
- **List**: tabel tugas yang diurutkan berdasarkan tenggat, status bisa diubah langsung.
- **Timeline**: batang waktu per tugas dengan penanda hari ini. Tugas terlambat berwarna merah.
- **Milestone**: tonggak penting per project dengan tanggal target dan status tercapai. Tampil sebagai belah ketupat di Timeline (merah kalau terlambat, hijau kalau tercapai) dan sebagai tab tersendiri.
- **Dashboard per client**: pilih client di Dashboard (atau klik ikon ▦ di sebelah nama client) untuk melihat ringkasan tugas, progres project, milestone mendatang, dan perubahan lingkup khusus client itu.
- **Konfirmasi hapus**: menghapus tugas, milestone, project, client, atau permintaan perubahan selalu meminta konfirmasi (dengan nama item dan jumlah data yang ikut terhapus) sebelum benar-benar dihapus.
- **Baseline**: setiap tugas menyimpan rencana awal (mulai dan tenggat). Di Timeline tampil sebagai garis abu-abu tipis di bawah batang, dan selisih hari terhadap jadwal saat ini ditampilkan di Timeline, List, dan Dashboard. Baseline mengikuti perubahan tanggal selama tugas masih To Do, lalu terkunci setelah pekerjaan dimulai.
- **Cari dan filter**: cari berdasarkan judul, catatan, atau nama project, serta filter status, prioritas, dan tenggat (terlambat, 7 hari ke depan, bergeser dari baseline). Berlaku di Board, List, dan Timeline.
- **Perubahan lingkup**: log permintaan perubahan (pengaju, status, deskripsi, catatan dampak dan risiko, dampak jadwal dalam hari). Setelah disetujui, tenggat tugas terdampak bisa digeser sekaligus.
- **Cadangan data**: ekspor dan impor semua data dalam file JSON.
- Mode terang dan gelap, serta tampilan yang menyesuaikan layar HP.

## Cara memakai

**Langsung dari komputer**

1. Unduh `index.html`.
2. Buka dengan browser (klik dua kali).

**Lewat GitHub Pages**

1. Unggah `index.html` ke repositori ini.
2. Buka **Settings → Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch**, lalu branch `main` dan folder `/ (root)`.
4. Simpan, lalu tunggu beberapa menit sampai alamat situsnya muncul.

GitHub Pages gratis untuk repositori publik. Untuk repositori privat, ketersediaannya bergantung pada paket GitHub Anda. Kalau tidak ingin repositori publik, cukup buka `index.html` langsung dari komputer.

## Penyimpanan data dan cadangan

- Data disimpan di browser (localStorage) pada perangkat yang sedang dipakai. Tidak ada data yang dikirim ke server mana pun.
- Data **tidak** tersinkron antar perangkat atau antar browser.
- Membersihkan cache atau data situs akan menghapus data. Gunakan **Ekspor cadangan** secara berkala dan simpan file JSON di tempat yang aman.
- Untuk memindahkan data ke perangkat lain, ekspor di perangkat lama lalu **Impor cadangan** di perangkat baru. Impor akan mengganti seluruh data yang ada.

## Privasi

- Jangan mengunggah file cadangan JSON ke repositori, terutama yang publik. File `.gitignore` di repositori ini sudah mengecualikan file `.json`.
- Jangan menaruh informasi rahasia pekerjaan di repositori publik.

## Catatan

- Versi ini tidak memiliki fitur AI dan tidak memanggil layanan apa pun di internet, jadi tidak ada biaya pemakaian.
- Satu file, tanpa dependensi, tanpa proses build. Untuk mengubah tampilan atau fitur, edit langsung `index.html`.

## Struktur repositori

```
.
├── index.html   # seluruh aplikasi
├── README.md
└── .gitignore
```
