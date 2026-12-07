# Kebijakan Privasi untuk GeoSweeper

**Tanggal efektif:** 7 Desember 2026

**Terakhir diperbarui:** 8 Desember 2026

## Versi singkat

GeoSweeper tidak mengumpulkan, mengirimkan, menjual, atau membagikan informasi pribadi
apa pun. Setiap papan yang Anda mainkan, setiap pengaturan yang Anda pilih, dan setiap
negara yang telah Anda selesaikan hanya disimpan di perangkat Anda. Tidak ada yang
dikirim kepada kami, dan sejak awal memang tidak ada akun yang perlu dibuat. GeoSweeper
hanya terhubung ke apa pun dalam tiga hal: StoreKit yang berkomunikasi dengan Apple saat
Anda melakukan atau memulihkan pembelian, pemeriksaan App Store sekali sehari untuk
melihat apakah ada versi GeoSweeper yang lebih baru, dan halaman yang sengaja Anda buka
dari tautan di dalam aplikasi (situs ini, App Store, atau halaman hukum milik Apple
sendiri). Ketiganya dijelaskan di bawah, dan tidak satu pun dari ketiganya membawa
progres Anda atau pengenal apa pun tentang Anda. Dua pengingat yang dapat dikirim
GeoSweeper dijadwalkan di perangkat Anda dan tidak pernah melewati server.

## Siapa kami

GeoSweeper dikembangkan oleh Ivan Cayabyab. Pertanyaan tentang kebijakan ini atau
aplikasinya dapat dikirim ke ivnsjdev@gmail.com.

## Apa yang disimpan aplikasi, dan di mana

Semua yang ada di bawah ini hanya berada di perangkat Anda, di salah satu dari tiga
tempat: `UserDefaults` (nilai pengaturan kecil), file JSON di folder Application Support
milik aplikasi, atau database SQLite lokal.

| Apa | Penyimpanan utama | Dikirim otomatis kepada kami? |
|---|---|---|
| Pengaturan tampilan — tema papan, warna neon, efek ledakan, suara ledakan, proyeksi peta (globe atau datar), tingkat kesulitan peta (Normal atau Expert), tingkat kesulitan Infinite Tower (Normal atau Expert), suara dan haptik aktif/nonaktif | `UserDefaults` | Tidak |
| Bahasa yang Anda pilih di dalam aplikasi | `UserDefaults` | Tidak |
| Mode yang terakhir Anda mainkan, dan layar sambutan serta layar cara bermain mana yang sudah pernah Anda lihat | `UserDefaults` | Tidak |
| Negara yang terakhir Anda mulai di setiap peta, agar pintasan **Continue** dapat membawa Anda kembali ke sana | `UserDefaults` | Tidak |
| Ukuran papan dan tingkat kesulitan yang terakhir Anda pilih di mode Classic | `UserDefaults` | Tidak |
| Progres Reverse Minesweeper — teka-teki mana yang sudah Anda buka, mana yang sudah Anda pecahkan, dan yang terakhir Anda buka | `UserDefaults` | Tidak |
| Catatan permintaan rating — tanggal-tanggal saat GeoSweeper meminta iOS menampilkan lembar rating bawaan, dan pencapaian mana yang memicu permintaan terakhir | `UserDefaults` | Tidak |
| Catatan pemeriksaan pembaruan — kapan GeoSweeper terakhir memeriksa App Store, nomor versi terbaru yang dilihatnya di sana, dan pemberitahuan pembaruan mana yang sudah Anda lihat atau sembunyikan | `UserDefaults` | Tidak |
| Penghitung uji coba gratis — berapa banyak dari 5 negara peta gratis dan 5 permainan Classic gratis Anda yang sudah terpakai | `UserDefaults` | Tidak |
| Catatan per negara — menang, kalah, waktu terbaik, dan kapan Anda membukanya, untuk setiap negara yang pernah Anda mainkan, disimpan terpisah untuk setiap peta | Dua file JSON di folder Application Support aplikasi: `progress.json` untuk Expert dan `progress-normal.json` untuk Normal | Tidak |
| Riwayat mode Classic — ukuran papan, tingkat kesulitan, jumlah ranjau, waktu, dan hasil menang atau kalah dari setiap permainan Classic yang selesai | Sebuah file JSON (`Classic/history.json`) di folder Application Support aplikasi | Tidak |
| Progres Infinite Tower — baris yang telah Anda capai, viewport yang tersimpan, dan baris mana yang telah Anda selesaikan, disimpan terpisah untuk setiap menara | Dua database SQLite lokal: `Tower/world.sqlite` untuk Expert dan `Tower/world-normal.sqlite` untuk Normal | Tidak |
| Pengingat yang Anda izinkan — dua notifikasi terjadwal yang dijelaskan di bawah | Penjadwal notifikasi milik iOS sendiri, di perangkat Anda | Tidak |

