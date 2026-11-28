---
title: "Genset diesel menyala tetapi tidak mengalihkan daya: pemeriksaan ATS, breaker, dan AVR"
date: "2026-11-28"
excerpt: "Jika mesin berjalan tetapi gedung tetap mati listrik, penyebab biasanya ada pada breaker keluaran, logika transfer ATS, sistem eksitasi/AVR, atau kabel beban. Panduan ini menjelaskan titik pengukuran pertama dan data yang perlu dikirim ke teknisi."
image: "/images/blog/blog-cummins-200kw-standard.jpg"
---

![Genset diesel terbuka yang disiapkan untuk pemeriksaan kelistrikan](/images/blog/blog-cummins-200kw-standard.jpg)

Genset yang menyala tetapi tidak mengambil beban adalah masalah yang berbeda dengan genset yang sama sekali tidak bisa start. Mesin sudah membuktikan bahwa ia dapat berputar, menyala, dan berjalan, tetapi pencahayaan, motor, atau peralatan proses tetap pada daya PLN, atau tetap mati setelah ATS seharusnya memindahkan bus gedung. Pada tahap ini, memeriksa aki atau bahan bakar saja tidak akan menyelesaikan masalah.

Panduan ini mengikuti urutan yang digunakan tim servis kami di lapangan: pertama memastikan alternator menghasilkan tegangan, lalu memeriksa breaker keluaran dan proteksi, kemudian sakelar transfer otomatis, dan terakhir kabel beban serta keseimbangan beban. Pengukuran kelistrikan harus dilakukan oleh teknisi listrik bersertifikat, dengan isolasi dan penguncian yang benar, probe ukur yang sesuai, serta diagram satu garis lokasi proyek.

## 1. Pisahkan “mesin berjalan” dan “daya sampai ke beban”

Sistem cadangan dapat gagal secara independen pada empat tahap:

1. Kontroler menerima sinyal kehilangan jaringan dan menghidupkan mesin.
2. Alternator membangun tegangan setelah mesin mencapai kecepatan nominal.
3. Breaker keluaran menutup dan sistem proteksi mengizinkan daya masuk ke beban.
4. ATS memindahkan bus gedung dari jaringan ke genset.

Jika mesin berjalan tetapi bus gedung tidak berubah, kerusakan bisa terjadi pada tahap mana pun setelah start. Jangan langsung menyimpulkan genset rusak sebelum mengukur tegangan di terminal alternator, breaker sisi genset, input ATS, dan terminal beban.

Catat apa yang ditampilkan kontroler: alarm, penundaan transfer, breaker terbuka, undervoltage, overcurrent, atau fase hilang. Pesan tersebut memperpendek pencarian sebelum panel dibuka.

## 2. Periksa keluaran alternator: tegangan, frekuensi, dan kecepatan

Sebelum memeriksa ATS, pastikan genset benar-benar menghasilkan listrik.

Untuk unit 50 Hz, kecepatan nominal biasanya 1500 rpm; untuk unit 60 Hz, 1800 rpm. Ukur frekuensi di kontroler atau terminal alternator. Jika frekuensi rendah atau tidak stabil, mesin mungkin tidak mencapai kecepatan nominal karena pembatasan bahan bakar, masalah governor, udara di sistem bahan bakar, atau kelebihan beban. Jika frekuensi stabil tetapi tegangan hilang atau berfluktuasi, kemungkinan kerusakan berada pada sistem eksitasi, AVR, sikat arang, kumparan medan, atau magnet sisa.

Pada alternator tanpa sikat yang lama menganggur, magnet sisa dapat hilang. Mesin berjalan normal, tetapi alternator tidak dapat membangun tegangan awal yang dibutuhkan untuk eksitasi. Hal ini didiagnosis ketika kecepatan dan bahan bakar normal, tetapi tegangan keluaran mendekati nol.

| Titik periksa | Yang diukur | Penyebab umum daya tidak keluar |
|---|---|---|
| Layar kontroler | Frekuensi, tegangan, kode alarm | Kecepatan normal tetapi tegangan nol: eksitasi atau AVR |
| Terminal alternator | Tegangan fase-fase dan fase-netral | Tidak ada tegangan di sini berarti kerusakan sebelum breaker |
| Kecepatan mesin | 1500 rpm pada 50 Hz atau 1800 rpm pada 60 Hz | Kecepatan rendah atau tidak stabil menunjuk ke bahan bakar/governor |
| Aki dan daya kontrol | Tegangan 12 V atau 24 V | Daya kontrol lemah dapat menghambat penutupan breaker atau transfer ATS |

## 3. Periksa breaker keluaran dan kuncian proteksi

Jika alternator menghasilkan tegangan yang benar tetapi beban tetap mati, titik berikutnya adalah breaker sisi genset.

Periksa apakah breaker trip ke posisi terbuka. Overcurrent, hubung singkat, gangguan tanah, atau kuncian proteksi dapat membuat mesin tetap berjalan tetapi mencegah breaker menyuplai bus. Catat indikasi trip sebelum melakukan reset. Mereset tanpa menemukan penyebab dapat mengulang trip saat pemadaman.

Periksa juga:

- Terminal breaker yang longgar, terbakar, atau berubah warna.
- Daya sirkuit penutup breaker.
- Pengaturan proteksi undervoltage, overcurrent, dan gangguan tanah.
- Penampang dan terminal kabel keluaran jika terjadi penurunan tegangan berlebihan.
- Keseimbangan tiga fase setelah beban kembali.

Start motor menghasilkan arus inrush yang besar. Jika breaker hanya trip saat motor menyala, tinjau metode start, penampang kabel, pengaturan kontroler, dan apakah kapasitas genset memenuhi kVA start motor.

