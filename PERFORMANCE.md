# Aturan Wajib Performa Castle Academy

Aturan ini berlaku untuk setiap pembaruan dan fitur baru. Jangan menghapus optimasi yang sudah ada tanpa pengganti yang setara atau lebih cepat.

## Backend (`Code.gs`)
- Wajib gunakan `read_()` untuk pembacaan data sheet; jangan membaca sheet berulang dalam satu request.
- Setiap perubahan data wajib melalui `write_()`/`del_()` agar cache server dibatalkan dengan benar.
- Jangan memanggil fungsi berat seperti `lview_()`, `asm_()`, atau membaca seluruh sheet berulang di dalam perulangan. Ambil sekali, kelompokkan dengan Map/object, lalu cari dari memori.
- Request tab harus mengembalikan hanya data yang dibutuhkan. Hindari mengirim isi panjang, foto, file, dan seluruh data pengguna jika tidak diperlukan.
- Gunakan lock hanya pada operasi tulis yang benar-benar memerlukannya, dengan cakupan sesingkat mungkin.
- Jangan menambahkan polling otomatis ke server untuk daftar catatan, dashboard, atau daftar kelas.

## Frontend (`index.html`)
- Pertahankan cache request baca melalui `RC`/`RTTL`; request dengan parameter sama dan TTL aktif tidak boleh mengulang panggilan server.
- Catatan memakai cache 60 detik dan daftar kelas 20 detik. Mutasi melalui `api()` harus mengosongkan cache agar data terbaru tetap diambil.
- Muat data independen secara paralel dengan `Promise.all`; jangan membuat antrean request yang tidak perlu.
- Navigasi tab tidak boleh menunggu pemuatan data tab lain. Jangan me-render ulang seluruh tampilan untuk perubahan kecil.
- Input dan editor tidak boleh memanggil server pada setiap ketukan tombol. Simpan hanya atas aksi pengguna atau debounce autosave bila ditambahkan.
- **Logo dan gambar:**
  - Satu unggahan Logo di Pengaturan menghasilkan dua WebP: **ikon kecil** (maks. 256px, <45.000 karakter; menu samping & ikon tab) dan **Logo HD** (hingga 800px, anggaran ~96KB, tidak pernah diperbesar; hanya halaman login). Logo HD disimpan dalam beberapa baris `LogoHD`, `LogoHD2`… di Settings karena batas satu sel 50.000 karakter.
  - `publicSettings(ver)` hanya mengirim gambar bila `LogoVer` berbeda dari yang tersimpan di perangkat (`ca_public_theme`); jika sama, balasannya `ImgSame` tanpa gambar. `settings_()` tanpa argumen tidak membaca gambar (di-cache); gambar hanya lewat `settings_(true)`.
  - Logo transparan 1 warna (`LogoMono`) disimpan sebagai bentuk hitam + alpha (<44.000 karakter) dan diwarnai ulang lewat canvas (`monoTint`) menjadi gelap (turunan warna utama) atau putih. Pewarnaan dan penyimpanan cache tema ditunda dengan `requestIdleCallback`.
  - Logo di-preload saat aplikasi dimuat pertama kali agar tidak lag saat pindah tab.
  - Pemasangan logo ke DOM menggunakan `requestIdleCallback` untuk menghindari blocking rendering utama.
  - Gambar background login dipisah per ukuran layar untuk mengurangi ukuran file yang dimuat.
- Gunakan lazy loading untuk gambar/file berat dan tunda render grafik atau iframe sampai diperlukan.

## Pengaturan Asesmen
- **Pertemuan Ujian** dan **KKM** sekarang diatur **per Program Paket**, bukan global di Settings.
- Setiap paket memiliki nilai `PertemuanUjian` (minimal pertemuan sebelum ujian akhir) dan `KKM` (standar kelulusan) sendiri.
- Laporan periode dan tampilan ujian akhir menggunakan nilai dari paket yang dipilih, bukan dari Settings.

