+++
title = 'Invoice / Kwitansi UMKM'
draft = false
+++

<style>
/* Desain Form Input (Tampilan Web) */
.form-container { max-width: 800px; margin: 2rem 0; font-family: sans-serif; }
.form-group { margin-bottom: 1rem; }
.form-group label { display: block; font-weight: bold; margin-bottom: 0.3rem; }
.form-group input, .form-group textarea { width: 100%; padding: 0.5rem; border: 1px solid #ccc; border-radius: 4px; }

/* Desain Kotak Panduan (Permanen) */
.info-box {
  background-color: #f8f9fa;
  border: 1px solid #dee2e6;
  border-left: 5px solid #0b6cf0;
  padding: 15px 20px;
  border-radius: 4px;
  margin-bottom: 1.5rem;
  font-size: 0.95rem;
  color: #333;
  box-shadow: 0 2px 4px rgba(0,0,0,0.02);
}
.info-box strong { color: #0b6cf0; display: block; margin-bottom: 8px; font-size: 1rem; }
.info-box ul { margin: 0; padding-left: 20px; line-height: 1.6; }
.info-box li { margin-bottom: 5px; }

/* Desain Tabel Item Dinamis (CSS Grid agar Sejajar) */
.item-row { 
  display: grid; 
  grid-template-columns: 3fr 1fr 2fr 36px; 
  gap: 10px; 
  margin-bottom: 0.5rem; 
}
.item-row input { 
  width: 100%; 
  padding: 0.5rem; 
  border: 1px solid #ccc; 
  border-radius: 4px; 
  box-sizing: border-box;
}
.btn-hapus { background: #dc3545; color: white; border: none; border-radius: 4px; cursor: pointer; font-weight: bold; }
.btn-tambah { background: #17a2b8; color: white; border: none; padding: 0.5rem 1rem; border-radius: 4px; cursor: pointer; font-weight: bold; margin-bottom: 1.5rem; margin-top: 0.5rem; }

/* Desain Invoice (Tampilan Cetak) */
#hasilSurat { font-family: sans-serif; font-size: 11pt; color: black; background: white; }
.invoice-header { display: flex; justify-content: space-between; border-bottom: 2px solid #333; padding-bottom: 20px; margin-bottom: 20px; }
.invoice-title { font-size: 24pt; font-weight: bold; color: #0b6cf0; margin: 0; }
.invoice-details table { text-align: right; }
.invoice-details td { padding: 2px 0 2px 10px; }
.invoice-info { display: flex; justify-content: space-between; margin-bottom: 30px; }
.bill-to h4, .bill-from h4 { margin: 0 0 5px 0; color: #555; text-transform: uppercase; font-size: 9pt; letter-spacing: 1px; }
.bill-to p, .bill-from p { margin: 0; line-height: 1.4; }
table.invoice-table { width: 100%; border-collapse: collapse; margin-bottom: 20px; }
table.invoice-table th { background-color: #f4f4f4; border-bottom: 2px solid #ddd; padding: 10px; text-align: left; font-size: 10pt; text-transform: uppercase; }
table.invoice-table td { border-bottom: 1px solid #ddd; padding: 10px; }
table.invoice-table th.right, table.invoice-table td.right { text-align: right; }
table.invoice-table th.center, table.invoice-table td.center { text-align: center; }
.grand-total { text-align: right; font-size: 14pt; font-weight: bold; margin-top: 10px; }
.ttd-container { margin-top: 50px; text-align: right; margin-right: 20px; page-break-inside: avoid; }
.ruang-ttd { height: 60px; }

@media print {
  @page { size: A4; margin: 1.5cm; }
  body * { visibility: hidden; }
  #hasilSurat, #hasilSurat * { visibility: visible; }
  #hasilSurat { position: absolute; left: 0; top: 0; width: 100%; }
  #hasilSurat > div { padding: 0 !important; } 
  .no-print { display: none !important; }
  table.invoice-table { page-break-inside: auto; }
  tr { page-break-inside: avoid; page-break-after: auto; }
}
</style>

<div class="no-print form-container">
  <h2>Formulir Invoice / Kwitansi</h2>
  
  <!-- KOTAK INFORMASI PERMANEN -->
  <div class="info-box">
    <strong>Panduan & Fitur Spesial Invoice Ini:</strong>
    <ul>
      <li><strong>Hitungan Otomatis:</strong> Jika Anda memasukkan 2 di Qty dan 50000 di Harga Satuan, sistem akan otomatis mengalikannya menjadi Rp 100.000.</li>
      <li><strong>Format Rupiah:</strong> Anda tidak perlu mengetik titik atau "Rp". Cukup ketik angkanya (misal 150000), dan saat dicetak akan berubah menjadi Rp 150.000.</li>
      <li><strong>Tabel Dinamis:</strong> Anda bisa mengklik "+ Tambah Baris" jika barang yang dijual lebih dari satu, dan tombol merah "X" untuk menghapus baris.</li>
      <li><strong>Desain Standar:</strong> Menggunakan tata letak invoice profesional (Header, Bill To, Tabel, dan Grand Total).</li>
    </ul>
  </div>

  <div style="display:flex; gap:15px; margin-bottom:1rem;">
    <div class="form-group" style="flex:1;">
      <label>Nama Perusahaan</label>
      <input type="text" id="namaPerusahaan" placeholder="Contoh: PT Maju Bersama">
    </div>
    <div class="form-group" style="flex:1;">
      <label>No. Invoice</label>
      <input type="text" id="noInvoice" placeholder="Contoh: INV/2026/001">
    </div>
  </div>

  <div class="form-group">
    <label>Alamat & Kontak Perusahaan</label>
    <input type="text" id="kontakPerusahaan" placeholder="Contoh: Jl. Merdeka No. 12, Jakarta | 08123456789">
  </div>

  <div class="form-group">
    <label>Kepada Yth (Nama Pembeli)</label>
    <input type="text" id="namaPembeli" placeholder="Contoh: Budi Santoso">
  </div>
  <div class="form-group">
    <label>Alamat Pembeli</label>
    <input type="text" id="alamatPembeli" placeholder="Contoh: Jl. Sudirman No. 4, Jakarta">
  </div>
  <div class="form-group">
    <label>Tanggal Invoice</label>
    <input type="date" id="tglInvoice">
  </div>

  <hr style="margin: 1.5rem 0;">
  <h3>Daftar Barang / Jasa</h3>

  <div id="itemsContainer">
    <!-- Default 1 baris item -->
    <div class="item-row">
      <input type="text" class="item-name" placeholder="Nama Barang / Jasa" value="">
      <input type="number" class="item-qty" placeholder="Qty" value="1">
      <input type="number" class="item-price" placeholder="Harga Satuan (Rp)" value="">
      <button type="button" class="btn-hapus" onclick="hapusItem(this)">X</button>
    </div>
  </div>
  
  <button type="button" class="btn-tambah" onclick="tambahItem()">+ Tambah Baris</button>
  
  <br>
  <button type="button" onclick="buatInvoice()" style="padding:0.8rem 1.5rem;background:#0b6cf0;color:#fff;border:none;border-radius:4px;cursor:pointer;font-weight:bold; font-size:16px;">Buat Invoice</button>
</div>

<div id="hasilSurat" style="display:none;"></div>

<script>
// Fungsi Tambah/Hapus Barang
function tambahItem() {
  var container = document.getElementById('itemsContainer');
  var div = document.createElement('div');
  div.className = 'item-row';
  div.innerHTML = `
    <input type="text" class="item-name" placeholder="Nama Barang / Jasa" value="">
    <input type="number" class="item-qty" placeholder="Qty" value="1">
    <input type="number" class="item-price" placeholder="Harga Satuan (Rp)" value="">
    <button type="button" class="btn-hapus" onclick="hapusItem(this)">X</button>
  `;
  container.appendChild(div);
}

function hapusItem(button) {
  button.parentNode.remove();
}

// Fungsi Format Rupiah
function formatRupiah(angka) {
  return new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', minimumFractionDigits: 0 }).format(angka);
}

// Fungsi Utama
function buatInvoice() {
  // Ambil data umum
  var namaPerusahaan = document.getElementById('namaPerusahaan').value || "Nama Perusahaan";
  var kontakPerusahaan = document.getElementById('kontakPerusahaan').value || "Alamat Perusahaan";
  var noInvoice = document.getElementById('noInvoice').value || "INV-001";
  var namaPembeli = document.getElementById('namaPembeli').value || "Pelanggan";
  var alamatPembeli = document.getElementById('alamatPembeli').value || "Alamat Pembeli";
  
  var tglInput = document.getElementById('tglInvoice').value;
  var opsiTanggal = { year: 'numeric', month: 'long', day: 'numeric' };
  var tanggalIndo = tglInput ? new Date(tglInput).toLocaleDateString('id-ID', opsiTanggal) : new Date().toLocaleDateString('id-ID', opsiTanggal);

  // Loop data barang
  var itemRows = document.querySelectorAll('.item-row');
  var tableHtml = "";
  var grandTotal = 0;
  var no = 1;

  itemRows.forEach(function(row) {
    var namaBarang = row.querySelector('.item-name').value;
    var qty = parseFloat(row.querySelector('.item-qty').value) || 0;
    var harga = parseFloat(row.querySelector('.item-price').value) || 0;
    
    if(namaBarang !== "") {
      var subtotal = qty * harga;
      grandTotal += subtotal;
      
      tableHtml += `
        <tr>
          <td class="center">${no}</td>
          <td>${namaBarang}</td>
          <td class="center">${qty}</td>
          <td class="right">${formatRupiah(harga)}</td>
          <td class="right">${formatRupiah(subtotal)}</td>
        </tr>
      `;
      no++;
    }
  });

  // Tampilkan Hasil
  var hasil = document.getElementById('hasilSurat');
  hasil.style.display = 'block';
  
  hasil.innerHTML = `
    <div style="padding: 1rem 2rem;">
      
      <!-- Header Invoice -->
      <div class="invoice-header">
        <div class="bill-from">
          <h2 style="margin:0; font-size:20pt;">${namaPerusahaan}</h2>
          <p>${kontakPerusahaan}</p>
        </div>
        <div class="invoice-details">
          <h1 class="invoice-title">INVOICE</h1>
          <table>
            <tr><td>No. Invoice:</td><td><strong>${noInvoice}</strong></td></tr>
            <tr><td>Tanggal:</td><td>${tanggalIndo}</td></tr>
          </table>
        </div>
      </div>

      <!-- Info Pembeli -->
      <div class="invoice-info">
        <div class="bill-to">
          <h4>Ditagihkan Kepada:</h4>
          <p><strong>${namaPembeli}</strong></p>
          <p>${alamatPembeli}</p>
        </div>
      </div>

      <!-- Tabel Barang -->
      <table class="invoice-table">
        <thead>
          <tr>
            <th class="center" style="width: 5%;">No</th>
            <th style="width: 45%;">Deskripsi Barang / Jasa</th>
            <th class="center" style="width: 10%;">Qty</th>
            <th class="right" style="width: 20%;">Harga Satuan</th>
            <th class="right" style="width: 20%;">Subtotal</th>
          </tr>
        </thead>
        <tbody>
          ${tableHtml}
        </tbody>
      </table>

      <!-- Grand Total -->
      <div class="grand-total">
        Total Tagihan: <span style="color: #0b6cf0;">${formatRupiah(grandTotal)}</span>
      </div>

      <!-- Tanda Tangan -->
      <div class="ttd-container">
        <p>Hormat kami,</p>
        <div class="ruang-ttd"></div>
        <p><strong><u>${namaPerusahaan}</u></strong></p>
      </div>
    </div>

    <div class="no-print" style="text-align:center;margin-top:2rem;margin-bottom:2rem;">
      <button type="button" onclick="window.print()" style="padding:0.8rem 1.5rem;background:#28a745;color:#fff;border:none;border-radius:4px;cursor:pointer;font-size:1.1rem;font-weight:bold;">🖨️ Cetak / Simpan PDF (A4)</button>
    </div>
  `;
  
  hasil.scrollIntoView({behavior:'smooth'});
}
</script>