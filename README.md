<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="icon" href="c:\Users\Dubai w\Desktop\mshro3 1\img\logo-green.svg">
     <title> Home-love Nature </title>
        <link rel="stylesheet" href="css/style.css">
        <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">
        <style>
         /* =========================
   RESET
========================= */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400&display=swap');
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
body {
    font-family: Arial, Helvetica, sans-serif;
    color: #2f4f32;
    width: 100%;
    max-width: 100%;
    overflow-x: hidden;
}
/* =========================
   CONTAINER
========================= */
.container {
    width: 90%;
    max-width: 1150px;
    margin: auto;
}
/* =========================
   NAVBAR
========================= */
header {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    z-index: 100;
}
.navbar {
    width: 90%;
    max-width: 1200px;
    margin: auto;
    height: 90px;
    display: flex;
    align-items: center;
    justify-content: space-between;
}
.navbar img{
left: -40px;
    position: relative;
    width: 60px;
}
/* LINKS */
.nav-right{
    display: flex;
    align-items:center;
    justify-content: space-between;
    gap: 50px;
}
.navbar ul {
    display: flex;
    gap: 30px;
    list-style: none;
    align-items: center;
}
.navbar ul li a {
    color: white;
    text-decoration: none;
    font-size: 16px;
    transition: 0.3s;
}
/* MOBILE BUTTON */
.menu-btn{
    background: transparent;
    border: 1px solid white;
    color: white;
    font-size: 17px;
    border-radius: 3px;
    cursor: pointer;
    padding: 12px 22px;
}
/* =========================
   HERO
========================= */
.hero {
    min-height: 100vh;
    background-image:
        linear-gradient(
            rgba(0, 0, 0, 0.35),
            rgba(0, 0, 0, 0.35)
        ), url(../img/header-hero.jpg);
    background-size: cover;
    background-position: center;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    position: relative;
    color: white;
}
/* HERO CONTENT */
.hero-content {
    width: 90%;
    max-width: 800px;
    position: relative;
    transform: translateY(80px);
}
/* SMALL TITLE */
.small-title {
    font-size: 50px;
    letter-spacing: -3px;
    font-weight: 400;
    font-family: 'Inter';
    margin: 0;
    margin-bottom: -20px;
}
/* NATURE TITLE */
.hero h1 {
    font-family: 'Inter';
    font-size: 117px;
    font-weight: 400;
    line-height: 0.8;
    margin:0 0 32px;
    letter-spacing: -3px;
}
/* HERO PARAGRAPH */
.hero-text {
    max-width: 600px;
    margin: 0 auto 35px;
    font-family: 'Inter';
    font-size: 14px;
    line-height: 1.8;
}
/* =========================
   BUTTON
========================= */
.btn {
    display: inline-block;
    padding: 16px 40px;
    background-color:#E5c333;
    color:#536942 ;
    text-decoration: none;
    font-size: 13px;
    font-weight: bold;
    letter-spacing:-0.9px;
    border-radius: 3px;
    transition: 0.3s;
    font-family: sans-serif;
    transform: translateY(-10px);
}
.btn:hover {
    background-color:#DAB200;
}
/* =========================
   SERVICES
========================= */
.Services {
    padding: 100px 0;
    background-color: white;
    text-align: center;
}
/* TITLE */
.customize {
    position: fixed;
    right: 0;
    top: 40%;
    transform: translateY(-50%);
    background: white;
    padding: 10px 5px;
    display: flex;
    align-items: center;
    gap: 12px;
    font-size: 16px;
    color: black;
    box-shadow: 0 2px 10px rgba(0,0,0,0.15);
    z-index: 9999;
    cursor:pointer;
}
.customize:hover{
color:#0274be;
}
.customize i{
    color:inherit;
    font-size: 15px;
}
.customize i:hover{
   color:#0274be;      
}
.container h2 {
    font-weight: 400;
    font-family: 'DM Sans', sans-serif;
    line-height: 1.3em;
    text-transform: none;
    color: #536942;
    font-size: 2.2em;
    clear: both;
    text-align: center;
    margin:15px;
    padding: 30px;
    transform: translateY(30px);
}
/* LINE */
.line {
    width: 90px;
    height: 2px;
    background-color:#E5c333;
    margin: 20px auto 50px;
}
/* CARDS */
.Services-cards{
    display: flex;
    justify-content:space-between;
    gap: 5%;
    width: 100%;
    margin: auto;
}
/* CARD */
.Services-card {
    text-align: left;
    width: 40% ;
    flex: 1;
    min-width: 0;
}
/* CARD IMAGE */
.Services-card img {
    width: 100%;
    aspect-ratio: 3/4;
    display:inline-block;
    vertical-align: middle;
    max-width: 100%;
    border-radius: 2px;
    object-fit: cover;
}
/* CARD TITLE */
.Services-card h3 {
    color: #536942;;
    margin-bottom: 15px;
    font-size: 20px;
    font-size: 1.25rem;
    font-weight: 400;
    font-family: 'DM Sans', sans-serif;
    line-height: 1.3em;
    text-transform: none;
}
/* CARD TEXT */
.Services-card p {
    color:#536942;;
    font-family: 'DM Sans', sans-serif;
    font-size: 15px;
    line-height: 1.8;
}
/* =========================
   QUOTE
========================= */
.quote {
    padding: 100px 20px;
    background-color: #f4f6f0;
    text-align: center;
    
}
.quote-content {
    max-width: 700px;
    margin: auto;
    transform: translateY(-20px);
     padding: 5px 0px 0px;
}
/* QUOTE ICON */
.quote-icon {
    color: #C5CDBF;
    font-size: 80px;
    margin-bottom: 10px;
    font-family: 'DM Sans', sans-serif;

}
/* QUOTE TEXT */
.quote p {
    color:#536942;
    font-style: italic;
    font-family: 'DM Sans', sans-serif;
    font-size: 24px;
        line-height: 38px;
        letter-spacing: -1.5px;
        margin: 0;
         padding: 5px 0px 0px;
}
/* AUTHOR */
.author {

    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 10px;
     padding: 5px 0px 0px;
}
/* AUTHOR IMAGE */
.author-img {
    width: 80px;
    height:80px;
}
.author-img img{
width: 80px;
height: 80px;
border-radius: 50%;
display: block;
}
/* AUTHOR NAME */
.author span {
    color: #687762;

    font-size: 15px;
}
/* ========================
   ABOUT
========================= */
.About {
    padding: 100px 0;
    background-color: white;
}
/* ABOUT CONTAINER */
.About-container {
    display: flex;
    align-items:center;
    justify-content: space-between;
    gap: 20px;
    padding-top: 70px;
        padding-bottom: 70px;
        padding-left: 25px;
        padding-right: 25px;
    }
