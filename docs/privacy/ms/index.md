# Dasar Privasi untuk GeoSweeper

**Tarikh berkuatkuasa:** 7 Disember 2026

**Terakhir dikemas kini:** 8 Disember 2026

## Versi ringkas

GeoSweeper tidak mengumpul, menghantar, menjual atau berkongsi sebarang maklumat
peribadi. Setiap papan yang anda mainkan, setiap tetapan yang anda pilih dan setiap
negara yang telah anda selesaikan disimpan hanya pada peranti anda. Tiada apa-apa yang
dihantar kepada kami, dan memang tiada akaun yang perlu dicipta sejak awal lagi.
GeoSweeper hanya bersambung kepada apa-apa dalam tiga keadaan: StoreKit berhubung dengan
Apple apabila anda membuat atau memulihkan pembelian, semakan App Store sekali sehari
untuk melihat sama ada terdapat versi GeoSweeper yang lebih baharu, dan halaman yang
sengaja anda buka daripada pautan di dalam apl (laman ini, App Store, atau halaman
undang-undang Apple sendiri). Ketiga-tiganya diterangkan di bawah, dan tiada satu pun
daripadanya membawa kemajuan anda atau sebarang pengecam tentang anda. Dua peringatan
yang boleh dihantar oleh GeoSweeper dijadualkan pada peranti anda dan tidak pernah
melalui pelayan.

## Siapa kami

GeoSweeper dibangunkan oleh Ivan Cayabyab. Soalan tentang dasar ini atau apl boleh
dihantar ke ivnsjdev@gmail.com.

## Apa yang disimpan oleh apl, dan di mana

Semua di bawah ini hanya berada pada peranti anda, di salah satu daripada tiga tempat:
`UserDefaults` (nilai tetapan kecil), fail JSON dalam folder Application Support milik
apl itu sendiri, atau pangkalan data SQLite setempat.

| Apa | Storan utama | Dihantar secara automatik kepada kami? |
|---|---|---|
| Tetapan paparan — tema papan, warna neon, kesan letupan, bunyi letupan, unjuran peta (glob atau rata), kesukaran peta (Normal atau Expert), kesukaran Infinite Tower (Normal atau Expert), bunyi dan haptik hidup/mati | `UserDefaults` | Tidak |
| Bahasa yang telah anda pilih di dalam apl | `UserDefaults` | Tidak |
| Mod yang terakhir anda mainkan, dan skrin alu-aluan serta skrin cara bermain yang telah anda lihat | `UserDefaults` | Tidak |
| Negara yang terakhir anda mulakan pada setiap peta, supaya pintasan **Continue** boleh membawa anda kembali ke sana | `UserDefaults` | Tidak |
| Saiz papan dan kesukaran yang terakhir anda pilih dalam mod Classic | `UserDefaults` | Tidak |
| Kemajuan Reverse Minesweeper — teka-teki yang telah anda buka, yang telah anda selesaikan, dan yang terakhir anda buka | `UserDefaults` | Tidak |
| Rekod gesaan penilaian — tarikh GeoSweeper meminta iOS memaparkan helaian penilaian asli, dan pencapaian mana yang mencetuskan gesaan terakhir | `UserDefaults` | Tidak |
| Rekod semakan kemas kini — bila GeoSweeper terakhir menyemak App Store, nombor versi terbaharu yang dilihatnya di sana, dan notis kemas kini mana yang telah anda lihat atau sembunyikan | `UserDefaults` | Tidak |
| Pembilang percubaan percuma — berapa banyak daripada 5 negara peta percuma dan 5 permainan Classic percuma anda yang telah digunakan | `UserDefaults` | Tidak |
| Rekod setiap negara — menang, kalah, masa terbaik dan bila anda membukanya, bagi setiap negara yang telah anda mainkan, disimpan berasingan untuk setiap peta | Dua fail JSON dalam folder Application Support apl: `progress.json` untuk Expert dan `progress-normal.json` untuk Normal | Tidak |
| Sejarah mod Classic — saiz papan, kesukaran, bilangan periuk api, masa dan keputusan menang atau kalah bagi setiap permainan Classic yang tamat | Satu fail JSON (`Classic/history.json`) dalam folder Application Support apl | Tidak |
| Kemajuan Infinite Tower — baris yang telah anda capai, paparan yang disimpan, dan baris yang telah anda selesaikan, disimpan berasingan untuk setiap menara | Dua pangkalan data SQLite setempat: `Tower/world.sqlite` untuk Expert dan `Tower/world-normal.sqlite` untuk Normal | Tidak |
| Peringatan yang anda benarkan — dua pemberitahuan berjadual yang diterangkan di bawah | Penjadual pemberitahuan iOS sendiri, pada peranti anda | Tidak |

