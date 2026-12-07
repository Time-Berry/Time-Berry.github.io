
---
layout: default
title: TIME AURA | Explore Beyond Limits
description: A personal universe of science, time, space, technology, Python and ideas.
---

<style>
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;500;600;700;800;900&family=Space+Grotesk:wght@300;400;500;600;700&display=swap');

/* =====================================================
   TIME AURA — COSMIC DESIGN SYSTEM
===================================================== */

:root {
  --bg: #030610;
  --bg-soft: #071020;
  --panel: rgba(12, 25, 49, 0.78);
  --panel-strong: rgba(13, 29, 56, 0.94);
  --line: rgba(103, 177, 255, 0.19);
  --blue: #258cff;
  --cyan: #55e6ff;
  --purple: #a16bff;
  --red: #ff4668;
  --gold: #ffd477;
  --green: #62edbd;
  --white: #eff6ff;
  --muted: #9aacc8;
  --font-main: 'Space Grotesk', sans-serif;
  --font-tech: 'Orbitron', sans-serif;
  --radius: 22px;
  --shadow: 0 18px 55px rgba(0, 0, 0, .32);
}

html {
  scroll-behavior: smooth;
  scroll-padding-top: 90px;
}

body {
  background:
    radial-gradient(ellipse at 12% 8%, rgba(25, 105, 220, .15), transparent 32%),
    radial-gradient(ellipse at 88% 25%, rgba(130, 58, 220, .12), transparent 32%),
    radial-gradient(ellipse at 50% 75%, rgba(0, 160, 220, .07), transparent 35%),
    var(--bg) !important;
  color: var(--white) !important;
  font-family: var(--font-main);
  line-height: 1.7;
  overflow-x: hidden;
}

.site-header,
.site-footer {
  background: rgba(3, 8, 19, .94) !important;
  border: 0 !important;
}

.site-title,
.site-nav .page-link {
  color: var(--white) !important;
  font-family: var(--font-tech);
}

.site-title {
  letter-spacing: 2px;
  font-size: 17px !important;
}

.site-nav .page-link {
  font-family: var(--font-main);
  font-size: 13px;
}

.page-content {
  padding-top: 18px !important;
}

.wrapper {
  max-width: 1180px !important;
}

a {
  color: var(--cyan);
  text-decoration: none;
}

a:hover {
  color: var(--white);
}

/* =====================================================
   BACKGROUND DETAILS
===================================================== */

#time-aura {
  position: relative;
  isolation: isolate;
}

#time-aura::before,
#time-aura::after {
  content: "";
  position: fixed;
  width: 260px;
  height: 260px;
  border-radius: 50%;
  filter: blur(100px);
  opacity: .13;
  pointer-events: none;
  z-index: -1;
}

#time-aura::before {
  background: var(--blue);
  top: 18%;
  left: -150px;
}

#time-aura::after {
  background: var(--purple);
  bottom: 8%;
  right: -150px;
}

.ta-container {
  width: 100%;
  max-width: 1120px;
  margin: auto;
}

.ta-section {
  margin: 90px 0;
  scroll-margin-top: 85px;
}

.ta-kicker {
  color: var(--cyan);
  text-transform: uppercase;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 3px;
  margin-bottom: 10px;
}

.ta-heading {
  color: var(--white);
  font-family: var(--font-tech);
  font-size: clamp(24px, 4vw, 36px);
  line-height: 1.3;
  margin: 0 0 12px;
  letter-spacing: 1px;
}

.ta-heading span {
  color: var(--cyan);
}

.ta-intro {
  color: var(--muted);
  max-width: 720px;
  font-size: 15px;
  margin-bottom: 30px;
}

.ta-divider {
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--blue), var(--purple), transparent);
  opacity: .45;
  margin: 55px 0;
}

/* =====================================================
   HERO
===================================================== */

.ta-hero {
  position: relative;
  overflow: hidden;
  min-height: 500px;
  padding: 85px 35px 75px;
  margin: 22px 0 65px;
  border: 1px solid var(--line);
  border-radius: 30px;
  background:
    radial-gradient(circle at 78% 32%, rgba(48, 120, 255, .24), transparent 28%),
    radial-gradient(circle at 90% 80%, rgba(151, 75, 255, .17), transparent 30%),
    linear-gradient(135deg, rgba(8, 22, 48, .97), rgba(4, 9, 23, .96));
  box-shadow: var(--shadow);
}

.ta-hero::before {
  content: "";
  position: absolute;
  width: 290px;
  height: 290px;
  right: 8%;
  top: 12%;
  border-radius: 50%;
  border: 1px solid rgba(85, 230, 255, .18);
  box-shadow:
    0 0 50px rgba(37, 140, 255, .15),
    inset 0 0 50px rgba(37, 140, 255, .1);
}