Tidak satu pun dari data ini dikirimkan, dijual, atau dibagikan kepada siapa pun,
termasuk kami. Lalu lintas StoreKit sendiri, pemeriksaan pembaruan, dan tautan eksternal
yang Anda ketuk (semuanya dijelaskan di bawah) tidak membawa satu pun dari data ini.
Cadangan perangkat iOS dapat menyertakan file-file ini sebagai bagian dari pencadangan
aplikasi secara keseluruhan — cadangan itu dimulai oleh Anda atau oleh iOS, tidak pernah
oleh GeoSweeper, dan tetap berada di tempat Anda mengirimkannya (iCloud atau komputer
Anda), bukan pada kami.

## Tanpa akun, tanpa masuk, tanpa cloud

GeoSweeper tidak pernah meminta nama, alamat email, nomor telepon, tanggal lahir, atau
informasi identitas lainnya — tidak ada yang perlu dipakai untuk masuk, karena memang
tidak ada akun. Progres Anda tidak disinkronkan melalui iCloud, CloudKit, atau layanan
lain apa pun: progres hanya berada di perangkat tempat Anda bermain. Mainkan negara yang
sama di perangkat kedua, dan negara itu akan dimulai dari awal di sana, karena tidak ada
salinan di server mana pun untuk disinkronkan.

## Hal yang sengaja tidak disimpan

Papan yang sedang Anda mainkan — setiap petak yang Anda buka, setiap bendera yang Anda
pasang — hanya disimpan di memori selama Anda bermain. Ini berlaku di peta (Normal atau
Expert), di mode Classic, dan di Reverse Minesweeper, tempat ranjau yang Anda letakkan
pada teka-teki yang belum terpecahkan tidak disimpan. Tutup aplikasi di tengah permainan
dan papan itu hilang; papan tersebut tidak pernah ditulis ke disk, dan tidak ada simpan
otomatis untuk melanjutkan papan yang belum selesai. Hanya permainan yang *selesai*
(menang atau kalah) yang memperbarui catatan per negara atau riwayat Classic, dan hanya
teka-teki yang berhasil dipecahkan yang menandai sebuah teka-teki Reverse Minesweeper
sebagai terpecahkan. Infinite Tower adalah satu-satunya pengecualian, dan memang
dirancang demikian: baris tempat Anda berada disimpan setelah setiap langkah, seperti
dijelaskan di atas.

## Satu hal yang terdengar tidak lokal

Saat pertama kali Anda membuka aplikasi, peta terbuka di dekat negara Anda sendiri — di
negara itu, atau di negara kecil di dekatnya, agar papan pertama cepat diselesaikan. Ini
berasal dari **pengaturan wilayah** perangkat Anda (negara yang terkait dengan bahasa
dan lokal Anda, yang juga digunakan iOS untuk memilih keyboard dan kalender) — bukan
dari GPS, Wi-Fi, atau bentuk pelacakan lokasi lainnya. GeoSweeper tidak meminta akses
lokasi dan tidak dapat membaca koordinat Anda bahkan jika ingin.

## Pengingat

