PAKET ASET CUSTOM – GAME EDUKASI

Struktur:
- soal_21.png, soal_23.png, soal_28.png, soal_29.png (folder root)
- assets/bg/ : bg_login.png, bg_exam.png, bg_certificate.png
- assets/char/ : mascot_welcome.png, mascot_pass.png, mascot_remedial.png
- assets/icons/ : logo_sekolah.png, icon_trophy.png, icon_warning.png,
  icon_btn_start.png, icon_btn_submit.png, icon_cert_stamp.png
- assets/audio/ : backsound dan SFX (format MP3 jika encoder tersedia; jika tidak WAV)

CATATAN:
1. logo_sekolah.png adalah emblem generik sementara. Ganti dengan logo resmi sekolah.
2. Ilustrasi soal adalah stimulus generik dan dapat diganti sesuai naskah soal.
3. Audio merupakan nada orisinal sintetis sederhana, bukan lagu berhak cipta.

CSS efek 3D (tambahkan ke stylesheet aplikasi):

.card-3d,.card-3d-blue,.card-3d-emerald,.card-3d-rose {
  --tilt-x: 0deg; --tilt-y: 0deg;
  transform: perspective(900px) rotateX(var(--tilt-x)) rotateY(var(--tilt-y));
  transform-style: preserve-3d; transition: transform .18s ease, box-shadow .18s ease;
  border-radius: 24px; box-shadow: 0 18px 0 rgba(20,35,65,.16),0 24px 38px rgba(20,35,65,.18);
}
.card-3d-blue { background: linear-gradient(145deg,#e8f5ff,#8dc9ff); }
.card-3d-emerald { background: linear-gradient(145deg,#e6fff5,#8de2c1); }
.card-3d-rose { background: linear-gradient(145deg,#fff0f3,#ffb2c3); }
.btn-kids {
  position:relative; overflow:hidden; border:0; border-radius:18px; padding:14px 26px;
  color:white; font-weight:800; background:linear-gradient(135deg,#ffb347,#ff6b6b);
  box-shadow:0 7px 0 #c84e52,0 12px 22px rgba(0,0,0,.18);
  transition:transform .15s ease, filter .15s ease;
}
.btn-kids:hover { transform:translateY(-3px); filter:brightness(1.08); }
.btn-kids:active { transform:translateY(4px); box-shadow:0 3px 0 #c84e52; }
.btn-kids::after {
  content:""; position:absolute; top:-60%; left:-35%; width:25%; height:220%;
  transform:rotate(25deg); background:rgba(255,255,255,.48); filter:blur(5px);
  animation:shine 2.8s infinite;
}
@keyframes shine { 0%{left:-40%} 65%,100%{left:130%} }
.float-3d { animation:float3d 5s ease-in-out infinite; filter:drop-shadow(0 16px 12px rgba(0,0,0,.18)); }
@keyframes float3d { 0%,100%{transform:translateY(0) rotate(-2deg)} 50%{transform:translateY(-18px) rotate(2deg)} }