.ta-hero::after {
  content: "";
  position: absolute;
  width: 190px;
  height: 190px;
  right: calc(8% + 50px);
  top: calc(12% + 50px);
  border-radius: 50%;
  background: radial-gradient(circle at 35% 30%, #9beaff, #258cff 35%, #312c91 75%, #10152f);
  box-shadow: 0 0 75px rgba(37, 140, 255, .35);
}

.ta-hero-content {
  position: relative;
  z-index: 2;
  max-width: 650px;
}

.ta-status {
  display: inline-flex;
  align-items: center;
  gap: 9px;
  padding: 7px 13px;
  border: 1px solid rgba(98, 237, 189, .3);
  background: rgba(98, 237, 189, .07);
  color: var(--green);
  border-radius: 30px;
  font-size: 11px;
  letter-spacing: 1.3px;
  text-transform: uppercase;
  font-weight: 700;
}

.ta-status-dot {
  width: 7px;
  height: 7px;
  background: var(--green);
  border-radius: 50%;
  box-shadow: 0 0 12px var(--green);
}

.ta-hero h1 {
  color: var(--white);
  font-family: var(--font-tech);
  font-size: clamp(38px, 8vw, 76px);
  font-weight: 900;
  letter-spacing: 5px;
  line-height: 1.1;
  margin: 25px 0 15px;
  text-shadow: 0 0 35px rgba(37, 140, 255, .25);
}

.ta-hero h1 span {
  background: linear-gradient(90deg, var(--cyan), var(--blue), var(--purple));
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.ta-hero-subtitle {
  color: #d2e5ff;
  font-family: var(--font-tech);
  font-size: clamp(12px, 2vw, 17px);
  letter-spacing: 3px;
  text-transform: uppercase;
  margin-bottom: 22px;
}

.ta-hero-description {
  color: var(--muted);
  font-size: 16px;
  max-width: 560px;
  margin-bottom: 30px;
}

.ta-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.ta-button {
  display: inline-block;
  padding: 12px 20px;
  border-radius: 12px;
  font-size: 13px;
  font-weight: 700;
  letter-spacing: .5px;
  transition: .25s ease;
}

.ta-button-primary {
  color: #03101f;
  background: linear-gradient(100deg, var(--cyan), var(--blue));
  box-shadow: 0 8px 25px rgba(37, 140, 255, .22);
}

.ta-button-primary:hover {
  color: #03101f;
  transform: translateY(-3px);
  box-shadow: 0 12px 30px rgba(37, 140, 255, .35);
}

.ta-button-secondary {
  color: var(--white);
  border: 1px solid rgba(85, 230, 255, .4);
  background: rgba(85, 230, 255, .06);
}

.ta-button-secondary:hover {
  color: var(--cyan);
  border-color: var(--cyan);
  transform: translateY(-3px);
}

/* =====================================================
   QUICK NAVIGATION
===================================================== */

.ta-nav {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 9px;
  margin: 25px 0 65px;
}

.ta-nav a {
  color: #c7d9f2;
  background: rgba(12, 25, 49, .72);
  border: 1px solid var(--line);
  border-radius: 30px;
  padding: 8px 14px;
  font-size: 12px;
  transition: .2s ease;
}

.ta-nav a:hover {
  color: var(--cyan);
  border-color: var(--cyan);
  background: rgba(37, 140, 255, .1);
}

/* =====================================================
   GENERAL CARDS
===================================================== */

.ta-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 17px;
}

.ta-grid-2 {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 17px;
}

.ta-card {
  position: relative;
  min-width: 0;
  padding: 22px;
  overflow: hidden;
  border: 1px solid var(--line);
  border-radius: var(--radius);
  background: linear-gradient(145deg, var(--panel), rgba(6, 14, 30, .9));
  box-shadow: 0 10px 30px rgba(0, 0, 0, .15);
  transition: transform .25s ease, border-color .25s ease, background .25s ease;
}

.ta-card:hover {
  transform: translateY(-5px);
  border-color: rgba(85, 230, 255, .5);
  background: linear-gradient(145deg, rgba(17, 38, 72, .95), rgba(7, 16, 34, .95));
}

.ta-card h3,
.ta-card h4 {
  color: var(--white);
  margin-top: 0;
}

.ta-card h3 {
  font-size: 18px;
  margin-bottom: 9px;
}

.ta-card h4 {
  font-size: 15px;
  margin-bottom: 8px;
}

.ta-card p {
  color: var(--muted);
  font-size: 13px;
  margin-bottom: 0;
}

.ta-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 43px;
  height: 43px;
  margin-bottom: 15px;
  border-radius: 13px;
  background: rgba(37, 140, 255, .12);
  border: 1px solid rgba(85, 230, 255, .2);
  font-size: 21px;
}

.ta-card-blue { border-top: 2px solid var(--blue); }
.ta-card-cyan { border-top: 2px solid var(--cyan); }
.ta-card-purple { border-top: 2px solid var(--purple); }
.ta-card-red { border-top: 2px solid var(--red); }
.ta-card-gold { border-top: 2px solid var(--gold); }
.ta-card-green { border-top: 2px solid var(--green); }

.ta-tag {
  display: inline-block;
  padding: 4px 9px;
  margin: 10px 5px 0 0;
  border-radius: 20px;
  color: #b8eaff;
  background: rgba(37, 140, 255, .1);
  border: 1px solid rgba(85, 230, 255, .15);
  font-size: 10px;
}

/* =====================================================
   PROFILE
===================================================== */

.ta-profile {
  display: grid;
  grid-template-columns: .9fr 1.5fr;
  gap: 20px;
}

.ta-profile-main {
  padding: 28px;
  border-radius: var(--radius);
  border: 1px solid rgba(85, 230, 255, .25);
  background:
    radial-gradient(circle at 85% 10%, rgba(37, 140, 255, .18), transparent 40%),
    var(--panel);
}

.ta-profile-symbol {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 75px;
  height: 75px;
  margin-bottom: 20px;
  border-radius: 22px;
  color: var(--cyan);
  font-family: var(--font-tech);
  font-size: 25px;
  background: linear-gradient(135deg, rgba(37, 140, 255, .2), rgba(161, 107, 255, .2));
  border: 1px solid rgba(85, 230, 255, .35);
}

.ta-profile-main h3 {
  font-family: var(--font-tech);
  color: var(--white);
  font-size: 20px;
}

.ta-profile-main p,
.ta-profile-info p {
  color: var(--muted);
  font-size: 13px;
}

.ta-info-list {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
}

.ta-info-item {
  padding: 17px;
  border-radius: 15px;
  border: 1px solid var(--line);
  background: rgba(9, 21, 42, .75);
}

.ta-info-item span {
  display: block;
  color: var(--muted);
  font-size: 10px;
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-bottom: 5px;
}

.ta-info-item strong {
  color: var(--white);
  font-size: 14px;
}

/* =====================================================
   GOALS AND SKILLS
===================================================== */

.ta-goal {
  display: flex;
  gap: 13px;
  align-items: flex-start;
  padding: 14px 0;
  border-bottom: 1px solid rgba(103, 177, 255, .12);
}

.ta-goal:last-child {
  border-bottom: 0;
}

.ta-goal-number {
  flex: 0 0 30px;
  height: 30px;
  display: flex;
  justify-content: center;
  align-items: center;
  border-radius: 9px;
  color: var(--cyan);
  background: rgba(37, 140, 255, .13);
  font-family: var(--font-tech);
  font-size: 11px;
}

.ta-goal strong {
  display: block;
  color: var(--white);
  font-size: 14px;
}

.ta-goal p {
  margin: 3px 0 0;
  font-size: 12px;
}

.ta-skill {
  margin: 17px 0;
}

.ta-skill-top {
  display: flex;
  justify-content: space-between;
  gap: 10px;
  color: #dbeaff;
  font-size: 12px;
  margin-bottom: 7px;
}

.ta-skill-track {
  height: 7px;
  border-radius: 20px;
  background: rgba(154, 172, 200, .13);
  overflow: hidden;
}

.ta-skill-fill {
  height: 100%;
  width: var(--skill-width);
  border-radius: inherit;
  background: linear-gradient(90deg, var(--blue), var(--cyan));
}

/* =====================================================
   ROADMAP
===================================================== */

.ta-timeline {
  position: relative;
  margin-left: 10px;
  padding-left: 30px;
  border-left: 1px solid rgba(85, 230, 255, .35);
}

.ta-timeline-item {
  position: relative;
  margin: 0 0 23px;
  padding: 19px 21px;
  border: 1px solid var(--line);
  border-radius: 16px;
  background: rgba(9, 21, 42, .76);
}

.ta-timeline-item:last-child {
  margin-bottom: 0;
}

