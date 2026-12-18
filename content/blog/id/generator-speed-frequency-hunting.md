---
title: "Mengapa Kecepatan atau Frekuensi Generator Diesel Berfluktuasi (Berburu): Pemeriksaan Pasokan Bahan Bakar, Governor, dan Aktuator"
date: "2026-12-18"
excerpt: "Saat jarum frekuensi naik turun dan mesin berdenyut atau berburu, masalah biasanya berada di sisi pengatur kecepatan mesin, bukan di alternator. Panduan ini memisahkan gangguan pasokan bahan bakar dari gangguan governor dan actuator, menyusun pemeriksaan sesuai urutan lapangan, dan menjelaskan bagaimana kecepatan tidak stabil memengaruhi beban yang terhubung."
image: "/images/blog/generator-speed-frequency-hunting.jpg"
---

![Genset diesel rangka terbuka Cummins di halaman pabrik: terlihat mesin, radiator, alternator, dan panel kontrol](/images/blog/generator-speed-frequency-hunting.jpg)

Pada generator siaga yang sehat, frekuensi tetap stabil di 50 Hz (1500 rpm untuk set empat kutub), dan jarum tegangan serta arus bergerak tenang. Gambaran berbeda muncul ketika frekuensi berfluktuasi naik turun, mesin berdenyut, dan set mulai berburu atau berputar siklus: jarum bergerak bolak-balik, warna asap berubah mengikuti denyut, dan kontaktor atau relai dapat bergetar akibat fluktuasi. Panduan ini mengikuti pertanyaan purna jual dan praktik bank beban yang tercatat di pabrik Yangzhou kami. Fokusnya pada sisi pengatur kecepatan mesin, serta memisahkan gangguan pasokan bahan bakar dari gangguan governor dan actuator, alih-alih memperlakukan seluruh set sebagai satu angka tak diketahui.

## 1. Seperti apa kecepatan atau frekuensi tidak stabil

Ketidakstabilan kecepatan muncul pertama pada tampilan frekuensi kontroler, lalu pada beban yang terhubung.

- **Oszilasi frekuensi:** jarum frekuensi berada di atas dan di bawah titik setel berulang kali, bukannya mempertahankan 50 Hz. Kecepatan mesin yang sesuai berosilasi di sekitar 1500 rpm. Pada set 60 Hz, kecepatan referensi adalah 1800 rpm.
- **Berburu dan asap:** mesin berdenyut, warna gas buang berubah setiap impuls, dan set tidak menetap pada putaran idle atau putaran beban yang stabil.
- **Tanda dari sisi beban:** lampu berkedip, motor dan kontaktor bereaksi terhadap fluktuasi, serta tegangan dan frekuensi bergerak bersamaan ketika mesin kekurangan pengatur kecepatan.

Memisahkan kedua sisi sejak awal membantu. Tegangan yang merosot atau runtuh di bawah beban menunjuk ke alternator atau AVR, diulas dalam [panduan: menyala tapi tidak mengalirkan daya](/blog/diesel-generator-starts-but-does-not-transfer-power-ats-breaker-and-avr-checks/). Frekuensi yang berosilasi sementara tegangan masih ada sekitar cukup menunjuk ke sisi pengatur kecepatan mesin yang dibahas di sini. Jika mesin tidak berputar sama sekali, pemeriksaan gangguan start yang terpisah ada di [panduan: tidak menyala](/blog/why-your-diesel-generator-won-t-start-7-common-causes-and-fixes/).

## 2. Pemeriksaan pertama: pasokan bahan bakar

Pasokan bahan bakar tidak merata adalah titik awal yang umum untuk berburu, karena mesin hanya dapat mempertahankan kecepatan stabil ketika bahan bakar tiba di silinder dengan laju yang konsisten.

- **Filter bahan bakar atau pemisah air tersumbat:** filter yang terbatas membuat mesin kekurangan bahan bakar secara intermiten, dan pemisah yang menampung air membuat bahan bakar tiba tidak merata. Jika pemisah harus dikuras setiap hari atau terlihat air di bahan bakar, gejala dan langkah pembersihan diulas dalam [panduan: air dalam bahan bakar diesel](/blog/water-in-diesel-generator-fuel-symptoms-sources-and-how-to-keep-the-fuel-system-clean/).
- **Kualitas bahan bakar buruk:** bahan bakar di luar spesifikasi, kontaminasi, atau campuran grade menyebabkan pembakaran tidak teratur dan kecepatan tidak stabil.
- **Udara atau air di saluran bahan bakar:** gelembung udara atau kelembapan terperangkap membuat pasokan terputus-putus, sehingga kecepatan mengendor dan mengencang setiap denyut.

