+++
title = 'Surat Keterangan Penghasilan'
draft = false
+++

<style>
.form-container { max-width: 600px; margin: 2rem 0; font-family: sans-serif; }
.form-group { margin-bottom: 1rem; }
.form-group label { display: block; font-weight: bold; margin-bottom: 0.3rem; }
.form-group input, .form-group select, .form-group textarea { width: 100%; padding: 0.5rem; border: 1px solid #ccc; border-radius: 4px; font-family: inherit; }
#hasilSurat { font-family: "Times New Roman", Times, serif; font-size: 12pt; line-height: 1.5; color: black; background: white; }
.header-surat { text-align: center; margin-bottom: 20px; }
.header-surat h3 { margin: 0; font-size: 14pt; text-decoration: underline; text-underline-offset: 4px; }
.header-surat hr { border: none; border-top: 1px solid black; margin-top: 5px; }
.data-table { margin-left: 20px; margin-bottom: 15px; }
.data-table td { padding: 2px 10px 2px 0; vertical-align: top; }
.ttd-container { display: flex; justify-content: space-between; margin-top: 40px; padding: 0 20px; }
.ttd-box { text-align: center; width: 45%; }
.ruang-ttd { height: 70px; }
@media print {
  @page { size: A4; margin: 2cm; }
  body * { visibility: hidden; }
  #hasilSurat, #hasilSurat * { visibility: visible; }
  #hasilSurat { position: absolute; left: 0; top: 0; width: 100%; }
  .no-print { display: none !important; }
}
</style>

<div class="no-print form-container">
  <h2>Formulir Surat Keterangan Penghasilan</h2>
  <div class="form-group"><label>Kota/Kabupaten (Untuk Tanggal)</label><input type="text" id="kota" placeholder="Contoh: Bandung"></div>
  <div class="form-group"><label>Keperluan Surat</label><select id="keperluan" onchange="toggleKeperluanLain()"><option value="melengkapi persyaratan pendaftaran Beasiswa / KIP Kuliah">Beasiswa / KIP Kuliah</option><option value="melengkapi berkas pendaftaran sekolah / perguruan tinggi">Pendaftaran Sekolah / Kampus</option><option value="melengkapi persyaratan pengajuan Visa / Perjalanan ke Luar Negeri">Pengajuan Visa / Luar Negeri</option><option value="melengkapi persyaratan pengajuan Bantuan Sosial (Bansos) / Subsidi">Bantuan Sosial / Bansos</option><option value="melengkapi persyaratan pengajuan Kredit / Pembiayaan Bank">Pengajuan Kredit / Bank</option><option value="lainnya">Lainnya (Tulis Sendiri)</option></select></div>
  <div class="form-group" id="inputKeperluanLain" style="display:none;"><label>Tulis Keperluan Spesifik</label><input type="text" id="keperluanCustom" placeholder="Contoh: melengkapi syarat bebas biaya wisuda"></div>
  <hr style="margin: 1.5rem 0;"><h3>Data Orang Tua</h3>
  <div class="form-group"><label>Nama Orang Tua</label><input type="text" id="ortuNama" placeholder="Contoh: Budi Santoso"></div>
  <div class="form-group"><label>NIK Orang Tua</label><input type="text" id="ortuNik" placeholder="Contoh: 3273000000000000"></div>
  <div class="form-group"><label>Pekerjaan</label><input type="text" id="ortuPekerjaan" placeholder="Contoh: Karyawan Swasta / Petani"></div>
  <div class="form-group"><label>Alamat Lengkap</label><textarea id="ortuAlamat" rows="2" placeholder="Contoh: Jl. Merdeka No. 12"></textarea></div>
  <hr style="margin: 1.5rem 0;"><h3>Data Anak (Jika Diperlukan)</h3>
  <div class="form-group"><label>Nama Anak (Kosongkan jika tidak ada)</label><input type="text" id="anakNama" placeholder="Contoh: Andi Pratama"></div>
  <div class="form-group"><label>NIM / NISN / Sekolah</label><input type="text" id="anakInfo" placeholder="Contoh: NIM 12345678 - Universitas Maju"></div>
  <hr style="margin: 1.5rem 0;"><h3>Penghasilan & Pengesahan</h3>
  <div class="form-group"><label>Penghasilan per Bulan (Angka)</label><input type="text" id="penghasilanAngka" placeholder="Contoh: 3.500.000"></div>
  <div class="form-group"><label>Penghasilan per Bulan (Huruf)</label><input type="text" id="penghasilanHuruf" placeholder="Contoh: Tiga Juta Lima Ratus Ribu Rupiah"></div>
  <div class="form-group"><label>Pengesahan (Sesuai Jenis Pekerjaan)</label><select id="pengesahan"><option value="informal">Pekerja Informal (Disahkan RT/RW)</option><option value="formal">Pekerja Formal (Disahkan HRD / Perusahaan)</option></select></div>
  <button type="button" onclick="buatSurat()" style="padding:0.8rem 1.5rem;background:#0b6cf0;color:#fff;border:none;border-radius:4px;cursor:pointer;font-weight:bold; font-size:16px; margin-top:1rem;">Buat Surat</button>
</div>

<div id="hasilSurat" style="display:none;"></div>

<script>
function toggleKeperluanLain() {
  var select = document.getElementById('keperluan');
  var inputLain = document.getElementById('inputKeperluanLain');
  if (select.value === 'lainnya') { inputLain.style.display = 'block'; } else { inputLain.style.display = 'none'; }
}
function buatSurat() {
  var kota = document.getElementById('kota').value || ".......................";
  var keperluanSelect = document.getElementById('keperluan').value;
  var keperluan = keperluanSelect === 'lainnya' ? document.getElementById('keperluanCustom').value : keperluanSelect;
  var ortuNama = document.getElementById('ortuNama').value || ".......................";
  var ortuNik = document.getElementById('ortuNik').value || ".......................";
  var ortuPekerjaan = document.getElementById('ortuPekerjaan').value || ".......................";
  var ortuAlamat = document.getElementById('ortuAlamat').value || ".......................";
  var anakNama = document.getElementById('anakNama').value;
  var anakInfo = document.getElementById('anakInfo').value;
  var penghasilanAngka = document.getElementById('penghasilanAngka').value || ".......................";
  var penghasilanHuruf = document.getElementById('penghasilanHuruf').value || ".......................";
  var pengesahan = document.getElementById('pengesahan').value;
  var opsiTanggal = { year: 'numeric', month: 'long', day: 'numeric' };
  var tanggalIndo = new Date().toLocaleDateString('id-ID', opsiTanggal);
  var teksAnak = "";
  if(anakNama !== "") { teksAnak = `<p style="margin-top: 15px;">Yang bersangkutan adalah Orang Tua / Wali dari:</p><table class="data-table"><tr><td>Nama Anak</td><td>:</td><td>${anakNama}</td></tr><tr><td>NIM/NISN/Instansi</td><td>:</td><td>${anakInfo}</td></tr></table>`; }
  var teksTtdKiri = "";
  if(pengesahan === "informal") { teksTtdKiri = `<p>Mengetahui,<br>Ketua RT / RW</p><div class="ruang-ttd"></div><p>(..................................)</p>`; } else { teksTtdKiri = `<p>Mengesahkan,<br>HRD / Pimpinan Perusahaan</p><div class="ruang-ttd"></div><p>(..................................)</p>`; }
  var hasil = document.getElementById('hasilSurat');
  hasil.style.display = 'block';
  
  hasil.innerHTML = `
    <div style="padding: 1rem 2rem;">
      <div class="header-surat"><h3>SURAT KETERANGAN PENGHASILAN</h3><hr></div>
      <p style="margin-top: 20px;">Yang bertanda tangan di bawah ini:</p>
      <table class="data-table"><tr><td>Nama</td><td>:</td><td>${ortuNama}</td></tr><tr><td>NIK</td><td>:</td><td>${ortuNik}</td></tr><tr><td>Pekerjaan</td><td>:</td><td>${ortuPekerjaan}</td></tr><tr><td>Alamat</td><td>:</td><td>${ortuAlamat}</td></tr></table>
      ${teksAnak}
      <p style="text-align: justify; margin-top: 20px;">Dengan ini menerangkan dengan sebenar-benarnya bahwa penghasilan rata-rata per bulan yang saya terima adalah sebesar <strong>Rp ${penghasilanAngka} (${penghasilanHuruf})</strong>.</p>
      <p style="text-align: justify;">Surat keterangan ini saya buat untuk keperluan <strong>${keperluan}</strong>.</p>
      <p style="text-align: justify;">Demikian surat keterangan ini dibuat dengan sebenar-benarnya dan dapat dipergunakan sebagaimana mestinya.</p>
      <div class="ttd-container">
        <div class="ttd-box" style="margin-top: 20px;">${teksTtdKiri}</div>
        <div class="ttd-box"><p>${kota}, ${tanggalIndo}</p><p style="margin-top: 0;">Hormat Saya,</p><div class="ruang-ttd"></div><p><strong><u>${ortuNama}</u></strong></p></div>
      </div>
    </div>
    <div class="no-print" style="text-align:center;margin-top:2rem;margin-bottom:2rem;"><button type="button" onclick="window.print()" style="padding:0.8rem 1.5rem;background:#28a745;color:#fff;border:none;border-radius:4px;cursor:pointer;font-size:1.1rem;font-weight:bold;">🖨️ Cetak / Simpan PDF (A4)</button></div>
  `;
  hasil.scrollIntoView({behavior:'smooth'});
}
</script>