.ta-timeline-item::before {
  content: "";
  position: absolute;
  left: -37px;
  top: 23px;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: var(--cyan);
  border: 3px solid var(--bg);
  box-shadow: 0 0 15px rgba(85, 230, 255, .55);
}

.ta-timeline-item span {
  color: var(--cyan);
  font-family: var(--font-tech);
  font-size: 10px;
  letter-spacing: 1px;
}

.ta-timeline-item h3 {
  color: var(--white);
  font-size: 16px;
  margin: 5px 0;
}

.ta-timeline-item p {
  color: var(--muted);
  font-size: 13px;
  margin: 0;
}

/* =====================================================
   SCIENCE UNIVERSE
===================================================== */

.ta-science-card {
  min-height: 190px;
}

.ta-science-card .ta-card-link {
  display: inline-block;
  color: var(--cyan);
  font-size: 12px;
  font-weight: 700;
  margin-top: 14px;
}

.ta-science-card .ta-card-link:hover {
  color: var(--white);
}

/* =====================================================
   EXPANDABLE DETAILS
===================================================== */

.ta-details {
  border: 1px solid var(--line);
  border-radius: 16px;
  background: rgba(9, 21, 42, .75);
  margin: 12px 0;
  overflow: hidden;
}

.ta-details summary {
  cursor: pointer;
  list-style: none;
  padding: 17px 20px;
  color: var(--white);
  font-weight: 700;
  font-size: 14px;
}

.ta-details summary::-webkit-details-marker {
  display: none;
}

.ta-details summary::after {
  content: "+";
  float: right;
  color: var(--cyan);
  font-size: 20px;
  line-height: 1;
}

.ta-details[open] summary::after {
  content: "−";
}

.ta-details[open] summary {
  color: var(--cyan);
  border-bottom: 1px solid var(--line);
}

.ta-details-content {
  padding: 17px 20px;
  color: var(--muted);
  font-size: 13px;
}

.ta-details-content h4 {
  color: var(--white);
  margin: 10px 0 5px;
}

.ta-details-content p:last-child {
  margin-bottom: 0;
}

/* =====================================================
   FEATURE STRIP AND STATS
===================================================== */

.ta-stat-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 13px;
}

.ta-stat {
  text-align: center;
  padding: 22px 12px;
  border: 1px solid var(--line);
  border-radius: 17px;
  background: rgba(10, 24, 48, .78);
}

.ta-stat strong {
  display: block;
  color: var(--cyan);
  font-family: var(--font-tech);
  font-size: 23px;
}

.ta-stat span {
  color: var(--muted);
  font-size: 11px;
}

/* =====================================================
   JOURNAL AND PROJECTS
===================================================== */

.ta-project-label {
  display: inline-block;
  color: var(--purple);
  font-size: 10px;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  font-weight: 700;
  margin-bottom: 9px;
}

.ta-project-card {
  display: flex;
  flex-direction: column;
  min-height: 210px;
}

.ta-project-card .ta-project-bottom {
  margin-top: auto;
  padding-top: 17px;
}

.ta-text-link {
  display: inline-block;
  color: var(--cyan);
  font-size: 12px;
  font-weight: 700;
  margin-top: 12px;
}

/* =====================================================
   CONTACT
===================================================== */

.ta-contact {
  padding: 35px;
  border: 1px solid rgba(85, 230, 255, .25);
  border-radius: 25px;
  background:
    radial-gradient(circle at 90% 20%, rgba(161, 107, 255, .17), transparent 35%),
    linear-gradient(135deg, rgba(9, 27, 55, .95), rgba(5, 12, 27, .95));
}

.ta-contact h3 {
  color: var(--white);
  font-family: var(--font-tech);
  font-size: 23px;
}

.ta-contact p {
  color: var(--muted);
  font-size: 14px;
}

.ta-contact-note {
  padding: 13px 15px;
  margin-top: 20px;
  border-radius: 12px;
  background: rgba(255, 212, 119, .07);
  border: 1px solid rgba(255, 212, 119, .2);
  color: #e8d5a6;
  font-size: 12px;
}

/* =====================================================
   FOOTER
===================================================== */

.ta-footer {
  text-align: center;
  padding: 35px 15px 20px;
  margin-top: 80px;
  border-top: 1px solid var(--line);
}

.ta-footer-logo {
  color: var(--white);
  font-family: var(--font-tech);
  font-size: 21px;
  letter-spacing: 4px;
}

.ta-footer-logo span {
  color: var(--cyan);
}

.ta-footer p {
  color: var(--muted);
  font-size: 12px;
  margin: 9px 0;
}

.ta-footer-links {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 17px;
  margin: 17px 0;
  font-size: 12px;
}

/* =====================================================
   RESPONSIVE DESIGN
===================================================== */

@media (max-width: 850px) {
  .ta-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .ta-hero::before {
    right: -80px;
    opacity: .6;
  }

  .ta-hero::after {
    right: -30px;
    opacity: .65;
  }

  .ta-profile {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 600px) {
  .ta-section {
    margin: 65px 0;
  }

  .ta-hero {
    min-height: 0;
    padding: 55px 22px;
    border-radius: 22px;
  }

  .ta-hero::before {
    width: 190px;
    height: 190px;
    right: -100px;
    top: 20px;
  }

  .ta-hero::after {
    width: 125px;
    height: 125px;
    right: -65px;
    top: 52px;
  }

  .ta-hero-content {
    max-width: 100%;
  }

  .ta-hero h1 {
    letter-spacing: 2px;
  }

  .ta-hero-subtitle {
    letter-spacing: 1.5px;
  }

  .ta-grid,
  .ta-grid-2 {
    grid-template-columns: 1fr;
  }

  .ta-info-list {
    grid-template-columns: 1fr 1fr;
  }

  .ta-stat-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .ta-contact {
    padding: 24px 19px;
  }

  .ta-nav {
    justify-content: flex-start;
  }

  .ta-card {
    padding: 19px;
  }
}

@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }

  .ta-card,
  .ta-button,
  .ta-nav a {
    transition: none;
  }
}
</style>

<div id="time-aura">
<div class="ta-container">

<!-- ==================================================
     01. HERO
================================================== -->

<section class="ta-hero">
  <div class="ta-hero-content">
    <div class="ta-status">
      <span class="ta-status-dot"></span>
      Exploring • Learning • Creating
    </div>

    <h1>TIME <span>AURA</span></h1>

    <div class="ta-hero-subtitle">
      Beyond the limits of time
    </div>

    <p class="ta-hero-description">
      Welcome to my digital universe — a place where science,
      time, space, technology and curiosity come together.
      Explore fascinating concepts, discover new ideas and
      follow my journey of learning and creation.
    </p>

    <div class="ta-actions">
      <a class="ta-button ta-button-primary" href="#universe">
        Explore the Universe ↗
      </a>
      <a class="ta-button ta-button-secondary" href="#about">
        Discover My Journey
      </a>
    </div>
  </div>
