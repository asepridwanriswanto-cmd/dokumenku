+++
title = 'Surat Perjanjian Sewa Menyewa'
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
.pasal { margin-top: 20px; }
.pasal h4 { margin: 0 0 5px 0; text-align: center; font-size: 12pt; }
.pasal p { margin: 0 0 10px 0; text-align: justify; }
.ttd-container { display: flex; justify-content: space-between; margin-top: 50px; padding: 0 40px; page-break-inside: avoid; }
.ttd-box { text-align: center; width: 40%; }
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
  <h2>Formulir Perjanjian Sewa Menyewa</h2>
  
  <div class="form-group">
    <label>Kota/Kabupaten (Untuk Tanggal)</label>
    <input type="text" id="kota" placeholder="Contoh: Jakarta">
  </div>

  <hr style="margin: 1.5rem 0;">
  <h3>Pihak Pertama (Pemilik)</h3>
  <div class="row-group">
    <div class="form-group" style="flex:2;"><label>Nama Lengkap</label><input type="text" id="p1Nama" placeholder="Contoh: Ahmad"></div>
    <div class="form-group" style="flex:1;"><label>NIK</label><input type="text" id="p1Nik" placeholder="Contoh: 3171..."></div>
    <div class="form-group" style="flex:1;"><label>No. HP</label><input type="text" id="p1Hp" placeholder="Contoh: 0812..."></div>
  </div>
  <div class="form-group"><label>Alamat</label><textarea id="p1Alamat" rows="2" placeholder="Contoh: Jl. Merdeka No. 12"></textarea></div>

  <hr style="margin: 1.5rem 0;">
  <h3>Pihak Kedua (Penyewa)</h3>
  <div class="row-group">
    <div class="form-group" style="flex:2;"><label>Nama Lengkap</label><input type="text" id="p2Nama" placeholder="Contoh: Budi"></div>
    <div class="form-group" style="flex:1;"><label>NIK</label><input type="text" id="p2Nik" placeholder="Contoh: 3171..."></div>
    <div class="form-group" style="flex:1;"><label>No. HP</label><input type="text" id="p2Hp" placeholder="Contoh: 0898..."></div>
  </div>
  <div class="form-group"><label>Alamat</label><textarea id="p2Alamat" rows="2" placeholder="Contoh: Jl. Sudirman No. 4"></textarea></div>

  <hr style="margin: 1.5rem 0;">
  <h3>Detail Objek & Kesepakatan</h3>
  <div class="form-group">
    <label>Objek Sewa (Detail)</label>
    <input type="text" id="objek" placeholder="Contoh: Ruko 2 Lantai di Jl. Merdeka No. 12, Luas 100m2, Listrik 1300W">
  </div>
  <div class="row-group">
    <div class="form-group" style="flex:1;"><label>Harga Sewa (Rp)</label><input type="number" id="harga" placeholder="Contoh: 5000000"></div>
    <div class="form-group" style="flex:1;"><label>Jangka Waktu</label><input type="text" id="durasi" placeholder="Contoh: 1 Tahun / 6 Bulan"></div>
  </div>
  <div class="row-group">
    <div class="form-group" style="flex:1;"><label>Tanggal Mulai</label><input type="date" id="tglMulai"></div>
    <div class="form-group" style="flex:1;"><label>Tanggal Selesai</label><input type="date" id="tglSelesai"></div>
  </div>
  <div class="form-group"><label>Ketentuan Tambahan (Opsional)</label><textarea id="ketentuan" rows="2" placeholder="Contoh: Uang muka sebesar 50% saat tanda tangan."></textarea></div>

  <button type="button" onclick="buatSurat()" style="padding:0.8rem 1.5rem;background:#0b6cf0;color:#fff;border:none;border-radius:4px;cursor:pointer;font-weight:bold; font-size:16px; margin-top:1rem;">Buat Surat Perjanjian</button>
</div>

<div id="hasilSurat" style="display:none;"></div>

<script>
function formatRupiah(angka) {
  return new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', minimumFractionDigits: 0 }).format(angka);
}