## Kantin
- `kantinData` hanya memuat sheet sesuai subtab dan di-cache frontend selama 15 detik; mutasi mengosongkan cache baca melalui `api()`.
- Harga penjualan dan stok divalidasi ulang di server; transaksi dibungkus `withLock_()` dan memakai `RequestID` untuk mencegah klik/ulang permintaan ganda.
- Google Sheets tidak menyediakan transaksi multi-sheet atomik. Semua validasi harus selesai sebelum tulis pertama; jangan menganggap lock mencegah kegagalan sebagian.
- Barcode dan pustaka label dimuat hanya saat dibutuhkan. Foto produk/QRIS tetap terkompresi agar tidak membebani sheet dan pembukaan tab.
- Kasir memuat data lewat satu permintaan `kantinData` dengan `Tab: 'pos'` (produk aktif + pembeli baru + siswa/pegawai dalam kolom aman + maks. 50 penjualan terbaru). Jangan memecahnya menjadi beberapa permintaan.
- Siswa & pegawai otomatis menjadi pembeli (`PembeliID` = `U:<username>`); `KantinPembeli` hanya untuk pembeli baru di luar data pengguna.
- Tanggal+jam transaksi POS hanya bisa diatur admin; kasir lain selalu memakai waktu server. Kolom tanggal Kantin harus tetap terdaftar di `TIME_COLS_` (teks) agar jam tidak hilang, dan kolom barcode di `TEXT_COLS_` agar angka 0 di depan tidak terhapus.
- Stok Masuk tanpa ceklis Pembelanjaan hanya menambah stok. Dengan ceklis (atau lewat tab Pembelanjaan) tercatat sebagai pembelanjaan; metode `Hutang Belanja` membuat baris Hutang tanpa kas keluar.
- Pustaka pemindai (ZXing) dimuat hanya saat tombol scan ditekan; kamera dimatikan saat modal ditutup. Pemilih produk/pembeli memfilter dari data yang sudah dimuat (tanpa permintaan server per ketikan). Filter Semua/Tanggal/Bulan/Tahun (termasuk rekap per bulan) bekerja di sisi klien.
- POS tidak boleh menggambar ulang seluruh panel saat keranjang berubah; hanya daftar item dan ringkasan pembayaran yang diperbarui.
- Penjualan terbaru di bawah POS dibalik halaman (10 per halaman) di klien; jangan menambah permintaan server per halaman.
- Cetak struk otomatis adalah setelan per perangkat (`ca_printer` di localStorage). Keranjang harus dikosongkan sebelum mencetak agar kegagalan printer tidak mengulang transaksi.
- **Laporan (Kantin > Laporan):** satu permintaan `kantinReport` per periode (`Dari`/`Sampai`, maks. 366 hari) dengan cache frontend 15 detik (`RTTL.kantinReport`, terdaftar di `READS`). Jangan memecahnya menjadi beberapa permintaan per jenis laporan.
- Server hanya mengirim data periode: foto/barcode produk tidak ikut, stok awal/akhir dan saldo awal dihitung sebagai agregat di server, piutang/hutang hanya yang belum lunas atau dicatat pada periode. Semua pembacaan sheet lewat `read_()` (satu kali per sheet).
- Berpindah jenis laporan dihitung di klien dari data yang sudah dimuat (tanpa permintaan server). Tombol "Muat ulang" mengosongkan `RC` lalu mengambil data baru; perubahan periode hanya memuat sesuai aksi pengguna (tanpa polling).
- Pratinjau tabel dibatasi 300-400 baris per bagian; PDF, cetak, dan Excel memuat seluruh baris. PDF dibuat dengan jsPDF yang sudah ada (tanpa plugin), ExcelJS dimuat hanya saat tombol Excel ditekan (cadangan: SheetJS).
- HPP/laba pada laporan adalah **estimasi** (memakai harga beli produk saat laporan dibuat, karena harga beli saat transaksi tidak disimpan di `KantinPenjualan`).