</section>

<!-- ==================================================
     02. QUICK NAVIGATION
================================================== -->

<nav class="ta-nav" aria-label="Main navigation">
  <a href="#about">About Me</a>
  <a href="#goals">My Goals</a>
  <a href="#roadmap">Roadmap</a>
  <a href="#universe">Science Universe</a>
  <a href="#theories">Ideas & Theories</a>
  <a href="#technology">Technology</a>
  <a href="#projects">Projects</a>
  <a href="#journal">Learning Journal</a>
  <a href="#contact">Contact</a>
</nav>

<!-- ==================================================
     03. INTRODUCTION
================================================== -->

<section class="ta-section" id="about">
  <div class="ta-kicker">01 / The person behind the universe</div>
  <h2 class="ta-heading">About <span>Me</span></h2>
  <p class="ta-intro">
    A student, a curious learner and an explorer of scientific ideas.
    This website represents my interests, ambitions, experiments and
    the knowledge I discover along the way.
  </p>

  <div class="ta-profile">
    <div class="ta-profile-main">
      <div class="ta-profile-symbol">TA</div>
      <h3>The Explorer</h3>
      <p>
        I am currently a Class 10 student with a strong interest in
        science, physics, space and technology. I enjoy understanding
        how the universe works and learning how technology can turn
        ideas into reality.
      </p>
      <span class="ta-tag">Science Enthusiast</span>
      <span class="ta-tag">Future Scientist</span>
      <span class="ta-tag">Python Learner</span>
    </div>

    <div class="ta-profile-info">
      <div class="ta-info-list">
        <div class="ta-info-item">
          <span>Current Class</span>
          <strong>Class 10</strong>
        </div>
        <div class="ta-info-item">
          <span>Board</span>
          <strong>CBSE</strong>
        </div>
        <div class="ta-info-item">
          <span>Learning</span>
          <strong>Python Programming</strong>
        </div>
        <div class="ta-info-item">
          <span>Main Interest</span>
          <strong>Physics & Space</strong>
        </div>
        <div class="ta-info-item">
          <span>Career Ambition</span>
          <strong>Become a Scientist</strong>
        </div>
        <div class="ta-info-item">
          <span>Future Vision</span>
          <strong>International Opportunities</strong>
        </div>
      </div>
    </div>
  </div>
</section>

<div class="ta-divider"></div>

<!-- ==================================================
     04. MY GOALS
================================================== -->

<section class="ta-section" id="goals">
  <div class="ta-kicker">02 / Direction and ambition</div>
  <h2 class="ta-heading">My <span>Goals</span></h2>
  <p class="ta-intro">
    Big ambitions are built through consistent learning, curiosity,
    patience and practical experience.
  </p>

  <div class="ta-grid">
    <article class="ta-card ta-card-blue">
      <div class="ta-icon">🐍</div>
      <h3>Learn Python</h3>
      <p>
        Develop programming fundamentals, logical thinking and the
        ability to build useful applications and projects.
      </p>
    </article>

    <article class="ta-card ta-card-cyan">
      <div class="ta-icon">🔬</div>
      <h3>Become a Scientist</h3>
      <p>
        Build a strong foundation in science and explore research,
        experiments and unanswered questions.
      </p>
    </article>

    <article class="ta-card ta-card-purple">
      <div class="ta-icon">🌌</div>
      <h3>Understand the Universe</h3>
      <p>
        Explore physics, astronomy, relativity, black holes,
        quantum physics and the mysteries of space.
      </p>
    </article>

    <article class="ta-card ta-card-red">
      <div class="ta-icon">🌍</div>
      <h3>International Future</h3>
      <p>
        Explore higher education, scientific opportunities and
        the possibility of eventually settling abroad.
      </p>
    </article>

    <article class="ta-card ta-card-gold">
      <div class="ta-icon">💡</div>
      <h3>Create New Ideas</h3>
      <p>
        Develop original questions, document thoughts and learn
        to evaluate ideas using scientific reasoning.
      </p>
    </article>

    <article class="ta-card ta-card-green">
      <div class="ta-icon">🚀</div>
      <h3>Build Real Projects</h3>
      <p>
        Turn knowledge into practical work through programming,
        experiments, research and creative projects.
      </p>
    </article>
  </div>
</section>

<!-- ==================================================
     05. ACADEMIC PROFILE
================================================== -->

<section class="ta-section" id="academics">
  <div class="ta-kicker">03 / Learning foundation</div>
  <h2 class="ta-heading">Academic <span>Profile</span></h2>
  <p class="ta-intro">
    A strong academic foundation is an important step towards
    scientific research and advanced learning.
  </p>

  <div class="ta-grid-2">
    <div class="ta-card ta-card-blue">
      <div class="ta-icon">📘</div>
      <h3>Current Education</h3>
      <p>
        Class 10 — Central Board of Secondary Education (CBSE).
        Focused on strengthening concepts, improving problem-solving
        and preparing for future academic opportunities.
      </p>
    </div>

    <div class="ta-card ta-card-purple">
      <div class="ta-icon">🧠</div>
      <h3>Core Subjects</h3>
      <p>
        Mathematics and Science are important foundations for my
        interests in physics, programming, astronomy and scientific
        research.
      </p>
    </div>
  </div>

  <div class="ta-grid" style="margin-top:17px;">
    <div class="ta-card">
      <h3>Mathematics</h3>
      <p>Logical reasoning, calculations, patterns and problem-solving.</p>
    </div>
    <div class="ta-card">
      <h3>Physics</h3>
      <p>Motion, energy, light, electricity, space and the laws of nature.</p>
    </div>
    <div class="ta-card">
      <h3>Computer Science</h3>
      <p>Programming, algorithms, computational thinking and technology.</p>
    </div>
  </div>

  <details class="ta-details">
    <summary>Academic results and examination record</summary>
    <div class="ta-details-content">
      <p>
        This section is reserved for my actual examination results,
        academic milestones and important achievements.
      </p>
      <p>
        I will update it with verified information as I progress.
        No marks or rankings are displayed until they are confirmed.
      </p>
    </div>
  </details>
</section>

<!-- ==================================================
     06. MY SKILLS
================================================== -->

