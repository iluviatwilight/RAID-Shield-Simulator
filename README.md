# RAID-Shield Simulator

Simulator RAID yang dibungkus jadi game. Kamu berperan sebagai sysadmin yang harus menjaga data server tetap aman selama 30 hari. Disk bisa rusak kapan saja, dan tugasmu adalah menggantinya lalu memulihkan datanya sebelum semuanya hilang. Tipe RAID yang tersedia: RAID 0, 1, 5, dan 10.

Selain mode utama itu, ada juga mini-game latihan XOR, yaitu cara RAID 5 menghitung ulang data dari disk yang masih hidup. Mini-game ini bisa dimainkan sendiri, berdua di satu laptop, atau online bareng teman pakai kode room.

Semuanya berjalan di browser. Dibuat dengan HTML, CSS, dan JavaScript biasa, tanpa framework dan tanpa proses build.

## Cara menjalankan

Paling gampang, unduh atau clone repositori ini lalu buka `index.html` di browser.

```
git clone <url repositori ini>
cd RAID-Shield-Simulator
```

Kalau mau mencoba Mabar Online atau link undangan, sebaiknya dibuka lewat server lokal supaya halamannya punya alamat http. Contohnya dengan Python:

```
python -m http.server 8000
```

Lalu buka `http://localhost:8000`. Ekstensi Live Server di VS Code atau `npx serve` juga bisa dipakai. Karena isinya file statis, proyek ini bisa langsung di-host di GitHub Pages.

Survival, XOR Rescue, dan Mabar Lokal tetap jalan tanpa internet, hanya font Google yang diganti font bawaan browser. Mabar Online butuh internet karena PeerJS dimuat dari CDN.

## Isi game

- Survival 30 Hari, 1 pemain. Mode utama, dengan visualisasi 4 disk, terminal parity, dan grafik efisiensi penyimpanan.
- XOR Rescue, 1 pemain. 8 ronde menghitung XOR untuk memulihkan disk RAID 5 yang hancur.
- Mabar Lokal, di satu perangkat. Ada XOR Duel untuk 2 pemain dan Turnamen untuk 2 sampai 6 pemain.
- Mabar Online, 2 sampai 8 pemain lewat kode room 4 huruf. Ada mode Duel, Turnamen sistem gugur, dan chat.

Ada juga mode terang dan gelap, efek suara, tampilan yang menyesuaikan layar HP, dan skor tertinggi yang tersimpan di browser.

## Konsep RAID yang dipakai

Simulator memakai 4 disk dengan 12 sel per disk. Teks yang kamu ketik (maksimal 12 karakter, otomatis huruf besar, spasi dibuang) dibagi ke disk-disk itu sesuai aturan tipe RAID yang dipilih.

RAID 0 memakai striping, data dibagi rata ke 4 disk. Kapasitas terpakai 100%, tapi tidak ada cadangan sama sekali. Satu disk rusak berarti data hilang dan tidak bisa di-rebuild. Penghasilan $60 per hari.

RAID 1 memakai mirroring, keempat disk berisi salinan yang sama. Kapasitas terpakai hanya 25%, tapi data masih aman selama masih ada satu disk yang hidup. Pemulihan tinggal menyalin dari disk yang sehat. Penghasilan $15 per hari.

RAID 5 memakai striping ditambah parity XOR yang letaknya bergantian di setiap stripe. Kapasitas terpakai 75% dan tahan 1 disk rusak. Disk yang hilang dihitung ulang dengan XOR. Penghasilan $45 per hari.

RAID 10 adalah dua pasang mirror yang di-stripe (Disk 1 dan 2 sebagai satu pasang, Disk 3 dan 4 sebagai pasangan lain). Kapasitas terpakai 50% dan setiap pasang boleh kehilangan satu disk. Pemulihan dengan menyalin dari pasangannya. Penghasilan $30 per hari.

Jadi makin aman tipenya, makin kecil penghasilannya.

### Cara kerja XOR parity

Di RAID 5, blok parity dihitung dari XOR kode ASCII blok-blok data. Misalnya ada tiga data, A, B, dan C:

```
A      = 0x41 = 01000001
B      = 0x42 = 01000010
C      = 0x43 = 01000011
parity = 01000000 = 0x40
```

Kalau disk yang berisi B rusak, isinya bisa dihitung lagi dari yang tersisa:

```
A XOR C XOR parity = 0x41 XOR 0x43 XOR 0x40 = 0x42 = "B"
```

