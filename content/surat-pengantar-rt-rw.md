+++
title = 'Surat Pengantar RT/RW'
draft = false
+++

<style>
/* Desain Form Input (Tampilan Web) */
.form-container { max-width: 600px; margin: 2rem 0; font-family: sans-serif; }
.form-group { margin-bottom: 1rem; }
.form-group label { display: block; font-weight: bold; margin-bottom: 0.3rem; }
.form-group input, .form-group select, .form-group textarea { width: 100%; padding: 0.5rem; border: 1px solid #ccc; border-radius: 4px; font-family: inherit; }

/* Desain Surat (Tampilan Cetak) */
#hasilSurat { font-family: "Times New Roman", Times, serif; font-size: 12pt; line-height: 1.5; color: black; background: white; }
.header-surat { text-align: center; margin-bottom: 20px; }
.header-surat h3 { margin: 0; font-size: 14pt; text-decoration: underline; text-underline-offset: 4px; }
.header-surat p { margin: 5px 0 0 0; font-size: 11pt; }
.header-surat hr { border: none; border-top: 1px solid black; margin-top: 10px; margin-bottom: 20px;}
.data-table { margin-left: 20px; margin-bottom: 15px; }
.data-table td { padding: 2px 10px 2px 0; vertical-align: top; }
.ttd-container { display: flex; justify-content: space-between; margin-top: 40px; padding: 0 30px; }
.ttd-box { text-align: center; width: 45%; }
.ruang-ttd { height: 70px; }

/* ATURAN KHUSUS PRINT / PDF */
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
  <h2>Formulir Surat Pengantar RT/RW</h2>
  
  <div class="form-group">
    <label>Kota/Kabupaten (Untuk Tanggal)</label>
    <input type="text" id="kota" placeholder="Contoh: Jakarta">
  </div>

  <hr style="margin: 1.5rem 0;">
  <h3>Data Wilayah</h3>
  <div style="display:flex; gap:10px;">
    <div class="form-group" style="flex:1;"><label>RT</label><input type="text" id="rt" placeholder="Contoh: 01"></div>
    <div class="form-group" style="flex:1;"><label>RW</label><input type="text" id="rw" placeholder="Contoh: 02"></div>
  </div>
  <div class="form-group">
    <label>Desa / Kelurahan & Kecamatan</label>
    <input type="text" id="desa" placeholder="Contoh: Kel. Menteng, Kec. Menteng">
  </div>

  <hr style="margin: 1.5rem 0;">
  <h3>Data Warga</h3>
  <div class="form-group">
    <label>Nama Lengkap</label>
    <input type="text" id="nama" placeholder="Contoh: Budi Santoso">
  </div>
  <div class="form-group">
    <label>NIK</label>
    <input type="text" id="nik" placeholder="Contoh: 3171000000000000">
  </div>
  <div class="form-group">
    <label>Tempat, Tanggal Lahir</label>
    <input type="text" id="ttl" placeholder="Contoh: Jakarta, 12 Mei 1998">
  </div>
  <div style="display:flex; gap:10px;">
    <div class="form-group" style="flex:1;">
      <label>Jenis Kelamin</label>
      <select id="jk"><option value="Laki-laki">Laki-laki</option><option value="Perempuan">Perempuan</option></select>
    </div>
    <div class="form-group" style="flex:1;">
      <label>Agama</label>
      <input type="text" id="agama" placeholder="Contoh: Islam">
    </div>
  </div>
  <div class="form-group">
    <label>Pekerjaan</label>
    <input type="text" id="pekerjaan" placeholder="Contoh: Karyawan Swasta">
  </div>
  <div class="form-group">
    <label>Alamat Lengkap</label>
    <textarea id="alamat" rows="2" placeholder="Contoh: Jl. Merdeka No. 12"></textarea>
  </div>

  <hr style="margin: 1.5rem 0;">
  <h3>Keperluan Surat</h3>
  <div class="form-group">
    <label>Pilih Keperluan</label>
    <select id="keperluan">
      <option value="Pembuatan Kartu Tanda Penduduk (KTP)">Pembuatan KTP</option>
      <option value="Pembuatan Surat Keterangan Catatan Kepolisian (SKCK)">Pembuatan SKCK</option>
      <option value="Pengajuan Surat Keterangan Domisili">Surat Keterangan Domisili</option>
      <option value="Pengurusan Surat Pernyataan Ahli Waris">Surat Pernyataan Ahli Waris</option>
      <option value="lainnya">Lainnya (Tulis Sendiri)</option>
    </select>
  </div>
  <div class="form-group" id="inputKeperluanLain" style="display:none;">
    <label>Tulis Keperluan Spesifik</label>
    <input type="text" id="keperluanCustom" placeholder="Contoh: Pengurusan Administrasi Bank">
  </div>

  <button type="button" onclick="buatSurat()" style="padding:0.8rem 1.5rem;background:#0b6cf0;color:#fff;border:none;border-radius:4px;cursor:pointer;font-weight:bold; font-size:16px; margin-top:1rem;">Buat Surat</button>
</div>

<div id="hasilSurat" style="display:none;"></div>

<script>
// Fungsi Tampilkan Input Keperluan Lain
document.getElementById('keperluan').addEventListener('change', function() {
  var inputLain = document.getElementById('inputKeperluanLain');
  if (this.value === 'lainnya') { inputLain.style.display = 'block'; } else { inputLain.style.display = 'none'; }
});

function buatSurat() {
  // Ambil data
  var kota = document.getElementById('kota').value || ".......................";
  var rt = document.getElementById('rt').value || "...";
  var rw = document.getElementById('rw').value || "...";
  var desa = document.getElementById('desa').value || ".......................";
  
  var nama = document.getElementById('nama').value || ".......................";
  var nik = document.getElementById('nik').value || ".......................";
  var ttl = document.getElementById('ttl').value || ".......................";
  var jk = document.getElementById('jk').value;
  var agama = document.getElementById('agama').value || ".......................";
  var pekerjaan = document.getElementById('pekerjaan').value || ".......................";
  var alamat = document.getElementById('alamat').value || ".......................";
  
  var keperluanSelect = document.getElementById('keperluan').value;
  var keperluan = keperluanSelect === 'lainnya' ? document.getElementById('keperluanCustom').value : keperluanSelect;

  // Format Tanggal Indonesia
  var opsiTanggal = { year: 'numeric', month: 'long', day: 'numeric' };
  var tanggalIndo = new Date().toLocaleDateString('id-ID', opsiTanggal);

  // Tampilkan Hasil
  var hasil = document.getElementById('hasilSurat');
  hasil.style.display = 'block';
  
  hasil.innerHTML = `
    <div style="padding: 1rem 2rem;">
      
      <!-- Header Surat -->
      <div class="header-surat">
        <h3>PENGURUS RT ${rt} / RW ${rw}</h3>
        <p>${desa}</p>
        <hr>
      </div>

      <p style="margin-top: 20px;">Yang bertanda tangan di bawah ini, Pengurus RT ${rt} / RW ${rw}, menerangkan dengan sebenarnya bahwa:</p>
      
      <table class="data-table">
        <tr><td>Nama</td><td>:</td><td>${nama}</td></tr>
        <tr><td>NIK</td><td>:</td><td>${nik}</td></tr>
        <tr><td>Tempat, Tgl Lahir</td><td>:</td><td>${ttl}</td></tr>
        <tr><td>Jenis Kelamin</td><td>:</td><td>${jk}</td></tr>
        <tr><td>Agama</td><td>:</td><td>${agama}</td></tr>
        <tr><td>Pekerjaan</td><td>:</td><td>${pekerjaan}</td></tr>
        <tr><td>Alamat</td><td>:</td><td>${alamat}</td></tr>
      </table>

      <p style="text-align: justify; margin-top: 20px;">
        Adalah benar nama tersebut di atas berdomisili di wilayah RT ${rt} / RW ${rw}, ${desa}.
      </p>
      <p style="text-align: justify;">
        Surat pengantar ini dibuat untuk keperluan <strong>${keperluan}</strong>.
      </p>
      <p style="text-align: justify;">
        Demikian surat pengantar ini dibuat dengan sebenar-benarnya untuk dapat dipergunakan sebagaimana mestinya.
      </p>

      <!-- Tanda Tangan -->
      <div class="ttd-container">
        <div class="ttd-box">
          <p>Mengetahui,<br>Ketua RW ${rw}</p>
          <div class="ruang-ttd"></div>
          <p><strong><u>(..................................)</u></strong></p>
        </div>
        <div class="ttd-box">
          <p>${kota}, ${tanggalIndo}<br>Ketua RT ${rt}</p>
          <div class="ruang-ttd"></div>
          <p><strong><u>(..................................)</u></strong></p>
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