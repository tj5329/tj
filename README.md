<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Grandcrest Global University</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">
<style>
body {margin:0;font-family:Poppins, sans-serif;background:#f4f6f9;color:#1a1a1a;}
header {background:#0b3d91;color:white;padding:20px 40px;display:flex;justify-content:space-between;align-items:center;}
header h1 {margin:0;font-size:24px;}
nav a {color:white;margin-left:20px;text-decoration:none;font-weight:500;}
.hero {background:url('https://images.unsplash.com/photo-1503676260728-1c00da094a0b') center/cover;height:90vh;color:white;display:flex;flex-direction:column;justify-content:center;align-items:center;text-align:center;padding:20px;}
.hero h2 {font-size:48px;margin-bottom:10px;text-shadow:2px 2px 8px rgba(0,0,0,0.6);}
.section {padding:60px 40px;}
.section h2 {text-align:center;margin-bottom:30px;font-size:32px;color:#0b3d91;}
.grid {display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:25px;}
.card {background:white;padding:20px;border-radius:10px;box-shadow:0 5px 15px rgba(0,0,0,0.1);}
.card img {width:100%;border-radius:8px;margin-bottom:10px;}
.mascot {text-align:center;}
.map {background:#e3e9f2;padding:20px;border-radius:10px;}
footer {background:#0b3d91;color:white;text-align:center;padding:20px;margin-top:40px;font-size:14px;}
button {background:#f5b400;color:black;border:none;padding:12px 20px;border-radius:6px;font-weight:bold;cursor:pointer;}
button:hover {opacity:0.9;}
</style>
</head>

<body>

<header>
  <h1>🎓 Grandcrest Global University</h1>
  <nav>
    <a href="#majors">Majors</a>
    <a href="#athletics">Athletics</a>
    <a href="#campus">Campus</a>
    <a href="#scholarships">Scholarships</a>
    <a href="#apply">Apply</a>
  </nav>
</header>

<section class="hero">
  <h2>Excellence, Innovation, and Mildly Impressive Brilliance</h2>
  <p>A Fictional University for Creative & Parody Purposes</p>
  <button onclick="document.getElementById('apply').scrollIntoView()">Begin My Prestigious Journey</button>
</section>

<section class="section" id="majors">
  <h2>STEM & Academic Programs</h2>
  <div class="grid">
    <div class="card">
      <img src="https://images.unsplash.com/photo-1581091870622-1e7d3e6a9a16">
      <h3>Computer Science & AI</h3>
      <p>Advanced algorithms, innovation labs, and confident use of the word “neural.”</p>
    </div>
    <div class="card">
      <img src="https://images.unsplash.com/photo-1581092334651-ddf26d9a09d0">
      <h3>Quantum Engineering</h3>
      <p>We don’t fully understand it either, but it sounds impressive.</p>
    </div>
    <div class="card">
      <img src="https://images.unsplash.com/photo-1532094349884-543bc11b234d">
      <h3>Biomedical Innovation</h3>
      <p>Where science, tech, and hopeful nodding meet.</p>
    </div>
  </div>
</section>

<section class="section" id="athletics">
  <h2>Guardian Athletics</h2>
  <div class="grid">
    <div class="card">
      <img src="https://images.unsplash.com/photo-1508098682722-e99c643e7f0b">
      <h3>Football & Soccer</h3>
      <p>Regional participation award winners.</p>
    </div>
    <div class="card">
      <img src="https://images.unsplash.com/photo-1521412644187-c49fa049e84d">
      <h3>Track & Field</h3>
      <p>We run. Sometimes fast.</p>
    </div>
    <div class="card">
      <img src="https://images.unsplash.com/photo-1606813907291-d86efa9b94db">
      <h3>Varsity Esports</h3>
      <p>Elite gaming chairs and competitive clicking.</p>
    </div>
  </div>
</section>

<section class="section mascot">
  <h2>Mascot: Sir Reginald “Reggie” the Regal Hawk</h2>
  <img src="https://images.unsplash.com/photo-1501706362039-c6e80948bb43" width="300">
  <p>Defender of Knowledge. Guardian of the Quad. Slightly judgmental.</p>
</section>

<section class="section" id="campus">
  <h2>Campus Map Highlights</h2>
  <div class="map">
    Founders Hall • Newton Science Complex • Innovation Dome • Guardian Stadium • Esports Arena • Reflection Pond • Hawk’s Nest Café • Library of Intellectual Intimidation
  </div>
</section>

<section class="section" id="scholarships">
  <h2>Scholarships & Awards</h2>
  <div class="grid">
    <div class="card"><h3>Excellence in Trying</h3><p>For effort, enthusiasm, and opening PDFs.</p></div>
    <div class="card"><h3>Future Innovator STEM Award</h3><p>For saying “AI” confidently.</p></div>
    <div class="card"><h3>Guardian Athlete Grant</h3><p>Hydration. Dedication. Dramatic comebacks.</p></div>
    <div class="card"><h3>Creative Spirit Fellowship</h3><p>Artists, storytellers, dramatic thinkers.</p></div>
  </div>
</section>

<section class="section" id="apply">
  <h2>Apply to GGU</h2>
  <div class="card">
    <form>
      <label>Full Name</label><br>
      <input type="text" style="width:100%;padding:8px;margin:8px 0"><br>
      <label>Intended Major</label><br>
      <input type="text" style="width:100%;padding:8px;margin:8px 0"><br>
      <label>Sports Interest</label><br>
      <input type="text" style="width:100%;padding:8px;margin:8px 0"><br>
      <label>STEM Interest</label><br>
      <input type="text" style="width:100%;padding:8px;margin:8px 0"><br>
      <label>Extracurriculars</label><br>
      <input type="text" style="width:100%;padding:8px;margin:8px 0"><br>
      <button type="submit">Submit Application</button>
    </form>
  </div>
</section>

<footer>
Contact: admissions@grandcrestglobal.edu | sports@grandcrestglobal.edu | stem@ggu-edu.org  
<br><br>
Grandcrest Global University is a fictional institution created for parody and creative purposes only.
</footer>

</body>
</html>
