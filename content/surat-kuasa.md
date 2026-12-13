+++
title = 'Surat Kuasa Pengambilan Dokumen/Gaji'
draft = false
+++

<style>
/* Desain Form Input (Tampilan Web) */
.form-container { max-width: 800px; margin: 2rem 0; font-family: sans-serif; }
.form-group { margin-bottom: 1rem; }
.form-group label { display: block; font-weight: bold; margin-bottom: 0.3rem; }
.form-group input, .form-group textarea { width: 100%; padding: 0.5rem; border: 1px solid #ccc; border-radius: 4px; box-sizing: border-box; }
.row-group { display: flex; gap: 15px; margin-bottom: 1rem; }

/* Desain Surat (Tampilan Cetak) */
#hasilSurat { font-family: "Times New Roman", Times, serif; font-size: 12pt; line-height: 1.5; color: black; background: white; }
.header-surat { text-align: center; margin-bottom: 30px; }
.header-surat h3 { margin: 0; font-size: 14pt; text-decoration: underline; text-underline-offset: 4px; }
.data-table { margin-left: 20px; margin-bottom: 15px; }
.data-table td { padding: 2px 10px 2px 0; vertical-align: top; }
.ttd-container { display: flex; justify-content: space-between; margin-top: 40px; padding: 0 20px; page-break-inside: avoid; }
.ttd-box { text-align: center; width: 45%; }
.ruang-ttd { height: 70px; display: flex; align-items: center; justify-content: center; }
.meterai { width: 80px; height: 40px; border: 1px dashed #000; display: flex; align-items: center; justify-content: center; text-align: center; font-size: 8pt; font-family: sans-serif; color: #555; }

@media print {
  @page { size: A4; margin: 2cm; }
  body * { visibility: hidden; }
  #hasilSurat, #hasilSurat * { visibility: visible; }
  #hasilSurat { position: absolute; left: 0; top: 0; width: 100%; }
  #hasilSurat > div { padding: 0 !important; } 
  .no-print { display: none !important; }
}
</style>

<div class="no-print form-container">
  <h2>Formulir Surat Kuasa</h2>
  
  <div class="form-group">
    <label>Kota/Kabupaten (Untuk Tanggal)</label>
    <input type="text" id="kota" placeholder="Contoh: Jakarta">
  </div>

  <hr style="margin: 1.5rem 0;">
  <h3>Pemberi Kuasa (Yang Memberi Izin)</h3>
  <div class="row-group">
    <div class="form-group" style="flex:2;"><label>Nama Lengkap</label><input type="text" id="p1Nama" placeholder="Contoh: Budi Santoso"></div>
    <div class="form-group" style="flex:1;"><label>NIK</label><input type="text" id="p1Nik" placeholder="Contoh: 3171..."></div>
  </div>
  <div class="row-group">
    <div class="form-group" style="flex:1;"><label>Jabatan / Instansi</label><input type="text" id="p1Jabatan" placeholder="Contoh: Staf HRD PT Maju"></div>
    <div class="form-group" style="flex:1;"><label>Alamat</label><input type="text" id="p1Alamat" placeholder="Contoh: Jl. Merdeka No. 12"></div>
  </div>

  <hr style="margin: 1.5rem 0;">
  <h3>Penerima Kuasa (Yang Mengambil)</h3>
  <div class="row-group">
    <div class="form-group" style="flex:2;"><label>Nama Lengkap</label><input type="text" id="p2Nama" placeholder="Contoh: Siti Aminah"></div>
    <div class="form-group" style="flex:1;"><label>NIK</label><input type="text" id="p2Nik" placeholder="Contoh: 3171..."></div>
  </div>
  <div class="row-group">
    <div class="form-group" style="flex:1;"><label>Hubungan / Jabatan</label><input type="text" id="p2Hubungan" placeholder="Contoh: Istri / Rekan Kerja"></div>
    <div class="form-group" style="flex:1;"><label>No. HP Penerima</label><input type="text" id="p2Hp" placeholder="Contoh: 0812..."></div>
  </div>

  <hr style="margin: 1.5rem 0;">
  <h3>Detail Objek / Dokumen</h3>
  <div class="form-group">
    <label>Dokumen / Barang yang Diambil</label>
    <input type="text" id="dokumen" placeholder="Contoh: Gaji Bulan Desember 2026, Ijazah Asli, atau BPKB Mobil">
  </div>
  <div class="form-group">
    <label>Nama Instansi / Perusahaan Tujuan</label>
    <input type="text" id="instansi" placeholder="Contoh: PT Maju Bersama Sejahtera (Bagian Keuangan)">
  </div>

  <button type="button" onclick="buatSurat()" style="padding:0.8rem 1.5rem;background:#0b6cf0;color:#fff;border:none;border-radius:4px;cursor:pointer;font-weight:bold; font-size:16px; margin-top:1rem;">Buat Surat Kuasa</button>
</div>

<div id="hasilSurat" style="display:none;"></div>

<script>
function buatSurat() {
  var kota = document.getElementById('kota').value || ".......................";
  
  var p1Nama = document.getElementById('p1Nama').value || ".......................";
  var p1Nik = document.getElementById('p1Nik').value || ".......................";
  var p1Jabatan = document.getElementById('p1Jabatan').value || ".......................";
  var p1Alamat = document.getElementById('p1Alamat').value || ".......................";
  
  var p2Nama = document.getElementById('p2Nama').value || ".......................";
  var p2Nik = document.getElementById('p2Nik').value || ".......................";
  var p2Hubungan = document.getElementById('p2Hubungan').value || ".......................";
  var p2Hp = document.getElementById('p2Hp').value || ".......................";
  
  var dokumen = document.getElementById('dokumen').value || ".......................";
  var instansi = document.getElementById('instansi').value || ".......................";

  var opsiTanggal = { year: 'numeric', month: 'long', day: 'numeric' };
  var tanggalIndo = new Date().toLocaleDateString('id-ID', opsiTanggal);

  var hasil = document.getElementById('hasilSurat');
  hasil.style.display = 'block';
  
  hasil.innerHTML = `
    <div style="padding: 1rem 2rem;">
      
      <div class="header-surat">
        <h3>SURAT KUASA</h3>
      </div>

      <p style="text-align: justify;">Yang bertanda tangan di bawah ini:</p>
      
      <table class="data-table">
        <tr><td>Nama</td><td>:</td><td>${p1Nama}</td></tr>
        <tr><td>NIK</td><td>:</td><td>${p1Nik}</td></tr>
        <tr><td>Jabatan/Instansi</td><td>:</td><td>${p1Jabatan}</td></tr>
        <tr><td>Alamat</td><td>:</td><td>${p1Alamat}</td></tr>
      </table>
      <p style="text-align: justify;">Dalam hal ini bertindak sebagai <strong>PEMBERI KUASA</strong>.</p>

      <p style="text-align: justify; margin-top: 20px;">Dengan ini memilih dan memberikan kuasa kepada:</p>
      
      <table class="data-table">
        <tr><td>Nama</td><td>:</td><td>${p2Nama}</td></tr>
        <tr><td>NIK</td><td>:</td><td>${p2Nik}</td></tr>
        <tr><td>Hubungan/Jabatan</td><td>:</td><td>${p2Hubungan}</td></tr>
        <tr><td>No. HP</td><td>:</td><td>${p2Hp}</td></tr>
      </table>
      <p style="text-align: justify;">Dalam hal ini bertindak sebagai <strong>PENERIMA KUASA</strong>.</p>

      <p style="text-align: justify; margin-top: 20px;">Untuk dan atas nama Pemberi Kuasa, Penerima Kuasa diberikan kewenangan penuh untuk mengambil dokumen/barang berupa: <strong>${dokumen}</strong> yang berada di <strong>${instansi}</strong>.</p>
      
      <p style="text-align: justify;">Kuasa ini diberikan dengan hak substitusi dan segala akibat hukum yang timbul dari pemberian kuasa ini menjadi tanggung jawab Pemberi Kuasa.</p>
      
      <p style="text-align: justify;">Demikian Surat Kuasa ini dibuat dengan sebenar-benarnya untuk dapat dipergunakan sebagaimana mestinya.</p>

      <div class="ttd-container">
        <div class="ttd-box">
          <p>Penerima Kuasa,</p>
          <div class="ruang-ttd"></div>
          <p><strong><u>${p2Nama}</u></strong></p>
        </div>
        <div class="ttd-box">
          <p>${kota}, ${tanggalIndo}<br>Pemberi Kuasa,</p>
          <div class="ruang-ttd"><div class="meterai">Meterai</div></div>
          <p><strong><u>${p1Nama}</u></strong></p>
        </div>
      </div>
    </div>

    <div class="no-print" style="text-align:center;margin-top:2rem;margin-bottom:2rem;">
      <button type="button" onclick="window.print()" style="padding:0.8rem 1.5rem;background:#28a745;color:#fff;border:none;border-radius:4px;cursor:pointer;font-size:1.1rem;font-weight:bold;">🖨️ Cetak / Simpan PDF (A4)</button>
    </div>
  `;
  
  hasil.scrollIntoView({behavior:'smooth'});
}
</script>