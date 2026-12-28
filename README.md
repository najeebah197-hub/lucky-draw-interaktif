<img src="icon.svg" width="120" alt="Ikon Lucky Draw Interaktif">

# Lucky Draw Interaktif

Pemilih nama rawak dengan 48 permainan 3D untuk sebarang majlis, kelas atau acara. Web app penuh berada dalam satu fail `index.html`; fail lain hanyalah ikon dan gambar pratonton. Tiada database: senarai nama kekal dalam pelayar pengguna.

- **Permainan:** Gores & Menang, Pilih Blind Box, Bola Bingo, Cabut Kertas di Kedai Runcit, Kejar Ayam, Bunga Api di Jambatan Temburong, Undi Pemenang, Lompat Guni di Pusing Keliling Teko Kuala Belait, Tarik Pelepah di Bangar Town Foyer, Isi Air ke Botol, Lumba Bola Pingpong di Berakas, Lumba Basikal di Bandar Seri Begawan, Lumba Vakum di dalam Masjid Ash Shaliheen, Lumba Memanah Berkuda di Taman Eco-Corridor, Galah Panjang di Taman Mahkota Jubli Emas, Kikik Terakhir di Langit, Lampu Hijau Lampu Merah, Lompat Tali Beramai di Stadium Hassanal Bolkiah, Baling Selipar di Jerudong Park, Lumba Itik, Larian Muslim & Muslimah, Hiking, Hiking Gunung Everest, Lumba Sport Car, Lumba Perahu Kampong Ayer, Lumba Unta di Mesir, Lumba Kuda Di Polo Club Jerudong, Lampu Suluh Misteri, Cabaran Ambuyat, Sediakan Nasi Katok Brunei, Anyam Ketupat di Taman Haji Sir Muda, Melipat Sejadah di dalam Masjid SOAS, Menyapu di Jame' Asr Hassanil Bolkiah, Lumba Perahu di Sungai Tutong, Perahu Kayak, Lumba Kart di Jerudong Park, Playground, Lumba Roket, Lumba Kapal Terbang, Memancing Ikan, Dart, Mesin Sepit, Roda Impian, أَنْت وَحَظُّك, Mesin Slot Nama, Kad Rawak Selak, Cari Harta Karun, Baling Belon, Siapa Terakhir
- **Masa lumba:** 10, 20, 30, 45 saat, 1, 2 atau 3 minit untuk semua permainan lumba, Lampu Hijau Lampu Merah, Lompat Tali, Ambuyat dan Nasi Katok
- **Gaya paparan:** Sinematik, POV, Miniatur, Pusing 3D
- **Kesan visual 3D:** rumput prosedur, tekstur PBR, pantulan air dan lantai, cahaya mekar, sinar cahaya isipadu dan gred warna bagi setiap permainan. Turut termasuk hingar prosedur, bump dan roughness map, ambient occlusion (dibakar dengan Blender serta SSAO), bayang matahari, subsurface scattering, rim Fresnel, kabus jarak dan ACES tone mapping. Langit atmosfera, kabus rendah, sinar matahari, bayang lembut dan bayang sentuhan, pantulan ruang skrin (SSR), displacement mapping, pokok fraktal dengan daun alpha mask, flow map air dan sistem zarah juga digunakan. Gambar ditajamkan (CAS) dan ketajaman ialah perkara terakhir dikurangkan pada peranti perlahan. Pilih Auto, Penuh, Ringan atau Tutup dalam *Bunyi & tetapan*; Auto turun sendiri jika peranti perlahan
- **Papan kekunci (laptop):** A dan D (atau anak panah) menukar permainan; W dan S membuka paparan semua permainan dan bergerak antara baris; Enter atau Space memulakan cabutan. Jalur permainan juga boleh dileret dengan tetikus
- **Bahasa:** Bahasa Melayu, English, العربية
- **Senarai nama:** tiada had bilangan; tampal, atau muat naik PDF, Word (.docx), Excel atau CSV
- **Lelaki / Perempuan:** dua kotak nama berasingan; watak perempuan bertudung, watak lelaki bersongkok atau berkopiah
- **Masuk melalui link / QR:** peserta imbas QR, tulis nama dan pilih Lelaki/Perempuan; nama terus masuk ke senarai
- **Undi Pemenang:** peserta mengundi dari telefon; kedudukan dirahsiakan sehingga butang tamat ditekan, kemudian undi terbanyak menang (seri dipilih rawak). Satu undi setiap peranti
- **Pelawat:** butang Pelawat memaparkan bilangan pelawat mengikut negara, dengan bendera dan bar, dalam dua jadual
- **Permainan popular:** carta permainan paling ramai dimainkan, dengan bar bagi setiap permainan

## Cara guna

Buka `index.html` dalam pelayar. Sambungan internet diperlukan untuk memuatkan Three.js, fon dan pembaca fail.

## Bagaimana link / QR berfungsi tanpa pangkalan data

Nama dan undi dihantar melalui pelayan perantara MQTT awam (Eclipse, EMQX, HiveMQ, Mosquitto) yang hanya menyampaikan mesej. Setiap mesej disulitkan (AES-GCM); kuncinya hanya ada dalam link/QR. Halaman utama perlu kekal terbuka semasa peserta masuk atau mengundi. Sesiapa yang memegang link boleh masuk, jadi tekan **Link baharu** untuk majlis seterusnya.

## Bagaimana kiraan pelawat berfungsi tanpa pangkalan data

Kiraan disimpan oleh perkhidmatan kaunter awam percuma Abacus (`abacus.jasoncameron.dev`). Negara ditentukan daripada alamat IP melalui GeoJS (`get.geojs.io`), dengan `api.country.is` sebagai simpanan. Hanya kod negara, jenis permainan dan jumlah dihantar ke kaunter; tiada nama peserta. Setiap peranti dikira sekali sehari. Kiraan bagi sesebuah negara luput jika tiada pelawat dari negara itu selama kira-kira 5 bulan. Angka ini anggaran, bukan statistik rasmi.

## Terbitkan di GitHub Pages

Settings → Pages → Source: **Deploy from a branch** → Branch: **main**, folder **/ (root)** → Save.
