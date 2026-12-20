<p align="center"><img src="images/icon.png" width="112" alt="Ikon BakeryOS"></p>

<h1 align="center">BakeryOS</h1>

<p align="center">Sistem operasional toko roti dalam satu aplikasi: kasir, dapur, pesanan, stok bahan, resep, karyawan, pelanggan, dan WhatsApp.<br>
<em>One app to run a bakery: POS, kitchen display, orders, stock, recipes, staff, customers and WhatsApp.</em></p>

<p align="center"><img src="images/promo.gif" width="720" alt="Cuplikan BakeryOS"></p>

<p align="center"><a href="https://bakery-cashflow-oadi.vercel.app">Buka aplikasi</a> · <a href="images/promo.mp4">Tonton video promo (MP4)</a></p>

## Fitur

**Penjualan**
- **Kasir (POS).** Katalog bergambar, keranjang, diskon, pembayaran tunai, transfer, QRIS, atau metode buatan sendiri, kembalian otomatis, poin pelanggan, dan struk yang bisa dikirim lewat WhatsApp.
- **Pesanan dan pre-order.** Pesanan biasa, pre-order, custom, dan pesanan dari WhatsApp dalam satu daftar, dengan filter, DP atau lunas, dan hitung mundur sampai siap diambil.
- **WhatsApp.** Kotak masuk, balasan template, dan pesan yang bisa diubah langsung menjadi pesanan.

**Dapur dan stok**
- **Papan produksi.** Tahap Tunggu, Aduk, Fermentasi, Panggang, dan Kemas, berjalan otomatis sesuai waktu tiap tahap, dengan mode per pesanan atau per batch dan checklist QC.
- **Rencana produksi harian.** Jumlah roti yang perlu dibuat dihitung dari riwayat penjualan dan pre-order besok.
- **Stok bahan dan FEFO.** Batch dengan tanggal kedaluwarsa, peringatan stok kritis, opname, catatan waste, dan draf pembelian ke vendor.
- **Resep dan HPP.** Komposisi bahan per produk, biaya modal, margin, dan masa simpan.

**Toko dan tim**
- **Karyawan.** Shift, presensi wajah dan sidik jari, izin dan cuti, penggajian, dan skor kinerja.
- **Pelanggan.** Direktori, poin loyalitas, deposit, kampanye, dan ulasan.
- **Laporan.** Penjualan, HPP, margin, waste, laporan bulanan, dan ekspor XLSX.
- **Multi-outlet.** Dapur pusat dan outlet, transfer stok antar outlet.
- **PWA dan Android.** Bisa dipasang di tablet kasir atau ponsel.

## Tampilan

| | |
|---|---|
| ![Papan dapur](images/previews/preview-1.png) | ![Kasir](images/previews/preview-2.png) |
| ![Manajemen pesanan](images/previews/preview-3.png) | ![Produk, resep, dan HPP](images/previews/preview-4.png) |
| ![Stok bahan dan kedaluwarsa](images/previews/preview-5.png) | ![Pelanggan](images/previews/preview-6.png) |

Gambar dan video diambil dari aplikasi BakeryOS yang dijalankan di browser dengan data contoh. Foto produk adalah foto milik aplikasi. Nama pelanggan, karyawan, pesanan, dan angka penjualan adalah data contoh, bukan data toko yang sebenarnya.

## Teknologi

React 19 · TypeScript · Vite · Zustand · Supabase (PostgreSQL, Auth, Storage) · GSAP · server WhatsApp terpisah (Node.js) · pengenalan wajah untuk presensi · PWA dan Android WebView · Vercel.

## Kode sumber

Repo ini adalah etalase BakeryOS. Kode sumbernya ada di repo privat dan bisa diperlihatkan atas permintaan.

![Repo privat BakeryOS](images/github-private.png)