- **Pajak:** `kTaxCalc` (index.html) dan `kTaxCalc_` (Kantin.gs) HARUS identik; ubah keduanya sekaligus lalu uji kesamaannya dengan banyak kasus acak. Server selalu menghitung ulang; POS mengirim `TotalTampil` dan transaksi ditolak bila berbeda. Pembulatan diskon dan pajak per baris memakai cara kumulatif agar tidak ada nilai negatif.
- Pajak transaksi disimpan di baris penjualan (`Pajak`, `DPP`, `PajakNama`, `PajakInklusif`, `PajakRincian`) sehingga perubahan tarif tidak mengubah transaksi lama. `Total` = yang dibayar pembeli (termasuk pajak); penjualan bersih/laba memakai `Total - Pajak`. Setoran dicatat di `KantinKeuangan` kategori `Setor Pajak` dan tidak dihitung sebagai biaya.
- Konfigurasi pajak disimpan sebagai satu baris `KantinPajak` di sheet Settings. Tab Pajak memakai satu `kantinData` (`Tab: 'pajak'`) dengan rekap bulanan yang dihitung di server.
- Pegawai toko (`KantinPegawai`, `KantinAbsensi`) dimuat lewat satu `kantinData` (`Tab: 'pegawai'`); jam absen selalu dari server, koreksi hanya admin.
- Kontak tambahan siswa/pegawai disimpan di `KantinPembeli` (satu baris per `Username`). WhatsApp kosong berarti mengikuti No. HP pengguna; nomor HP pegawai hanya dikirim ke admin.
- **Urutan menu & sub-tab** disimpan per akun di sheet `UserPrefs`, dikirim bersama respons `login` (tanpa request tambahan), dan hanya ditulis saat pengguna menekan Simpan. Menerapkan urutan cukup memindahkan tombol di DOM, tanpa menggambar ulang panel. Tab baru yang ditambahkan kelak otomatis berada di akhir.
- Mengganti cara pilih pada toolbar periode Laporan tidak boleh memuat data; hanya memilih nilai yang memuat.
- Kolom baru pada sheet selalu ditambahkan **di akhir** `SCHEMA` agar data lama tidak bergeser.

- POS: etalase 60% dan keranjang 40%, tinggi keduanya sama dan diatur `posFit()` mengikuti layar. Isi yang panjang digulir di dalam panel.
- Keranjang yang ditunda disimpan di `localStorage` perangkat kasir (`ca_kantin_hold`), tanpa request server dan tanpa memesan stok. Harga/stok diperiksa lagi saat dibuka; entri baru dihapus setelah pembayaran berhasil. Entri yang hasil kirimnya tidak pasti diberi tanda dan harus dikonfirmasi sebelum dibuka lagi.
- Sertifikat berukuran 1247×812 (rasio F4 landscape). Hiasan harus berupa elemen nyata (SVG pada `<img>`), bukan `::before/::after`, karena pseudo-element tidak ikut saat diunduh. Huruf khusus sertifikat dimuat hanya saat fitur dipakai.

## Keuangan
- Termin dihitung dari **nominal**: tiap termin `ceil(harga / jumlah termin)` (`terminState_`). `Dibuka` menentukan akses pertemuan, `Dibayar` = termin yang lunas, `Sisa`/`Kurang`/`Tagihan` untuk pengingat. Paket tanpa harga (0) tetap dihitung per transaksi.
- Harga dikunci per pendaftaran (`Langganan.Harga`); saat harga paket diubah, pendaftaran lama yang belum terkunci diisi harga sebelumnya.
- Posisi termin/sisa pada tiap pembayaran dihitung saat dibaca (`payRows_`, urut tanggal lalu baris), sehingga tetap benar setelah ubah/hapus. Jangan menyimpannya sebagai angka tetap.
- Pajak pembayaran: `payTax`/`payRate` (index.html) dan `payTax_`/`payRate_` (Code.gs) HARUS identik. Tarif disimpan di baris pembayaran; perubahan pengaturan tidak mengubah transaksi lama. `Jumlah` = uang diterima; yang mengurangi tagihan = `payPokok_`. Konfigurasi satu baris `KeuPajak` di Settings, kategori di `KeuKategori`.
- Ubah/hapus pembayaran, ubah/hapus pemasukan-pengeluaran, seluruh aksi gaji, pengaturan pajak, dan hapus kategori hanya admin (diperiksa di server). Selain admin tidak menerima nama/rincian gaji.
- Satu permintaan `keuangan` untuk semua sub-tab (cache 15 dtk) dan satu `keuReport` per periode (maks. 366 hari). Pindah jenis laporan tidak memanggil server. Laporan Keuangan dan Kantin memakai kerangka yang sama (`lapShell`, `kRepHtml`, `kRepPdf`, `kRepXlsx`).
- Saldo = pembayaran siswa + pemasukan - pengeluaran - gaji - pengambilan dana. Gaji hanya disimpan di `KeuGaji` (tidak digandakan ke `KeuTransaksi`).
- Di laporan, kategori yang mengandung kata "modal" atau "penarikan", serta pengambilan dana, tidak dihitung sebagai hasil usaha.
- Aksi keuangan baru harus berawalan `keu` atau masuk daftar `setup_()` di `route_`, dan aksi baca didaftarkan di `READS`.

