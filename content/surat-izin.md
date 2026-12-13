+++
title = 'Surat Izin Tidak Masuk'
draft = false
+++

<style>
.form-container { max-width: 600px; margin: 2rem 0; font-family: sans-serif; }
.form-group { margin-bottom: 1rem; }
.form-group label { display: block; font-weight: bold; margin-bottom: 0.3rem; }
.form-group input, .form-group textarea { width: 100%; padding: 0.5rem; border: 1px solid #ccc; border-radius: 4px; }
#hasilSurat { font-family: "Times New Roman", Times, serif; font-size: 12pt; line-height: 1.6; color: black; background: white; }
.tanggal-surat { text-align: right; margin-bottom: 20px; }
.tujuan-surat { margin-bottom: 20px; }
.data-table { margin-left: 30px; margin-bottom: 20px; }
.data-table td { padding: 2px 10px 2px 0; vertical-align: top; }
.ttd-container { margin-top: 30px; text-align: right; margin-right: 20px; }
.ruang-ttd { height: 60px; }
@media print {
  @page { size: A4; margin: 2cm; }
  body * { visibility: hidden; }
  #hasilSurat, #hasilSurat * { visibility: visible; }
  #hasilSurat { position: absolute; left: 0; top: 0; width: 100%; }
  .no-print { display: none !important; }
}
</style>

<div class="no-print form-container">
  <h2>Formulir Surat Izin (Resmi Orang Tua)</h2>
  <div class="form-group"><label>Kota/Kabupaten</label><input type="text" id="kota" placeholder="Contoh: Bandung"></div>
  <div class="form-group"><label>Ditujukan Kepada</label><input type="text" id="tujuan" placeholder="Contoh: Bapak/Ibu Wali Kelas XII IPA 1"></div>
  <hr style="margin: 1.5rem 0;">
  <div class="form-group"><label>Nama Orang Tua / Wali</label><input type="text" id="ortuNama" placeholder="Contoh: Budi Santoso"></div>
  <div class="form-group"><label>Pekerjaan Orang Tua</label><input type="text" id="ortuPekerjaan" placeholder="Contoh: Karyawan Swasta"></div>
  <div class="form-group"><label>Alamat Orang Tua</label><textarea id="ortuAlamat" rows="2" placeholder="Contoh: Jl. Merdeka No. 12"></textarea></div>
  <div class="form-group"><label>No. HP / WhatsApp</label><input type="tel" id="ortuHp" placeholder="Contoh: 081234567890"></div>
  <hr style="margin: 1.5rem 0;">
  <div class="form-group"><label>Nama Siswa / Mahasiswa</label><input type="text" id="siswaNama" placeholder="Contoh: Andi Pratama"></div>
  <div class="form-group"><label>NIS / NIM</label><input type="text" id="siswaNis" placeholder="Contoh: 12345678"></div>
  <div class="form-group"><label>Kelas / Jurusan</label><input type="text" id="siswaKelas" placeholder="Contoh: XII IPA 1"></div>
  <div class="form-group"><label>Tanggal Izin</label><input type="date" id="tglIzin"></div>
  <div class="form-group"><label>Alasan</label><input type="text" id="alasanIzin" placeholder="Contoh: Sakit demam"></div>
  <button type="button" onclick="buatSurat()" style="padding:0.8rem 1.5rem;background:#0b6cf0;color:#fff;border:none;border-radius:4px;cursor:pointer;font-weight:bold; font-size:16px;">Buat Surat</button>
</div>

<div id="hasilSurat" style="display:none;"></div>

<script>
function buatSurat() {
  var kota = document.getElementById('kota').value || ".......................";
  var tujuan = document.getElementById('tujuan').value || "Bapak/Ibu Guru Wali Kelas";
  var ortuNama = document.getElementById('ortuNama').value || ".......................";
  var ortuPekerjaan = document.getElementById('ortuPekerjaan').value || ".......................";
  var ortuAlamat = document.getElementById('ortuAlamat').value || ".......................";
  var ortuHp = document.getElementById('ortuHp').value || ".......................";
  var siswaNama = document.getElementById('siswaNama').value || ".......................";
  var siswaNis = document.getElementById('siswaNis').value || ".......................";
  var siswaKelas = document.getElementById('siswaKelas').value || ".......................";
  var tglInput = document.getElementById('tglIzin').value;
  var alasan = document.getElementById('alasanIzin').value || ".......................";
  var opsiTanggal = { year: 'numeric', month: 'long', day: 'numeric' };
  var tanggalIndo = tglInput ? new Date(tglInput).toLocaleDateString('id-ID', opsiTanggal) : ".......................";
  var hasil = document.getElementById('hasilSurat');
  hasil.style.display = 'block';
  
  hasil.innerHTML = `
    <div style="padding: 1rem 2rem;">
      <div class="tanggal-surat">${kota}, ${tanggalIndo}</div>
      <div class="tujuan-surat">Kepada Yth.<br><strong>${tujuan}</strong><br>Di Tempat</div>
      <p>Dengan hormat,</p>
      <p style="text-indent: 30px; text-align: justify;">Yang bertanda tangan di bawah ini:</p>
      <table class="data-table">
        <tr><td>Nama</td><td>:</td><td>${ortuNama}</td></tr>
        <tr><td>Pekerjaan</td><td>:</td><td>${ortuPekerjaan}</td></tr>
        <tr><td>Alamat</td><td>:</td><td>${ortuAlamat}</td></tr>
        <tr><td>No. HP</td><td>:</td><td>${ortuHp}</td></tr>
      </table>
      <p style="text-indent: 30px; text-align: justify;">Selaku Orang Tua / Wali dari:</p>
      <table class="data-table">
        <tr><td>Nama</td><td>:</td><td>${siswaNama}</td></tr>
        <tr><td>NIS / NIM</td><td>:</td><td>${siswaNis}</td></tr>
        <tr><td>Kelas / Jurusan</td><td>:</td><td>${siswaKelas}</td></tr>
      </table>
      <p style="text-indent: 30px; text-align: justify; margin-top: 20px;">Dengan ini memberitahukan bahwa anak kami tersebut di atas, tidak dapat mengikuti kegiatan belajar mengajar pada tanggal <strong>${tanggalIndo}</strong> dikarenakan <strong>${alasan}</strong>.</p>
      <p style="text-indent: 30px; text-align: justify;">Demikian surat pemberitahuan ini kami sampaikan. Atas perhatian dan kebijaksanaan Bapak/Ibu, kami ucapkan terima kasih.</p>
      <div class="ttd-container">
        <p>Hormat kami,<br>Orang Tua / Wali</p>
        <div class="ruang-ttd"></div>
        <p><strong><u>${ortuNama}</u></strong></p>
      </div>
    </div>
    <div class="no-print" style="text-align:center;margin-top:2rem;margin-bottom:2rem;">
      <button type="button" onclick="window.print()" style="padding:0.8rem 1.5rem;background:#28a745;color:#fff;border:none;border-radius:4px;cursor:pointer;font-size:1.1rem;font-weight:bold;">🖨️ Cetak / Simpan PDF (A4)</button>
    </div>
  `;
  hasil.scrollIntoView({behavior:'smooth'});
}
</script>