<section class="ta-section" id="skills">
  <div class="ta-kicker">04 / Knowledge in progress</div>
  <h2 class="ta-heading">Skills & <span>Learning</span></h2>
  <p class="ta-intro">
    These are learning areas I am developing. The bars represent
    areas of focus, not measured skill levels.
  </p>

  <div class="ta-card">
    <div class="ta-skill">
      <div class="ta-skill-top">
        <strong>Python Programming</strong>
        <span>Learning</span>
      </div>
      <div class="ta-skill-track">
        <div class="ta-skill-fill" style="--skill-width:35%;"></div>
      </div>
    </div>

    <div class="ta-skill">
      <div class="ta-skill-top">
        <strong>Scientific Knowledge</strong>
        <span>Developing</span>
      </div>
      <div class="ta-skill-track">
        <div class="ta-skill-fill" style="--skill-width:45%;"></div>
      </div>
    </div>

    <div class="ta-skill">
      <div class="ta-skill-top">
        <strong>Mathematical Reasoning</strong>
        <span>Developing</span>
      </div>
      <div class="ta-skill-track">
        <div class="ta-skill-fill" style="--skill-width:40%;"></div>
      </div>
    </div>

    <div class="ta-skill">
      <div class="ta-skill-top">
        <strong>Web Development</strong>
        <span>Exploring</span>
      </div>
      <div class="ta-skill-track">
        <div class="ta-skill-fill" style="--skill-width:25%;"></div>
      </div>
    </div>

    <div class="ta-skill">
      <div class="ta-skill-top">
        <strong>Research and Critical Thinking</strong>
        <span>Developing</span>
      </div>
      <div class="ta-skill-track">
        <div class="ta-skill-fill" style="--skill-width:35%;"></div>
      </div>
    </div>
  </div>
</section>

<!-- ==================================================
     07. FUTURE ROADMAP
================================================== -->

<section class="ta-section" id="roadmap">
  <div class="ta-kicker">05 / The journey ahead</div>
  <h2 class="ta-heading">My Future <span>Roadmap</span></h2>
  <p class="ta-intro">
    A flexible roadmap showing the direction I want to follow.
    The journey may evolve as I discover new interests and opportunities.
  </p>

  <div class="ta-timeline">
    <div class="ta-timeline-item">
      <span>STAGE 01 — PRESENT</span>
      <h3>Class 10: Build the Foundation</h3>
      <p>
        Strengthen Mathematics and Science, develop disciplined
        learning habits and prepare for the next academic stage.
      </p>
    </div>

    <div class="ta-timeline-item">
      <span>STAGE 02 — PROGRAMMING</span>
      <h3>Learn Python and Computer Science</h3>
      <p>
        Understand variables, conditions, loops, functions,
        data structures and practical programming projects.
      </p>
    </div>

    <div class="ta-timeline-item">
      <span>STAGE 03 — HIGHER EDUCATION</span>
      <h3>Explore Advanced Scientific Subjects</h3>
      <p>
        Study relevant subjects in greater depth and explore
        educational pathways connected with science and technology.
      </p>
    </div>

    <div class="ta-timeline-item">
      <span>STAGE 04 — RESEARCH</span>
      <h3>Develop Research Experience</h3>
      <p>
        Learn scientific methods, ask meaningful questions,
        conduct suitable projects and understand research work.
      </p>
    </div>

    <div class="ta-timeline-item">
      <span>STAGE 05 — INTERNATIONAL FUTURE</span>
      <h3>Explore Opportunities Abroad</h3>
      <p>
        Research international universities, scholarships,
        scientific careers and long-term opportunities abroad.
      </p>
    </div>
  </div>
</section>

<div class="ta-divider"></div>


<!-- TIME AURA ARTICLE LIBRARY -->

<section class="ta-section" id="articles">
  <div class="ta-kicker">07 / Explore my writings</div>
  <h2 class="ta-heading">The <span>TIME AURA</span> Archives</h2>

  <p class="ta-intro">
    Explore my articles, scientific explanations, research notes
    and thoughts about time, space, physics and technology.
  </p>

  <div class="ta-grid">

    <article class="ta-card ta-card-cyan">
      <div class="ta-icon">⏳</div>
      <h3>Time & Realities</h3>
      <p>
        Exploring the concept of time, different dimensions
        and the mysteries of reality.
      </p>
      <a class="ta-card-link" href="{{ '/time-realities/' | relative_url }}">
        Read Article →
      </a>
    </article>

    <article class="ta-card ta-card-purple">
      <div class="ta-icon">🌌</div>
      <h3>Space & The Universe</h3>
      <p>
        Discover fascinating concepts about galaxies,
        stars, black holes and the universe.
      </p>
      <a class="ta-card-link" href="{{ '/categories/space/' | relative_url }}">
        Explore Articles →
      </a>
    </article>

    <article class="ta-card ta-card-blue">
      <div class="ta-icon">⚛️</div>
      <h3>Physics & Relativity</h3>
      <p>
        Learn about spacetime, gravity, relativity
        and the fundamental laws of nature.
      </p>
      <a class="ta-card-link" href="{{ '/categories/physics/' | relative_url }}">
        Explore Articles →
      </a>
    </article>

  </div>

  <div style="text-align:center; margin-top:25px;">
    <a class="ta-button ta-button-primary"
       href="{{ '/blog/' | relative_url }}">
      View All Articles →
    </a>
  </div>
</section>

<!-- ==================================================
     08. TIME AURA UNIVERSE
================================================== -->

<section class="ta-section" id="universe">
  <div class="ta-kicker">06 / Explore the unknown</div>
  <h2 class="ta-heading">The Science <span>Universe</span></h2>
  <p class="ta-intro">
    Enter different areas of science and explore concepts that
    challenge our understanding of reality.
  </p>

  <div class="ta-grid">
    <article class="ta-card ta-card-cyan ta-science-card">
      <div class="ta-icon">⏳</div>
      <h3>Time & Relativity</h3>
      <p>
        Why does time pass differently for observers moving at
        different speeds or experiencing different gravitational fields?
      </p>
      <a class="ta-card-link" href="#time-relativity">Explore topic ↓</a>
    </article>

    <article class="ta-card ta-card-purple ta-science-card">
      <div class="ta-icon">🌀</div>
      <h3>Time Loops</h3>
      <p>
        Explore the idea of repeating timelines, causality,
        paradoxes and the relationship between time and physics.
      </p>
      <a class="ta-card-link" href="#time-loops">Explore topic ↓</a>
    </article>

    <article class="ta-card ta-card-blue ta-science-card">
      <div class="ta-icon">🌑</div>
      <h3>Black Holes</h3>
      <p>
        Discover extreme gravity, event horizons, spacetime
        curvature and what makes black holes fascinating.
      </p>
      <a class="ta-card-link" href="#black-holes">Explore topic ↓</a>
    </article>

    <article class="ta-card ta-card-red ta-science-card">
      <div class="ta-icon">🕳️</div>
      <h3>Wormholes</h3>
      <p>
        Investigate hypothetical shortcuts through spacetime
        and the scientific challenges behind these ideas.
      </p>
      <a class="ta-card-link" href="#wormholes">Explore topic ↓</a>
    </article>

    <article class="ta-card ta-card-gold ta-science-card">
      <div class="ta-icon">⚛️</div>
      <h3>Quantum Physics</h3>
      <p>
        Explore particles, uncertainty, quantum states and
        the surprising rules of the microscopic world.
      </p>
      <a class="ta-card-link" href="#quantum">Explore topic ↓</a>
    </article>

    <article class="ta-card ta-card-green ta-science-card">
      <div class="ta-icon">🚀</div>
      <h3>Space Exploration</h3>
      <p>
        Discover planets, stars, galaxies, telescopes,
        space missions and humanity's exploration of space.
      </p>
      <a class="ta-card-link" href="#space">Explore topic ↓</a>
    </article>
  </div>