Tiada satu pun daripada ini dihantar, dijual atau dikongsi dengan sesiapa, termasuk
kami. Trafik StoreKit sendiri, semakan kemas kini, dan pautan luar yang anda ketik
(semuanya diterangkan di bawah) tidak membawa apa-apa daripadanya. Sandaran peranti iOS
mungkin termasuk fail-fail ini sebagai sebahagian daripada sandaran apl secara
keseluruhan — sandaran itu dimulakan oleh anda atau oleh iOS, tidak pernah oleh
GeoSweeper, dan ia kekal di mana sahaja anda menghantarnya (iCloud atau komputer anda),
bukan pada kami.

## Tiada akaun, tiada log masuk, tiada awan

GeoSweeper tidak pernah meminta nama, alamat e-mel, nombor telefon, tarikh lahir atau
sebarang maklumat pengenalan lain — tiada apa-apa untuk log masuk, kerana tiada akaun.
Kemajuan anda tidak disegerakkan melalui iCloud, CloudKit atau mana-mana perkhidmatan
lain: ia hanya berada pada peranti yang anda gunakan untuk bermain. Mainkan negara yang
sama pada peranti kedua dan ia bermula semula di sana, kerana tiada salinan pelayan di
mana-mana untuk disegerakkan.

## Perkara yang sengaja tidak disimpan

Papan yang sedang anda mainkan — setiap petak yang anda buka, setiap bendera yang anda
pasang — hanya disimpan dalam memori semasa anda bermain. Ini benar pada peta (Normal
atau Expert), dalam mod Classic, dan dalam Reverse Minesweeper, di mana periuk api yang
anda letakkan pada teka-teki yang belum diselesaikan tidak disimpan. Tutup apl di
tengah-tengah permainan dan papan itu hilang; ia tidak pernah ditulis ke cakera, dan
tiada simpanan automatik untuk menyambung semula papan yang belum selesai. Hanya
permainan yang *tamat* (menang atau kalah) mengemas kini rekod setiap negara atau
sejarah Classic, dan hanya teka-teki yang berjaya diselesaikan menandakan teka-teki
Reverse Minesweeper sebagai selesai. Infinite Tower ialah satu-satunya pengecualian, dan
ini memang direka begitu: baris tempat anda berada disimpan selepas setiap langkah,
seperti yang diterangkan di atas.

## Satu perkara yang kedengaran seperti bukan setempat

Kali pertama anda melancarkan apl, peta dibuka berhampiran negara anda sendiri — pada
negara itu, atau pada negara kecil yang berdekatan, supaya papan pertama cepat
diselesaikan. Ini datang daripada **tetapan wilayah** peranti anda (negara yang
dikaitkan dengan bahasa dan tempatan anda, sama seperti yang digunakan iOS untuk memilih
papan kekunci dan kalendar) — bukan daripada GPS, Wi-Fi atau sebarang bentuk penjejakan
lokasi lain. GeoSweeper tidak meminta akses lokasi dan tidak dapat membaca koordinat
anda walaupun ia mahu.

## Peringatan