## 4. Uji logika transfer ATS dan deteksi jaringan

ATS memutuskan kapan melepas jaringan, menutup kontaktor genset, dan mengembalikan bus setelah jaringan stabil. Genset dapat berjalan dengan baik tetapi ATS tidak transfer karena masalah deteksi, daya kontrol, atau kontaktor.

Periksa secara berurutan:

1. **Mode otomatis:** Pastikan kontroler dan ATS berada di mode otomatis, bukan manual atau uji.
2. **Deteksi jaringan:** Pastikan sirkuit pengukur jaringan mendeteksi kehilangan daya yang nyata. Kabel sampel putus, fase hilang, atau sinyal transformator salah dapat membuat ATS mengira jaringan masih sehat.
3. **Daya kontrol:** Sirkuit bantu ATS membutuhkan daya yang stabil. Aki lemah, sekring longgar, atau daya kontrol mati dapat menghambat kontaktor menutup.
4. **Kumparan kontaktor atau breaker:** Dengarkan apakah kontaktor transfer berenergi. Jika kumparan tidak tertarik, mungkin perlu diganti; jika tertarik tetapi bus tidak berubah, cari kontak, interlock, atau sambungan mekanis.
5. **Penundaan transfer dan kembali:** Beberapa kontroler menunggu pemanasan mesin, stabilitas jaringan, dan penundaan tetap sebelum transfer atau kembali. Pastikan pengaturan sesuai desain lokasi.
6. **Interlock mekanis:** Kontaktor jaringan dan genset tidak boleh menutup bersamaan. Interlock yang rusak atau tidak disetel benar dapat mengunci transfer genset karena alasan keamanan.

Jika jaringan kembali tetapi genset tidak berhenti, periksa sirkuit deteksi ATS dan parameter penundaan kembali kontroler secara terpisah.

## 5. Telusuri sisi beban setelah ATS

Ketika ATS menunjukkan sudah transfer tetapi peralatan tidak bekerja, lanjut ke bus beban.

Periksa apakah breaker sisi beban tertutup, terminal terpasang kencang, dan ada fase yang hilang atau tidak. Ketidakseimbangan tiga fase parah, sambungan netral longgar, atau trip kebocoran tanah dapat membuat sebagian perangkat tetap bertegangan dan sebagian lain berhenti. Untuk stopkontak satu fase, pastikan fase dan netral; untuk motor tiga fase, pastikan urutan fase dan pengaturan proteksi motor.

Jika tegangan ada di keluaran ATS tetapi tidak di panel distribusi, titik putus biasanya berada di kabel, blok terminal, breaker, atau sambungan antar titik tersebut. Ukur tegangan di setiap langkah yang dapat diakses, jangan berasumsi kabel baik.

## 6. Bedakan gangguan tegangan dan gangguan mesin

Pola gejala membantu mengidentifikasi sisi sistem:

- **Frekuensi dan tegangan berfluktuasi bersamaan:** Periksa bahan bakar, filter, hambatan udara, governor, aktuator, dan perubahan beban.
- **Frekuensi stabil, tegangan berfluktuasi atau turun saat diberi beban:** Periksa AVR, kumparan medan, sikat pada alternator bersikat, sambungan eksitasi longgar, dan keseimbangan fase.
- **Tegangan normal di alternator, hilang di ATS:** Fokus pada breaker, kuncian proteksi, kabel kontrol, dan kontak ATS.
- **ATS sudah transfer tetapi panel beban mati:** Periksa breaker hilir, terminal, kontinuitas fase, dan proteksi netral/tanah.

## 7. Persiapkan sebelum memanggil teknisi

Paket diagnosa yang jelas memperpendek waktu perbaikan. Kumpulkan:

- Kode alarm dan riwayat alarm kontroler.
- Tegangan di terminal alternator, input/output ATS, dan panel terdampak.
- Frekuensi, kecepatan mesin, dan jam operasi.
- Tegangan aki atau daya kontrol.
- Diagram satu garis, model ATS, dan pengaturan breaker.
- Foto layar kontroler, lemari ATS, dan terminal kabel.
- Apakah masalah muncul saat start pertama, setelah lama menganggur, atau hanya saat motor start.

Pabrik kami di Yangzhou menguji setiap unit ekspor di bawah beban pada bank beban digital 2 MW sebelum pengiriman, dengan memeriksa tegangan, frekuensi, tekanan oli, suhu pendingin, dan fungsi proteksi di seluruh rentang beban. Garansi standar pabrik mencakup satu tahun atau 1000 jam operasi, mana yang tercapai lebih dulu; kondisi mesin, alternator, dan kontroler mengikuti kontrak pembelian dan dokumen garansi. Di lapangan, instalasi kabel, pengaturan ATS, penampang kabel, dan keseimbangan beban tetap harus sesuai desain proyek.

## Pemeriksaan terkait dan langkah berikutnya

Jika genset Anda sama sekali tidak start, tinjau penyebab umum di [panduan diagnosa genset diesel](/blog/why-your-diesel-generator-won-t-start-7-common-causes-and-fixes/). Untuk pencegahan rutin, ikuti [daftar perawatan bulanan genset](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/). Unit terbuka seperti [genset diesel Cummins 200–290 kW tipe terbuka](/products/cummins-200-290kw-open-diesel-generator/) sering digunakan ketika ruang proyek menyediakan kanopi, ventilasi, dan panel ATS sendiri.

Kirim daftar beban, diagram satu garis, kode alarm kontroler, dan pembacaan tegangan yang sudah diukur. Tim teknik kami dapat membantu mengidentifikasi apakah masalahnya pada kerusakan eksitasi alternator, transfer ATS, trip proteksi, atau kerusakan kabel di sisi beban sebelum layanan lapangan dijadwalkan.
