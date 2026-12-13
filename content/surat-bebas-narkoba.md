+++
title = 'Surat Pernyataan Bebas Narkoba'
draft = false
+++

<style>
/* Desain Form Input (Tampilan Web) */
.form-container { max-width: 700px; margin: 2rem 0; font-family: sans-serif; }
.form-group { margin-bottom: 1rem; }
.form-group label { display: block; font-weight: bold; margin-bottom: 0.3rem; }
.form-group input, .form-group select, .form-group textarea { width: 100%; padding: 0.5rem; border: 1px solid #ccc; border-radius: 4px; box-sizing: border-box; font-family: inherit;}
.row-group { display: flex; gap: 15px; margin-bottom: 1rem; }

/* Desain Surat (Tampilan Cetak) */
#hasilSurat { font-family: "Times New Roman", Times, serif; font-size: 12pt; line-height: 1.6; color: black; background: white; }
.header-surat { text-align: center; margin-bottom: 30px; }
.header-surat h3 { margin: 0; font-size: 14pt; text-decoration: underline; text-underline-offset: 4px; }
.data-table { margin-left: 30px; margin-bottom: 20px; }
.data-table td { padding: 2px 10px 2px 0; vertical-align: top; }

/* Pengaturan Tanda Tangan */
.ttd-container-double { display: flex; justify-content: space-between; margin-top: 40px; padding: 0 20px; page-break-inside: avoid; }
.ttd-container-single { margin-top: 40px; text-align: right; margin-right: 40px; page-break-inside: avoid; }
.ttd-box { text-align: center; width: 45%; }
.ruang-ttd { height: 70px; display: flex; align-items: center; justify-content: center; }
.ruang-ttd-single { height: 70px; display: flex; align-items: center; justify-content: flex-end; margin-right: 20px;}
.meterai { width: 85px; height: 45px; border: 1px dashed #000; display: flex; align-items: center; justify-content: center; text-align: center; font-size: 8pt; font-family: sans-serif; color: #555; }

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
  <h2>Formulir Surat Pernyataan Bebas Narkoba</h2>
  
  <div class="form-group">
    <label>Kota/Kabupaten (Untuk Tanggal)</label>
    <input type="text" id="kota" placeholder="Contoh: Jakarta">
  </div>

  <hr style="margin: 1.5rem 0;">
  <h3>Jenis Penggunaan</h3>
  <div class="form-group">
    <label>Pilih Tujuan Surat</label>
    <select id="jenisPenggunaan" onchange="toggleOrtu()">
      <option value="umum">Umum / Daftar Kuliah / Lamaran Pegawai (Ttd Pribadi)</option>
      <option value="kedinasan">Daftar Sekolah Kedinasan (Ttd Pribadi + Orang Tua)</option>
    </select>
  </div>

  <hr style="margin: 1.5rem 0;">
  <h3>Data Diri Pelamar</h3>
  
  <div class="form-group">
    <label>Nama Lengkap</label>
    <input type="text" id="nama" placeholder="Contoh: Budi Santoso">
  </div>
  <div class="row-group">
    <div class="form-group" style="flex:1;">
      <label>NIK</label>
      <input type="text" id="nik" placeholder="Contoh: 3171...">
    </div>
    <div class="form-group" style="flex:1;">
      <label>Jenis Kelamin</label>
      <select id="jk">
        <option value="Laki-laki">Laki-laki</option>
        <option value="Perempuan">Perempuan</option>
      </select>
    </div>
  </div>
  <div class="form-group">
    <label>Tempat, Tanggal Lahir</label>
    <input type="text" id="ttl" placeholder="Contoh: Bandung, 12 Mei 1998">
  </div>
  <div class="form-group">
    <label>Alamat Lengkap</label>
    <textarea id="alamat" rows="2" placeholder="Contoh: Jl. Merdeka No. 12, RT 01/RW 02"></textarea>
  </div>
  <div class="form-group">
    <label>Pekerjaan / Pendidikan</label>
    <input type="text" id="pekerjaan" placeholder="Contoh: Mahasiswa / Karyawan Swasta">
  </div>

  <!-- BAGIAN ORANG TUA (Hanya Muncul Jika Pilih Kedinasan) -->
  <div id="sectionOrtu" style="display:none;">
    <hr style="margin: 1.5rem 0;">
    <h3>Data Orang Tua / Wali</h3>
    <div class="form-group">
      <label>Nama Orang Tua / Wali</label>
      <input type="text" id="ortuNama" placeholder="Contoh: Ahmad Sodrajat">
    </div>
  </div>

  <hr style="margin: 1.5rem 0;">
  <h3>Keperluan</h3>
  <div class="form-group">
    <label>Untuk Keperluan Spesifik</label>
    <input type="text" id="keperluan" placeholder="Contoh: Melengkapi syarat pendaftaran IPDN / Beasiswa / PT Maju">
  </div>

  <button type="button" onclick="buatSurat()" style="padding:0.8rem 1.5rem;background:#0b6cf0;color:#fff;border:none;border-radius:4px;cursor:pointer;font-weight:bold; font-size:16px; margin-top:1rem;">Buat Surat Pernyataan</button>
</div>

<div id="hasilSurat" style="display:none;"></div>

<script>
// Fungsi untuk menampilkan/menyembunyikan input orang tua
function toggleOrtu() {
  var jenis = document.getElementById('jenisPenggunaan').value;
  var sectionOrtu = document.getElementById('sectionOrtu');
  if (jenis === 'kedinasan') {
    sectionOrtu.style.display = 'block';
  } else {
    sectionOrtu.style.display = 'none';
  }
}

function buatSurat() {
  var jenis = document.getElementById('jenisPenggunaan').value;
  var kota = document.getElementById('kota').value || ".......................";
  var nama = document.getElementById('nama').value || ".......................";
  var nik = document.getElementById('nik').value || ".......................";
  var jk = document.getElementById('jk').value;
  var ttl = document.getElementById('ttl').value || ".......................";
  var alamat = document.getElementById('alamat').value || ".......................";
  var pekerjaan = document.getElementById('pekerjaan').value || ".......................";
  var keperluan = document.getElementById('keperluan').value || ".......................";
  
  var ortuNama = "";
  var ttdHtml = "";

  var opsiTanggal = { year: 'numeric', month: 'long', day: 'numeric' };
  var tanggalIndo = new Date().toLocaleDateString('id-ID', opsiTanggal);

  // Logika Penentuan Tanda Tangan
  if (jenis === 'kedinasan') {
    ortuNama = document.getElementById('ortuNama').value || ".......................";
    
    // Tanda Tangan 2 Kolom (Orang Tua & Pelamar)
    ttdHtml = `
      <div class="ttd-container-double">
        <div class="ttd-box">
          <p>Mengetahui,<br>Orang Tua / Wali</p>
          <div class="ruang-ttd"></div>
          <p><strong><u>${ortuNama}</u></strong></p>
        </div>
        <div class="ttd-box">
          <p>${kota}, ${tanggalIndo}<br>Yang membuat pernyataan,</p>
          <div class="ruang-ttd"><div class="meterai">Meterai<br>Rp10.000</div></div>
          <p><strong><u>${nama}</u></strong></p>
        </div>
      </div>
    `;
  } else {
    // Tanda Tangan 1 Kolom (Hanya Pelamar)
    ttdHtml = `
      <div class="ttd-container-single">
        <p>${kota}, ${tanggalIndo}<br>Yang membuat pernyataan,</p>
        <div class="ruang-ttd-single"><div class="meterai">Meterai<br>Rp10.000</div></div>
        <p style="margin-right: 20px;"><strong><u>${nama}</u></strong></p>
      </div>
    `;
  }

  var hasil = document.getElementById('hasilSurat');
  hasil.style.display = 'block';
  
  hasil.innerHTML = `
    <div style="padding: 1rem 2rem;">
      
      <div class="header-surat">
        <h3>SURAT PERNYATAAN BEBAS NARKOBA</h3>
      </div>

      <p style="text-align: justify;">Yang bertanda tangan di bawah ini:</p>
      
      <table class="data-table">
        <tr><td>Nama</td><td>:</td><td>${nama}</td></tr>
        <tr><td>NIK</td><td>:</td><td>${nik}</td></tr>
        <tr><td>Jenis Kelamin</td><td>:</td><td>${jk}</td></tr>
        <tr><td>Tempat, Tgl Lahir</td><td>:</td><td>${ttl}</td></tr>
        <tr><td>Alamat</td><td>:</td><td>${alamat}</td></tr>
        <tr><td>Pekerjaan</td><td>:</td><td>${pekerjaan}</td></tr>
      </table>

      <p style="text-align: justify; margin-top: 20px;">
        Dengan ini menyatakan dengan sesungguhnya bahwa saya <strong>TIDAK PERNAH</strong> dan <strong>TIDAK SEDANG</strong> menggunakan, menyalahgunakan, memiliki, menyimpan, mengedarkan, maupun terlibat dalam penyalahgunaan Narkotika, Psikotropika, dan Zat Adiktif lainnya (Narkoba).
      </p>
      <p style="text-align: justify;">
        Surat pernyataan ini saya buat dengan sebenar-benarnya untuk keperluan <strong>${keperluan}</strong>.
      </p>
      <p style="text-align: justify;">
        Apabila di kemudian hari terbukti bahwa pernyataan saya ini tidak benar, saya bersedia menerima sanksi administratif maupun sanksi hukum yang berlaku, serta bersedia dicabut statusnya dari instansi terkait.
      </p>

      ${ttdHtml}
    </div>

    <div class="no-print" style="text-align:center;margin-top:2rem;margin-bottom:2rem;">
      <button type="button" onclick="window.print()" style="padding:0.8rem 1.5rem;background:#28a745;color:#fff;border:none;border-radius:4px;cursor:pointer;font-size:1.1rem;font-weight:bold;">🖨️ Cetak / Simpan PDF (A4)</button>
    </div>
  `;
  
  hasil.scrollIntoView({behavior:'smooth'});
}
</script>