Pada skrin alu-aluan kali pertama anda membuka GeoSweeper, iOS bertanya sama ada apl
boleh menghantar pemberitahuan kepada anda. Inilah satu-satunya kali GeoSweeper
bertanya, dan anda boleh menolak; apl berfungsi sama sahaja dalam kedua-dua keadaan.
Jika anda membenarkannya, GeoSweeper menjadualkan paling banyak dua peringatan: satu
tiga hari selepas anda terakhir membuka apl, dan satu lagi tujuh hari selepas itu,
setiap satunya dihantar pada pukul 7 malam waktu tempatan anda. Setiap kali anda membuka
apl, kedua-duanya ditangguhkan, jadi sesiapa yang terus bermain tidak akan melihat
mana-mana satu pun, dan selepas yang kedua tiada lagi peringatan.

Peringatan ini ialah pemberitahuan setempat: ia dijadualkan pada peranti anda oleh iOS
sendiri, bukan dihantar dari pelayan, dan GeoSweeper tidak mempunyai perkhidmatan
pemberitahuan tolak, tiada token peranti, dan tiada cara untuk menghantar apa-apa kepada
anda dari luar apl. Teksnya tetap — jemputan ringkas untuk kembali ke peta — dan tidak
mengandungi angka kemajuan atau apa-apa yang bersifat promosi. Anda boleh mematikannya
pada bila-bila masa dalam **Settings → Notifications → GeoSweeper** pada peranti anda;
apl tidak akan bertanya lagi.

## Menyemak kemas kini

Paling banyak sekali sehari, apabila anda membuka GeoSweeper, ia bertanya kepada
perkhidmatan carian App Store awam Apple (`itunes.apple.com/lookup`) versi GeoSweeper
mana yang kini berada di App Store. Permintaan itu hanya membawa ID App Store milik
GeoSweeper sendiri, yang sama untuk semua orang — tiada akaun, tiada pengecam peranti,
tiada kemajuan, dan tiada apa-apa tentang cara anda bermain. Jawapannya ialah nombor
versi. Jika ia lebih baharu daripada versi yang sedang anda jalankan, satu titik muncul
pada butang Settings dan notis dalam Settings menawarkan pautan ke halaman App Store.
Nombor versi disimpan pada peranti anda, supaya notis boleh hilang dengan sendirinya
selepas anda mengemas kini.

