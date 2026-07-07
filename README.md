<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday Ageng ❤️</title>

<style>
body{
    margin:0;
    padding:0;
    background:linear-gradient(135deg,#ff9ecf,#ffd6e7);
    font-family:Arial,sans-serif;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    overflow:hidden;
}

.card{
    width:350px;
    background:white;
    padding:30px;
    border-radius:20px;
    text-align:center;
    box-shadow:0 10px 30px rgba(0,0,0,.2);
}

h1{
    color:#ff4081;
}

button{
    padding:12px 25px;
    border:none;
    border-radius:30px;
    background:#ff4081;
    color:white;
    font-size:16px;
    cursor:pointer;
}

button:hover{
    background:#e91e63;
}

#message{
    display:none;
    margin-top:20px;
    color:#555;
    line-height:1.7;
    animation:fade 1s;
}

@keyframes fade{
from{opacity:0;}
to{opacity:1;}
}

.heart{
    position:absolute;
    color:red;
    animation:fall linear infinite;
}

@keyframes fall{
0%{
transform:translateY(-100px);
opacity:1;
}
100%{
transform:translateY(100vh);
opacity:0;
}
}
</style>
</head>

<body>

<div class="card">
<h1>🎉 Happy Birthday 🎂</h1>
<h2>Ageng ❤️</h2>

<button onclick="showMessage()">
Buka Ucapan
</button>

<div id="message">
<p>
Selamat ulang tahun yang ke-23, Sayang ❤️<br><br>

Semoga setiap langkahmu dipenuhi kebahagiaan,
kesehatan, rezeki yang melimpah, dan semua impianmu
bisa tercapai satu per satu.

Terima kasih sudah menjadi seseorang yang begitu
berarti dalam hidupku.

Aku berharap kita bisa terus bersama,
melewati hari-hari indah, saling mendukung,
dan menciptakan banyak kenangan baru.

Aku sayang kamu. ❤️
</p>
</div>
</div>

<script>
function showMessage(){
document.getElementById("message").style.display="block";
}

setInterval(()=>{
const heart=document.createElement("div");
heart.className="heart";
heart.innerHTML="❤️";
heart.style.left=Math.random()*100+"vw";
heart.style.fontSize=(20+Math.random()*30)+"px";
heart.style.animationDuration=(3+Math.random()*4)+"s";
document.body.appendChild(heart);

setTimeout(()=>{
heart.remove();
},7000);

},300);
</script>

</body>
</html>
