+++
title = 'Surat Lamaran Kerja'
draft = false
+++

<style>
.form-container { max-width: 600px; margin: 2rem 0; font-family: sans-serif; }
.form-group { margin-bottom: 1rem; }
.form-group label { display: block; font-weight: bold; margin-bottom: 0.3rem; }
.form-group input, .form-group textarea { width: 100%; padding: 0.5rem; border: 1px solid #ccc; border-radius: 4px; }
.lampiran-item { display: flex; gap: 10px; margin-bottom: 0.5rem; }
.lampiran-item input { flex: 1; padding: 0.5rem; border: 1px solid #ccc; border-radius: 4px; }
.btn-hapus { background: #dc3545; color: white; border: none; padding: 0 12px; border-radius: 4px; cursor: pointer; font-weight: bold; }
.btn-tambah { background: #17a2b8; color: white; border: none; padding: 0.5rem 1rem; border-radius: 4px; cursor: pointer; font-weight: bold; margin-bottom: 1.5rem; }
#hasilSurat { font-family: "Times New Roman", Times, serif; font-size: 12pt; line-height: 1.4; color: black; background: white; }
.tanggal-surat { text-align: right; margin-bottom: 10px; }
.hal-lampiran { margin-bottom: 15px; }
.tujuan-surat { margin-bottom: 15px; }
.data-table { margin-left: 30px; margin-bottom: 10px; }
.data-table td { padding: 1px 10px 1px 0; vertical-align: top; }
.ttd-container { margin-top: 20px; text-align: right; margin-right: 20px; page-break-inside: avoid; }
.ruang-ttd { height: 50px; }
@media print {
  @page { size: A4; margin: 1.5cm 2cm; }
  body * { visibility: hidden; }
  #hasilSurat, #hasilSurat * { visibility: visible; }
  #hasilSurat { position: absolute; left: 0; top: 0; width: 100%; }
  #hasilSurat > div { padding: 0 !important; } 
  .no-print { display: none !important; }
}
</style>

<div class="no-print form-container">
  <h2>Formulir Surat Lamaran Kerja</h2>
  <div class="form-group"><label>Kota/Kabupaten (Untuk Tanggal)</label><input type="text" id="kota" placeholder="Contoh: Jakarta"></div>
  <div class="form-group"><label>Nama Perusahaan / Instansi Tujuan</label><input type="text" id="perusahaan" placeholder="Contoh: PT Maju Bersama"></div>
  <div class="form-group"><label>Posisi yang Dilamar</label><input type="text" id="posisi" placeholder="Contoh: Staf Administrasi"></div>
  <div class="form-group"><label>Sumber Informasi Lowongan</label><input type="text" id="sumberInfo" placeholder="Contoh: Website LinkedIn"></div>
  <hr style="margin: 1.5rem 0;"><h3>Data Diri Pelamar</h3>
  <div class="form-group"><label>Nama Lengkap (Sesuai Ijazah)</label><input type="text" id="nama" placeholder="Contoh: Budi Santoso, S.Kom"></div>
  <div class="form-group"><label>Tempat, Tanggal Lahir</label><input type="text" id="ttl" placeholder="Contoh: Bandung, 12 Mei 1998"></div>
  <div class="form-group"><label>Pendidikan Terakhir</label><input type="text" id="pendidikan" placeholder="Contoh: S1 Teknik Informatika - Universitas Maju"></div>
  <div class="form-group"><label>Alamat Lengkap</label><textarea id="alamat" rows="2" placeholder="Contoh: Jl. Merdeka No. 12"></textarea></div>
  <div class="form-group"><label>No. HP / WhatsApp</label><input type="tel" id="hp" placeholder="Contoh: 081234567890"></div>
  <div class="form-group"><label>Alamat Email</label><input type="email" id="email" placeholder="Contoh: budi@gmail.com"></div>
  <hr style="margin: 1.5rem 0;"><h3>Berkas Lampiran</h3>
  <p style="font-size: 0.9rem; color: #666; margin-bottom: 1rem;">Hapus atau tambah baris sesuai syarat dari perusahaan.</p>
  <div id="lampiranContainer">
    <div class="lampiran-item"><input type="text" class="input-lampiran" value="Daftar Riwayat Hidup (CV)"><button type="button" class="btn-hapus" onclick="hapusLampiran(this)">X</button></div>
    <div class="lampiran-item"><input type="text" class="input-lampiran" value="Fotokopi Ijazah dan Transkrip Nilai"><button type="button" class="btn-hapus" onclick="hapusLampiran(this)">X</button></div>
    <div class="lampiran-item"><input type="text" class="input-lampiran" value="Fotokopi KTP"><button type="button" class="btn-hapus" onclick="hapusLampiran(this)">X</button></div>
  </div>
  <button type="button" class="btn-tambah" onclick="tambahLampiran()">+ Tambah Lampiran Baru</button>
  <br>
  <button type="button" onclick="buatSurat()" style="padding:0.8rem 1.5rem;background:#0b6cf0;color:#fff;border:none;border-radius:4px;cursor:pointer;font-weight:bold; font-size:16px;">Buat Surat</button>
</div>

<div id="hasilSurat" style="display:none;"></div>

<script>
function tambahLampiran() { var container = document.getElementById('lampiranContainer'); var div = document.createElement('div'); div.className = 'lampiran-item'; div.innerHTML = `<input type="text" class="input-lampiran" placeholder="Ketik nama berkas..."><button type="button" class="btn-hapus" onclick="hapusLampiran(this)">X</button>`; container.appendChild(div); }
function hapusLampiran(button) { button.parentNode.remove(); }
function buatSurat() {
  var kota = document.getElementById('kota').value || ".......................";
  var perusahaan = document.getElementById('perusahaan').value || ".......................";
  var posisi = document.getElementById('posisi').value || ".......................";
  var sumberInfo = document.getElementById('sumberInfo').value || ".......................";
  var nama = document.getElementById('nama').value || ".......................";
  var ttl = document.getElementById('ttl').value || ".......................";
  var pendidikan = document.getElementById('pendidikan').value || ".......................";
  var alamat = document.getElementById('alamat').value || ".......................";
  var hp = document.getElementById('hp').value || ".......................";
  var email = document.getElementById('email').value || ".......................";
  var lampiranInputs = document.querySelectorAll('.input-lampiran');
  var listLampiranHtml = "";
  var adaLampiran = false;
  lampiranInputs.forEach(function(input) { if(input.value.trim() !== "") { listLampiranHtml += `<li>${input.value}</li>`; adaLampiran = true; } });
  var teksLampiran = "";
  if(adaLampiran) { teksLampiran = `<p style="text-indent: 30px; text-align: justify; margin-top: 10px; margin-bottom: 5px;">Sebagai bahan pertimbangan, saya melampirkan berkas-berkas sebagai berikut:</p><ol style="margin-left: 30px; margin-bottom: 10px; margin-top: 0;">${listLampiranHtml}</ol>`; }
  var opsiTanggal = { year: 'numeric', month: 'long', day: 'numeric' };
  var tanggalIndo = new Date().toLocaleDateString('id-ID', opsiTanggal);
  var hasil = document.getElementById('hasilSurat');
  hasil.style.display = 'block';
  
  hasil.innerHTML = `
    <div style="padding: 1rem 2rem;">
      <div class="tanggal-surat">${kota}, ${tanggalIndo}</div>
      <div class="hal-lampiran"><table style="border: none;"><tr><td>Hal</td><td>:</td><td>Lamaran Pekerjaan</td></tr><tr><td>Lampiran</td><td>:</td><td>${adaLampiran ? '1 (Satu) Berkas' : '-'}</td></tr></table></div>
      <div class="tujuan-surat">Kepada Yth.<br>HRD / Pimpinan <strong>${perusahaan}</strong><br>Di Tempat</div>
      <p>Dengan hormat,</p>
      <p style="text-indent: 30px; text-align: justify; margin-top: 5px;">Berdasarkan informasi mengenai lowongan pekerjaan yang saya peroleh dari <strong>${sumberInfo}</strong>, saya bermaksud untuk mengajukan lamaran kerja sebagai <strong>${posisi}</strong> di perusahaan yang Bapak/Ibu pimpin.</p>
      <p style="text-indent: 30px; text-align: justify; margin-bottom: 5px;">Berikut ini adalah data diri saya:</p>
      <table class="data-table"><tr><td>Nama</td><td>:</td><td>${nama}</td></tr><tr><td>Tempat, Tgl Lahir</td><td>:</td><td>${ttl}</td></tr><tr><td>Pendidikan Terakhir</td><td>:</td><td>${pendidikan}</td></tr><tr><td>Alamat</td><td>:</td><td>${alamat}</td></tr><tr><td>No. HP</td><td>:</td><td>${hp}</td></tr><tr><td>Email</td><td>:</td><td>${email}</td></tr></table>
      ${teksLampiran}
      <p style="text-indent: 30px; text-align: justify; margin-bottom: 5px;">Saya memiliki motivasi yang tinggi, mampu bekerja secara individu maupun dalam tim, dan siap untuk memberikan kontribusi terbaik bagi kemajuan perusahaan. Besar harapan saya untuk dapat diberikan kesempatan wawancara guna menjelaskan lebih detail mengenai kemampuan saya.</p>
      <p style="text-indent: 30px; text-align: justify;">Demikian surat lamaran ini saya buat dengan sebenar-benarnya. Atas perhatian dan kebijaksanaan Bapak/Ibu, saya ucapkan terima kasih.</p>
      <div class="ttd-container"><p>Hormat saya,</p><div class="ruang-ttd"></div><p><strong><u>${nama}</u></strong></p></div>
    </div>
    <div class="no-print" style="text-align:center;margin-top:2rem;margin-bottom:2rem;"><button type="button" onclick="window.print()" style="padding:0.8rem 1.5rem;background:#28a745;color:#fff;border:none;border-radius:4px;cursor:pointer;font-size:1.1rem;font-weight:bold;">🖨️ Cetak / Simpan PDF (A4)</button></div>
  `;
  hasil.scrollIntoView({behavior:'smooth'});
}
</script>