/* ABOUT TEXT */
.About-text {
    width: 50%;
    padding: 0 20px;
}
/* ABOUT TITLE */
.About-text h2 {
    font-size: 10px;
    color: #86967A;
    font-weight: 400;
    margin-bottom: 35px;
    padding: 0;
    text-align: left;
    transform: none;
}
/* ABOUT PARAGRAPH */
.About-text p:first-of-type{
    color:#536942;
    margin-bottom: 25px;
    font-family: 'Forum', display ;
    font-size: 35px;
    line-height: 1.2em;
    text-transform: none;
    font-weight: 400;
    font-size:2.1875rem;
    clear: both;
    display: block;
    margin-block-start: 1.33em;
    margin-block-end: 1.33em;
    text-align: left;
}
.About-text p:nth-of-type(2){
color: #777;
font-family: Arial, sans-serif;
font-size: 15px;
line-height: 1.8;
margin-bottom: 30px;
 text-align: left;
 margin: 0px 0px 20px;
}
/* ABOUT BUTTON */
.green-btn {
    background-color:white;
    color: #536942;
    border: 1px solid #536942;
    font-family:'DM Sans', sans-serif;;
    font-size: 12px;
    font-weight: 500;
    margin-bottom: 35px;
    transform: translateY(30px);
}
.green-btn:hover {
    background-color:white;
    color: #9FCE00;
    border: 1px solid #9FCE00;
}
/* ABOUT IMAGE */
.About-img {
    flex: 1;
    width: 50%;
}
.About-img img {
    width: 400px;
    object-fit:cover;
    display: block;
    transform: translateX(100px);
}
/* =========================
   CONTACT
========================= */
.Contact {
    min-height: 550px;
    background-image: url(../img/footer-hero-big.jpg);
    background-size: cover;
    background-position: center;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    color: #536942;
}
.Contact-overlay {
    width: 100%;
}
.Contact-content {
    max-width: 400px;
    margin: auto;
    padding: 30px;
}
.Contact h2 {
    font-size: 50px;
    margin-bottom: 25px;
    font-family: 'DM Sans', sans-serif;;
}
.Contact p {
    font-size: 15px;
    line-height: 1.8;

    margin-bottom: 35px;
}
/* =========================
   FOOTER
========================= */
footer {
    background-color: #f5f6f1;
    padding: 15px 0;
    font-family: 'DM Sans', sans-serif;;
}
.footer-container {
    width: 90%;
    max-width: 1150px;
    margin: auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
}
/* FOOTER LINKS */
.footer-container ul {
    display: flex;

    gap: 25px;

    list-style: none;
}
.footer-container a {
    color: #52644d;
    text-decoration: none;
    font-size: 14px;
    transition: 0.3s;
}
.footer-container a:hover {
    color: #263d23;
}
/* FOOTER LOGO */
.footer-logo {
    color: #52644d;
    font-weight: bold;
    letter-spacing: 3px;
}
/* FOOTER TEXT */
.footer-container p {
    color: #888;
    font-size: 13px;
}
/* =========================
   TABLET
========================= */
@media (max-width: 800px) {
    /* NAV */
    .nav-links {
        display: none;
    }
    .menu-btn {
        display: block;
    }
    /* HERO */
    .hero h1 {
        font-size: 60px;
    }
    .small-title {
        font-size: 18px;
    }
    .hero-text {
        font-size: 16px;
    }
    /* SERVICES */
    .Services-cards {
        flex-direction: column;
        gap: 50px;
    }
    .Services-card {
        width: 100%;
    }
    /* ABOUT */
    .About-container {
        flex-direction: column;
        gap: 50px;
    }
    .About-text {
        width: 100%;
    }
    .About-image {
        width: 100%;
    }
    /* FOOTER */
    .footer-container {
        flex-direction: column;
        text-align: center;
    }
    .footer-container ul {
        flex-wrap: wrap;
        justify-content: center;
    }
}
/* =========================
   MOBILE
========================= */
@media (max-width: 500px) {
    .navbar {
        padding: 20px 0;
    }
    .logo {
        font-size: 15px;
        line-height: 15px;
    }
    .hero h1 {
        font-size: 45px;

        letter-spacing: 3px;
    }
    .small-title {
        font-size: 16px;

        letter-spacing: 3px;
    }
    .hero-text {
        font-size: 15px;
    }
    .Services {
        padding: 70px 0;
    }
    .Services h2,
    .About-text h2 {
        font-size: 32px;
    }
    .quote {
        padding: 70px 20px;
    }
    .quote p {
        font-size: 21px;
    }
    .Contact {
        min-height: 450px;
    }
    .contact h2 {
        font-size: 40px;
    }
    .Contact p {
        font-size: 16px;
    }
}
        </style>