Aturan gampangnya per kolom bit: kalau jumlah angka 1 ganjil, hasilnya 1. Kalau genap, hasilnya 0. Langkah-langkah ini ditampilkan di panel Terminal Parity saat rebuild berjalan.

## Mode Survival 30 Hari

Tujuannya bertahan sampai hari ke-30 tanpa kehilangan data, dengan semua disk dalam keadaan sehat.

Cara mainnya:

1. Ketik data di kolom Input Data, lalu pilih tipe RAID.
2. Klik Proses Penyimpanan (atau tekan Enter). Data akan dibagi ke 4 disk, server menyala, dan hari mulai berjalan.
3. Pantau status server (OPTIMAL, DEGRADED, OVERHEAT, atau DATA LOST) dan uangmu di bar atas.
4. Kalau ada disk yang terbakar (merah), klik Beli Pengganti ($100) pada disk itu, lalu klik Jalankan Rebuild Data. Rebuild butuh 3 detik, dan selama itu risiko disk lain ikut rusak naik.
5. Kalau hari ke-30 sudah tercapai tapi masih ada disk rusak, selesaikan rebuild dulu baru kamu menang.

Angka-angka yang perlu diketahui:

- Modal awal $1500.
- Disk pengganti $100.
- Backup $150, sekali beli dan sekali pakai. Kalau data sampai hilang, kamu dipulihkan dari backup dengan denda $200 dan game lanjut. RAID memang bukan pengganti backup.
- Peluang ada disk rusak tiap hari adalah 6% ditambah 0,6% dikali nomor hari. Peluang ini dikali 1,5 saat rebuild berjalan, dan dikali 2 saat ruang server sedang panas.
- Setiap hari ada 14% kemungkinan kejadian acak: klien memberi bonus $80 sampai $150, kena denda audit $60, atau ruang server jadi panas selama 3 hari.
- Bonus $500 kalau berhasil bertahan 30 hari.

Game over terjadi kalau:

- RAID 0: 1 disk rusak.
- RAID 5: 2 disk rusak bersamaan.
- RAID 1: keempat disk rusak bersamaan.
- RAID 10: kedua disk dalam satu pasangan rusak.
- Uangmu kurang dari $100 saat ada disk yang perlu diganti.

Skor akhir adalah uang akhir ditambah bonus $500. Skor $2900 ke atas dapat peringkat SYSADMIN LEGEND, $2400 ke atas SENIOR ADMIN, selain itu JUNIOR ADMIN.

### Mode demo

Mode ini berguna kalau game dipakai untuk presentasi. Buka Pengaturan lalu ubah Bencana acak jadi MATI (MODE DEMO). Server tidak akan rusak sendiri, jadi kamu yang menentukan kapan disk rusak, lewat tombol Simulasikan Disk Rusak atau dengan mengklik kartu disk yang masih sehat. Dengan begitu proses degraded, ganti disk, dan rebuild bisa diperagakan pelan-pelan. Tombol Simulasikan Disk Rusak sebenarnya ada di semua mode, tapi klik langsung di kartu disk hanya bisa saat bencana acak dimatikan.

## XOR Rescue

Satu disk di stripe RAID 5 hancur. Pulihkan isinya dengan meng-XOR tiga disk yang selamat, caranya klik kotak bit (0 atau 1) di baris disk yang hancur.

- 8 ronde, 3 nyawa, 25 detik per ronde.
- Jawaban salah atau waktu habis mengurangi 1 nyawa dan mengembalikan streak ke nol.
- Poin per ronde: (100 + sisa detik x 5) x (1 + streak x 0,25). Kalau memakai Petunjuk (menampilkan jumlah angka 1 di tiap kolom), poinnya dikali 0,5.
- Skor 2000 ke atas dapat XOR MASTER, 1000 ke atas SENIOR ADMIN, selain itu JUNIOR ADMIN.

## Mabar Lokal

Main bareng di satu perangkat, tanpa internet.

XOR Duel untuk 2 pemain. Keduanya mengerjakan soal yang sama secara bersamaan, dan yang paling cepat menjawab benar memenangkan ronde. Siapa yang lebih dulu meraih 3 kemenangan jadi pemenang, dengan batas 7 ronde dan 20 detik per ronde. Hasilnya bisa seri kalau banyak ronde berakhir karena waktu habis. Jawaban salah membuat pemain kena stun 2 detik.

Kontrol keyboard:

- Player 1: tombol A S D F G H J K untuk membalik bit 1 sampai 8, Spasi untuk mengirim jawaban.
- Player 2: tombol angka 1 sampai 8 untuk membalik bit, Enter untuk mengirim jawaban.

