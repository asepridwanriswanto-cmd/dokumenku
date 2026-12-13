+++
title = 'Surat Pernyataan Penghasilan Orang Tua'
draft = false
+++

<style>
.form-container { max-width: 600px; margin: 2rem 0; font-family: sans-serif; }
.form-group { margin-bottom: 1rem; }
.form-group label { display: block; font-weight: bold; margin-bottom: 0.3rem; }
.form-group input, .form-group textarea { width: 100%; padding: 0.5rem; border: 1px solid #ccc; border-radius: 4px; }
#hasilSurat { font-family: "Times New Roman", Times, serif; font-size: 12pt; line-height: 1.5; color: black; background: white; }
.header-surat { text-align: center; margin-bottom: 20px; }
.header-surat h3 { margin: 0; font-size: 14pt; text-decoration: underline; text-underline-offset: 4px; }
.header-surat hr { border: none; border-top: 1px solid black; margin-top: 5px; }
.data-table { margin-left: 20px; margin-bottom: 15px; }
.data-table td { padding: 2px 10px 2px 0; vertical-align: top; }
.tgl-surat { text-align: right; margin-bottom: 5px; margin-right: 20px;}
.ttd-container { display: flex; justify-content: space-between; margin-top: 30px; padding: 0 40px; }
.ttd-box { text-align: center; }
.ruang-ttd { height: 70px; display: flex; flex-direction: column; align-items: center; justify-content: center; }
.meterai { width: 85px; height: 45px; border: 1px dashed #000; display: flex; align-items: center; justify-content: center; text-align: center; font-size: 8pt; font-family: sans-serif; color: #555; margin: 5px 0; }
@media print {
  @page { size: A4; margin: 2cm; }
  body * { visibility: hidden; }
  #hasilSurat, #hasilSurat * { visibility: visible; }
  #hasilSurat { position: absolute; left: 0; top: 0; width: 100%; }
  .no-print { display: none !important; }
}
</style>

<div class="no-print form-container">
  <h2>Formulir Pernyataan Penghasilan (UTBK/Beasiswa)</h2>
  <div class="form-group"><label>Kota/Kabupaten (Untuk Tanggal)</label><input type="text" id="kota" placeholder="Contoh: Jakarta"></div>
  <hr style="margin: 1.5rem 0;"><h3>Data Orang Tua</h3>
  <div class="form-group"><label>Nama Orang Tua</label><input type="text" id="ortuNama" placeholder="Contoh: Ahmad Sodrajat"></div>
  <div class="form-group"><label>Usia</label><input type="text" id="ortuUsia" placeholder="Contoh: 48 Tahun"></div>
  <div class="form-group"><label>Pekerjaan</label><input type="text" id="ortuPekerjaan" placeholder="Contoh: Wiraswasta"></div>
  <div class="form-group"><label>Alamat</label><textarea id="ortuAlamat" rows="2" placeholder="Contoh: Jl. Merdeka No. 12"></textarea></div>
  <hr style="margin: 1.5rem 0;"><h3>Data Anak / Calon Mahasiswa</h3>
  <div class="form-group"><label>Nama Anak</label><input type="text" id="anakNama" placeholder="Contoh: Rizky Saputra"></div>
  <div class="form-group"><label>No. Peserta UTBK / NIM</label><input type="text" id="anakUtbk" placeholder="Contoh: 240311998"></div>
  <div class="form-group"><label>Fakultas / Jurusan</label><input type="text" id="anakFakultas" placeholder="Contoh: Ilmu Komputer"></div>
  <div class="form-group"><label>Universitas</label><input type="text" id="anakUniv" placeholder="Contoh: Universitas Maju"></div>
  <hr style="margin: 1.5rem 0;"><h3>Penghasilan</h3>
  <div class="form-group"><label>Angka Penghasilan</label><input type="text" id="penghasilanAngka" placeholder="Contoh: 3.500.000,-"></div>
  <div class="form-group"><label>Huruf Penghasilan</label><input type="text" id="penghasilanHuruf" placeholder="Contoh: Tiga Juta Lima Ratus Ribu Rupiah"></div>
  <button type="button" onclick="buatSurat()" style="padding:0.8rem 1.5rem;background:#0b6cf0;color:#fff;border:none;border-radius:4px;cursor:pointer;font-weight:bold; font-size:16px; margin-top:1rem;">Buat Surat</button>
</div>

<div id="hasilSurat" style="display:none;"></div>

<script>
function buatSurat() {
  var kota = document.getElementById('kota').value || ".......................";
  var ortuNama = document.getElementById('ortuNama').value || ".......................";
  var ortuUsia = document.getElementById('ortuUsia').value || ".......................";
  var ortuPekerjaan = document.getElementById('ortuPekerjaan').value || ".......................";
  var ortuAlamat = document.getElementById('ortuAlamat').value || ".......................";
  var anakNama = document.getElementById('anakNama').value || ".......................";
  var anakUtbk = document.getElementById('anakUtbk').value || ".......................";
  var anakFakultas = document.getElementById('anakFakultas').value || ".......................";
  var anakUniv = document.getElementById('anakUniv').value || ".......................";
  var penghasilanAngka = document.getElementById('penghasilanAngka').value || ".......................";
  var penghasilanHuruf = document.getElementById('penghasilanHuruf').value || ".......................";
  var opsiTanggal = { year: 'numeric', month: 'long', day: 'numeric' };
  var tanggalIndo = new Date().toLocaleDateString('id-ID', opsiTanggal);
  var hasil = document.getElementById('hasilSurat');
  hasil.style.display = 'block';
  
  hasil.innerHTML = `
    <div style="padding: 1rem 2rem;">
      <div class="header-surat"><h3>SURAT PERNYATAAN PENGHASILAN ORANG TUA</h3><hr></div>
      <p style="margin-top: 20px;">Saya yang bertanda tangan di bawah ini:</p>
      <table class="data-table">
        <tr><td>Nama</td><td>:</td><td>${ortuNama}</td></tr>
        <tr><td>Usia</td><td>:</td><td>${ortuUsia}</td></tr>
        <tr><td>Pekerjaan</td><td>:</td><td>${ortuPekerjaan}</td></tr>
        <tr><td>Alamat</td><td>:</td><td>${ortuAlamat}</td></tr>
      </table>
      <p style="margin-top: 20px;">Merupakan orang tua/wali dari calon mahasiswa:</p>
      <table class="data-table">
        <tr><td>Nama</td><td>:</td><td>${anakNama}</td></tr>
        <tr><td>No. Peserta UTBK</td><td>:</td><td>${anakUtbk}</td></tr>
        <tr><td>Fakultas/Jurusan</td><td>:</td><td>${anakFakultas}</td></tr>
        <tr><td>Universitas</td><td>:</td><td>${anakUniv}</td></tr>
      </table>
      <p style="text-align: justify; margin-top: 20px;">Dengan ini menyatakan bahwa saat ini saya memiliki penghasilan rata-rata sebesar <strong>Rp${penghasilanAngka} (${penghasilanHuruf})</strong> per bulan.</p>
      <p style="text-align: justify;">Demikian surat pernyataan ini saya buat dengan sebenar-benarnya. Jika di kemudian hari ditemukan bahwa data ini tidak benar, saya bersedia menerima sanksi berupa pembatalan hak UKT atau sanksi hukum yang berlaku.</p>
      <div class="ttd-container">
        <div class="ttd-box" style="margin-top: 40px;"><p>Mengetahui,<br>Ketua RT 05 / RW 02</p><div class="ruang-ttd"></div><p style="font-size: 10pt;">(Tanda Tangan & Cap)</p></div>
        <div class="ttd-box"><div class="tgl-surat">${kota}, ${tanggalIndo}</div><p style="margin-top: 0;">Hormat Saya,</p><div class="ruang-ttd"><div class="meterai">Meterai<br>Rp10.000</div></div><p><strong><u>${ortuNama}</u></strong><br><span style="font-size: 10pt;">(Materai Rp10.000 & Tanda Tangan)</span></p></div>
      </div>
    </div>
    <div class="no-print" style="text-align:center;margin-top:2rem;margin-bottom:2rem;"><button type="button" onclick="window.print()" style="padding:0.8rem 1.5rem;background:#28a745;color:#fff;border:none;border-radius:4px;cursor:pointer;font-size:1.1rem;font-weight:bold;">🖨️ Cetak / Simpan PDF (A4)</button></div>
  `;
  hasil.scrollIntoView({behavior:'smooth'});
}
</script>