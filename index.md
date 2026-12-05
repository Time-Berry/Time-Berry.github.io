---
layout: default
title: TIME AURA | Beyond The Limits Of Time
description: Exploring Time, Space, Science and Technology.
---

<style>
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@500;600;700;800&family=Space+Grotesk:wght@400;500;600;700&display=swap');

:root {
  --bg:#05070D;
  --navy:#081426;
  --card:rgba(12,26,48,.85);
  --blue:#168BFF;
  --cyan:#59DFFF;
  --red:#FF344F;
  --purple:#845BFF;
  --white:#EAF2FF;
  --muted:#9AADC7;
  --border:rgba(89,223,255,.2);
}

* { box-sizing:border-box; }

body {
  background:var(--bg)!important;
  color:var(--white)!important;
  font-family:'Space Grotesk',sans-serif!important;
}

.page-content { background:transparent!important; padding:0!important; }
.wrapper { max-width:1200px!important; }

.site-header {
  background:#05070D!important;
  border-top:0!important;
  border-bottom:1px solid var(--border)!important;
}

.site-title {
  font-family:'Orbitron',sans-serif!important;
  color:var(--cyan)!important;
  letter-spacing:3px;
}

.site-nav .page-link { color:var(--white)!important; }

.ta {
  max-width:1100px;
  margin:auto;
  padding:20px;
}

.hero {
  text-align:center;
  padding:75px 12px 55px;
  background:radial-gradient(ellipse at top,rgba(22,139,255,.13),transparent 65%);
}

