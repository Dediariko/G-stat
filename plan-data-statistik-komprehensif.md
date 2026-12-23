# Plan Data Statistik Garuda /stat — Lebih Komprehensif dari Kompetitor, Tanpa Mengutip DataReportal

Tanggal susun: 23 Desember 2026. Status: plan, belum ada perubahan live dari dokumen ini.
Konteks: halaman payung Digital Indonesia 2027 ditunda sampai data kluster Indonesia cukup dalam.
Gelombang pertama sudah live: internet, media sosial, e-commerce, WhatsApp dipertebal data BPS/BI/APJII/Komdigi.

## 1. Vonis dan prinsip

Kompetitor (DataReportal/We Are Social/Meltwater) kuat di satu hal: laporan negara tahunan yang rapi,
angka kepala lengkap, mudah dikutip media. Kelemahannya untuk Indonesia: angka Indonesia adalah
olahan sekunder (ITU, GSMA, GWI, alat iklan platform), tanpa rincian provinsi resmi, tanpa sisi
penjual/usaha, tanpa seri rupiah resmi, dan definisi sering tertukar pembaca (identitas vs orang,
jangkauan iklan vs pengguna aktif).

Kita tidak menang dengan meniru slide mereka. Kita menang dengan data yang tidak mereka punya:

1. **Sumber primer Indonesia setara atau di atas mereka**: BPS (Susenas, Survei E-Commerce,
   Sakernas, Podes), APJII (survei lapangan perilaku), Komdigi/BAKTI (cakupan jaringan),
   Bank Indonesia (transaksi, QRIS, pembayaran), OJK (pinjaman daring, BNPL, literasi),
   Kemendag (PMSE), Kementerian UMKM, BSSN (keamanan siber).
2. **Sumber primer platform**: laporan investor/earnings Meta, Alphabet, Sea (Shopee),
   GoTo, Grab, Spotify; pengumuman resmi perusahaan. Bukan alat iklan pihak ketiga.
3. **Panel hanya pelengkap berlabel panel**: StatCounter (browser/OS), Ookla (kecepatan),
   Similarweb (trafik situs), GWI (perilaku platform). Selalu disebut panel/survei, tidak pernah
   disajikan sebagai hitungan resmi.
4. **DataReportal tidak dikutip sebagai sumber angka.** Boleh disebut hanya untuk menjelaskan
   perbedaan definisi bila pembaca membandingkan, tanpa mengambil angkanya sebagai fondasi.
   Setiap angka kepala payung harus bisa ditelusur ke sumber primer di atas.
5. **Keunggulan yang dijual**: rincian 38 provinsi, kota–desa, gender, usia, pendidikan,
   sisi penjual dan UMKM, seri rupiah resmi, kartu angka siap kutip, embed per angka,
   CSV per tabel, PDF edisi, versi Indonesia yang memang ditulis untuk Indonesia.

Aturan tetap: satu metrik satu label; penyebut selalu disebut; angka beda definisi tidak
dirata-rata; hitungan sendiri dilabeli "hitungan Garuda /stat"; paragraf maks 35 kata;
tanggal terbit mundur bervariasi mengikuti tanggal data; URL dibagikan per pekerjaan selesai;
verifikasi mobile 390px sebelum dilaporkan.

## 2. Peta bab payung dan data yang dibutuhkan

Payung Digital Indonesia hanya memuat angka kepala 1–2 kalimat per bab.
Rincian hidup di kluster. Tabel berikut adalah daftar belanja datanya.

### Bab 1 — Penduduk dan akses internet
- Populasi, median usia, urbanisasi: BPS (proyeksi penduduk, Susenas).
- Penduduk mengakses internet, rumah tangga mengakses internet, kepemilikan ponsel/komputer,
  perangkat, lokasi akses, frekuensi, tujuan memakai internet, pengeluaran telekomunikasi
  rumah tangga: BPS Statistik Telekomunikasi (Susenas), per provinsi/kota-desa/gender/usia.
- Penetrasi dan perilaku, alasan belum online, generasi: APJII survei tahunan.
- Cakupan 4G/5G, desa blankspot, BTS 3T, SATRIA-1, fixed broadband: Komdigi/BAKTI.
- Kecepatan mobile/fixed: Ookla, berlabel panel tes pengguna.
- Kluster: statistik-internet-indonesia (sudah dipertebal), tambah tabel 38 provinsi penuh
  dan seri 2021–2025; kluster baru statistik-kecepatan-internet-indonesia bila kata kunci real.

