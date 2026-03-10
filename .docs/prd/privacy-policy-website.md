# PRD - Website Privacy Policy Kindora

## 1. Ringkasan

Dokumen ini menjabarkan kebutuhan produk untuk website Privacy Policy `Kindora`, aplikasi edukasi anak berbasis Unity milik `PT Penerbit Erlangga`.

Website ini berfungsi sebagai:
- URL kebijakan privasi untuk kebutuhan upload Play Store
- referensi orang tua, guru, dan sekolah
- dokumen publik yang menjelaskan penggunaan kamera, QR activation, dan perlindungan privasi anak

## 2. Latar Belakang

Kindora memiliki 3 jilid konten. Setiap jilid diaktifkan menggunakan QR code aktivasi. Alur ini menimbulkan kebutuhan komunikasi yang sangat jelas terkait:
- izin kamera
- fungsi QR code
- penyimpanan status aktivasi
- kemungkinan validasi lisensi
- bagaimana perlindungan data anak diterapkan

Karena Kindora ditujukan untuk anak usia TK, bahasa policy harus mudah dipahami orang tua sekaligus cukup formal untuk kebutuhan review Google Play.

## 3. Tujuan

Tujuan utama:
- menyediakan halaman Privacy Policy publik yang rapi, responsif, dan mudah dibagikan
- menjelaskan bahwa kamera dipakai untuk scan QR aktivasi, bukan untuk profiling anak
- menjelaskan bahwa tidak ada login akun, iklan, atau tracking analytics pada asumsi implementasi saat ini
- menjelaskan model aktivasi per jilid secara transparan

## 4. Non-Goals

Di luar scope implementasi ini:
- portal akun pengguna
- dashboard admin
- backend aktivasi baru
- consent manager kompleks
- CMS atau editor konten dinamis

## 5. Pemangku Kepentingan

- Product owner: Kindora
- Company owner: PT Penerbit Erlangga
- Audiens utama: orang tua, guru, sekolah
- Audiens sekunder: reviewer app store, partner distribusi, internal legal/produk

## 6. Asumsi Produk Saat Ini

- Nama produk: `Kindora`
- Perusahaan: `PT Penerbit Erlangga`
- Platform utama: aplikasi Unity multi-platform
- Tidak ada login akun
- Tidak ada iklan
- Tidak ada analytics/tracking yang dikonfirmasi di brief
- Aktivasi konten dilakukan per jilid melalui QR code
- Kamera digunakan untuk memindai QR code aktivasi
- Status aktivasi dapat disimpan di perangkat
- QR tidak digunakan untuk profiling anak
- Tidak ada pengaitan QR dengan identitas pengguna atau device identifier dalam brief saat ini

## 7. Klarifikasi Aktivasi QR

Website harus menjelaskan proses berikut secara hati-hati:

1. Pemindaian QR dilakukan di aplikasi menggunakan kamera perangkat.
2. QR dipakai untuk membuka akses ke jilid tertentu.
3. Status aktivasi dapat disimpan di perangkat agar jilid tidak perlu dibuka ulang setiap kali.
4. Distribusi tertentu dapat melibatkan validasi lisensi secara online.
5. Jika validasi online terjadi, penjelasan policy harus menekankan bahwa proses itu terkait verifikasi aktivasi produk, bukan pengumpulan profil anak.

## 8. Problem Statement

Tanpa halaman privacy policy yang jelas, Kindora berisiko:
- ditolak pada Play Store review
- menimbulkan keraguan dari orang tua terkait akses kamera
- menimbulkan kebingungan apakah QR digunakan untuk pelacakan anak
- sulit memenuhi kebutuhan dokumentasi distribusi aplikasi anak

## 9. Solusi yang Diusulkan

Bangun microsite statis dengan halaman tunggal yang memuat:
- ringkasan cepat untuk orang tua
- identitas perusahaan
- penjelasan penggunaan kamera
- penjelasan mekanisme QR activation per jilid
- penjelasan data yang diproses dan yang tidak diproses
- bagian khusus privasi anak
- bagian keamanan dan retensi data sederhana
- bagian perubahan kebijakan dan kontak resmi

