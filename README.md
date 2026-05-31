<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Portfolio Contact Section</title>

<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400;500&family=Montserrat:wght@300;400;500&display=swap" rel="stylesheet">

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    background:#050505;
    color:#fff;
    font-family:'Montserrat',sans-serif;
}

.container{
    width:90%;
    max-width:1400px;
    margin:auto;
}

.contact-section{
    padding:80px 0;
}

.contact-grid{
    display:grid;
    grid-template-columns:1.2fr 1fr 1fr;
    border:1px solid rgba(255,255,255,.15);
}

.card{
    padding:40px;
    border-right:1px solid rgba(255,255,255,.15);
    min-height:320px;
}

.card:last-child{
    border-right:none;
}

.label{
    text-transform:uppercase;
    letter-spacing:4px;
    font-size:11px;
    color:#999;
    margin-bottom:40px;
}

.email{
    font-family:'Cormorant Garamond',serif;
    font-size:48px;
    line-height:1.1;
    margin-bottom:30px;
}

.small{
    font-size:12px;
    letter-spacing:3px;
    color:#999;
}

.location{
    font-family:'Cormorant Garamond',serif;
    font-size:42px;
    margin-top:40px;
}

.status{
    margin-top:20px;
    color:#56d4c1;
    letter-spacing:3px;
    font-size:12px;
}

.phone{
    margin-top:20px;
    color:#aaa;
}

.social{
    display:flex;
    flex-direction:column;
    gap:15px;
}

.social a{
    text-decoration:none;
    color:white;
    border:1px solid rgba(255,255,255,.15);
    padding:18px 20px;
    display:flex;
    justify-content:space-between;
    align-items:center;
}

.resume-btn{
    margin-top:15px;
    background:#d89a3b;
    color:#000;
    text-decoration:none;
    font-weight:600;
    padding:20px;
    display:flex;
    justify-content:space-between;
    align-items:center;
}

footer{
    padding:40px 0;
    color:#888;
    font-size:12px;
    letter-spacing:4px;
    display:flex;
    justify-content:space-between;
    flex-wrap:wrap;
}
</style>
</head>

<body>

<section class="contact-section">
<div class="container">

<div class="contact-grid">

<div class="card">
    <div class="label">PRIMARY CHANNEL</div>

    <div class="email">
        gurdeepsainio5@gmail.com
    </div>

    <div class="small">
        AVG. RESPONSE &lt; 12 HOURS
    </div>
</div>

<div class="card">
    <div class="label">LOCATION · STATUS</div>

    <div class="location">
        Riverside, CA
    </div>

    <div class="status">
        ● STEM OPT – WORK AUTHORIZED
    </div>

    <div class="phone">
        702-324-3864
    </div>
</div>

<div class="card">
    <div class="label">CHANNELS</div>

    <div class="social">
        <a href="#">
            <span>LinkedIn</span>
            <span>↗</span>
        </a>

        <a href="#">
            <span>GitHub</span>
            <span>↗</span>
        </a>

        <a href="#" class="resume-btn">
            <span>DOWNLOAD RÉSUMÉ</span>
            <span>↗</span>
        </a>
    </div>
</div>

</div>

<footer>
    <div>© 2026 GURDEEP SINGH · ALL METRICS VERIFIABLE ON REQUEST</div>
    <div>CRAFTED WITH PRECISION · RIVERSIDE · CA</div>
</footer>

</div>
</section>

</body>
</html>
