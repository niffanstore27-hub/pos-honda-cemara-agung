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