### Bab 2 — Media sosial dan platform
- Tujuan bermedia sosial, membuat konten, berjualan: BPS Susenas (sudah masuk).
- Platform paling sering diakses per generasi: APJII (sudah masuk sebagian).
- Pengguna global dan pengumuman resmi: Meta (Facebook, Instagram, WhatsApp, Threads),
  Alphabet (YouTube), ByteDance/TikTok (pengumuman resmi saja, label klaim perusahaan),
  Snap, Pinterest, LinkedIn/Microsoft, Telegram, X, Reddit: laporan investor/earnings.
- Yang TIDAK diterbitkan perusahaan (pengguna Indonesia per platform) dinyatakan tidak
  diterbitkan; penggantinya survei APJII/GWI berlabel survei, bukan angka perusahaan.
- Kluster: media-sosial-indonesia, tiktok, instagram, facebook, youtube, whatsapp (sudah),
  threads, telegram, x, reddit, linkedin, pinterest, snapchat, messenger, discord, line.
  Pertebal tiap kluster dengan: angka resmi perusahaan terbaru, lapis Indonesia dari
  APJII/BPS, dan pernyataan eksplisit bila angka Indonesia tidak diterbitkan.

### Bab 3 — E-commerce dan UMKM digital
- Nilai dan volume transaksi rupiah, seri bulanan/tahunan: Bank Indonesia (sudah masuk).
- Sisi penjual: jumlah usaha online, skala usaha, lapangan usaha, saluran, pembayaran,
  pengiriman, provinsi: BPS Statistik e-Commerce (sudah masuk sebagian; lengkapi tabel
  provinsi, pembayaran tunai 74,79%, website sendiri 1,36%, nilai di luar marketplace 84,21%).
- Kinerja PMSE, aduan perdagangan daring, dark pattern: Kemendag.
- UMKM go digital, NIB, rasio kewirausahaan: Kementerian UMKM + BPS Sakernas.
- Platform: Sea/Shopee dan GoTo/Tokopedia laporan investor (GMV, pengguna, merchant bila ada).
- Kluster: e-commerce-indonesia (sudah), shopee, tokopedia; kluster baru
  statistik-umkm-digital-indonesia dan statistik-live-shopping-indonesia bila kata kunci real.

### Bab 4 — Pembayaran dan keuangan digital
- QRIS pengguna, merchant, volume, nilai, MDR, antarnegara: Bank Indonesia rilis RDG bulanan.
  Contoh posisi Nov 2026: 73,27 juta pengguna, 53,47 juta merchant, tumbuh 69,73% tahunan.
- Pembayaran digital total, uang elektronik, BI-FAST: Bank Indonesia.
- Pinjaman daring outstanding, TWP90, BNPL bank dan multifinance, literasi/inklusi:
  OJK (RDK bulanan, Statistik LPBBTI, SNLIK OJK-BPS-LPS).
- Kluster baru: statistik-qris-indonesia, statistik-pinjaman-online-indonesia,
  statistik-pembayaran-digital-indonesia. Ini bab yang kompetitor hampir tidak punya
  kedalaman Indonesianya; prioritas tinggi untuk kutipan media dan kampus.

### Bab 5 — Iklan dan pemasaran digital
- Belanja iklan Indonesia dan pangsa digital: Nielsen/MMP atau asosiasi periklanan,
  berlabel riset industri; jangan mengarang seri resmi yang tidak ada.
- Biaya iklan per platform: benchmark panel berlabel panel (sudah ada statistik-biaya-iklan).
- Harga backlink dan jasa digital: survei pasar publik teragregat (sudah ada).
- Kluster: iklan-indonesia, biaya-iklan, digital-marketing, harga-backlink, link-building,
  seo, konten-marketing, video-marketing, copywriting, ux. Pertebal dengan data Indonesia
  primer bila ada (BPS tujuan internet untuk konten/berjualan; APJII alasan online).

### Bab 6 — AI dan pencarian
- Pemakaian AI penduduk: APJII dan survei resmi yang tersedia; klaim perusahaan
  (OpenAI, Google/Gemini, Microsoft/Copilot, Meta AI, Anthropic, Perplexity, DeepSeek)
  dari pengumuman/laporan resmi, berlabel klaim.