.hero h1 {
  font:800 clamp(40px,8vw,80px) 'Orbitron',sans-serif;
  letter-spacing:5px;
  margin:15px 0;
  background:linear-gradient(100deg,#fff,var(--cyan),var(--blue),var(--red));
  -webkit-background-clip:text;
  background-clip:text;
  color:transparent;
}

.hero h2 {
  font:500 16px 'Orbitron',sans-serif;
  color:var(--cyan);
  letter-spacing:4px;
}

.hero p {
  max-width:650px;
  margin:20px auto;
  color:var(--muted);
  line-height:1.8;
}

.label {
  display:inline-block;
  border:1px solid var(--cyan);
  border-radius:30px;
  padding:8px 17px;
  color:var(--cyan);
  font-size:11px;
  letter-spacing:2px;
}

.btn {
  display:inline-block;
  padding:12px 23px;
  margin:8px;
  border-radius:7px;
  background:linear-gradient(100deg,#087DE0,#168BFF);
  color:white!important;
  text-decoration:none!important;
  font-size:13px;
  font-weight:700;
}

.btn.alt {
  background:transparent;
  border:1px solid var(--cyan);
  color:var(--cyan)!important;
}

.section { margin-top:48px; scroll-margin-top:80px; }

.heading {
  display:flex;
  align-items:center;
  gap:13px;
  margin-bottom:20px;
}

.heading span { color:var(--red); font-family:'Orbitron'; }

.heading h2 {
  font:600 19px 'Orbitron',sans-serif;
  letter-spacing:2px;
  margin:0;
}

.line {
  flex:1;
  height:1px;
  background:linear-gradient(90deg,var(--blue),transparent);
}

.intro,.feature,.contact {
  background:linear-gradient(120deg,rgba(15,35,65,.9),rgba(8,15,30,.95));
  border:1px solid var(--border);
  border-radius:14px;
  padding:24px;
}

.intro { border-left:3px solid var(--blue); }

.intro h3,.feature h3 {
  color:var(--cyan);
  font-family:'Orbitron',sans-serif;
}

.intro p,.feature p,.contact p {
  color:var(--muted);
  line-height:1.85;
  font-size:14px;
}

.grid {
  display:grid;
  grid-template-columns:repeat(3,minmax(0,1fr));
  gap:15px;
}

.card {
  background:var(--card);
  border:1px solid var(--border);
  border-radius:13px;
  padding:19px;
  min-height:115px;
  transition:.25s;
  backdrop-filter:blur(8px);
}

.card:hover {
  border-color:var(--cyan);
  box-shadow:0 0 17px rgba(22,139,255,.17);
  transform:translateY(-3px);
}

.card summary {
  cursor:pointer;
  list-style:none;
  font-weight:700;
  font-size:14px;
  display:flex;
  align-items:center;
  gap:10px;
}

.card summary::-webkit-details-marker { display:none; }

.card summary:after {
  content:"+";
  margin-left:auto;
  color:var(--cyan);
  font-size:20px;
}

.card[open] summary:after { content:"−"; }

.card[open] { border-color:var(--blue); }

.card p {
  color:var(--muted);
  font-size:13px;
  line-height:1.8;
  margin-top:17px;
}

.card a { color:var(--cyan); }

.stats {
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:12px;
}

.stat {
  text-align:center;
  background:var(--navy);
  border:1px solid var(--border);
  padding:18px 8px;
  border-radius:12px;
}

.stat h3 {
  color:var(--cyan);
  font:700 19px 'Orbitron',sans-serif;
  margin:0 0 8px;
}

.stat p { color:var(--muted); font-size:10px; margin:0; }

.roadmap {
  border-left:2px solid var(--blue);
  padding-left:22px;
  margin-left:10px;
}

.step {
  position:relative;
  padding:16px;
  margin-bottom:15px;
  background:var(--card);
  border:1px solid var(--border);
  border-radius:10px;
}

.step:before {
  content:"";
  position:absolute;
  left:-29px;
  top:20px;
  width:12px;
  height:12px;
  border-radius:50%;
  background:var(--blue);
}

.step h4 { color:var(--cyan); margin:0 0 7px; }
.step p { color:var(--muted); font-size:13px; margin:0; line-height:1.7; }

.universe {
  padding:22px;
  border-radius:15px;
  border:1px solid rgba(132,91,255,.3);
  background:radial-gradient(circle at top right,rgba(132,91,255,.12),var(--navy));
}

.contact {
  text-align:center;
  background:radial-gradient(ellipse at top,rgba(22,139,255,.15),var(--navy));
}

.contact h2 {
  font:700 23px 'Orbitron',sans-serif;
  color:var(--cyan);
}

.footer {
  text-align:center;
  padding:35px 10px;
  color:#7185A2;
  font-size:11px;
  letter-spacing:2px;
}

.footer strong {
  font:700 17px 'Orbitron',sans-serif;
  color:var(--cyan);
}

@media(max-width:750px) {
  .grid { grid-template-columns:repeat(2,minmax(0,1fr)); }
}

@media(max-width:450px) {
  .ta { padding:13px; }
  .grid { gap:9px; }
  .card { padding:13px; min-height:105px; }
  .card summary { font-size:12px; }
  .card p { font-size:12px; }
  .heading h2 { font-size:15px; }
}

</style>


<div class="ta">

<!-- HERO -->

<section class="hero">

  <div class="label">SCIENCE • TECHNOLOGY • EXPLORATION</div>

  <h1>TIME AURA</h1>

  <h2>BEYOND THE LIMITS OF TIME</h2>

  <p>
    Exploring the mysteries of time, space,
    science and technology. A digital world
    of curiosity, imagination and discovery.
  </p>

  <a href="#profile" class="btn">EXPLORE PROFILE</a>
  <a href="#universe" class="btn alt">ENTER UNIVERSE</a>

</section>


<!-- ABOUT -->

<section class="section" id="profile">

  <div class="heading">
    <span>01</span><h2>ABOUT ME</h2><div class="line"></div>
  </div>

  <div class="intro">
    <h3>WELCOME TO MY DIGITAL WORLD.</h3>
    <p>
      I am a student passionate about science,
      mathematics, programming and technology.
      I love exploring the mysteries of our universe
      and understanding how things work.
      TIME AURA represents my journey of learning,
      questioning, exploring and creating.
    </p>
  </div>

</section>


<!-- PROFILE -->

<section class="section">

  <div class="heading">
    <span>02</span><h2>MY PROFILE</h2><div class="line"></div>
  </div>

  <div class="grid">

    <details class="card">
      <summary>👤 Personal Profile</summary>
      <p>
        Name: Chirag Dixit<br><br>
        Class: Class 10th<br><br>
        Board: CBSE<br><br>
        Interests: Science, Technology and Programming.
      </p>
    </details>

    <details class="card">
      <summary>🎓 Academic Profile</summary>
      <p>
        Class: 9th<br><br>
        Percentage: 92.83<br><br>
        Favourite Subjects: Mathematics, Physics and Computer Science.
      </p>
    </details>

    <details class="card">
      <summary>🎯 My Goals</summary>
      <p>
        Pursue Computer Science, become a skilled
        software developer, explore research
        and build meaningful projects.
      </p>
    </details>

    <details class="card">
      <summary>🏆 Achievements</summary>
      <p>
        Academic achievements, science competitions,
        mathematics quizzes, certificates
        and important milestones.
      </p>
    </details>

    <details class="card">
      <summary>💻 Technical Skills</summary>
      <p>
        Python Programming<br><br>
        HTML and CSS<br><br>
        Web Development<br><br>
        GitHub and Technology.
      </p>
    </details>

    <details class="card">
      <summary>🌍 My Vision</summary>
      <p>
        Explore science and technology,
        develop innovative ideas and
        contribute through knowledge
        and creativity.
        I want to give the world anther    P.O.V. I will definitely do that.
      </p>
    </details>

  </div>

</section>


<!-- STATS -->

<section class="section">

  <div class="heading">
    <span>03</span><h2>ACADEMIC HIGHLIGHTS</h2><div class="line"></div>
  </div>

  <div class="stats">

    <div class="stat">
      <h3>YOUR %</h3>
      <p>ACADEMIC SCORE</p>
    </div>

    <div class="stat">
      <h3>YOUR CLASS</h3>
      <p>EDUCATION</p>
    </div>

    <div class="stat">
      <h3>CBSE</h3>
      <p>BOARD</p>
    </div>

  </div>

</section>


<!-- ROADMAP -->

<section class="section">

  <div class="heading">
    <span>04</span><h2>MY FUTURE ROADMAP</h2><div class="line"></div>
  </div>

  <div class="roadmap">

    <div class="step">
      <h4>01 — Strong Foundations</h4>
      <p>Develop knowledge in mathematics, science and logical reasoning.</p>
    </div>

    <div class="step">
      <h4>02 — Programming</h4>
      <p>Learn Python, data structures and software development.</p>
    </div>

    <div class="step">
      <h4>03 — Build Projects</h4>
      <p>Create websites, applications and technology projects.</p>
    </div>

    <div class="step">
      <h4>04 — Computer Science</h4>
      <p>Pursue higher education in computer science.</p>
    </div>

    <div class="step">
      <h4>05 — Research & Innovation</h4>
      <p>Explore scientific research and innovative ideas.</p>
    </div>

  </div>

</section>


<div style="height:1px;margin:55px 0;background:linear-gradient(90deg,transparent,#168BFF,#FF344F,transparent)"></div>


<!-- UNIVERSE -->

<section class="section" id="universe">

  <div class="heading">
    <span>05</span><h2>TIME AURA UNIVERSE</h2><div class="line"></div>
  </div>

  <div class="universe">

    <p style="color:#A9C7E5;line-height:1.8;font-size:14px">
      Explore the mysteries of our universe,
      from the nature of time to the extreme
      environments of space.
    </p>

    <div class="grid">

      <details class="card">
        <summary>⏳ Time & Relativity</summary>
        <p>Time dilation, Einstein's relativity, gravity and spacetime.</p>
      </details>

      <details class="card">
        <summary>🔄 Time Loops</summary>
        <p>Hypothetical timelines, causality and time paradoxes.</p>
      </details>

      <details class="card">
        <summary>🌌 Black Holes</summary>
        <p>Event horizons, singularities and extreme gravity.</p>
      </details>

      <details class="card">
        <summary>🌀 Wormholes</summary>
        <p>Theoretical shortcuts through spacetime.</p>
      </details>

      <details class="card">
        <summary>⚛️ Quantum Physics</summary>
        <p>Quantum mechanics, particles and uncertainty.</p>
      </details>

      <details class="card">
        <summary>🚀 Space Exploration</summary>
        <p>Galaxies, stars, planets and cosmic discoveries.</p>
      </details>

    </div>

  </div>

</section>


<!-- THEORIES -->

<section class="section">

  <div class="heading">
    <span>06</span><h2>MY THEORIES & IDEAS</h2><div class="line"></div>
  </div>

  <div class="feature">

    <h3>BEYOND WHAT WE KNOW.</h3>

    <p>
      Science begins with curiosity.
      This section is dedicated to my own
      scientific thoughts, hypotheses and
      interpretations about time, space
      and the universe.

      Established scientific knowledge
      and personal speculation will be
      presented separately.
    </p>

    <details class="card">
      <summary>💡 Explore My Ideas</summary>
      <p>
        Future articles about time,
        dimensions, spacetime, cosmic
        phenomena and scientific possibilities.
      </p>
    </details>

  </div>

</section>


<!-- TECHNOLOGY -->

<section class="section">

  <div class="heading">
    <span>07</span><h2>TECHNOLOGY & DEVELOPMENT</h2><div class="line"></div>
  </div>

  <div class="grid">

    <details class="card">
      <summary>🐍 Python Development</summary>
      <p>My journey into Python, programming logic and software development.</p>
    </details>

    <details class="card">
      <summary>🌐 Web Development</summary>
      <p>HTML, CSS, website design and digital experiences.</p>
    </details>

    <details class="card">
      <summary>🤖 Artificial Intelligence</summary>
      <p>Exploring AI, machine learning and emerging technologies.</p>
    </details>

  </div>

</section>


<!-- CONTACT -->

<section class="section" id="contact">

  <div class="heading">
    <span>08</span><h2>CONNECT WITH ME</h2><div class="line"></div>
  </div>

  <div class="contact">

    <h2>HAVE AN IDEA?</h2>

    <p>
      Have a scientific question, suggestion
      or interesting project idea?
      I would love to hear about it.
    </p>

    <a class="btn"
       href="mailto:YOUR_EMAIL@example.com?subject=TIME%20AURA%20Message">
       SEND A MESSAGE →
    </a>

  </div>

</section>


<!-- FOOTER -->

<footer class="footer">

  <strong>TIME AURA</strong><br><br>

  BEYOND THE LIMITS OF TIME<br><br>

  SCIENCE • SPACE • TECHNOLOGY • CURIOSITY<br><br>

  © 2026 TIME AURA

</footer>

</div￼Enter
