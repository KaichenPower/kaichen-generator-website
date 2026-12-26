---
title: "Genset diesel: tegangan berfluktuasi atau turun saat berbeban — urutan diagnosis yang praktis"
date: "2026-12-26"
excerpt: "Tegangan yang tidak stabil pada genset diesel hampir selalu disalahkan pada regulator AVR, padahal AVR hanya satu dari tujuh kemungkinan penyebab. Artikel ini menetapkan urutan pengukuran yang tetap: dua titik ukur yang benar, «uji frekuensi», cabang mesin, cabang eksitasi, cabang beban dan bentuk gelombang — lengkap dengan toleransi yang menentukan apakah unit benar-benar bermasalah."
image: "/images/blog/generator-voltage-fluctuation.jpg"
---

![Genset diesel tipe terbuka dengan mesin, alternator dan kabinet kontrol di atas rangka dasar di bengkel perakitan](/images/blog/generator-voltage-fluctuation.jpg)

Keluhan datang setiap minggu dengan kata-kata yang sama, tetapi menggambarkan dua kerusakan berbeda. Kadang berupa gerakan: lampu di bengkel naik-turun sepanjang hari, jarum voltmeter tidak pernah tenang, dan pencatat tegangan menunjukkan ayunan lambat antara 388 dan 412 V pada unit berating 400 V. Kadang berupa penurunan: tegangan bertahan tepat 400 V sampai kompresor atau mesin las menyala, lalu jatuh satu atau dua detik sebelum kembali. Keluhan pertama adalah masalah regulasi. Keluhan kedua biasanya masalah beban atau cadangan eksitasi. Keduanya tertukar karena sama-sama dilaporkan sebagai «tegangan tidak stabil» dan karena keduanya sering dijawab dengan mengganti AVR.

Kami mengganti lebih sedikit AVR daripada yang diperkirakan pelanggan. Dalam laporan purnajual unit yang dirakit di pabrik kami di Yangzhou, tegangan tidak stabil paling sering berakhir pada terminal pengukuran yang kendor, sikat arang yang aus, saluran bahan bakar yang menghisap udara, fasa yang kelebihan beban, atau kabel yang sejak awal terlalu tipis untuk jaraknya. Mengganti AVR menyamarkan gejala beberapa hari ketika penyebab sebenarnya adalah terminal yang intermiten, dan itulah sebabnya keluhan yang sama kembali setelah musim hujan berikutnya.

Berikut adalah urutan yang kami pakai di lapangan, dalam rangkaian yang menyingkirkan paling banyak penyebab dengan pekerjaan paling sedikit. Ini mengasumsikan unit tiga fasa 400/230 V, 50 Hz, tetapi logikanya berlaku untuk mesin 380 V, 415 V dan 60 Hz.

## Seperti apa unit yang sehat sebenarnya

Sebelum sesuatu disebut kerusakan, sebaiknya disepakati angka yang dihasilkan unit sehat. Dengan regulator kecepatan elektronik yang bekerja dan AVR yang bekerja:

- **Kondisi mantap, beban tetap:** tegangan antar-fasa dalam kisaran ±1–2 % dari nilai nominal, dan nyaman di dalam ±5 % yang diterima sebagian besar kontrak pasokan.
- **Frekuensi:** dalam ±0,5 % dari nominal, yakni 49,75–50,25 Hz untuk unit 50 Hz. Regulator mekanis boleh sedikit lebih longgar saat beban berubah bertingkat, tetapi harus tenang dalam beberapa detik.
- **Penurunan sesaat saat motor start langsung:** jatuh sekitar 10–25 % dari tegangan nominal, pulih dalam satu sampai dua detik. Penurunan dalam kisaran itu adalah fisika normal, bukan cacat.
- **Keseimbangan antar-fasa:** tegangan fasa berbeda sekitar 1–2 % satu sama lain pada arus fasa yang serupa.