function buatSurat() {
  var kota = document.getElementById('kota').value || ".......................";
  
  var p1Nama = document.getElementById('p1Nama').value || ".......................";
  var p1Nik = document.getElementById('p1Nik').value || ".......................";
  var p1Hp = document.getElementById('p1Hp').value || ".......................";
  var p1Alamat = document.getElementById('p1Alamat').value || ".......................";
  
  var p2Nama = document.getElementById('p2Nama').value || ".......................";
  var p2Nik = document.getElementById('p2Nik').value || ".......................";
  var p2Hp = document.getElementById('p2Hp').value || ".......................";
  var p2Alamat = document.getElementById('p2Alamat').value || ".......................";
  
  var objek = document.getElementById('objek').value || ".......................";
  var hargaInput = document.getElementById('harga').value;
  var harga = hargaInput ? formatRupiah(hargaInput) : ".......................";
  var durasi = document.getElementById('durasi').value || ".......................";
  
  var tglMulaiInput = document.getElementById('tglMulai').value;
  var tglSelesaiInput = document.getElementById('tglSelesai').value;
  var ketentuan = document.getElementById('ketentuan').value;

  var opsiTanggal = { year: 'numeric', month: 'long', day: 'numeric' };
  var tanggalIndo = new Date().toLocaleDateString('id-ID', opsiTanggal);
  
  var tglMulaiIndo = tglMulaiInput ? new Date(tglMulaiInput).toLocaleDateString('id-ID', opsiTanggal) : ".......................";
  var tglSelesaiIndo = tglSelesaiInput ? new Date(tglSelesaiInput).toLocaleDateString('id-ID', opsiTanggal) : ".......................";

  var teksKetentuan = "";
  if(ketentuan !== "") {
    teksKetentuan = `<div class="pasal"><h4>Pasal 4<br>Ketentuan Tambahan</h4><p>${ketentuan}</p></div>`;
  }

  var hasil = document.getElementById('hasilSurat');
  hasil.style.display = 'block';
  
  hasil.innerHTML = `
    <div style="padding: 1rem 2rem;">
      
      <div class="header-surat">
        <h3>SURAT PERJANJIAN SEWA MENYEWA</h3>
      </div>

      <p style="text-align: justify;">Pada hari ini, tanggal <strong>${tanggalIndo}</strong>, bertempat di <strong>${kota}</strong>, kami yang bertanda tangan di bawah ini:</p>
      
      <table class="data-table">
        <tr><td>Nama</td><td>:</td><td>${p1Nama}</td></tr>
        <tr><td>NIK</td><td>:</td><td>${p1Nik}</td></tr>
        <tr><td>No. HP</td><td>:</td><td>${p1Hp}</td></tr>
        <tr><td>Alamat</td><td>:</td><td>${p1Alamat}</td></tr>
      </table>
      <p style="text-align: justify;">Selanjutnya disebut sebagai <strong>PIHAK PERTAMA (Pemilik)</strong>.</p>

      <table class="data-table" style="margin-top:20px;">
        <tr><td>Nama</td><td>:</td><td>${p2Nama}</td></tr>
        <tr><td>NIK</td><td>:</td><td>${p2Nik}</td></tr>
        <tr><td>No. HP</td><td>:</td><td>${p2Hp}</td></tr>
        <tr><td>Alamat</td><td>:</td><td>${p2Alamat}</td></tr>
      </table>
      <p style="text-align: justify;">Selanjutnya disebut sebagai <strong>PIHAK KEDUA (Penyewa)</strong>.</p>
      
      <p style="text-align: justify; margin-top: 20px;">Kedua belah pihak sepakat untuk mengikatkan diri dalam Perjanjian Sewa Menyewa dengan ketentuan sebagai berikut:</p>

      <div class="pasal">
        <h4>Pasal 1<br>Objek Sewa</h4>
        <p>PIHAK PERTAMA menyewakan kepada PIHAK KEDUA, dan PIHAK KEDUA menyewa dari PIHAK PERTAMA berupa: <strong>${objek}</strong>.</p>
      </div>

      <div class="pasal">
        <h4>Pasal 2<br>Harga Sewa dan Jangka Waktu</h4>
        <p>Harga sewa disepakati sebesar <strong>${harga}</strong> untuk jangka waktu <strong>${durasi}</strong>, terhitung sejak tanggal <strong>${tglMulaiIndo}</strong> sampai dengan <strong>${tglSelesaiIndo}</strong>.</p>
      </div>

      <div class="pasal">
        <h4>Pasal 3<br>Kewajiban Para Pihak</h4>
        <p>1. PIHAK KEDUA wajib membayar harga sewa sesuai kesepakatan dan menjaga kondisi objek sewa dengan baik.</p>
        <p>2. PIHAK PERTAMA wajib menyerahkan objek sewa dalam keadaan baik dan siap pakai kepada PIHAK KEDUA pada tanggal yang disepakati.</p>
      </div>

      ${teksKetentuan}

      <p style="text-align: justify; margin-top: 20px;">Demikian perjanjian ini dibuat dengan sadar, tanpa paksaan dari pihak mana pun, dan dibuat dalam rangkap 2 (dua) yang memiliki kekuatan hukum yang sama.</p>

      <div class="ttd-container">
        <div class="ttd-box">
          <p>PIHAK PERTAMA<br>(Pemilik)</p>
          <div class="ruang-ttd"><div class="meterai">Meterai</div></div>
          <p><strong><u>${p1Nama}</u></strong></p>
        </div>
        <div class="ttd-box">
          <p>PIHAK KEDUA<br>(Penyewa)</p>
          <div class="ruang-ttd"><div class="meterai">Meterai</div></div>
          <p><strong><u>${p2Nama}</u></strong></p>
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