## Database terpisah (`Database.gs`)
- Semua akses sheet tetap lewat `read_()`/`write_()`/`del_()`; jangan memanggil `getSheetByName` langsung untuk sheet Kantin/Payments. `where_(nama)` memilih database utama, database utama Kantin, atau spreadsheet bulanan.
- Sheet bulanan: `KantinPenjualan`, `KantinStok`, `KantinPembelanjaan`, `KantinKeuangan` (grup K) dan `Payments` (grup P). Bulan ditentukan dari kolom `Tanggal`; spreadsheet bulan dibuat saat tulis pertama dan didaftarkan di sheet `DbShards` (database utama). `_row` bulanan = kode bulan × 1.000.000 + baris; jangan menganggapnya nomor baris biasa. Mengubah `Tanggal` ke bulan lain memindahkan baris antarspreadsheet.
- **Selalu beri rentang bulan** bila hanya butuh sebagian: `read_(nama, 'YYYY-MM', 'YYYY-MM')`. `read_(nama)` tanpa rentang membuka semua bulan (dibantu cache 30 menit per bulan, dihapus saat ada tulis). Daftar Stok/Penjualan/Pembelanjaan/Keuangan Kantin memakai `Rentang` (bawaan 3 bulan, kunjungan kedua tetap kena cache 15 dtk). POS hanya membaca bulan ini dan bulan lalu.
- Saldo awal kas, rekap pajak, dan jumlah penjualan Kantin diambil dari sheet `KantinRingkasan` (satu baris per bulan, di database utama Kantin) yang diperbarui otomatis di akhir tiap penulisan (`flushDirty_` di dalam `withLock_`). Jangan menjumlah semua bulan secara manual; pakai `kKas_` dan `kRingkas_`.
- `Payments` tetap dibaca seluruh bulan (termin & sisa tagihan butuh riwayat penuh). Bila data sangat banyak, pertimbangkan ringkasan per langganan.
- Perpindahan dilakukan admin di Pengaturan > Database terpisah: bertahap (maks. ~4 menit per permintaan), aman diulang, verifikasi jumlah baris sebelum aktif, sheet lama diganti nama `ARSIP_*` (tidak dihapus). Selama proses, tulis Kantin/Pembayaran ditolak oleh `dbGuard_`.
- Edit manual di spreadsheet bulanan baru terlihat setelah cache habis atau tombol "Segarkan cache & ringkasan".
- Uji: jalankan perpindahan pada salinan data; cocokkan Laporan Kantin, Laporan Keuangan, Pajak, dan tab Pembayaran sebelum/sesudah; uji ubah tanggal pembayaran lintas bulan; uji POS saat bulan baru dimulai.

## LMS: akses konten & progres
- Tiap item LMS punya kolom `Akses` (`tampil` | `sembunyi` | `kunci`); item lama tanpa kolom ini: `GuruOnly=1` = sembunyi. Pertemuan punya status sendiri (`Visible`/`Locked`). Aturan siswa ada di `postShown_` (muncul di daftar) dan `postAllowed_` (boleh dibuka). Semua jalur yang membuka isi, lampiran, komentar, pengumpulan, dan asesmen wajib memakai `postAllowed_`.
- Item dikunci dikirim ke siswa hanya sebagai judul (isi, lampiran, tautan, soal tidak dikirim). Jangan menambah field baru ke stub tersebut tanpa memeriksa kebocorannya.
- Progres siswa (`done`, `persenSiswa`) dihitung dari data yang sudah dibaca `kelasView_`/`kelasList_` (satu kali baca `Results`); jangan membuat permintaan tambahan. Seret-lepas dan ubah akses hanya memanggil `movePost`/`setAkses` atas aksi pengguna.
- Tirai pertemuan murni sisi klien (`tm-closed`, tanpa permintaan server atau render ulang): bawaan tertutup kecuali pertemuan bertanda dan yang terakhir dibuka (`ca_kl_open_<user>_<kelas>` di localStorage). Ringkasan persen (`lmsStat`) dihitung dari data `kelasView` yang sama; daftar isi berupa daftar vertikal, bukan baris yang digulir ke samping.