Di layar sambutan saat pertama kali Anda membuka GeoSweeper, iOS menanyakan apakah
aplikasi boleh mengirimi Anda notifikasi. Hanya kali ini GeoSweeper bertanya, dan Anda
boleh menolak; aplikasi berfungsi persis sama apa pun pilihan Anda. Jika Anda
mengizinkan, GeoSweeper menjadwalkan paling banyak dua pengingat: satu tiga hari setelah
terakhir kali Anda membuka aplikasi, dan satu lagi tujuh hari setelahnya, masing-masing
dikirim pukul 19.00 waktu setempat Anda. Setiap kali Anda membuka aplikasi, keduanya
diundur, sehingga siapa pun yang terus bermain tidak akan pernah melihat keduanya, dan
setelah yang kedua tidak ada lagi pengingat.

Pengingat ini adalah notifikasi lokal: dijadwalkan di perangkat Anda oleh iOS sendiri,
bukan dikirim dari server, dan GeoSweeper tidak memiliki layanan notifikasi push, tidak
memiliki token perangkat, dan tidak memiliki cara untuk mengirimi Anda apa pun dari luar
aplikasi. Teksnya tetap — ajakan singkat untuk kembali ke peta — dan tidak memuat angka
progres ataupun hal promosi apa pun. Anda dapat mematikannya kapan saja di **Settings →
Notifications → GeoSweeper** di perangkat Anda; aplikasi tidak akan bertanya lagi.

## Memeriksa pembaruan

Paling banyak sekali sehari, saat Anda membuka GeoSweeper, aplikasi menanyakan kepada
layanan pencarian App Store publik milik Apple (`itunes.apple.com/lookup`) versi
GeoSweeper mana yang saat ini ada di App Store. Permintaan itu hanya memuat ID App Store
milik GeoSweeper sendiri, yang sama untuk semua orang — tanpa akun, tanpa pengenal
perangkat, tanpa progres, dan tanpa apa pun tentang cara Anda bermain. Jawabannya berupa
nomor versi. Jika versi itu lebih baru daripada yang sedang Anda jalankan, sebuah titik
muncul di tombol Settings dan sebuah pemberitahuan di Settings menawarkan tautan ke
halaman App Store. Nomor versi disimpan di perangkat Anda, agar pemberitahuan dapat
hilang sendiri setelah Anda memperbarui.