</section>

<!-- TIME AURA ARTICLE LIBRARY -->

<section class="ta-section" id="articles">
  <div class="ta-kicker">07 / Explore my writings</div>
  <h2 class="ta-heading">The <span>TIME AURA</span> Archives</h2>

  <p class="ta-intro">
    Explore my articles, scientific explanations, research notes
    and thoughts about time, space, physics and technology.
  </p>

  <div class="ta-grid">

    <article class="ta-card ta-card-cyan">
      <div class="ta-icon">⏳</div>
      <h3>Time & Realities</h3>
      <p>
        Exploring the concept of time, different dimensions
        and the mysteries of reality.
      </p>
      <a class="ta-card-link" href="{{ '/time-realities/' | relative_url }}">
        Read Article →
      </a>
    </article>

    <article class="ta-card ta-card-purple">
      <div class="ta-icon">🌌</div>
      <h3>Space & The Universe</h3>
      <p>
        Discover fascinating concepts about galaxies,
        stars, black holes and the universe.
      </p>
      <a class="ta-card-link" href="{{ '/categories/space/' | relative_url }}">
        Explore Articles →
      </a>
    </article>

    <article class="ta-card ta-card-blue">
      <div class="ta-icon">⚛️</div>
      <h3>Physics & Relativity</h3>
      <p>
        Learn about spacetime, gravity, relativity
        and the fundamental laws of nature.
      </p>
      <a class="ta-card-link" href="{{ '/categories/physics/' | relative_url }}">
        Explore Articles →
      </a>
    </article>

  </div>

  <div style="text-align:center; margin-top:25px;">
    <a class="ta-button ta-button-primary"
       href="{{ '/blog/' | relative_url }}">
      View All Articles →
    </a>
  </div>
</section>

<!-- ==================================================
     09. SCIENCE TOPIC NOTES
================================================== -->

<section class="ta-section" id="science-notes">
  <div class="ta-kicker">07 / The knowledge archive</div>
  <h2 class="ta-heading">Explore the <span>Concepts</span></h2>
  <p class="ta-intro">
    Short introductions to some of the fascinating subjects
    that I want to study and understand in greater depth.
  </p>

  <details class="ta-details" id="time-relativity">
    <summary>⏳ Time and Einstein's Relativity</summary>
    <div class="ta-details-content">
      <h4>What is the central idea?</h4>
      <p>
        Einstein's theories of relativity changed our understanding
        of space and time. Time is not measured identically by every
        observer in every situation.
      </p>
      <h4>Two important effects</h4>
      <p>
        Special relativity describes time dilation associated with
        relative motion. General relativity explains how gravity
        is connected with the curvature of spacetime.
      </p>
      <p><strong>My exploration:</strong> Time dilation, spacetime,
        light speed and the geometry of the universe.</p>
    </div>
  </details>

  <details class="ta-details" id="time-loops">
    <summary>🌀 Time Loops and Causality</summary>
    <div class="ta-details-content">
      <h4>What is a time loop?</h4>
      <p>
        A time loop is an idea in which events or a timeline
        appear to repeat. It is common in fiction, while some
        mathematical solutions in relativity raise questions
        about unusual causal structures.
      </p>
      <h4>Important question</h4>
      <p>
        How do cause and effect work if a hypothetical spacetime
        path returns to an earlier event?
      </p>
      <p><strong>My exploration:</strong> Causality, paradoxes
        and scientific limits of time travel ideas.</p>
    </div>
  </details>

  <details class="ta-details" id="black-holes">
    <summary>🌑 Black Holes and Event Horizons</summary>
    <div class="ta-details-content">
      <h4>What is a black hole?</h4>
      <p>
        A black hole is a region of spacetime where gravity is
        so strong that, beyond its event horizon, nothing can
        escape to distant observers — not even light.
      </p>
      <h4>Why are they important?</h4>
      <p>
        Black holes help scientists investigate gravity,
        extreme matter, galaxies and the behaviour of spacetime.
      </p>
      <p><strong>My exploration:</strong> Event horizons,
        accretion disks, gravitational waves and singularities.</p>
    </div>
  </details>

  <details class="ta-details" id="wormholes">
    <summary>🕳️ Wormholes and Spacetime Shortcuts</summary>
    <div class="ta-details-content">
      <h4>What is a wormhole?</h4>
      <p>
        A wormhole is a hypothetical structure that could connect
        distant regions of spacetime. It appears in some theoretical
        discussions of general relativity.
      </p>
      <h4>What does science say?</h4>
      <p>
        No traversable wormhole has been observed. Their possible
        existence and stability remain open theoretical questions.
      </p>
      <p><strong>My exploration:</strong> Spacetime geometry,
        theoretical models and the difference between science
        and science fiction.</p>
    </div>
  </details>

  <details class="ta-details" id="quantum">
    <summary>⚛️ Quantum Physics and the Microscopic World</summary>
    <div class="ta-details-content">
      <h4>What is quantum physics?</h4>
      <p>
        Quantum physics is the framework used to understand
        matter and energy at very small scales, including atoms,
        electrons and photons.
      </p>
      <h4>Key ideas</h4>
      <p>
        Quantum states, superposition, uncertainty,
        measurement and entanglement are central concepts.
      </p>
      <p><strong>My exploration:</strong> How quantum theory
        differs from everyday classical intuition.</p>
    </div>
  </details>

  <details class="ta-details" id="space">
    <summary>🚀 Space, Stars and Galaxies</summary>
    <div class="ta-details-content">
      <h4>The universe at large scales</h4>
      <p>
        The universe contains stars, planets, nebulae, galaxies
        and enormous structures. Astronomy uses observations
        and physics to investigate how they form and evolve.
      </p>
      <h4>Questions to explore</h4>
      <p>
        How do stars form? How do galaxies evolve? What can
        telescopes reveal about the early universe?
      </p>
      <p><strong>My exploration:</strong> Cosmology, exoplanets,
        stellar evolution and space missions.</p>
    </div>
  </details>
</section>

<!-- ==================================================
     10. MY THEORIES AND IDEAS