- Pangsa pencarian: StatCounter berlabel panel; Google Search tidak menerbitkan
  pangsa per negara, dinyatakan apa adanya.
- Kluster: ai, chatgpt, gemini, copilot, claude, perplexity, meta-ai, deepseek,
  google-search, bing, algoritma-google, pencarian-suara.

### Bab 7 — Perangkat, browser, sistem operasi, website
- Kepemilikan perangkat rumah tangga dan penduduk: BPS Susenas.
- Pangsa browser/OS: StatCounter berlabel panel page-view (sudah ada chrome, safari,
  edge, android, ios, windows).
- WordPress dan CMS: W3Techs berlabel panel deteksi situs (sudah ada, 37,6%).
- Domain .id dan website usaha: PANDI (registrasi .id) dan BPS (website usaha 1,36%).
- Kluster baru: statistik-domain-id bila data PANDI terbit berkala dan kata kunci real.

### Bab 8 — Keamanan, pendidikan, layanan publik digital
- Insiden dan anomali siber, konten ilegal diturunkan: BSSN dan Komdigi.
- Pembelajaran online per provinsi: BPS Statistik Telekomunikasi dan Statistik Pendidikan.
- Indeks Masyarakat Digital Indonesia (IMDI) per provinsi: Komdigi.
- Layanan publik digital/SPBE: KemenPAN-RB bila seri tahunan jelas.
- Kluster baru selektif: statistik-keamanan-siber-indonesia, statistik-pembelajaran-online.
  Hanya bila kata kunci real tercek di internet lebih dulu, sesuai arahan pemilik.

## 3. Registri metrik (sistemnya)

Setiap angka yang masuk payung/kluster dicatat satu baris registri:
metrik, nilai, satuan, penyebut/basis, periode data, tanggal rilis sumber, penerbit,
URL sumber primer, definisi satu kalimat, kluster tujuan, angka kepala payung ya/tidak,
jadwal pembaruan berikutnya, status verifikasi pemeriksa terpisah.

Tanpa baris registri, angka tidak naik ke payung. Ini yang membuat kita setara:
kompetitor punya laporan; kita punya registri yang hidup dan bisa diaudit.

## 4. Urutan eksekusi

Gelombang A (fondasi payung, sumber primer Indonesia):
1. Internet: tabel 38 provinsi BPS + seri tahun + kota/desa + pengeluaran telekomunikasi.
2. E-commerce: lengkapi BPS sisi penjual (pembayaran, website, provinsi) + Kemendag PMSE.
3. QRIS dan pembayaran digital: kluster baru dari rilis BI bulanan + News pendukung.
4. Pinjaman online dan BNPL: kluster baru dari OJK + News pendukung.

Gelombang B (platform setara sumber perusahaan):
5. TikTok, Instagram, Facebook, YouTube: angka resmi perusahaan terbaru + lapis APJII/BPS
   Indonesia + pernyataan tidak diterbitkan bila memang tidak ada.
6. Shopee, Tokopedia: laporan investor Sea/GoTo + konteks BI/BPS Indonesia.
7. AI cluster: klaim resmi perusahaan bertanggal + survei Indonesia berlabel.

Gelombang C (pembeda yang kompetitor tidak punya):
8. UMKM digital, live shopping, domain .id, keamanan siber, pembelajaran online,
   IMDI provinsi — masing-masing cek kata kunci real dulu, satu paket beserta News,
   tanggal mundur bervariasi.

Terakhir: bangun payung Digital Indonesia 2027 dari registri, mockup yang sudah ada,
pemeriksa terpisah, verifikasi mobile, baru live dan URL dibagikan.

## 5. Kriteria "lebih komprehensif" yang bisa dibuktikan

- Setiap bab payung punya minimal satu seri primer Indonesia yang kompetitor tidak muat
  (provinsi BPS, penjual BPS, rupiah BI, QRIS BI, OJK, Komdigi).
- Nol angka kepala bersumber DataReportal.
- Setiap angka berlabel penyebut dan tanggal; angka panel/survei/klaim perusahaan
  tidak pernah menyamar jadi hitungan resmi.
- Tiap tabel bisa diunduh CSV, tiap grafik bisa di-embed, tiap angka bisa dikutip satu klik.
- Kluster Indonesia inti minimal setebal gelombang pertama sekarang, dan payung tidak
  kanibal: payung niat laporan, kluster niat platform/topik.