Seperti mana-mana permintaan di internet, pelayan Apple melihat alamat IP peranti anda
apabila ia menjawab. Itu dikendalikan oleh Apple di bawah
[Dasar Privasi Apple](https://www.apple.com/legal/privacy/), bukan oleh kami: GeoSweeper
tidak pernah menerima alamat IP anda, dan kami tiada pelayan untuk dicapai oleh
permintaan itu. Jika semakan gagal, contohnya kerana anda di luar talian, tiada apa-apa
berlaku dan apl mencuba lagi kemudian.

## Kebenaran

Satu-satunya kebenaran yang pernah diminta oleh GeoSweeper ialah untuk menghantar
pemberitahuan, bagi dua peringatan yang diterangkan di atas. Ia tidak pernah meminta
kamera, pustaka foto, mikrofon, lokasi, kenalan, kalendar, data kesihatan atau data
gerakan. Ini sepadan dengan `Info.plist` apl: tiada satu pun entri penerangan penggunaan
di dalamnya, kerana kebenaran pemberitahuan tidak memerlukannya.

## Pembelian

GeoSweeper percuma untuk dimuat turun, dan setiap satu daripada empat modnya mempunyai
percubaan percumanya sendiri. 5 negara pertama anda — pada mana-mana peta, mana-mana
peringkat, termasuk Beginner — percuma untuk dimainkan, dan sebaik sahaja anda telah
memainkan sesebuah negara, ia kekal boleh dimainkan semula buat selamanya, pada
kedua-dua peta, walaupun selepas percubaan itu habis. Mod Classic memberi anda 5
permainan percuma dengan cara yang sama. Infinite Tower percuma sehingga baris 5, pada
menara Normal dan juga menara Expert. Reverse Minesweeper membolehkan anda membuka 2
teka-teki berbeza secara percuma, dan mana-mana teka-teki yang telah anda buka kekal
boleh dimainkan semula buat selamanya. Selepas had tersebut, terdapat empat pembelian
berasingan dan satu himpunan, semuanya sekali beli, tidak boleh guna habis, ditawarkan
melalui StoreKit Apple dan diproses sepenuhnya oleh Apple:

- **All Countries** — membuka kunci kesemua 204 negara secara kekal pada kedua-dua peta
  Normal dan Expert.
- **Classic Lifetime** — membuka kunci permainan Classic tanpa had secara kekal selepas
  5 permainan percuma anda habis.
- **Infinite Tower Lifetime** — membuka kunci pendakian melepasi baris 5 secara kekal
  pada kedua-dua menara.
- **Unlock Reverse** — membuka kunci teka-teki Reverse Minesweeper secara kekal untuk
  setiap negara.
- **Unlock Everything** — satu pembelian yang memberikan keempat-empat di atas sekali
  gus. Ia hanya ditawarkan selagi anda tidak memiliki mana-mana satu daripada
  keempat-empatnya.

Tiada satu pun daripadanya diperbaharui, dan GeoSweeper tidak menawarkan sebarang jenis
langganan.

Apple, bukan GeoSweeper, memproses setiap pembayaran. Tiada nombor kad, alamat
pengebilan atau bukti kelayakan Apple Account yang pernah kelihatan kepada kami —
StoreKit hanya memberitahu apl apa yang diperlukannya untuk memaparkan paywall dan
memberikan akses: harga untuk dipaparkan, dan sama ada anda kini memiliki setiap item.
Jawapan tersebut kekal pada peranti anda; GeoSweeper tidak menjalankan pelayan
pembeliannya sendiri dan tiada tempat untuk menghantarnya. Memulihkan pembelian meminta
Apple mengesahkan semula apa yang dimiliki oleh Apple Account anda dan menggunakan
jawapannya secara setempat — ia tidak mencipta atau menghantar sebarang rekod baharu.

Lihat juga [App Store & Privacy](https://www.apple.com/legal/privacy/data/en/appstore/),
[Media Services Terms](https://www.apple.com/legal/internet-services/itunes/) dan
[Standard EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/)
Apple, yang mengawal pembelian itu sendiri.

## Komunikasi sokongan

Jika anda menghantar e-mel ke ivnsjdev@gmail.com, kami menerima alamat e-mel anda, apa
sahaja yang anda tulis, dan sebarang lampiran yang anda pilih untuk ditambah. Kami
menggunakannya hanya untuk membalas anda dan membetulkan masalah yang anda tulis kepada
kami — asas sah kami ialah kepentingan sah kami untuk membalas orang yang menghubungi
kami. Peti mel itu ialah akaun Gmail standard, diproses oleh Google LLC di bawah
[Dasar Privasi Google](https://policies.google.com/privacy), dan dihoskan pada
infrastruktur yang mungkin terletak di luar negara anda sendiri, sebab itulah pemindahan
tersebut didedahkan di sini. Kami menyimpan e-mel sokongan sehingga 24 bulan dan
kemudian memadamkannya; anda boleh meminta kami memadamkan e-mel tertentu lebih awal
pada bila-bila masa dengan menulis ke alamat yang sama.

## Pautan luar

Paywall GeoSweeper memaut ke dasar privasi laman ini sendiri dan ke Standard EULA Apple.
Settings boleh memaut ke halaman tulis ulasan App Store dan, apabila kemas kini
tersedia, ke halaman GeoSweeper di App Store. Tiada data pengguna atau pengecam khusus
apl ditambahkan pada mana-mana pautan ini — semuanya URL biasa, sama untuk semua orang.

## Tiada apa untuk dipertaruhkan

GeoSweeper tiada mata wang dalam apl, tiada loot, tiada cabutan bertuah, dan tiada ciri
di mana sesuatu keputusan dipertaruhkan. Setiap pembelian ialah harga tetap yang
didedahkan untuk akses kekal kepada kandungan; tiada apa-apa yang boleh dimenangi,
hilang atau dijudikan.

## Apa yang TIDAK kami lakukan

- Tiada analitik, laporan ranap atau telemetri dalam apa jua bentuk
- Tiada iklan, tiada rangkaian iklan dan tiada pengecam pengiklanan
- Tiada penjejakan merentas apl atau merentas laman, dan tiada broker data
- Tiada akaun, tiada log masuk, tiada kata laluan
- Tiada pelayan pemberitahuan tolak — kedua-dua peringatan dijadualkan pada peranti anda
- Tiada kamera, pustaka foto, mikrofon, kenalan, lokasi tepat atau anggaran, atau data
  kesihatan
- Tiada latihan model pembelajaran mesin menggunakan data anda
- Tiada SDK pihak ketiga dalam apa jua bentuk — satu-satunya kod dalam apl ini ialah kod
  kami sendiri

Ini sepadan dengan label "Data Not Collected (data tidak dikumpul)" yang dibawa oleh
GeoSweeper di App Store.

## Pengekalan dan pemadaman

Memadamkan apl memadamkan setiap fail yang disimpannya pada peranti anda — tetapan,
rekod setiap negara anda pada kedua-dua peta, sejarah Classic, kemajuan Reverse
Minesweeper, dan kedua-dua pendakian Infinite Tower — dan membatalkan sebarang
peringatan yang masih dijadualkan, serta-merta dan sepenuhnya, kerana tidak pernah ada
salinan pelayan untuk kami simpan atau padamkan di pihak kami. Sandaran peranti iCloud
yang dibuat sebelum pemadaman mungkin masih mengandungi salinan; sandaran itu sepenuhnya
di bawah kawalan anda melalui **Settings → your name → iCloud → Manage Account Storage**
pada peranti anda. E-mel sokongan disimpan dan dipadamkan secara berasingan, seperti
yang diterangkan di atas.

## Hak anda

Oleh sebab GeoSweeper tidak menyimpan salinan data dalam apl anda, hak akses,
pembetulan, eksport dan pemadaman yang diterangkan oleh GDPR, UK GDPR dan CCPA/CPRA
ialah hak yang sudah anda laksanakan secara langsung, pada peranti anda sendiri — tiada
rekod di sini untuk kami kemukakan atau padamkan bagi pihak anda. Satu-satunya perkara
yang kami simpan ialah e-mel sokongan yang telah anda hantar kepada kami, dan anda boleh
meminta untuk melihat, membetulkan atau memadamkannya pada bila-bila masa dengan menulis
ke ivnsjdev@gmail.com. Kami tidak menjual atau berkongsi maklumat peribadi untuk
pengiklanan tingkah laku rentas konteks, dan tidak pernah berbuat demikian. Jika anda
percaya kami telah salah mengendalikan data anda, anda berhak membuat aduan kepada pihak
berkuasa perlindungan data tempatan anda.

## Kanak-kanak

GeoSweeper mempunyai penarafan umur yang sesuai untuk khalayak umum dan tidak ditujukan
khusus kepada kanak-kanak. Kami tidak dengan sengaja mengumpul maklumat peribadi
daripada sesiapa, termasuk kanak-kanak di bawah 13 tahun, dan tiada apa-apa dalam apl
yang boleh berbuat demikian — tiada sembang, tiada perkongsian, tiada ciri sosial, tiada
iklan, dan tiada akaun yang boleh digunakan oleh pihak ketiga untuk menghubungi
kanak-kanak.

## Perubahan kepada dasar ini

Jika dasar ini berubah, tarikh di bahagian atas akan berubah bersamanya, dan perubahan
material kepada apa yang dilakukan GeoSweeper dengan data juga akan dinyatakan dalam
nota keluaran kemas kini tersebut.

Kemas kini 7 Disember 2026 menambah dua peringatan pilihan dan semakan kemas kini sekali
sehari, serta merangkumi Reverse Minesweeper, menara Normal dan Expert, dan himpunan
Unlock Everything.

## Hubungi

ivnsjdev@gmail.com
