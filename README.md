<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<title>Valentine Mahishya & Royan 💖</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

<style>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:'Poppins',sans-serif;
}

body{
  background:#111;
  height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;
}

/* ===== FRAME HP ===== */
.app{
  width:100%;
  max-width:430px;
  aspect-ratio:9/16;
  background:linear-gradient(135deg,#ffd6e8,#ffeef5);
  border-radius:18px;
  overflow:hidden;
  position:relative;
}

/* ===== HEART ===== */
.heart{
  position:absolute;
  bottom:-20px;
  color:rgba(255,105,180,.6);
  animation:floatUp linear infinite;
}
@keyframes floatUp{
  0%{transform:translateY(0);opacity:0}
  20%{opacity:1}
  100%{transform:translateY(-120%);opacity:0}
}

/* ===== POPUP ===== */
.popup{
  position:absolute;
  inset:0;
  background:rgba(0,0,0,.6);
  display:flex;
  justify-content:center;
  align-items:center;
  z-index:10;
}
.popup-box{
  background:#fff;
  padding:25px;
  border-radius:20px;
  width:85%;
  text-align:center;
}
.popup-box h2{
  color:#ff4f9a;
  margin-bottom:20px;
}

/* ===== BUTTON ===== */
button{
  padding:10px 24px;
  border:none;
  border-radius:25px;
  background:#ff4f9a;
  color:white;
  font-size:15px;
  cursor:pointer;
}
#noBtn{
  background:#ddd;
  color:#333;
  position:absolute;
}

/* ===== CONTENT ===== */
.content{
  height:100%;
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
  padding:25px;
  text-align:center;
  animation:fade .8s;
}
h1,h2{color:#ff4f9a;margin-bottom:12px}
p{font-size:15px;line-height:1.8;max-width:320px}

@keyframes fade{
  from{opacity:0;transform:translateY(20px)}
  to{opacity:1;transform:translateY(0)}
}

audio{display:none}
</style>
</head>

<body>
<div class="app">

<!-- MUSIK ROMANTIS -->
<audio id="music" loop>
  <source src="https://cdn.pixabay.com/audio/2023/02/14/audio_3f3cbb9c18.mp3">
</audio>

<!-- POPUP -->
<div class="popup" id="popup">
  <div class="popup-box">
    <h2>
      Selamat Valentine Sayang ❤️<br><br>
      Kamu mau terus sama aku nggak?
    </h2>
    <button onclick="start()">YES 💖</button>
    <button id="noBtn">NO 🙃</button>
  </div>
</div>

<!-- KONTEN UTAMA -->
<div class="content" id="content"></div>

</div>

<script>
/* ===== ISI HALAMAN ===== */
const pages=[
`<h1>Happy Valentine 💖</h1>
<p>
Ini Valentine kedua kita bareng…<br>
Aku bersyukur banget punya kamu, Royan 🥺❤️
</p>
<button onclick="next()">Lanjut</button>`,

`<h2>Tentang Kita 💕</h2>
<p>
Aku nggak tahu masa depan bakal seperti apa,<br>
tapi aku mau menjalaninya sama kamu.<br><br>
Pelan-pelan, bareng-bareng 💗
</p>
<button onclick="next()">Lanjut</button>`,

`<h2>Untuk Kamu 🤍</h2>
<p>
Berapa banyak kenangan yang kita punya?<br>
Tak terhitung jumlahnya.<br><br>
Setiap detik bareng kamu itu berarti.<br><br>
I looooveeee uuuuu ❤️❤️❤️
</p>
<button onclick="next()">Lanjut</button>`,

`<h2>Dari Aku 💌</h2>
<p>
Terima kasih sudah jadi bagian paling indah
di hidupku, mmwahhh.<br><br>
— Mahishya untuk Royan ❤️
</p>
<button onclick="reply()">Balas Sekarang 💌</button>`
];

let index=0;
const content=document.getElementById("content");

function start(){
  document.getElementById("popup").style.display="none";
  document.getElementById("music").play();
  content.innerHTML=pages[0];
}

function next(){
  index++;
  content.style.animation="none";
  content.offsetHeight;
  content.style.animation=null;
  content.innerHTML=pages[index];
}

function reply(){
  window.location.href=
  "https://wa.me/6285788063510?text=Iyaa%20aku%20mau%20terus%20sama%20kamu%20❤️%20Happy%20Valentine%20sayang%20MMMUACHHH!";
}

/* TOMBOL NO KABUR */
const noBtn=document.getElementById("noBtn");
noBtn.addEventListener("mouseover",()=>{
  noBtn.style.left=Math.random()*70+"%";
  noBtn.style.top=Math.random()*70+"%";
});

/* HATI MELAYANG */
setInterval(()=>{
  const h=document.createElement("div");
  h.className="heart";
  h.innerHTML="❤";
  h.style.left=Math.random()*100+"%";
  h.style.fontSize=12+Math.random()*18+"px";
  h.style.animationDuration=4+Math.random()*4+"s";
  document.querySelector(".app").appendChild(h);
  setTimeout(()=>h.remove(),8000);
},300);
</script>

</body>
</html>
