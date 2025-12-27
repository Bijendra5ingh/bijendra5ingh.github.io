<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Bijendra Singh | Ultra Pro Max Digital Brand</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<meta name="description" content="Bijendra Singh – IT B.Tech Student, Content Creator & Future Software Engineer">
<meta name="keywords" content="Bijendra Singh, Software Engineer, YouTuber, IT Student">
<meta name="author" content="Bijendra Singh">

<style>
body{
margin:0;
font-family:'Segoe UI',sans-serif;
background:radial-gradient(circle at top,#0ea5e9,#020617);
color:white;
}

/* HERO */
.hero{
text-align:center;
padding:80px 20px;
}
.hero img{
width:170px;height:170px;
border-radius:50%;
border:5px solid #38bdf8;
box-shadow:0 0 40px #38bdf8;
object-fit:cover;
}
.hero h1{font-size:34px;margin:15px 0 5px;}
.hero p{color:#cbd5f5;font-size:16px}

/* BUTTONS */
.btn{
display:inline-block;
margin:8px;
padding:14px 26px;
border-radius:40px;
background:linear-gradient(45deg,#38bdf8,#6366f1);
color:white;
font-weight:bold;
text-decoration:none;
box-shadow:0 0 15px rgba(56,189,248,.7);
}
.btn:hover{transform:scale(1.05)}

/* SECTIONS */
section{
margin:30px 20px;
padding:35px;
border-radius:20px;
background:rgba(255,255,255,.08);
backdrop-filter:blur(14px);
}
h2{color:#38bdf8}

/* SKILLS */
.skill{
margin-bottom:12px;
}
.skill div{
background:#020617;
border-radius:20px;
overflow:hidden;
}
.skill span{
display:block;
padding:8px;
background:#38bdf8;
}

/* GALLERY */
.gallery img{
width:100%;
max-width:230px;
margin:10px;
border-radius:16px;
box-shadow:0 0 20px rgba(0,0,0,.6);
}

/* FLOATING */
.float{
position:fixed;
right:18px;
z-index:999;
}
.float a{
display:block;
background:#22c55e;
color:white;
padding:16px;
border-radius:50%;
font-size:20px;
text-decoration:none;
margin-top:10px;
box-shadow:0 0 15px rgba(0,0,0,.6);
}
.whatsapp{bottom:90px;}
.call{bottom:25px;}

footer{
text-align:center;
padding:25px;
color:#cbd5f5;
font-size:14px;
}
</style>
</head>

<body>

<!-- HERO -->
<div class="hero">
<img src="profile.jpg">
<h1>Bijendra Singh</h1>
<p id="type"></p>
<a class="btn" href="https://youtube.com/@bijendra_5ingh?si=inyy2AzjfRkZxgda" target="_blank">🎥 YouTube</a>
<a class="btn" href="mailto:bijendrasingh058006@gmail.com">📧 Gmail</a>
</div>

<section>
<h2>🚀 About Me</h2>
<p>
I am an IT B.Tech student with a strong vision to become a professional software engineer.
Alongside my technical journey, I am building my presence as a content creator and digital brand.
</p>
</section>

<section>
<h2>📈 Skill Power Meter</h2>

<div class="skill">
HTML & CSS
<div><span style="width:75%">75%</span></div>
</div>

<div class="skill">
JavaScript
<div><span style="width:60%">60%</span></div>
</div>

<div class="skill">
Programming Logic
<div><span style="width:65%">65%</span></div>
</div>

<div class="skill">
Content Creation
<div><span style="width:55%">55%</span></div>
</div>

</section>

<section>
<h2>🎯 Vision Roadmap</h2>
<ul>
<li>🎓 Complete IT B.Tech with strong fundamentals</li>
<li>💻 Become a skilled Software Engineer</li>
<li>🎥 Grow YouTube & content brand</li>
<li>💼 Launch tech-based business</li>
<li>🌍 Build long-term digital authority</li>
</ul>
</section>

<section>
<h2>📸 Photo Gallery</h2>
<div class="gallery">
<img src="photo1.jpg">
<img src="photo2.jpg">
<img src="photo3.jpg">
</div>
</section>

<section>
<h2>🎬 YouTube Content</h2>
<iframe width="100%" height="315"
src="https://www.youtube.com/embed?listType=user_uploads&list=bijendra_5ingh"
frameborder="0" allowfullscreen></iframe>
</section>

<section>
<h2>🔗 Connect With Me</h2>
<a class="btn" href="https://www.instagram.com/bijendra_5ingh?igsh=MmFiNmV6azBzZmM1" target="_blank">📸 Instagram</a>
<a class="btn" href="https://www.facebook.com/share/1C4rbNBQqa/" target="_blank">📘 Facebook</a>
</section>

<!-- FLOATING BUTTONS -->
<div class="float whatsapp">
<a href="https://wa.me/917037198247">💬</a>
</div>
<div class="float call">
<a href="tel:7037198247">📞</a>
</div>

<footer>
© 2025 Bijendra Singh | Ultra Pro Max Digital Identity 🚀
</footer>

<script>
let text="IT B.Tech Student | Content Creator | Future Software Engineer";
let i=0;
function type(){
if(i<text.length){
document.getElementById("type").innerHTML+=text.charAt(i);
i++;
setTimeout(type,75);
}}
type();
</script>

</body>
</html>