## Editor teks berformat (`rtEditor`)
- Satu mesin untuk Catatan Guru/Siswa, isi materi & tugas LMS, jawaban siswa, Canvas, dan teks soal asesmen CBT. Jangan membuat editor baru; pasang `rtEditor(host, {html, onInput})` lalu simpan `.html()`. Callback `onInput` terpanggil juga saat pemasangan awal; abaikan dengan penanda `ready` agar tidak menandai "belum disimpan".
- Tampilkan teks berformat hanya lewat `rich()`/`richBox()` (sanitasi di sisi klien setiap kali ditampilkan, termasuk teks lama tanpa tag). Server membersihkan lagi dengan `cleanRich_` (satu-satunya sanitizer; `cleanHtml_` hanya meneruskan ke sana). Daftar gaya/tag yang diizinkan harus sama di `rtStyle`/`lmsSafeHTML` (index.html) dan `cleanRich_` (Code.gs); ubah keduanya sekaligus.
- Rumus disimpan sebagai `<span class="mf" data-tex="LaTeX">` (tanpa hasil render). KaTeX + mhchem dimuat dari cdnjs hanya saat ada rumus di halaman atau panel rumus dibuka; bila gagal dimuat, kode LaTeX ditampilkan apa adanya. Daftar contoh rumus diganti lewat `RT_TEX`, simbol lewat `XSYM`/`RT_SYM_EXTRA`.
- Batas panjang: Catatan 45.000, materi/tugas/jawaban 40.000, teks soal 12.000 karakter termasuk format (satu asesmen total 48.000). Tabel besar dan format berlapis memakan batas ini.
- Satu halaman dengan banyak editor (pembuat soal) memasang satu editor per soal; tetap ringan karena pendengar `selectionchange` hanya bekerja saat editor itu difokuskan.

- Aksi cepat "Penampilan Konten" (`aksesMassal`) mengubah pertemuan dan item sekaligus dalam satu permintaan; "pertemuan terakhir diberikan" = yang terbesar antara pertemuan Materi terakhir diberikan dan pertemuan yang sudah dilaksanakan (`lmsLast`). Toolbar `rtEditor` memakai warna tetap (tidak mengikuti tema ujian) dan tata letak 3 baris; jangan menaruh aturan CSS toolbar tanpa awalan `.rte`.

- Penilaian tugas: `gradeModal` (kelasSubs + nilaiTugas, tanpa permintaan tambahan); emblem nilai tugas (`taskEmb`, level 1–10 dari persen nilai) tampil di kartu tugas dan dihitung dari data `kelasView_` (`rata` untuk guru, `sub.Nilai` untuk siswa). Jangan memakai nama kelas `sr` untuk komponen baru: sr-only kini bernama `.sr-only` (sebelumnya bentrok dan menyembunyikan blok pengumpulan tugas).

## Emblem siswa di LMS
- `kelasView_` (siswa) mengirim `Emblem` dari catatan `Progress` yang `LmsID`-nya milik kelas itu (rata-rata indikator 1–10), tanpa permintaan tambahan. Tampilan memakai `BADGE`/`medal3D` yang sama dengan rapor.

## Kartu Identitas & login QR
- Satu permintaan `kartuData` memuat pengaturan kartu + daftar pengguna (kolom aman; HP pegawai hanya untuk admin; siswa hanya menerima datanya sendiri). `KodeReg` yang kosong dibuat otomatis (`kodeBaru_`) untuk semua peran. Pengaturan (desain, warna, teks, logo, ornamen) disimpan sebagai satu JSON `KartuCfg` di Settings lewat `saveKartu` (admin saja, divalidasi `cleanKartuSet_`).
- Kartu dibuat dari elemen HTML biasa dengan posisi mutlak; ornamen, QR, logo, dan foto berupa `<img>` data URL (bukan `::before/::after` dan bukan URL luar) agar ikut terunduh lewat `nodeToCanvas`. Foto, QR, dan logo disiapkan dulu (`kPrep`) sebelum penyusunan sinkron; QR memuat `qrcode-generator` hanya saat dibutuhkan. Pratinjau tidak memanggil server per perubahan warna/teks.
- Login menerima Username **atau** KodeReg (`login`, Username diutamakan bila bentrok). QR hanya berisi KodeReg dan tidak melewati password; pindai hanya mengisi kolom Username.
- Kelas `sr-only` (bukan `sr`) dipakai untuk teks khusus pembaca layar.