</head>
 <body>
         <div class="customize">
<div class="customize">
    <i class="fa-solid fa-palette"></i>
    <span>Customize</span>
</div>
      </div>
     <header>
      <nav class="navbar">
      <div class="img">
         <img src="img/logo-white.svg" alt="logo-white">
      </div>
      <div class="nav-right">
         <ul>
            <li><a href="#html">Home</a></li>
            <li><a href="#html">About</a></li>
            <li><a href="#html">Services</a></li>
            <li><a href="#html">Contact</a></li>
           </ul>
            <button class="menu-btn">202-555-0188</button>
</div>
         </nav>
         </header>
         <section class="hero" id="Home">
      <div class=" hero-content">
         <p class="small-title">we all love</p>
         <h1>nature</h1>
         <p class="hero-text">
            Look deep into nature, and you will
            <br>
            understand everything better.
            </p>
            <a href="#services" class="btn">Get Started</a>
      </div>
     </section>
     <section class="Services" id="Services">
     <div class="container">
<h2>Our Services</h2>
<div class="line"></div>
<div class="Services-cards">
   <div class="Services-card">
<img src="img/service-1.jpg" alt="img">
<h3>Web Design</h3>
<p>Focus on how you can help and benefit your user. Use simple words so that you don't confuse people.</p>
</div>
<div class=" Services-card">
<img src="img/service-2.jpg" alt="img">
<h3>Graphic Design</h3>
<p>Focus on how you can help and benefit your user. Use simple words so that you don't confuse people.</p>
</div>

<div class=" Services-card">
<img src="img/service-3.jpg" alt="img">
<h3>Content Creation</h3>
<p>Focus on how you can help and benefit your user. Use simple words so that you don't confuse people.</p>
</div>
</div>
</section>
<section class="quote">
   <div class="quote-content">
      <div class="quote-icon">❝</div>
      <p>
“Original and with an innate understanding of their customer’s needs, the team at Love Nature are always a pleasure to work with.”
      </p>
<div class="author">
   <div class="author-img"><img src="img/avatar_on_home.png" alt="img"></div>
   <span>Jane Miller</span>
    </div>
</div>
</section>
<section class="About" id="About">
   <div class="container About-container">
      <div class="About-text">
      <h2>ABOUT US</h2> 
<p>
   Tell website visitors who you are and why they should choose your business.
</p>
<p>
   Because when a visitor first lands on your website, you're a stranger to them. They have to get to know you in order to want to read your blog posts, subscribe to your email newsletter, or buy what you're selling.
</p>
<a href="#contact" class="btn green-btn">Find Out More</a>
   </div>
   <div class="About-img"><img src="img/leaf.jpg" alt="img"></div>
   </div>
</section>
<section class="Contact" id="Contact">
   <div class="Contact-overlay">

      <div class="Contact-content">
         <h2>QUESTIONS?</h2>
         <p>
            Whether you’re curious about features, a free trial, or even press, we’re here to answer any questions.
         </p>
           <a href="mailto:hello@example.com" class="btn">
             Let's Talk Now</a>
</div>
</div> 
</div>
</section>
<footer>
   <div class="footer-container">
<ul>
   <li><a href="#home">Home</a></li>
   <li><a href="#about">About</a></li>
   <li><a href="#services">Services</a></li>
   <li><a href="#contact">Contact</a></li>
</ul>
<div class="footer-logo"><img src="img/logo-green.svg" alt="img"></div>
<p>Love Nature by Tyler Moore</p>
   </div>
</footer>
</body>
</html>