Jika lokasi tidak bisa menyebutkan ambang ini, perdebatan apakah unit bermasalah tidak akan pernah selesai. Catatan commissioning dengan empat pembacaan ini di bawah beban yang diketahui lebih bernilai daripada pendapat apa pun di kemudian hari.

## Langkah 1 — Ukur di dua titik, bukan satu

Sore yang paling banyak terbuang adalah sore yang dipakai menguji genset yang tidak pernah menjadi penyebabnya. Ukur tegangan di terminal genset dan sekali lagi di beban, pada saat yang sama dan pada beban yang sama.

Jika tegangan terminal stabil sementara tegangan di ujung beban turun, genset meregulasi dengan benar dan kesalahannya ada pada penyaluran: penampang kabel terhadap panjang, terminal kabel yang terlalu kecil, konduktor aluminium pada busbar tembaga tanpa antarmuka bimetal, atau jalur panjang berarus tinggi di mana penurunan dua sampai tiga persen menjadi kedipan yang terlihat. Penurunan pada feeder sebaiknya tetap di bawah sekitar 3 % pada beban penuh, dan di bawah 5 % bahkan pada jalur panjang. Ukur penurunannya, jangan menaksirnya, dan ukurlah di bawah beban nyata bukan tanpa beban.

Jika kedua pembacaan bergerak bersama, genset atau eksitasinya terlibat, dan langkah berikutnya berlaku.

## Langkah 2 — Frekuensi membelah kerusakan menjadi dua

Alat ukur yang menampilkan tegangan dan frekuensi sekaligus menjawab pertanyaan berikutnya dengan cepat, dan itulah pertanyaan yang menentukan apakah memanggil mekanik atau listrik.

| Yang ditampilkan alat ukur | Di mana kesalahannya hampir selalu ada |
|---|---|
| Tegangan dan frekuensi bergerak bersama | Kecepatan mesin: pasokan bahan bakar, regulator, aktuator |
| Frekuensi tenang, tegangan bergerak | Eksitasi: AVR, sikat, eksiter, kabel pengukuran |
| Tegangan turun hanya saat beban diterapkan | Arus start, kabel, cadangan alternator |
| Satu fasa rendah, dua lainnya tenang | Distribusi beban, belitan atau sambungan fasa |
| Tegangan tinggi tanpa beban, benar saat berbeban | Penyetelan pengukuran atau droop, kadang AVR yang mulai rusak |

Tegangan dan frekuensi terikat pada kecepatan mesin, jadi bila keduanya mengayun, alternator hanya melaporkan masalah kecepatan dengan setia. Bila frekuensi teguh sementara voltmeter melayang, mesin mempertahankan putarannya dan alternator tidak diberi tahu apa yang harus dilakukan.

## Langkah 3 — Cabang mesin: hunting, udara dan bahan bakar

Unit yang hunting pada beban ringan dan tenang saat berbeban biasanya menghisap udara ke sistem bahan bakar. Telusuri sisi isap: saluran bahan bakar, rumah filter pendahulu, seal pompa priming tangan, dan O-ring kepala filter yang dipakai ulang sekali terlalu sering. Filter yang tersumbat sebagian berperilaku sama pada aliran rendah dan lebih buruk pada aliran tinggi, jadi periksa kedua kondisi.

Di luar sistem bahan bakar, periksa regulator. Regulator elektronik dengan sensor kecepatan kotor, sambungan aktuator longgar, atau gain yang disetel terlalu tinggi akan hunting pada beban ringan dan menghalus saat beban naik. Pada regulator mekanis, periksa kelonggaran sambungan dan level oli di rumah regulator. Pada unit yang paralel, droop yang belum pernah disamakan dengan mesin lain muncul sebagai pertukaran tegangan dan frekuensi lambat antar-unit yang tampak persis seperti masalah AVR sampai pembagian beban diperhatikan.

## Langkah 4 — Cabang eksitasi, menurut urutan kemungkinan

