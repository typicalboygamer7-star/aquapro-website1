# aquapro-website1
from pathlib import Path

html = r"""<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Aqua Pro Pressure Washing</title>
<style>
body{margin:0;font-family:Arial,sans-serif;background:#f4f8fc;color:#222}
header{background:linear-gradient(135deg,#0077cc,#00b4ff);color:white;padding:20px}
nav{display:flex;justify-content:space-between;align-items:center}
.hero{padding:80px 20px;text-align:center;color:white}
.hero h1{font-size:56px;margin:10px 0}
.hero p{font-size:22px}
.btn{display:inline-block;background:white;color:#0077cc;padding:14px 28px;border-radius:30px;text-decoration:none;font-weight:bold}
.section{padding:60px 20px;max-width:1100px;margin:auto}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:20px}
.card{background:white;padding:25px;border-radius:15px;box-shadow:0 4px 12px rgba(0,0,0,.1)}
footer{background:#111;color:white;text-align:center;padding:25px}
.logo{max-width:320px}
</style>
</head>
<body>
<header>
<nav>
<h2>Aqua Pro</h2>
<div>440-497-8325</div>
</nav>
<div class="hero">
<img src="logo.png" class="logo" alt="Aqua Pro Logo">
<h1>Pressure Washing Done Right</h1>
<p>Cleaner • Safer • Better</p>
<a class="btn" href="tel:4404978325">Call Now</a>
</div>
</header>

<section class="section">
<h2>Our Services</h2>
<div class="cards">
<div class="card"><h3>House Washing</h3><p>Restore your home's appearance.</p></div>
<div class="card"><h3>Driveways</h3><p>Remove dirt, oil, and stains.</p></div>
<div class="card"><h3>Decks & Patios</h3><p>Bring outdoor spaces back to life.</p></div>
<div class="card"><h3>Commercial Cleaning</h3><p>Keep your business looking professional.</p></div>
</div>
</section>

<section class="section">
<h2>Why Choose Aqua Pro?</h2>
<p>Professional equipment, attention to detail, and customer satisfaction on every job.</p>
</section>

<footer>
© Aqua Pro Pressure Washing Services
</footer>
</body>
</html>"""

path = "/mnt/data/AquaProWebsite.html"
Path(path).write_text(html)
print(path)
