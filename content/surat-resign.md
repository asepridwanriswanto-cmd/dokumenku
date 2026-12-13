+++
title = 'Surat Pengunduran Diri'
draft = false
+++

<style>
/* Desain Form Input (Tampilan Web) */
.form-container { max-width: 600px; margin: 2rem 0; font-family: sans-serif; }
.form-group { margin-bottom: 1rem; }
.form-group label { display: block; font-weight: bold; margin-bottom: 0.3rem; }
.form-group input, .form-group textarea { width: 100%; padding: 0.5rem; border: 1px solid #ccc; border-radius: 4px; }

/* Desain Surat (Tampilan Cetak) */
#hasilSurat {
  font-family: "Times New Roman", Times, serif;
  font-size: 12pt;
  line-height: 1.5;
  color: black;
  background: white;
}
.tanggal-surat { text-align: right; margin-bottom: 20px; }
.tujuan-surat { margin-bottom: 25px; }
.data-table { margin-left: 30px; margin-bottom: 20px; }
.data-table td { padding: 2px 10px 2px 0; vertical-align: top; }
.ttd-container { margin-top: 30px; text-align: right; margin-right: 20px; page-break-inside: avoid; }
.ruang-ttd { height: 60px; }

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
  <h2>Formulir Surat Pengunduran Diri</h2>
  
  <div class="form-group">
    <label>Kota/Kabupaten (Untuk Tanggal)</label>
    <input type="text" id="kota" placeholder="Contoh: Jakarta">
  </div>
  <div class="form-group">
    <label>Ditujukan Kepada</label>
    <input type="text" id="tujuan" placeholder="Contoh: Yth. HRD PT Maju Bersama / Bapak Direktur">
  </div>

  <hr style="margin: 1.5rem 0;">
  <h3>Data Diri Karyawan</h3>

  <div class="form-group">
    <label>Nama Lengkap</label>
    <input type="text" id="nama" placeholder="Contoh: Budi Santoso">
  </div>
  <div class="form-group">
    <label>Jabatan / Posisi</label>
    <input type="text" id="jabatan" placeholder="Contoh: Staf Administrasi">
  </div>
  <div class="form-group">
    <label>Nama Perusahaan</label>
    <input type="text" id="perusahaan" placeholder="Contoh: PT Maju Bersama">
  </div>

  <hr style="margin: 1.5rem 0;">
  <h3>Detail Pengunduran Diri</h3>

  <div class="form-group">
    <label>Tanggal Efektif Berhenti</label>
    <input type="date" id="tglResign">
  </div>
  <div class="form-group">
    <label>Alasan (Opsional)</label>
    <textarea id="alasan" rows="3" placeholder="Contoh: Untuk melanjutkan pendidikan / alasan keluarga / mencari peluang baru."></textarea>
  </div>

  <button type="button" onclick="buatSurat()" style="padding:0.8rem 1.5rem;background:#0b6cf0;color:#fff;border:none;border-radius:4px;cursor:pointer;font-weight:bold; font-size:16px; margin-top:1rem;">Buat Surat</button>
</div>

<div id="hasilSurat" style="display:none;"></div>

<script>
function buatSurat() {
  // Ambil data
  var kota = document.getElementById('kota').value || ".......................";
  var tujuan = document.getElementById('tujuan').value || "Yth. Pimpinan Perusahaan";
  var nama = document.getElementById('nama').value || ".......................";
  var jabatan = document.getElementById('jabatan').value || ".......................";
  var perusahaan = document.getElementById('perusahaan').value || ".......................";
  
  var tglInput = document.getElementById('tglResign').value;
  var alasan = document.getElementById('alasan').value;

  // Format Tanggal Indonesia (Hari ini & Tanggal Resign)
  var opsiTanggal = { year: 'numeric', month: 'long', day: 'numeric' };
  var tanggalIndo = new Date().toLocaleDateString('id-ID', opsiTanggal);
  var tglResignIndo = tglInput ? new Date(tglInput).toLocaleDateString('id-ID', opsiTanggal) : ".......................";

  // Teks Alasan
  var teksAlasan = alasan !== "" ? `Dikarenakan ${alasan}` : "Dikarenakan adanya keperluan pribadi yang tidak dapat dihindari.";

  // Tampilkan Hasil
  var hasil = document.getElementById('hasilSurat');
  hasil.style.display = 'block';
  
  hasil.innerHTML = `
    <div style="padding: 1rem 2rem;">
      
      <!-- Tanggal di Kanan Atas -->
      <div class="tanggal-surat">
        ${kota}, ${tanggalIndo}
      </div>

      <!-- Tujuan Surat -->
      <div class="tujuan-surat">
        Kepada Yth.<br>
        <strong>${tujuan}</strong><br>
        Di Tempat
      </div>

      <!-- Salam Pembuka -->
      <p>Dengan hormat,</p>

      <!-- Isi Surat -->
      <p style="text-indent: 30px; text-align: justify;">
        Melalui surat ini, saya yang bertanda tangan di bawah ini:
      </p>
      <table class="data-table">
        <tr><td>Nama</td><td>:</td><td>${nama}</td></tr>
        <tr><td>Jabatan</td><td>:</td><td>${jabatan}</td></tr>
        <tr><td>Perusahaan</td><td>:</td><td>${perusahaan}</td></tr>
      </table>

      <p style="text-indent: 30px; text-align: justify;">
        Bermaksud untuk mengajukan pengunduran diri dari posisi saya saat ini sebagai <strong>${jabatan}</strong> di <strong>${perusahaan}</strong>, terhitung efektif mulai tanggal <strong>${tglResignIndo}</strong>. 
      </p>
      <p style="text-indent: 30px; text-align: justify;">
        ${teksAlasan}. Saya ingin menyampaikan rasa terima kasih yang sebesar-besarnya atas kesempatan, bimbingan, serta pengalaman kerja yang telah diberikan kepada saya selama bekerja di perusahaan ini.
      </p>
      <p style="text-indent: 30px; text-align: justify;">
        Saya berkomitmen untuk menyelesaikan seluruh tanggung jawab dan kewajiban saya, serta membantu proses serah terima pekerjaan (handover) dengan sebaik-baiknya sebelum tanggal efektif pengunduran diri. 
      </p>
      <p style="text-indent: 30px; text-align: justify;">
        Demikian surat pengunduran diri ini saya sampaikan. Atas perhatian dan pengertian dari Bapak/Ibu, saya ucapkan terima kasih.
      </p>

      <!-- Tanda Tangan Kanan Bawah -->
      <div class="ttd-container">
        <p>Hormat saya,</p>
        <div class="ruang-ttd"></div>
        <p><strong><u>${nama}</u></strong></p>
      </div>
    </div>

    <div class="no-print" style="text-align:center;margin-top:2rem;margin-bottom:2rem;">
      <button type="button" onclick="window.print()" style="padding:0.8rem 1.5rem;background:#28a745;color:#fff;border:none;border-radius:4px;cursor:pointer;font-size:1.1rem;font-weight:bold;">🖨️ Cetak / Simpan PDF (A4)</button>
    </div>
  `;
  
  hasil.scrollIntoView({behavior:'smooth'});
}
</script>