Ketika frekuensi tenang dan tegangan tidak, penyebabnya ada di rantai eksitasi: kabel pengukuran, AVR, sikat arang, eksiter, penyearah putar, dan akhirnya belitan.

**Kabel pengukuran** adalah tempat kami menemukan lebih banyak kerusakan daripada di tempat lain. AVR mengukur keluaran alternator melalui sepasang kabel yang sering terpasang di dalam kotak terminal, dan satu ujung kabel yang dikerimkan kurang rapat atau sekrup yang menghangat selama dua tahun menghasilkan persis gejala yang disebut pelanggan sebagai «AVR mati»: stabil berjam-jam, lalu melompat, lalu stabil lagi. Periksa kabel pengukuran di kedua ujung, pastikan berada di terminal yang benar untuk tegangan yang dipakai unit, dan periksa penurunan tegangan pada jalur pengukuran itu sendiri.

**AVR** menyusul. Trimmer stabilitas dan droop-nya memang bisa rusak, dan trimmer yang bergeser membuat tegangan lambat tenang setelah perubahan beban. Mengganti dengan unit yang diketahui baik adalah uji yang sah, tetapi hanya setelah kabel pengukuran dan sikat diperiksa; kalau tidak, unit baru akan mewarisi kesalahan yang sama.

**Sikat arang**, pada alternator bersikat, adalah komponen aus yang berperilaku seperti kesalahan regulasi. Sikat yang aus sampai setengah panjang aslinya, pegas yang kehilangan tekanan, slip ring dengan lapisan tidak merata, atau sikat yang tidak menempel di seluruh permukaannya semuanya memberi tegangan yang benar pada satu beban dan salah pada beban lain. Perhatikan slip ring saat unit berhenti, dan perhatikan permukaan sikat untuk mencari keretakan atau kilau cermin hanya di satu titik.

**Eksiter dan penyearah putar** datang berikutnya. Dioda yang mulai rusak di penyearah putar biasanya tampil sebagai tegangan rendah dan makin tidak stabil saat beban naik, dan ditemukan dengan menguji dioda, bukan dengan mengganti regulator.

**Belitan** berada di akhir karena paling tidak mungkin dan paling mahal untuk divonis. Uji tahanan isolasi saat unit berhenti, dibandingkan dengan catatan commissioning, memberi tahu apakah kelembapan telah masuk ke mesin. Belitan yang menyerap kelembapan setelah lama menganggur meregulasi dengan buruk dan bisa kehilangan seluruh magnetisme sisanya.

## Langkah 5 — Tidak ada tegangan sama sekali setelah lama menganggur

Ini kerusakan berbeda dengan nama yang sama. Alternator tanpa sikat yang berhenti berbulan-bulan bisa kehilangan magnetisme sisanya, lalu tidak menghasilkan apa pun saat mesin start, apa pun yang dilakukan AVR. Pastikan unit berada pada putaran nominal, pemutus keluaran tertutup, dan AVR mendapat suplai; lalu magnetkan medan sesuai prosedur pabrikan alternator. Pengmagnetan memulihkan medan, tetapi bila harus diulang setiap musim, tugas sebenarnya adalah prosedur pengeringan dan pemeriksaan isolasi mesin, bukan pengmagnetan lagi.

## Langkah 6 — Tegangan yang hanya turun ketika beban datang

Unit yang menahan tegangan sempurna tanpa beban, merosot saat berbeban dan pulih ketika beban dilepas sedang berbicara tentang cadangan, bukan regulasi.

Mulailah dari beban. Motor start langsung menarik lima sampai tujuh kali arus nominalnya selama sepersekian detik, dan unit yang hanya dipilih untuk beban operasi akan menampilkan lonjakan itu sebagai penurunan dalam. Soft starter, start bintang-segitiga dan inverter frekuensi mengurangi lonjakan start dan penurunannya ikut berkurang, dan biasanya lebih murah daripada alternator yang lebih besar.