Pemeriksaan berurutan: ganti filter bahan bakar, kuras dan periksa pemisah air, buang udara dari saluran, telusuri konektor atau seal longgar, dan pastikan bahan bakar yang digunakan sesuai spesifikasi mesin.

## 3. Pemeriksaan governor dan sistem pengatur kecepatan

Setelah sisi bahan bakar dikesampingkan, sistem pengatur kecepatan adalah tempat berikutnya untuk diperiksa.

- **Mekanisme governor mekanis:** pada kontrol mekanis, batang throttle longgar, penghubung aus, atau kelebihan free play membuat governor tidak dapat mengikuti beban mesin dengan cepat.
- **Setelan governor elektronik:** kontroler kecepatan elektronik yang disetel salah, keluar kalibrasi, atau kehilangan kendali dapat menghasilkan sinyal kecepatan yang naik turun.
- **Actuator dan batang penghubung:** actuator throttle dapat macet, dan batangnya dapat bengkok atau aus, sehingga rak bahan bakar tidak bergerak mulus sepanjang rentang.

Periksa batang throttle dan penghubung dari segi kekencangan dan free play, verifikasi parameter governor elektronik terhadap skema kontrol yang menyertai set, dan pastikan actuator bergerak mulus tanpa macet atau patahan dalam perjalanannya.

## 4. Pengaruh beban terhadap kecepatan

Beban juga memengaruhi cara governor harus bekerja.

- **Fluktuasi beban cepat:** start motor besar dan benturan beban berulang menurunkan kecepatan lalu membiarkannya pulih, memaksa governor memperbaiki berulang kali. Jika set trip atau kehilangan daya hanya setelah beban masuk, pemeriksaan kapasitas dan start motor diulas dalam [panduan: trip dan kehilangan daya](/blog/why-a-diesel-generator-trips-or-drops-power-under-load-capacity-fuel-supply-and-motor-starting-checks/).
- **Pengoperasian lama pada beban rendah:** penumpukan karbon dan wet stacking dari beban ringan berkepanjangan dapat membuat pembakaran tidak stabil, yang tampak sebagai putaran kasar dan kecepatan tidak merata. Penyebab dan praktik bank beban diulas dalam [panduan: underloading dan wet stacking](/blog/why-a-diesel-generator-should-not-run-on-very-low-load-underloading-wet-stacking-and-load-bank-practice/).

## 5. Urutan pemeriksaan lapangan yang disarankan

Dari yang paling umum dan mudah dijangkau menuju kontrol mesin:

1. **Catat pengamatan:** catat rentang osilasi frekuensi dan kecepatan, apakah gangguan muncul di bawah beban atau idle, dan kode alarm kontroler yang tampil di layar.
2. **Pasokan bahan bakar:** ganti filter, kuras pemisah, buang udara saluran, dan periksa kualitas bahan bakar.
3. **Penghubung mekanis:** kencangkan dan periksa batang throttle serta penghubung governor dari aus dan free play.
4. **Governor dan actuator:** verifikasi parameter governor elektronik dan periksa actuator dari macet, batang bengkok, atau perjalanan tidak merata.
5. **Beban dan tugas:** tinjau profil beban dan apakah set sudah terlalu lama berjalan sangat ringan.

## 6. Verifikasi sisi pabrik

Pabrik Yangzhou kami menguji setiap set ekspor di bawah beban pada bank beban digital 2 MW, memeriksa tegangan, frekuensi, tekanan oli, suhu pendingin, dan fungsi perlindungan di seluruh rentang beban sebelum pengiriman. Parameter governor diatur sesuai skema kontrol yang disepakati saat uji pabrik. Di lapangan, insinyur komisioning harus memverifikasi frekuensi pada kondisi stabil dan pemulihan setelah langkah beban jika kondisi memungkinkan, alih-alih menilai set hanya dari putaran idle. Pemeriksaan mesin rutin untuk setiap kunjungan bulanan tercantum dalam [daftar perawatan](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/).

## Kirimkan pengamatan kecepatan dan frekuensi Anda

Jika frekuensi generator Anda naik turun, mesin berdenyut atau berburu, atau kontroler memunculkan alarm kecepatan atau frekuensi, kirimkan pembacaan jam pemakaian, model kontroler dan pesan yang tampil, rentang osilasi frekuensi dan kecepatan, kondisi filter bahan bakar dan pemisah, serta apakah gangguan hanya muncul di bawah beban. Tim teknik kami dapat membantu menilai apakah masalah berada di pasokan bahan bakar, governor, atau actuator, serta memastikan setelan yang benar dan suku cadang pengganti untuk instalasi Anda.

[Minta Penawaran](/contact)
