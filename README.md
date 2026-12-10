# Honda Cemara Agung — Simulasi Kredit

Website statis responsif, siap diuji di Android dan dipublikasikan melalui GitHub + Vercel.

## Data sumber
- Workbook: PLBANDUNGRAYA1OKTOBER.xlsx
- Sheet/model yang memiliki harga dan skema: 62
- Baris skema DP yang diproses: 15,348
- Tenor yang terdeteksi: 11, 17, 23, 29, 35, 47 bulan. Tenor mengikuti sheet masing-masing model.
- Periode tabel berbeda antar sheet (April, Juni, Juli, Oktober 2026); periode tiap model disimpan di data.json.

## Fitur
Katalog & pencarian model, harga OTR, pilihan DP dari tabel, pencarian DP terdekat, pilihan tenor, angsuran bulanan, pencarian motor berdasarkan batas cicilan, WhatsApp.

## Jalankan
Upload semua file dalam folder ini ke satu repository GitHub. Di Vercel pilih Add New Project → Import Git Repository → Deploy. Tidak memerlukan build command khusus; output root folder.

## Catatan
Implementasi ini membangun ulang fitur utama, bukan kode asli situs referensi. Workbook berisi 62 sheet/model (bukan 62). Foto produk/sales tidak ada di workbook sehingga belum disertakan. Nomor WhatsApp mengikuti nomor yang tercantum pada situs referensi; ubah konstanta WA di app.js jika perlu. Angka ditampilkan sesuai sumber dan perlu konfirmasi sebelum transaksi.


## Pembaruan versi mobile + galeri model 2026
- Memperbaiki layout tombol "Ajukan via WhatsApp" agar tidak bertumpuk dengan catatan pembiayaan pada layar HP.
- Menambahkan galeri referensi foto BeAT Series, PCX160, ADV/Forza/Stylo/Vario, dan foto showroom.
- Menambahkan daftar model matic yang tercantum di katalog resmi Astra Honda Motor: BeAT, BeAT Street, Genio, Scoopy, Vario 125, Vario 125 Street, Vario Evo 160, Stylo 160, PCX160, ADV160, dan Forza.
- Foto galeri di-load dari URL penerbit eksternal sehingga perangkat harus terhubung ke internet. Hak foto tetap milik pemilik/penerbit sumber.
- Galeri model 2026 adalah referensi katalog; skema DP/angsuran tetap hanya berasal dari workbook FIFGROUP yang diunggah. Model yang tidak memiliki sheet pada workbook tidak otomatis memiliki simulasi kredit.
- Katalog resmi AHM: https://www.astra-honda.com/product


## Pembaruan identitas dealer CAM
- Nama homepage: Pos Honda Cisaranten - CAM.
- Logo Cemara Agung Motor ditempatkan di `cam-logo.jpg`.
- WhatsApp Bisnis: 0881-2277-642 (tautan wa.me menggunakan format internasional 628812277642).
- Alamat: Jl. Cisaranten Kulon Blok CK No. 2, Sukamiskin, Arcamanik, Kota Bandung.
- Nomor WhatsApp juga dipakai otomatis pada tombol chat dan pesan simulasi kredit.
