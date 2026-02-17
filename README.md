# saksham-8


<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Saksham Shrestha - CV</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family: Arial, sans-serif;
}

/* Full Background Image */
body{
    min-height:100vh;
    background-image: url("https://saksham-stha.blogspot.com/2026/02/saksham-stha.html?m=1");
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}

/* Hamburger */
.menu-toggle{
    position: fixed;
    top:20px;
    left:20px;
    font-size:30px;
    color:white;
    cursor:pointer;
    z-index:1000;
}

/* Sidebar */
.sidebar{
    position: fixed;
    top:0;
    left:-260px;
    width:260px;
    height:100%;
    background:rgba(30,41,59,0.95);
    color:white;
    padding:20px;
    transition:0.3s;
    z-index:999;
}

.sidebar.active{
    left:0;
}

/* Profile Picture */
.sidebar img{
    width:130px;
    height:130px;
    border-radius:50%;
    object-fit:cover;
    display:block;
    margin:20px auto;
    border:4px solid white;
}

.sidebar h2{
    text-align:center;
}

.sidebar p{
    text-align:center;
    font-size:14px;
    color:#cbd5f5;
    margin-bottom:20px;
}

.sidebar ul{
    list-style:none;
}

.sidebar ul li{
    margin:12px 0;
}

/* Social Links */
.social a{
    color:white;
    text-decoration:none;
    display:block;
    margin:10px 0;
    font-weight:bold;
}

.social a:hover{
    color:#38bdf8;
}

/* Main CV Card */
.cv{
    max-width:900px;
    margin:80px auto;
    background:rgba(255,255,255,0.9);
    padding:30px;
    border-radius:15px;
    box-shadow:0 10px 30px rgba(0,0,0,0.3);
}

.section{
    margin-bottom:25px;
}

.section h3{
    border-bottom:2px solid #1e293b;
    color:#1e293b;
    margin-bottom:8px;
}

@media(max-width:600px){
    .cv{
        margin:60px 10px;
    }
}
</style>
</head>

<body>

<!-- Hamburger -->
<div class="menu-toggle" onclick="toggleMenu()">☰</div>

<!-- Sidebar -->
<div class="sidebar" id="sidebar">
    <img src="https://saksham-stha.blogspot.com/2026/02/saksham-stha.html?m=1">
    <h2>Saksham Shrestha</h2>
    <p>CSIT Student</p>

    <ul>
        <li>📞 9762304280</li>
        <li>📍 Nepal</li>
        <li>📧 sakshamshrestha2004@gmail.com</li>
        <li>💻 HTML, CSS, JS</li>
    </ul>

    <div class="social">
        <h3>Social Links</h3>
        <a href="https://wa.me/9762304280" target="_blank">WhatsApp</a>
        <a href="https://www.tiktok.com/@sakshamstha134?_r=1&_t=ZS-93zfwf0HIl5" target="_blank">TikTok</a>
        <a href="https://www.facebook.com/sakycham.shrestha.7" target="_blank">Facebook</a>
    </div>
</div>

<!-- Main Content -->
<div class="cv">
    <div class="section">
        <h3>Career Objective</h3>
        <p>
            Motivated and enthusiastic CSIT student with strong interest in
            web development. Seeking opportunities to learn, grow and apply
            technical skills in real projects.
        </p>
    </div>

    <div class="section">
        <h3>Education</h3>
        <p>
            <strong>BSc. CSIT</strong><br>
            Aadim National College, Nepal<br>
            Currently Studying
        </p>
    </div>

    <div class="section">
        <h3>Technical Skills</h3>
        <ul>
            <li>HTML</li>
            <li>CSS</li>
            <li>JavaScript</li>
            <li>Responsive Web Design</li>
            <li>UI/UX Basics</li>
        </ul>
    </div>

    <div class="section">
        <h3>Projects</h3>
        <p>
            <strong>Personal Website / Web App</strong><br>
            Built using HTML, CSS, JavaScript. Responsive for mobile and desktop.
        </p>
    </div>

    <div class="section">
        <h3>Languages</h3>
        <p>Nepali – Good</p>
        <p>English – Good</p>
    </div>

    <div class="section">
        <h3>Declaration</h3>
        <p>
            I hereby declare that the above information is true and correct.
        </p>
    </div>
</div>

<script>
function toggleMenu(){
    document.getElementById("sidebar").classList.toggle("active");
}
</script>

</body>
</html>
