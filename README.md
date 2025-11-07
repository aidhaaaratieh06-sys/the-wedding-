# the-wedding-
<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Undangan Pernikahan — Edo & Siska</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#fbf9f7;
      --card:#ffffff;
      --muted:#9aa3a8;
      --accent:#cfdce8;
      --nude:#e9ddd4;
      --shadow: 0 6px 24px rgba(16,24,32,0.06);
      --radius:16px;
    }
    *{box-sizing:border-box}
    body{
      margin:0; font-family:Inter,system-ui,Arial,sans-serif; background:linear-gradient(180deg,var(--bg),#ffffff); color:#222;
      padding:24px; display:flex; align-items:center; justify-content:center; min-height:100vh;
    }
    .wrap{width:100%;max-width:920px}
    .card{background:var(--card); border-radius:var(--radius); box-shadow:var(--shadow); overflow:hidden; display:flex; gap:0;}
    .left{flex:1; padding:36px 32px; display:flex; flex-direction:column; justify-content:space-between;}
    .right{width:420px; background:linear-gradient(180deg,rgba(231,224,217,0.6),rgba(207,220,232,0.35)); padding:28px; display:flex; flex-direction:column; gap:12px; align-items:center; justify-content:flex-start}
    h1{font-family:'Playfair Display',serif; margin:0; font-size:28px; letter-spacing:0.6px}
    .subtitle{color:var(--muted); font-size:14px}
    .lead{color:#444; margin:18px 0 12px; line-height:1.5}
    .meta{display:flex; gap:12px; flex-wrap:wrap}
    .meta .item{background:rgba(255,255,255,0.7); padding:10px 12px; border-radius:12px; box-shadow:0 2px 6px rgba(0,0,0,0.03); font-size:14px}
    .names{display:flex; gap:18px; align-items:center}
    .person{flex:1; text-align:center}
    .person .name{font-family:'Playfair Display',serif; font-size:20px}
    .parents{font-size:13px; color:var(--muted); margin-top:6px}
    .datebox{margin:14px 0; padding:14px; background:linear-gradient(90deg,rgba(255,255,255,0.6),rgba(255,255,255,0.4)); border-radius:12px}
    .datebox b{display:block; font-size:16px}
    .gallery{display:flex; gap:8px; margin-top:12px}
    .gallery img{width:100%; height:120px; object-fit:cover; border-radius:8px;}
    .footer{font-size:14px; color:var(--muted); margin-top:18px}
    .r-card{background:var(--card); width:100%; border-radius:12px; padding:14px; box-shadow:0 6px 18px rgba(16,24,32,0.04);}
    .guest-input{display:flex; gap:8px; margin-bottom:14px}
    .guest-input input{flex:1; padding:10px 12px; border-radius:10px; border:1px solid rgba(16,24,32,0.06); font-size:14px}
    .btn{padding:10px 12px; border-radius:10px; background:var(--nude); border:none; cursor:pointer; font-weight:600}
    .btn:active{transform:translateY(1px)}
    a.link{display:inline-block; margin-top:8px; color:#355a7c; text-decoration:none; font-weight:600}
    .floral{position:absolute; right:28px; top:18px; opacity:0.12; transform:rotate(12deg)}
    @media (max-width:880px){ .card{flex-direction:column} .right{width:100%} }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="card" role="main" aria-label="Undangan Edo & Siska">
      <div class="left">
        <div>
          <div style="position:relative">
            <svg class="floral" width="160" height="160" viewBox="0 0 200 200" fill="none" xmlns="http://www.w3.org/2000/svg"><g fill="#d6c9c2"><path d="M32 64c24-22 66-34 98-18 32 16 38 54 20 82-18 28-60 38-92 24C28 146 8 98 32 64z"/></g></svg>
            <h1>Undangan Pernikahan</h1>
            <div class="subtitle">Edo Maulana &amp; Siska Adela</div>
          </div>

          <p class="lead">Assalamu'alaikum Warahmatullahi Wabarakatuh.<br>
          Puji syukur ke hadirat Allah SWT atas segala rahmat dan karunia-Nya, kami bermohon doa restu untuk pelaksanaan pernikahan putra-putri kami:</p>

          <div class="names">
            <div class="person">
              <div class="name">Edo Maulana</div>
              <div class="parents">Anak dari Ibu Fatima &amp; Bapak Aris Bima<br><small>(Gogorante, Kediri)</small></div>
            </div>
            <div style="align-self:center;font-size:18px;color:var(--muted)">✦</div>
            <div class="person">
              <div class="name">Siska Adela</div>
              <div class="parents">Anak dari Ibu Ratna &amp; Bapak Yudi Agung<br><small>(Sogo, Nganjuk)</small></div>
            </div>
          </div>

          <div class="datebox">
            <div><b>Ijab Kabul</b></div>
            <div>Hari: Jumat, 17 Juli 2026</div>
            <div>Waktu: 09:00 — 11:00 WIB</div>
            <div style="margin-top:8px"><b>Resepsi</b></div>
            <div>Waktu: 11:00 — Selesai (hari yang sama)</div>
          </div>

          <div class="meta">
            <div class="item">Lokasi Ijab &amp; Resepsi: Rumah Sogo, RT 05 / RW 02</div>
            <div class="item">Desa: Sogo — Nganjuk</div>
          </div>

          <div class="gallery">
            <img src="https://via.placeholder.com/400x300?text=Foto+Prewed+1" alt="Prewed 1">
            <img src="https://via.placeholder.com/400x300?text=Foto+Prewed+2" alt="Prewed 2">
            <img src="https://via.placeholder.com/400x300?text=Foto+Prewed+3" alt="Prewed 3">
          </div>

          <p class="footer">Dengan rendah hati, kami mengundang Bapak/Ibu/Saudara/i untuk hadir dan memberikan doa restu. Kehadiran dan do'a sahabat serta keluarga akan menjadi penguat bagi langkah kami menuju keluarga yang sakinah, mawaddah, dan rahmah.</p>
        </div>

        <div style="display:flex;gap:10px;align-items:center;justify-content:space-between;flex-wrap:wrap">
          <div style="font-size:13px;color:var(--muted)">Terima kasih atas perhatian, doa, dan kehadiran Anda.</div>
          <div style="font-size:13px;font-weight:600">Wassalamu'alaikum Warahmatullahi Wabarakatuh</div>
        </div>
      </div>

      <div class="right">
        <div style="width:100%">
          <div class="r-card">
            <div style="font-size:13px;color:var(--muted);margin-bottom:8px">Kepada Yth.</div>
            <div class="greeting" id="greeting">Bapak / Ibu / Saudara —</div>

            <div class="guest-input">
              <input id="guestName" placeholder="Ketik nama tamu di sini (kosong = umum)" aria-label="Nama tamu" />
              <button class="btn" id="applyBtn">Set</button>
            </div>

            <div style="font-size:13px;color:var(--muted)">Detail acara</div>
            <div style="margin-top:8px">
              <div style="font-weight:600">Ijab Kabul</div>
              <div style="font-size:13px;color:var(--muted)">17 Juli 2026 — 09:00 WIB</div>
            </div>
            <div style="margin-top:10px">
              <div style="font-weight:600">Resepsi</div>
              <div style="font-size:13px;color:var(--muted)">11:00 — Selesai</div>
            </div>

            <div style="margin-top:12px;font-size:13px;color:var(--muted)">Tempat</div>
            <div style="margin-top:6px">
              <div style="font-weight:600">Rumah Sogo</div>
              <div style="font-size:13px;color:var(--muted)">RT 05 / RW 02 — Sogo, Nganjuk</div>
              <a id="gmapLink" class="link" href="https://maps.app.goo.gl/example123" target="_blank">(Klik untuk buka peta)</a>
            </div>

            <div style="margin-top:12px;font-size:13px;color:var(--muted)">Catatan</div>
            <div style="font-size:13px;color:var(--muted);margin-top:6px">
              - Silakan isi nama tamu pada kolom di atas untuk menampilkan undangan personal.
            </div>
          </div>

          <div style="margin-top:12px;text-align:center;font-size:13px;color:var(--muted);">Bagikan undangan ini dengan menyalin URL halaman ini.</div>
        </div>

        <div style="width:100%">
          <div style="background:transparent;padding:10px;border-radius:10px;text-align:center;font-size:13px;color:var(--muted)">
            <div style="font-weight:700;margin-bottom:6px">Ucapan Terima Kasih</div>
            <div style="font-size:14px;line-height:1.5;color:#333">Terima kasih atas kehadiran, doa, dan dukungan Anda. Setiap doa dan senyum yang diberikan adalah anugerah yang kami syukuri — menjadi pelita kecil yang menerangi awal kehidupan kami bersama.</div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <script>
    const guestName=document.getElementById('guestName');
    const applyBtn=document.getElementById('applyBtn');
    const greeting=document.getElementById('greeting');
    applyBtn.addEventListener('click',()=>{
      const name=guestName.value.trim();
      greeting.textContent=name.length===0?'Bapak / Ibu / Saudara —':'Kepada Yth. '+name;
    });
    guestName.addEventListener('keydown',e=>{if(e.key==='Enter')applyBtn.click()});
    function getQueryParam(k){const p=new URLSearchParams(location.search);return p.get(k);}
    const to=getQueryParam('to');
    if(to){guestName.value=decodeURIComponent(to);applyBtn.click();}
  </script>
</body>
</html>