## Login, ujian, sertifikat, daftar kelas
- `setup_()` hanya melakukan pemeriksaan ringan (daftar nama sheet) tiap 10 menit; pemformatan berat dijalankan sekali per versi skema/kolom/mode database dan ditandai di Script Properties (`SUOK_<id>`). Jangan mengembalikan pemformatan semua sheet ke jalur login/baca. Ubah `SCHEMA`, `TIME_COLS_`, atau `TEXT_COLS_` otomatis memicu penyiapan ulang satu kali.
- Jawaban uraian ujian memakai `rtEditor` (mode `nocopy`, tanpa pemilih warna sistem agar jendela tidak kehilangan fokus) dan disimpan sebagai HTML yang dibersihkan `cleanRich_`; bila terlalu panjang, server menyimpannya sebagai teks biasa agar pengumpulan tidak gagal. Tampilkan jawaban hanya lewat `rich()`.
- Tata letak ujian: `.xroot` memakai `zoom:.75`, jadi lebar `.xin` (1700px) berarti ±1275px layar. Navigasi nomor ada di kiri (`.xside`), legendanya `.xleg`. Jangan memakai nama kelas `.xpg` (dipakai panel simbol lama).
- Sertifikat: 12 desain; `LogoUkuran` (40–200%) menjadi variabel CSS `--ls` yang dipakai semua tinggi logo. Hiasan tetap berupa `<img>` SVG.
- Hindari nama kelas CSS yang umum untuk komponen baru (`.kc`, `.sr`, `.xpg`): sebelumnya bentrok dan merusak kartu kelas/blok pengumpulan.

## Hasil asesmen ala game
- `xResultHtml`/`xResultFx` menampilkan emblem (`medal3D` + `BADGE`, level dari `taskLv(Skor,100)`) setelah `examSubmit`; tanpa permintaan tambahan. Bentuk emblem sama di semua tema; tema ujian (`data-xt`) hanya mewarnai latar, kartu, sinar, dan konfeti lewat variabel CSS `--xb/--xc/--xa/--xs`. Jangan menambah warna emblem per tema.
- Suara disintesis WebAudio (`xSfx`, tanpa berkas audio), dimulai dari klik/ketukan pertama (`prime`) agar tidak diblokir peramban, dapat dimatikan (`ca_sfx` di localStorage). Pengguna dengan `prefers-reduced-motion` mendapat tampilan statis tanpa animasi/konfeti. Daftar asesmen siswa memakai `taskEmb` untuk nilai yang sudah selesai.