Lalu periksa feeder, karena kabel yang sudah di ambang batas pada arus operasi bisa jauh melampaui batasnya saat start. Lalu lihat mesinnya: alternator yang ukuran rangkanya dipasang rapat dengan kW mesin akan menahan tegangan pada beban mantap dan kesulitan saat motor start, semata karena daya hubung singkat dan reaktansi subtransiennya disusun untuk tugas operasi. Unit dengan rangka alternator lebih besar daripada yang secara ketat dibutuhkan mesin akan start lebih halus dengan mesin yang sama, dan itulah sebabnya sebagian pembeli menetapkan ukuran rangka alternator terpisah dari rating mesin.

Terakhir, cocokkan beban dengan rating. Unit 400 V yang dibebani melebihi rating primernya merosot karena diminta menghasilkan lebih daripada yang dijual. Ukur arus pada ketiga fasa dengan tang ampere, jumlahkan kW, dan bandingkan dengan papan nama, bukan dengan angka pada pesanan.

## Langkah 7 — Bentuk gelombang, harmonisa dan netral

Beban modern mendistorsi tegangan tanpa unitnya rusak. Inverter frekuensi, penyearah UPS, driver LED dan inverter las menarik arus dalam pulsa pendek, dan puncak gelombang yang mendatar tampil pada alat ukur biasa sebagai tegangan yang tidak pernah benar-benar mencapai puncaknya. Gunakan alat ukur RMS sebenarnya, dan bila gelombang jelas terdistorsi, anggap pembacaan sebagai gejala beban, bukan mesin.

Pada sistem tiga fasa empat kawat, beban elektronik satu fasa dapat mendorong arus netral melebihi yang diperkirakan pemeriksaan sekilas. Netral yang hangat, terminal yang berubah warna, atau tegangan yang berbeda antar-fasa hanya ketika peralatan kantor bekerja semuanya menunjuk pada distribusi, bukan pembangkitan. Seimbangkan kembali beban satu fasa antar-fasa sebelum menyentuh alternator.

## Lembar catatan yang mengakhiri perdebatan

Setiap cabang di atas lebih mudah diputuskan dengan data yang diambil pada saat yang sama. Lembar yang kami minta pelanggan isi memiliki delapan baris: tanggal dan jam operasi; beban dalam kW dan arus per fasa; tegangan per fasa di terminal; tegangan di ujung beban; frekuensi; apakah pembacaan diambil tanpa beban, beban sebagian atau beban penuh; suhu lingkungan; dan setiap perbaikan terbaru. Dua set pembacaan, satu sebelum dan satu setelah perubahan, mengubah perdebatan dua minggu menjadi satu kunjungan.

## Perbaiki, setel, atau tetapkan spesifikasi lain

Diagnosis berakhir pada salah satu dari tiga jawaban. Ini kerusakan, dan sebuah terminal, sikat, filter atau dioda diganti. Ini penyetelan, dan stabilitas AVR, gain regulator atau droop disetel terhadap bank beban. Atau ini spesifikasi yang tidak cocok dengan tugas, dan jawaban jujurnya adalah lokasi membutuhkan rangka alternator lebih besar, feeder lebih pendek atau start yang lebih halus, bukan regulator lain.

Kami lebih suka memberi pelanggan jawaban ketiga daripada menjual AVR keempat. Unit yang dirakit di pabrik kami di Yangzhou diserahkan dengan catatan tegangan, frekuensi dan beban yang diambil di bawah beban diketahui, dan catatan itulah acuan bagi setiap keluhan di kemudian hari. Jika unit Anda menunjukkan masalah tegangan, kirimkan kepada kami beban yang memunculkannya, dua pembacaan — terminal dan ujung beban — serta frekuensi pada saat yang sama; biasanya kami bisa mengatakan cabang mana dari urutan yang perlu dikerjakan sebelum ada orang pergi ke lokasi. [Get a Quote](/contact)