================================================== -->

<section class="ta-section" id="theories">
  <div class="ta-kicker">08 / Think beyond the obvious</div>
  <h2 class="ta-heading">My Ideas & <span>Theories</span></h2>
  <p class="ta-intro">
    A space for questions, hypotheses, thought experiments
    and original ideas. Every idea here should be examined
    critically and distinguished from established science.
  </p>

  <div class="ta-grid-2">
    <article class="ta-card ta-card-purple">
      <div class="ta-icon">💭</div>
      <h3>Time and Reality</h3>
      <p>
        Exploring how time is understood in physics, how observers
        measure it and why our everyday experience may not tell
        the whole story.
      </p>
      <span class="ta-tag">Concept exploration</span>
      <span class="ta-tag">Relativity</span>
    </article>

    <article class="ta-card ta-card-blue">
      <div class="ta-icon">🌌</div>
      <h3>Dimensions of Space</h3>
      <p>
        Understanding dimensions through geometry, physics
        and mathematical models of the universe.
      </p>
      <span class="ta-tag">Geometry</span>
      <span class="ta-tag">Spacetime</span>
    </article>

    <article class="ta-card ta-card-cyan">
      <div class="ta-icon">🔭</div>
      <h3>Questions About the Universe</h3>
      <p>
        Collecting questions about cosmic evolution, gravity,
        dark matter, dark energy and the limits of observation.
      </p>
      <span class="ta-tag">Astronomy</span>
      <span class="ta-tag">Research questions</span>
    </article>

    <article class="ta-card ta-card-gold">
      <div class="ta-icon">🧩</div>
      <h3>Thought Experiments</h3>
      <p>
        Using carefully constructed hypothetical situations
        to examine scientific principles and logical consequences.
      </p>
      <span class="ta-tag">Critical thinking</span>
      <span class="ta-tag">Physics</span>
    </article>
  </div>

  <details class="ta-details">
    <summary>How I will document an original idea</summary>
    <div class="ta-details-content">
      <p><strong>1. The question:</strong> What am I trying to understand?</p>
      <p><strong>2. Existing science:</strong> What do reliable scientific sources already explain?</p>
      <p><strong>3. My hypothesis:</strong> What is my proposed explanation?</p>
      <p><strong>4. Evidence:</strong> What observations or mathematics could support or challenge it?</p>
      <p><strong>5. Conclusion:</strong> What did I learn, and what remains uncertain?</p>
    </div>
  </details>
</section>

<!-- ==================================================
     11. TECHNOLOGY AND PROGRAMMING
================================================== -->

<section class="ta-section" id="technology">
  <div class="ta-kicker">09 / Build with technology</div>
  <h2 class="ta-heading">Technology & <span>Development</span></h2>
  <p class="ta-intro">
    Technology is another way to explore ideas, solve problems
    and build useful things.
  </p>

  <div class="ta-grid">
    <article class="ta-card ta-card-blue">
      <div class="ta-icon">🐍</div>
      <h3>Python</h3>
      <p>
        Learning the foundations of programming and gradually
        moving towards practical applications.
      </p>
      <span class="ta-tag">Programming</span>
      <span class="ta-tag">Logic</span>
    </article>

    <article class="ta-card ta-card-purple">
      <div class="ta-icon">🌐</div>
      <h3>Web Development</h3>
      <p>
        Exploring HTML, CSS, website structure, responsive
        design and how the web works.
      </p>
      <span class="ta-tag">HTML</span>
      <span class="ta-tag">CSS</span>
    </article>

    <article class="ta-card ta-card-cyan">
      <div class="ta-icon">🤖</div>
      <h3>Artificial Intelligence</h3>
      <p>
        Understanding AI, machine learning, automation
        and the ways intelligent systems are developed.
      </p>
      <span class="ta-tag">AI</span>
      <span class="ta-tag">Technology</span>
    </article>

    <article class="ta-card ta-card-green">
      <div class="ta-icon">🧮</div>
      <h3>Scientific Computing</h3>
      <p>
        Exploring how programming and mathematics can help
        model, calculate and visualize scientific problems.
      </p>
      <span class="ta-tag">Mathematics</span>
      <span class="ta-tag">Simulation</span>
    </article>

    <article class="ta-card ta-card-red">
      <div class="ta-icon">🛠️</div>
      <h3>Problem Solving</h3>
      <p>
        Practising algorithms, logical reasoning,
        debugging and breaking complex tasks into steps.
      </p>
      <span class="ta-tag">Algorithms</span>
      <span class="ta-tag">Logic</span>
    </article>

    <article class="ta-card ta-card-gold">
      <div class="ta-icon">📂</div>
      <h3>Git and GitHub</h3>
      <p>
        Learning version control, project organisation
        and how to publish and maintain development work.
      </p>
      <span class="ta-tag">Git</span>
      <span class="ta-tag">GitHub</span>
    </article>
  </div>

  <details class="ta-details">
    <summary>My Python learning path</summary>
    <div class="ta-details-content">
      <p>01 — Variables, data types and input/output.</p>
      <p>02 — Conditions and decision-making.</p>
      <p>03 — Loops and repeated operations.</p>
      <p>04 — Functions and reusable code.</p>
      <p>05 — Lists, dictionaries, tuples and sets.</p>
      <p>06 — Files, modules and error handling.</p>
      <p>07 — Small projects and practical applications.</p>
      <p>08 — Explore web development and scientific computing.</p>
    </div>
  </details>
</section>

<!-- ==================================================
     12. PROJECTS
================================================== -->

<section class="ta-section" id="projects">
  <div class="ta-kicker">10 / Ideas turned into reality</div>
  <h2 class="ta-heading">Projects & <span>Experiments</span></h2>
  <p class="ta-intro">
    A growing collection of things I create, develop,
    investigate and improve.
  </p>

  <div class="ta-grid">
    <article class="ta-card ta-card-blue ta-project-card">
      <div class="ta-project-label">Website • Ongoing</div>
      <h3>TIME AURA</h3>
      <p>
        This website — a personal digital universe for science,
        ideas, programming and my learning journey.
      </p>
      <div class="ta-project-bottom">
        <span class="ta-tag">Jekyll</span>
        <span class="ta-tag">GitHub Pages</span>
      </div>
    </article>

    <article class="ta-card ta-card-purple ta-project-card">
      <div class="ta-project-label">Programming • Planned</div>
      <h3>Python Projects</h3>
      <p>
        A collection of small Python programs to practise
        coding, logic and problem-solving.
      </p>
      <div class="ta-project-bottom">
        <span class="ta-tag">Python</span>
        <span class="ta-tag">Learning</span>
      </div>
    </article>

    <article class="ta-card ta-card-cyan ta-project-card">
      <div class="ta-project-label">Science • Planned</div>
      <h3>Physics Explorations</h3>
      <p>
        Concept notes, mathematical explorations and suitable
        science demonstrations.
      </p>
      <div class="ta-project-bottom">
        <span class="ta-tag">Physics</span>
        <span class="ta-tag">Research</span>
      </div>
    </article>
  </div>

  <details class="ta-details">
    <summary>How I will add a new project</summary>
    <div class="ta-details-content">
      <p><strong>Project name:</strong> Give the project a clear title.</p>
      <p><strong>Purpose:</strong> Explain the problem or idea.</p>
      <p><strong>Tools:</strong> Mention the languages or materials used.</p>
      <p><strong>Progress:</strong> Describe what is completed and what is next.</p>
      <p><strong>Result:</strong> Add a screenshot, demonstration or project link when available.</p>
    </div>
  </details>