## Verifikasi sebelum rilis
1. Periksa sintaks JavaScript `Code.gs`, `Kantin.gs`, dan `index.html`.
2. Uji buka/tutup tab Catatan Guru, Catatan Siswa, LMS, dan Kantin berulang; kunjungan kedua dalam TTL tidak boleh mengirim request baca baru.
3. Uji tambah/edit/hapus; data harus langsung diperbarui dan tidak membaca cache lama.
4. Uji navigasi cepat antartab untuk memastikan respons lama tidak menimpa tab baru.
5. Uji desktop dan ponsel pada koneksi lambat.
6. Uji loading logo saat login dan pindah tab; harus smooth tanpa lag.
7. Uji transaksi kantin: stok tidak negatif atau berkurang dua kali, kembalian tunai, nominal Transfer/QRIS harus pas, Belum Bayar hanya pembeli terdaftar, pembelian menambah stok, dan cicilan memperbarui sisa serta jumlah dibayar.
8. Uji barcode pabrik/aplikasi, label thermal tinggi 39–45 mm, label A4/F4, dan struk pada printer yang benar-benar digunakan.
9. Uji scan barcode pada perangkat nyata (ponsel Android/iOS dan laptop): barcode pabrik EAN-13, label buatan aplikasi (Code128), dan alat scan USB di kolom pencarian.
10. Uji ulang tombol Batal pada modal bertumpuk (form produk > scan/kamera) dan pastikan kamera mati setelah modal ditutup.
11. Uji tab Laporan: ganti periode dan jenis laporan; pindah jenis laporan tidak boleh mengirim request baru, kunjungan kedua dalam 15 detik tidak boleh mengirim request baca baru, dan tombol Muat ulang harus mengambil data terbaru.
12. Uji Unduh PDF, Cetak (F4), dan Unduh Excel untuk setiap jenis laporan pada periode kosong, periode berisi, dan periode panjang (banyak halaman); cocokkan total laporan dengan tab Penjualan/Keuangan/Piutang/Hutang.
13. Jangan mengklaim lebih cepat atau transaksi atomik tanpa pengujian pada deployment yang sebenarnya.
14. Uji pajak: otomatis dan manual, harga belum/sudah termasuk pajak, produk tarif khusus/bebas, struk, serta cocokkan total Laporan Pajak dengan Penjualan.
15. Uji absen pegawai (masuk ganda ditolak, koreksi admin) dan urutan menu/sub-tab setelah keluar lalu masuk lagi.
16. Uji simpan/lanjutkan keranjang di POS, dan unduh PDF keenam desain sertifikat dengan satu dan dua penanda tangan di perangkat yang benar-benar dipakai.
17. Uji Keuangan: bayar kurang lalu lunasi (pengingat & struk), ubah/hapus sebagai admin, pastikan pegawai tidak melihat tombolnya, pajak termasuk/ditambahkan, gaji, saldo, dan cocokkan laporan dengan tab terkait di perangkat serta printer yang benar-benar dipakai.

## Ujian (CBT) — anti-curang, draf, dan ulang ujian
- Aturan anti-curang ada di `examRun` (index.html): keluar layar penuh, pindah tab/aplikasi, blur, split screen (mobile), membuka cetak (`beforeprint`), tombol F1-F12/Windows/Alt/Ctrl+huruf/PrintScreen, klik kanan, salin/tempel, dan seleksi teks soal. Pelanggaran memanggil `finish(alasan)`: jawaban terisi dikirim dan alasan tersimpan di `Results.Alasan`.
- Draf jawaban dikirim bersama `examPing` **hanya bila berubah** (tanpa permintaan tambahan) dan disimpan di cache server (`draf_<kode>_<username>`, 6 jam). Jangan menulis draf ke sheet pada tiap ping.
- Kolom `Draf` ada di akhir `SCHEMA.Sesi`. `resetSiswa` menerima `mode`: `kosong` (hapus sesi + hasil) atau `lanjut` (sesi berstatus `LANJUT` menyimpan jawaban terakhir dari `Results.Jawaban` atau draf cache; `myAsm_` menandai `lanjut`, `examStart_` mengembalikannya sebagai `draf`).
- `examSubmit_` membandingkan waktu server (`Sesi.Mulai`) dengan `Durasi + 3 menit`; bila lewat, `Alasan` ditambah "Melebihi batas waktu" (tetap diterima).

## Mode tampilan & cetak/ekspor
- Mode layar (Fullscreen / Browser biasa) disimpan per perangkat di `localStorage` (`ca_display`); tombol ⛶ di menu samping dan panel di Pengaturan. Layar penuh hanya bisa dimulai setelah sentuhan/klik (`dspArm`); setelah ujian selesai dipasang ulang otomatis.
- Semua lembar ekspor (PDF/JPG F4) dirender di iframe tersembunyi selebar 1366 px (`deskDoc`/`sheetBox`) agar `@media (max-width)` memakai tata letak laptop di HP/tablet. `exportSheets` menerima fungsi (`() => lembar`) supaya lembar dihitung setelah iframe siap; iframe dibuang 60 detik setelah ekspor. Jangan membuat lembar ekspor langsung di `document.body`.
- Cetak Kantin/Keuangan di HP/tablet memakai `kRepPdf` (jsPDF, F4); di desktop tetap `printEl`. Laporan hasil asesmen memakai `lapSheets` (F4 landscape), bukan `window.print()`.