Bit juga bisa diklik atau di-tap langsung.

Turnamen untuk 2 sampai 6 pemain. Setiap pemain mendapat giliran memainkan 5 ronde XOR Rescue dengan soal yang sama untuk semua orang, lalu skornya diurutkan di papan peringkat.

## Mabar Online

Main bareng teman di perangkat yang berbeda lewat kode room 4 huruf.

1. Klik Mabar Online (Room), isi nama, lalu pilih Buat Room Baru (kamu jadi host) atau masukkan kode dari teman dan klik Gabung Room.
2. Undang teman lewat Salin undangan, WhatsApp, atau Bagikan. Kalau halaman dibuka lewat http atau https, undangannya memuat link `?room=KODE` yang langsung membuka dialog gabung.
3. Host memilih mode lalu menekan MULAI.

Ada dua mode. Duel untuk 2 sampai 4 pemain, siapa yang lebih dulu meraih 3 kemenangan jadi pemenang. Turnamen untuk 2 sampai 8 pemain dengan sistem gugur (babak 1, babak 2, final), tiap pertandingan lebih dulu 2 kemenangan, dan pemain yang tidak kebagian lawan lolos otomatis.

Di dalam room:

- Soal XOR sama untuk semua peserta, 25 detik per ronde, dengan hitung mundur sebelum mulai.
- Tombol Rusakkan Disk membalik 3 bit acak di papan lawan dan membuatnya tertahan sebentar. Cooldown-nya 6 detik.
- Kamu bisa melihat progres lawan (berapa bit yang sudah benar), dan ada chat room. Pemain yang sedang menunggu giliran bisa menonton.
- Kontrol keyboard sama seperti Player 1 di XOR Duel: A sampai K untuk bit dan Spasi untuk kirim.

Pemain hanya bisa bergabung selagi room masih di lobi, maksimal 8 orang. Kalau host keluar, room ditutup untuk semua. Memuat ulang halaman saat bermain online juga akan memutus koneksi ke room.

## Pengaturan

Dibuka lewat tombol Pengaturan di menu utama.

- Kecepatan hari: Santai (6,5 detik per hari), Normal (4,5 detik), atau Cepat (3 detik).
- Bencana acak: aktif atau mati (mode demo).
- Suara: ON atau OFF.
- Tampilan: terang atau gelap.

Pengaturan, skor tertinggi, dan nama pemain online disimpan di `localStorage` browser dengan awalan `raidshield.`. Game survival yang sedang berjalan tidak ikut tersimpan.

Tombol lainnya: PAUSE untuk menjeda server, tanda tanya untuk membuka panduan (muncul otomatis saat pertama kali main), dan Esc untuk menutup dialog. Animasi otomatis dimatikan kalau sistem operasimu mengaktifkan pengaturan reduced motion.

## Teknologi

- HTML5, CSS3, dan JavaScript tanpa framework.
- PeerJS 1.5.2 dari CDN untuk koneksi WebRTC peer-to-peer di Mabar Online. Host yang menjalankan logika permainan lalu mengirim statusnya ke pemain lain.
- Web Audio API untuk efek suara.
- Google Fonts: Press Start 2P, Outfit, dan JetBrains Mono.

## Struktur file

```
index.html   struktur halaman: menu, game, XOR Rescue, duel, turnamen, room online, dialog
style.css    tema retro, mode gelap, animasi, tampilan responsif
script.js    logika RAID, game loop, XOR Rescue, duel, turnamen, mabar online
LICENSE      lisensi MIT
```

## Batasan

Ini simulasi untuk belajar, jadi banyak yang disederhanakan. Hanya ada 4 disk dengan 12 sel per disk, dan rebuild dipercepat jadi 3 detik padahal di dunia nyata bisa makan waktu berjam-jam.

RAID 1 di sini memakai 4 salinan identik supaya mudah dilihat, padahal konfigurasi yang umum hanya 2 disk.

Mabar Online tidak punya server game sendiri. Pemain dipertemukan lewat server publik bawaan PeerJS, lalu data dikirim langsung antar browser. Artinya koneksi bisa gagal kalau server itu sedang bermasalah atau kalau jaringannya membatasi WebRTC, misalnya firewall atau NAT yang ketat. Kalau itu terjadi, pakai Mabar Lokal saja.

## Lisensi

MIT. Detailnya ada di file [LICENSE](LICENSE).
<<<<<<< HEAD

=======
>>>>>>> c2f69ea6495424ad53c40ee56e4ac17bb1f0eca2