</section>

<!-- ==================================================
     13. ACHIEVEMENTS
================================================== -->

<section class="ta-section" id="achievements">
  <div class="ta-kicker">11 / Milestones along the way</div>
  <h2 class="ta-heading">Achievements & <span>Milestones</span></h2>
  <p class="ta-intro">
    A place to record genuine achievements, competitions,
    completed projects and important learning milestones.
  </p>

  <div class="ta-grid-2">
    <div class="ta-card ta-card-gold">
      <div class="ta-icon">🏆</div>
      <h3>Competitions</h3>
      <p>
        Add verified participation, results, certificates
        and achievements from academic competitions.
      </p>
    </div>

    <div class="ta-card ta-card-green">
      <div class="ta-icon">📜</div>
      <h3>Certificates</h3>
      <p>
        Showcase relevant certificates and completed
        learning programmes.
      </p>
    </div>

    <div class="ta-card ta-card-blue">
      <div class="ta-icon">💻</div>
      <h3>Technical Milestones</h3>
      <p>
        Record programming projects, new skills and
        technology-related work.
      </p>
    </div>

    <div class="ta-card ta-card-purple">
      <div class="ta-icon">🔭</div>
      <h3>Scientific Learning</h3>
      <p>
        Record important concepts understood, experiments
        completed and research questions explored.
      </p>
    </div>
  </div>
</section>

<!-- ==================================================
     14. LEARNING JOURNAL
================================================== -->

<section class="ta-section" id="journal">
  <div class="ta-kicker">12 / Keep discovering</div>
  <h2 class="ta-heading">Learning <span>Journal</span></h2>
  <p class="ta-intro">
    Learning is a continuous process. This section is a place
    to record discoveries, progress and questions.
  </p>

  <div class="ta-grid-2">
    <article class="ta-card ta-card-cyan">
      <div class="ta-icon">📖</div>
      <h3>Science Notes</h3>
      <p>
        Notes about physics, astronomy, space, time,
        scientific discoveries and important concepts.
      </p>
    </article>

    <article class="ta-card ta-card-blue">
      <div class="ta-icon">⌨️</div>
      <h3>Programming Notes</h3>
      <p>
        Python concepts, coding examples, errors,
        solutions and lessons from projects.
      </p>
    </article>

    <article class="ta-card ta-card-purple">
      <div class="ta-icon">❓</div>
      <h3>Questions to Explore</h3>
      <p>
        Interesting questions that need more reading,
        mathematical reasoning or scientific investigation.
      </p>
    </article>

    <article class="ta-card ta-card-gold">
      <div class="ta-icon">✨</div>
      <h3>New Discoveries</h3>
      <p>
        A record of new things learned and ideas
        that changed or improved my understanding.
      </p>
    </article>
  </div>

  <details class="ta-details">
    <summary>My learning principles</summary>
    <div class="ta-details-content">
      <p>• Understand concepts instead of only memorising them.</p>
      <p>• Ask questions and look for reliable evidence.</p>
      <p>• Practise regularly and learn from mistakes.</p>
      <p>• Build projects to apply theoretical knowledge.</p>
      <p>• Stay curious, patient and open to changing my ideas when evidence requires it.</p>
    </div>
  </details>
</section>

<!-- ==================================================
     15. VISION
================================================== -->

<section class="ta-section" id="vision">
  <div class="ta-kicker">13 / Looking towards the future</div>
  <h2 class="ta-heading">The <span>Vision</span></h2>

  <div class="ta-contact">
    <h3>Curiosity Today. Discoveries Tomorrow.</h3>
    <p>
      TIME AURA represents a journey — from learning the
      fundamentals of science and programming to exploring
      deeper questions about the universe.
    </p>
    <p>
      The future is not something I can predict. It is something
      I want to prepare for through education, effort, creativity
      and scientific thinking.
    </p>
    <div class="ta-actions">
      <a class="ta-button ta-button-primary" href="#universe">
        Explore Science
      </a>
      <a class="ta-button ta-button-secondary" href="#projects">
        View Projects
      </a>
    </div>
  </div>
</section>

<!-- ==================================================
     16. CONTACT
================================================== -->

<section class="ta-section" id="contact">
  <div class="ta-kicker">14 / Connect and communicate</div>
  <h2 class="ta-heading">Connect With <span>Me</span></h2>
  <p class="ta-intro">
    Have a question, a science topic to discuss or an interesting
    idea related to technology? You can use the contact details
    I add here when they are ready.
  </p>

  <div class="ta-grid-2">
    <div class="ta-card ta-card-cyan">
      <div class="ta-icon">✉️</div>
      <h3>Email</h3>
      <p>
        Add a contact email address here when you are ready
        to make it public.
      </p>
      <span class="ta-tag">Contact information</span>
    </div>

    <div class="ta-card ta-card-purple">
      <div class="ta-icon">💬</div>
      <h3>Questions and Ideas</h3>
      <p>
        I welcome thoughtful questions and discussions
        about science, physics and technology.
      </p>
      <span class="ta-tag">Science discussion</span>
    </div>
  </div>

  <div class="ta-contact-note">
    Note: A working visitor message form needs a form service or
    backend. This homepage does not pretend to submit messages yet.
    We can connect a secure form after the main website is working.
  </div>
</section>

<!-- ==================================================
     17. FOOTER
================================================== -->

<footer class="ta-footer">
  <div class="ta-footer-logo">TIME <span>AURA</span></div>
  <p>Science • Time • Space • Technology • Ideas</p>

  <div class="ta-footer-links">
    <a href="#about">About</a>
    <a href="#universe">Universe</a>
    <a href="#technology">Technology</a>
    <a href="#projects">Projects</a>
    <a href="#contact">Contact</a>
    <a href="#time-aura">Back to top ↑</a>
  </div>

  <p>Exploring beyond the limits of time.</p>
  <p>© TIME AURA — Personal learning and science website.</p>
</footer>

</div>
</div>
