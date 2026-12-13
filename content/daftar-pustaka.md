+++
title = 'Generator Daftar Pustaka (APA/IEEE)'
draft = false
+++

<style>
/* Desain Form */
.form-container { max-width: 700px; margin: 2rem 0; font-family: sans-serif; }
.form-group { margin-bottom: 1rem; }
.form-group label { display: block; font-weight: bold; margin-bottom: 0.3rem; }
.form-group input, .form-group select { width: 100%; padding: 0.5rem; border: 1px solid #ccc; border-radius: 4px; box-sizing: border-box; font-family: inherit; }
.row-group { display: flex; gap: 15px; margin-bottom: 1rem; }
.box-section { background: #f8f9fa; padding: 20px; border-radius: 8px; border-left: 4px solid #0b6cf0; margin-bottom: 1.5rem; }

/* Desain Hasil Output */
#resultBox { display: none; margin-top: 2rem; background: #e9ecef; padding: 20px; border-radius: 8px; border-left: 5px solid #28a745; }
#outputText { 
  font-family: "Times New Roman", Times, serif; 
  font-size: 12pt; 
  line-height: 1.6; 
  text-align: left; 
  background: white; 
  padding: 20px; 
  border: 1px solid #ddd; 
  border-radius: 4px; 
  margin-bottom: 15px;
  word-wrap: break-word; /* Agar URL panjang turun ke bawah */
  overflow-wrap: break-word;
}
.btn-copy { background: #28a745; color: white; border: none; padding: 10px 20px; border-radius: 4px; cursor: pointer; font-weight: bold; }
.btn-copy:hover { background: #218838; }
</style>

<div class="form-container">
  <h2>Generator Daftar Pustaka</h2>
  <p style="color: #666; margin-bottom: 1.5rem;">Pilih jenis sumber dan format sitasi, lalu isi data di bawah ini.</p>

  <div class="box-section">
    <div class="row-group">
      <div class="form-group" style="flex:1;">
        <label>Jenis Sumber</label>
        <select id="jenisSumber" onchange="toggleForm()">
          <option value="buku">Buku</option>
          <option value="jurnal">Jurnal / Artikel Ilmiah</option>
          <option value="website">Website / Internet</option>
        </select>
      </div>
      <div class="form-group" style="flex:1;">
        <label>Gaya Sitasi (Style)</label>
        <select id="gayaSitasi">
          <option value="apa">APA (American Psychological Association)</option>
          <option value="ieee">IEEE (Institute of Electrical and Electronics Engineers)</option>
        </select>
      </div>
    </div>
  </div>

  <!-- FORM BUKU -->
  <div id="formBuku" class="form-section">
    <div class="form-group"><label>Nama Penulis (Contoh: Budi Santoso)</label><input type="text" id="bukuPenulis" placeholder="Budi Santoso"></div>
    <div class="row-group">
      <div class="form-group" style="flex:1;"><label>Tahun Terbit</label><input type="number" id="bukuTahun" placeholder="2023"></div>
      <div class="form-group" style="flex:3;"><label>Judul Buku</label><input type="text" id="bukuJudul" placeholder="Belajar Pemrograman Web"></div>
    </div>
    <div class="row-group">
      <div class="form-group" style="flex:1;"><label>Kota Penerbit</label><input type="text" id="bukuKota" placeholder="Jakarta"></div>
      <div class="form-group" style="flex:1;"><label>Nama Penerbit</label><input type="text" id="bukuPenerbit" placeholder="Erlangga"></div>
    </div>
  </div>

  <!-- FORM JURNAL -->
  <div id="formJurnal" class="form-section" style="display:none;">
    <div class="form-group"><label>Nama Penulis (Contoh: Budi Santoso)</label><input type="text" id="jurnalPenulis" placeholder="Budi Santoso"></div>
    <div class="row-group">
      <div class="form-group" style="flex:1;"><label>Tahun Terbit</label><input type="number" id="jurnalTahun" placeholder="2023"></div>
      <div class="form-group" style="flex:3;"><label>Judul Artikel</label><input type="text" id="jurnalJudul" placeholder="Penerapan AI dalam Pendidikan"></div>
    </div>
    <div class="row-group">
      <div class="form-group" style="flex:2;"><label>Nama Jurnal</label><input type="text" id="jurnalNama" placeholder="Jurnal Teknologi Indonesia"></div>
      <div class="form-group" style="flex:1;"><label>Volume (Vol)</label><input type="text" id="jurnalVol" placeholder="12"></div>
      <div class="form-group" style="flex:1;"><label>Nomor (No)</label><input type="text" id="jurnalNo" placeholder="3"></div>
      <div class="form-group" style="flex:1;"><label>Halaman</label><input type="text" id="jurnalHalaman" placeholder="45-50"></div>
    </div>
  </div>

  <!-- FORM WEBSITE -->
  <div id="formWebsite" class="form-section" style="display:none;">
    <div class="form-group"><label>Nama Penulis / Organisasi</label><input type="text" id="webPenulis" placeholder="Kementerian Kesehatan"></div>
    <div class="row-group">
      <div class="form-group" style="flex:1;"><label>Tahun</label><input type="number" id="webTahun" placeholder="2023"></div>
      <div class="form-group" style="flex:3;"><label>Judul Artikel / Halaman</label><input type="text" id="webJudul" placeholder="Panduan Hidup Sehat"></div>
    </div>
    <div class="row-group">
      <div class="form-group" style="flex:1;"><label>Nama Website</label><input type="text" id="webNama" placeholder="Kemenkes.go.id"></div>
      <div class="form-group" style="flex:2;"><label>URL (Link)</label><input type="text" id="webUrl" placeholder="https://kemenkes.go.id/panduan"></div>
    </div>
  </div>

  <button type="button" onclick="generatePustaka()" style="padding:0.8rem 1.5rem;background:#0b6cf0;color:#fff;border:none;border-radius:4px;cursor:pointer;font-weight:bold; font-size:16px;">Buat Daftar Pustaka</button>
</div>

<!-- HASIL OUTPUT -->
<div id="resultBox">
  <h3 style="margin-top:0; color:#28a745;">Hasil Daftar Pustaka:</h3>
  <div id="outputText"></div>
  <button type="button" class="btn-copy" onclick="copyText()">📋 Salin Teks (Copy)</button>
</div>

<script>
function toggleForm() {
  var jenis = document.getElementById('jenisSumber').value;
  document.getElementById('formBuku').style.display = (jenis === 'buku') ? 'block' : 'none';
  document.getElementById('formJurnal').style.display = (jenis === 'jurnal') ? 'block' : 'none';
  document.getElementById('formWebsite').style.display = (jenis === 'website') ? 'block' : 'none';
}

// Fungsi Membalik Nama untuk APA (Budi Santoso -> Santoso, B.)
function formatNamaAPA(namaLengkap) {
  if(!namaLengkap) return "Anonim";
  var parts = namaLengkap.trim().split(" ");
  if(parts.length === 1) return parts[0];
  var lastName = parts.pop();
  var initials = parts.map(function(n) { return n.charAt(0).toUpperCase() + "."; }).join(" ");
  return lastName + ", " + initials;
}

// Fungsi Format Nama untuk IEEE (Budi Santoso -> B. Santoso)
function formatNamaIEEE(namaLengkap) {
  if(!namaLengkap) return "Anonim";
  var parts = namaLengkap.trim().split(" ");
  if(parts.length === 1) return parts[0];
  var lastName = parts.pop();
  var initials = parts.map(function(n) { return n.charAt(0).toUpperCase() + "."; }).join(" ");
  return initials + " " + lastName;
}

function generatePustaka() {
  var jenis = document.getElementById('jenisSumber').value;
  var gaya = document.getElementById('gayaSitasi').value;
  var result = "";

  if (jenis === 'buku') {
    var p = document.getElementById('bukuPenulis').value;
    var thn = document.getElementById('bukuTahun').value || "Tahun";
    var judul = document.getElementById('bukuJudul').value || "Judul";
    var kota = document.getElementById('bukuKota').value || "Kota";
    var penerbit = document.getElementById('bukuPenerbit').value || "Penerbit";

    if (gaya === 'apa') {
      result = `${formatNamaAPA(p)} (${thn}). <i>${judul}</i>. ${penerbit}.`;
    } else {
      result = `${formatNamaIEEE(p)}, <i>${judul}</i>. ${kota}: ${penerbit}, ${thn}.`;
    }
  } 
  else if (jenis === 'jurnal') {
    var p = document.getElementById('jurnalPenulis').value;
    var thn = document.getElementById('jurnalTahun').value || "Tahun";
    var judul = document.getElementById('jurnalJudul').value || "Judul Artikel";
    var namaJurnal = document.getElementById('jurnalNama').value || "Nama Jurnal";
    var vol = document.getElementById('jurnalVol').value || "Vol";
    var no = document.getElementById('jurnalNo').value || "No";
    var hal = document.getElementById('jurnalHalaman').value || "Hal";

    if (gaya === 'apa') {
      result = `${formatNamaAPA(p)} (${thn}). ${judul}. <i>${namaJurnal}, ${vol}</i>(${no}), ${hal}.`;
    } else {
      result = `${formatNamaIEEE(p)}, "${judul}," <i>${namaJurnal}</i>, vol. ${vol}, no. ${no}, pp. ${hal}, ${thn}.`;
    }
  } 
  else if (jenis === 'website') {
    var p = document.getElementById('webPenulis').value || "Anonim";
    var thn = document.getElementById('webTahun').value || "n.d.";
    var judul = document.getElementById('webJudul').value || "Judul Halaman";
    var namaWeb = document.getElementById('webNama').value || "Nama Website";
    var url = document.getElementById('webUrl').value || "URL";

    if (gaya === 'apa') {
      result = `${formatNamaAPA(p)} (${thn}). <i>${judul}</i>. ${namaWeb}. ${url}`;
    } else {
      result = `${formatNamaIEEE(p)}, "${judul}," ${namaWeb}, ${thn}. [Online]. Available: ${url}`;
    }
  }

  var outputBox = document.getElementById('outputText');
  outputBox.innerHTML = result;
  document.getElementById('resultBox').style.display = 'block';
}

function copyText() {
  var textToCopy = document.getElementById('outputText').innerText;
  navigator.clipboard.writeText(textToCopy).then(function() {
    alert("Daftar pustaka berhasil disalin ke clipboard!");
  }).catch(function(err) {
    alert("Gagal menyalin teks. Silakan blok manual teksnya.");
  });
}
</script>