## 10. Persyaratan Fungsional

Website harus:
- dapat dibuka sebagai file statis lokal atau static hosting
- responsif di mobile dan desktop
- menampilkan tanggal pembaruan
- memiliki navigasi anchor ke section penting
- memiliki section khusus `Privasi Anak`
- memiliki section khusus `Penggunaan Kamera dan QR Aktivasi`
- memiliki ringkasan poin penting yang mudah dipindai
- menjelaskan posisi validasi lisensi dengan bahasa hati-hati dan tidak menyesatkan

## 11. Persyaratan Konten

Konten wajib meliputi:
- siapa pengelola aplikasi
- jenis data yang diproses
- akses kamera dan alasannya
- QR code untuk aktivasi jilid
- penyimpanan status aktivasi di perangkat
- kemungkinan validasi lisensi untuk distribusi tertentu
- tidak ada iklan
- tidak ada login akun
- tidak ada profiling anak
- perlindungan data anak dan peran orang tua
- cara mengetahui pembaruan kebijakan

## 12. Persyaratan Desain

- Nuansa visual harus ramah anak namun tetap kredibel
- Hindari tampilan legal page yang kaku dan membosankan
- Gunakan tipografi yang lembut dan jelas
- Gunakan warna cerah terkontrol yang selaras dengan produk edukasi
- Gunakan card, highlight, dan visual hierarchy yang kuat agar teks panjang tetap nyaman dibaca
- Optimalkan keterbacaan di layar ponsel

## 13. Struktur Informasi

Urutan section yang disarankan:
- Hero / title
- Ringkasan cepat
- Tentang Kindora
- Data yang kami proses
- Kamera dan QR aktivasi
- Validasi lisensi dan koneksi internet
- Iklan, analytics, dan layanan
- Privasi anak
- Penyimpanan dan keamanan
- Hak orang tua / pengguna
- Perubahan kebijakan
- Kontak

## 14. Persyaratan Teknis

- Implementasi menggunakan HTML, CSS, dan JS ringan saja
- Tidak menambah dependency frontend besar
- Mudah dipindahkan ke hosting statis publik
- Menggunakan metadata dasar SEO/share
- Menggunakan struktur file sederhana untuk maintenance rendah

## 15. Risiko

Risiko utama:
- implementasi aplikasi ternyata berbeda dari policy final
- ada SDK scanner atau service pihak ketiga yang belum teridentifikasi
- validasi online membutuhkan disclosure lebih spesifik
- belum ada email/kontak privasi final yang dapat dipublikasikan

Mitigasi:
- gunakan wording yang akurat namun tidak overclaim
- hindari menyebut data yang belum terverifikasi sebagai tidak mungkin terkirim
- sediakan placeholder kontak resmi perusahaan yang bisa diperbarui

## 16. Acceptance Criteria

- File PRD tersimpan di `.docs/prd/privacy-policy-website.md`
- Website tersedia di `privacy-policy/`
- Halaman dapat dibuka tanpa build tool
- Teks menjelaskan penggunaan kamera untuk scan QR aktivasi
- Teks menjelaskan aktivasi jilid dan penyimpanan status aktivasi
- Teks menegaskan QR bukan untuk profiling anak
- Layout rapi pada mobile dan desktop
- Konten siap dipakai sebagai draft kebijakan privasi publik untuk Play Store

## 17. Deliverables

- PRD markdown
- halaman `index.html`
- stylesheet `styles.css`
- script kecil untuk navigasi/UX bila diperlukan

## 18. Catatan Lanjutan

Sebelum upload Play Store, bagian kontak sebaiknya diperbarui dengan email support atau privacy resmi PT Penerbit Erlangga.
Jika arsitektur aktivasi final sudah pasti sepenuhnya offline atau sepenuhnya online, wording policy perlu disempurnakan kembali agar sepenuhnya sinkron dengan implementasi produksi.