Seperti permintaan apa pun di internet, server Apple melihat alamat IP perangkat Anda
saat menjawab. Hal itu ditangani oleh Apple berdasarkan
[Kebijakan Privasi Apple](https://www.apple.com/legal/privacy/), bukan oleh kami:
GeoSweeper tidak pernah menerima alamat IP Anda, dan kami tidak memiliki server yang
dapat dijangkau oleh permintaan itu. Jika pemeriksaan gagal, misalnya karena Anda sedang
offline, tidak ada yang terjadi dan aplikasi mencoba lagi nanti.

## Izin

Satu-satunya izin yang pernah diminta GeoSweeper adalah izin untuk mengirim notifikasi,
untuk dua pengingat yang dijelaskan di atas. Aplikasi ini tidak pernah meminta akses ke
kamera, perpustakaan foto, mikrofon, lokasi, kontak, kalender, data kesehatan, atau data
gerakan. Ini sesuai dengan `Info.plist` aplikasi: tidak ada satu pun entri deskripsi
penggunaan di dalamnya, karena izin notifikasi tidak memerlukannya.

## Pembelian

GeoSweeper gratis untuk diunduh, dan masing-masing dari keempat modenya memiliki uji
coba gratisnya sendiri. 5 negara pertama Anda — di peta mana pun, tingkat mana pun,
termasuk Beginner — gratis dimainkan, dan setelah Anda memainkan sebuah negara, negara
itu tetap dapat dimainkan ulang selamanya, di kedua peta, bahkan setelah uji coba itu
habis. Mode Classic memberi Anda 5 permainan gratis dengan cara yang sama. Infinite
Tower gratis hingga baris 5, baik di menara Normal maupun di menara Expert. Reverse
Minesweeper memungkinkan Anda membuka 2 teka-teki berbeda secara gratis, dan teka-teki
apa pun yang sudah Anda buka tetap dapat dimainkan ulang selamanya. Di luar batas-batas
itu, ada empat pembelian terpisah dan satu paket, semuanya sekali bayar, non-konsumabel,
ditawarkan melalui StoreKit milik Apple dan diproses sepenuhnya oleh Apple:

- **All Countries** — membuka secara permanen ke-204 negara di peta Normal maupun peta
  Expert.
- **Classic Lifetime** — membuka secara permanen permainan Classic tanpa batas setelah
  5 permainan gratis Anda habis.
- **Infinite Tower Lifetime** — membuka secara permanen pendakian melewati baris 5 di
  kedua menara.
- **Unlock Reverse** — membuka secara permanen teka-teki Reverse Minesweeper untuk
  setiap negara.
- **Unlock Everything** — satu pembelian yang memberikan keempat pembelian di atas
  sekaligus. Paket ini hanya ditawarkan selama Anda belum memiliki satu pun dari
  keempatnya.

Tidak satu pun dari pembelian ini diperpanjang, dan GeoSweeper tidak menawarkan
langganan dalam bentuk apa pun.

Apple, bukan GeoSweeper, yang memproses setiap pembayaran. Tidak ada nomor kartu, alamat
penagihan, atau kredensial Apple Account yang pernah terlihat oleh kami — StoreKit hanya
memberi tahu aplikasi apa yang dibutuhkannya untuk menampilkan paywall dan memberikan
akses: harga yang ditampilkan, dan apakah Anda saat ini memiliki setiap item.
Jawaban-jawaban itu tetap berada di perangkat Anda; GeoSweeper tidak menjalankan server
pembelian sendiri dan tidak punya tempat untuk mengirimkannya. Memulihkan pembelian
meminta Apple untuk mengonfirmasi ulang apa yang dimiliki Apple Account Anda dan
menerapkan jawabannya secara lokal — tidak membuat atau mengirimkan catatan baru apa
pun.

Lihat juga [App Store & Privacy](https://www.apple.com/legal/privacy/data/en/appstore/),
[Media Services Terms](https://www.apple.com/legal/internet-services/itunes/), dan
[Standard EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/) dari
Apple, yang mengatur pembelian itu sendiri.

## Komunikasi dukungan

Jika Anda mengirim email ke ivnsjdev@gmail.com, kami menerima alamat email Anda, apa pun
yang Anda tulis, dan lampiran apa pun yang Anda pilih untuk ditambahkan. Kami
menggunakannya hanya untuk membalas Anda dan memperbaiki masalah yang Anda laporkan —
dasar hukum kami adalah kepentingan sah kami untuk menanggapi orang yang menghubungi
kami. Kotak surat itu adalah akun Gmail standar, yang diproses oleh Google LLC
berdasarkan [Kebijakan Privasi Google](https://policies.google.com/privacy), dan di-host
pada infrastruktur yang mungkin berada di luar negara Anda sendiri, itulah sebabnya
transfer tersebut diungkapkan di sini. Kami menyimpan email dukungan hingga 24 bulan
lalu menghapusnya; Anda dapat meminta kami menghapus email tertentu lebih awal kapan
saja dengan menulis ke alamat yang sama.

## Tautan eksternal

Paywall GeoSweeper menautkan ke kebijakan privasi situs ini dan ke Standard EULA milik
Apple. Settings dapat menautkan ke halaman tulis ulasan di App Store dan, saat pembaruan
tersedia, ke halaman GeoSweeper di App Store. Tidak ada data pengguna atau pengenal
khusus aplikasi yang ditambahkan ke tautan mana pun — semuanya URL biasa, sama untuk
semua orang.

## Tidak ada yang dipertaruhkan

GeoSweeper tidak memiliki mata uang dalam aplikasi, tidak ada loot, tidak ada undian
berhadiah, dan tidak ada fitur di mana suatu hasil dipertaruhkan. Setiap pembelian
adalah harga tetap yang diungkapkan untuk akses permanen ke konten; tidak ada yang bisa
dimenangkan, hilang, atau dijudikan.

## Apa yang TIDAK kami lakukan

- Tidak ada analitik, pelaporan kerusakan, atau telemetri dalam bentuk apa pun
- Tidak ada iklan, tidak ada jaringan iklan, dan tidak ada pengenal iklan
- Tidak ada pelacakan lintas aplikasi atau lintas situs, dan tidak ada pialang data
- Tidak ada akun, tidak ada proses masuk, tidak ada kata sandi
- Tidak ada server notifikasi push — kedua pengingat dijadwalkan di perangkat Anda
- Tidak ada akses ke kamera, perpustakaan foto, mikrofon, kontak, lokasi tepat maupun
  perkiraan, atau data kesehatan
- Tidak ada pelatihan model machine learning menggunakan data Anda
- Tidak ada SDK pihak ketiga dalam bentuk apa pun — satu-satunya kode di aplikasi ini
  adalah milik kami sendiri

Ini sesuai dengan label "Data Not Collected (data tidak dikumpulkan)" yang dimiliki
GeoSweeper di App Store.

## Retensi dan penghapusan

Menghapus aplikasi akan menghapus setiap file yang disimpannya di perangkat Anda —
pengaturan, catatan per negara Anda di kedua peta, riwayat Classic, progres Reverse
Minesweeper, dan kedua pendakian Infinite Tower — serta membatalkan pengingat yang masih
terjadwal, seketika dan sepenuhnya, karena tidak pernah ada salinan di server yang kami
simpan atau perlu kami hapus di pihak kami. Cadangan perangkat iCloud yang dibuat
sebelum penghapusan mungkin masih berisi salinan; cadangan itu sepenuhnya berada di
bawah kendali Anda melalui **Settings → your name → iCloud → Manage Account Storage** di
perangkat Anda. Email dukungan disimpan dan dihapus secara terpisah, seperti dijelaskan
di atas.

## Hak Anda

Karena GeoSweeper tidak menyimpan salinan data dalam aplikasi Anda, hak akses, koreksi,
ekspor, dan penghapusan yang dijelaskan oleh GDPR, UK GDPR, dan CCPA/CPRA adalah hak
yang sudah Anda jalankan secara langsung, di perangkat Anda sendiri — tidak ada catatan
di sini yang perlu kami berikan atau hapus atas nama Anda. Satu-satunya hal yang kami
simpan adalah email dukungan yang Anda kirimkan kepada kami, dan Anda dapat meminta
untuk melihat, memperbaiki, atau menghapusnya kapan saja dengan menulis ke
ivnsjdev@gmail.com. Kami tidak menjual atau membagikan informasi pribadi untuk iklan
perilaku lintas konteks, dan tidak pernah melakukannya. Jika Anda yakin kami telah salah
menangani data Anda, Anda berhak mengajukan keluhan kepada otoritas perlindungan data
setempat.

## Anak-anak

GeoSweeper memiliki rating usia yang sesuai untuk khalayak umum dan tidak ditujukan
khusus untuk anak-anak. Kami tidak dengan sengaja mengumpulkan informasi pribadi dari
siapa pun, termasuk anak-anak di bawah 13 tahun, dan tidak ada apa pun di aplikasi yang
dapat melakukannya — tidak ada obrolan, tidak ada fitur berbagi, tidak ada fitur sosial,
tidak ada iklan, dan tidak ada akun yang dapat digunakan pihak ketiga untuk menjangkau
anak.

## Perubahan pada kebijakan ini

Jika kebijakan ini berubah, tanggal di bagian atas akan ikut berubah, dan perubahan
material pada apa yang dilakukan GeoSweeper terhadap data juga akan dicatat dalam
catatan rilis pembaruan tersebut.

Pembaruan 7 Desember 2026 menambahkan dua pengingat opsional dan pemeriksaan pembaruan
sekali sehari, serta mencakup Reverse Minesweeper, menara Normal dan Expert, dan paket
Unlock Everything.

## Kontak

ivnsjdev@gmail.com
