<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Jasmene Agape | Web Developer</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Nunito:wght@400;600;700&display=swap" rel="stylesheet">
<link rel="stylesheet" href="style.css">
<link rel="stylesheet" href="backgrounds.css">
</head>
<body>

  <header class="top">
    <a class="brand" href="#home"><span>JA</span> Jasmene</a>
    <nav>
      <a href="#home">Home</a>
      <a href="#skills">Skills</a>
      <a href="#projects">Projects</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <!-- HERO -->
  <section class="hero" id="home">

    <div class="banner">

      <!-- background carousel: the JS shows one scene at a time -->
      <div class="bg-track" id="bgTrack">
        <div class="bg-slide bg-python active">
          <img class="bg-logo" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" alt="">
          <span class="bg-word">PYTHON</span>
          <div class="scene">
          <svg class="scene-svg" viewBox="0 0 1000 500" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
            <path class="snake" d="M-20 430 C 150 350 300 350 450 430 S 750 510 900 430 S 1000 370 1040 410"/>
            <path class="snake2" d="M-20 455 C 150 375 300 375 450 455 S 750 535 900 455 S 1000 395 1040 435"/>
          </svg>
          <span class="chip c-yellow" style="--x:47%; --y:9%; --d:0s">def solve(n):</span>
          <span class="chip c-blue" style="--x:79%; --y:8%; --d:1.2s">import random</span>
          <span class="chip c-yellow" style="--x:82%; --y:46%; --d:0.6s">print("Hi!")</span>
          <span class="chip c-blue" style="--x:50%; --y:82%; --d:1.8s">[x for x in data]</span>
        </div>
        </div>
        <div class="bg-slide bg-cpp">
          <img class="bg-logo" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" alt="">
          <span class="bg-word">C++</span>
          <div class="scene">
          <svg class="scene-svg" viewBox="0 0 1000 500" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
            <path class="trace" d="M0 100 H140 V200 H320 V120 H520"/><path class="trace" d="M1000 90 H860 V190 H700 V110 H600"/><path class="trace" d="M0 420 H200 V340 H380 V430 H560"/><path class="trace" d="M1000 410 H820 V330 H650 V420 H520"/><rect class="cpu" x="880" y="30" width="80" height="80" rx="10"/><rect class="core" x="905" y="55" width="30" height="30" rx="4"/><rect class="cpu" x="470" y="380" width="80" height="80" rx="10"/><rect class="core" x="495" y="405" width="30" height="30" rx="4"/><text class="addr" x="560" y="60" style="--d:0s">0x7ffe</text><text class="addr" x="880" y="250" style="--d:0.6s">0x00a4</text><text class="addr" x="440" y="250" style="--d:1.2s">0xc0de</text><text class="addr" x="760" y="470" style="--d:1.8s">0x1f3b</text>
          </svg>
          <span class="chip c-blue" style="--x:47%; --y:9%; --d:0.3s">int main() {</span>
          <span class="chip c-blue" style="--x:78%; --y:47%; --d:1.1s">std::cout &lt;&lt; "Hi";</span>
          <span class="chip c-violet" style="--x:52%; --y:84%; --d:1.7s">#include &lt;iostream&gt;</span>
        </div>
        </div>
        <div class="bg-slide bg-html">
          <img class="bg-logo" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" alt="">
          <span class="bg-word">HTML</span>
          <div class="scene">
          <svg class="scene-svg" viewBox="0 0 1000 500" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
            <path class="edge" style="--i:1" d="M730 56 C 730 82.5, 600 82.5, 600 109"/><path class="edge" style="--i:2" d="M730 56 C 730 82.5, 860 82.5, 860 109"/><path class="edge" style="--i:3" d="M600 141 C 600 167.5, 540 167.5, 540 194"/><path class="edge" style="--i:4" d="M600 141 C 600 167.5, 650 167.5, 650 194"/><path class="edge" style="--i:5" d="M860 141 C 860 167.5, 780 167.5, 780 194"/><path class="edge" style="--i:6" d="M860 141 C 860 167.5, 920 167.5, 920 194"/><path class="edge" style="--i:7" d="M780 226 C 780 252.5, 740 252.5, 740 279"/><path class="edge" style="--i:8" d="M780 226 C 780 252.5, 830 252.5, 830 279"/><path class="edge" style="--i:9" d="M920 226 C 920 252.5, 900 252.5, 900 279"/><path class="edge" style="--i:10" d="M920 226 C 920 252.5, 965 252.5, 965 279"/><g class="node" style="--i:0"><rect x="691.0" y="24" width="78" height="32" rx="9"/><text x="730" y="45" text-anchor="middle">&lt;html&gt;</text></g><g class="node" style="--i:1"><rect x="561.0" y="109" width="78" height="32" rx="9"/><text x="600" y="130" text-anchor="middle">&lt;head&gt;</text></g><g class="node" style="--i:2"><rect x="821.0" y="109" width="78" height="32" rx="9"/><text x="860" y="130" text-anchor="middle">&lt;body&gt;</text></g><g class="node" style="--i:3"><rect x="501.0" y="194" width="78" height="32" rx="9"/><text x="540" y="215" text-anchor="middle">&lt;meta&gt;</text></g><g class="node" style="--i:4"><rect x="606.5" y="194" width="87" height="32" rx="9"/><text x="650" y="215" text-anchor="middle">&lt;title&gt;</text></g><g class="node" style="--i:5"><rect x="732.0" y="194" width="96" height="32" rx="9"/><text x="780" y="215" text-anchor="middle">&lt;header&gt;</text></g><g class="node" style="--i:6"><rect x="881.0" y="194" width="78" height="32" rx="9"/><text x="920" y="215" text-anchor="middle">&lt;main&gt;</text></g><g class="node" style="--i:7"><rect x="705.5" y="279" width="69" height="32" rx="9"/><text x="740" y="300" text-anchor="middle">&lt;nav&gt;</text></g><g class="node" style="--i:8"><rect x="800.0" y="279" width="60" height="32" rx="9"/><text x="830" y="300" text-anchor="middle">&lt;h1&gt;</text></g><g class="node" style="--i:9"><rect x="874.5" y="279" width="51" height="32" rx="9"/><text x="900" y="300" text-anchor="middle">&lt;p&gt;</text></g><g class="node" style="--i:10"><rect x="939.5" y="279" width="51" height="32" rx="9"/><text x="965" y="300" text-anchor="middle">&lt;a&gt;</text></g>
          </svg>
          <span class="chip c-orange" style="--x:47%; --y:10%; --d:0.2s">&lt;h1&gt;Hello&lt;/h1&gt;</span>
          <span class="chip c-orange" style="--x:50%; --y:83%; --d:1.4s">&lt;a href="#"&gt;</span>
          <span class="chip c-rose" style="--x:70%; --y:88%; --d:0.8s">&lt;div class="card"&gt;</span>
        </div>
        </div>
        <div class="bg-slide bg-css">
          <img class="bg-logo" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" alt="">
          <span class="bg-word">CSS</span>
          <div class="scene">
          <svg class="scene-svg" viewBox="0 0 1000 500" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
            <circle class="swatch" cx="560" cy="70" r="20" fill="#b69cff" style="--d:0.0s"/><circle class="swatch" cx="620" cy="70" r="20" fill="#ff8fa3" style="--d:0.25s"/><circle class="swatch" cx="680" cy="70" r="20" fill="#f36b46" style="--d:0.5s"/><circle class="swatch" cx="740" cy="70" r="20" fill="#4fb3ff" style="--d:0.75s"/><circle class="swatch" cx="800" cy="70" r="20" fill="#f2d449" style="--d:1.0s"/>
            <line class="handle" x1="540" y1="400" x2="640" y2="180"/>
            <line class="handle" x1="960" y1="380" x2="860" y2="180"/>
            <path class="curve" d="M540 400 C 640 180, 860 180, 960 380"/>
            <rect class="anchor" x="532" y="392" width="16" height="16"/><rect class="anchor" x="952" y="372" width="16" height="16"/>
            <circle class="ctrl" cx="640" cy="180" r="7"/>
            <circle class="ctrl" cx="860" cy="180" r="7"/>
          </svg>
          <span class="chip c-violet" style="--x:47%; --y:24%; --d:0.3s">display: flex;</span>
          <span class="chip c-rose" style="--x:80%; --y:30%; --d:1.0s">padding: 24px;</span>
          <span class="chip c-violet" style="--x:50%; --y:84%; --d:1.6s">color: #b69cff;</span>
          <span class="chip c-rose" style="--x:74%; --y:88%; --d:0.7s">border-radius: 20px;</span>
        </div>
        </div>
        <div class="bg-slide bg-js">
          <img class="bg-logo" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" alt="">
          <span class="bg-word">JAVASCRIPT</span>
          <div class="scene">
          <svg class="scene-svg" viewBox="0 0 1000 500" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
            <defs><linearGradient id="barGrad" x1="0" y1="1" x2="0" y2="0"><stop offset="0" stop-color="#d6284d"/><stop offset="1" stop-color="#f2d449"/></linearGradient></defs>
            <rect class="bar" x="470" y="328" width="26" height="172" rx="5" style="--s:0.45; --d:0.00s"/><rect class="bar" x="510" y="309" width="26" height="191" rx="5" style="--s:0.35; --d:0.18s"/><rect class="bar" x="550" y="392" width="26" height="108" rx="5" style="--s:0.85; --d:0.36s"/><rect class="bar" x="590" y="386" width="26" height="114" rx="5" style="--s:0.55; --d:0.54s"/><rect class="bar" x="630" y="396" width="26" height="104" rx="5" style="--s:0.85; --d:0.72s"/><rect class="bar" x="670" y="356" width="26" height="144" rx="5" style="--s:0.35; --d:0.90s"/><rect class="bar" x="710" y="388" width="26" height="112" rx="5" style="--s:0.7; --d:1.08s"/><rect class="bar" x="750" y="303" width="26" height="197" rx="5" style="--s:0.35; --d:1.26s"/><rect class="bar" x="790" y="349" width="26" height="151" rx="5" style="--s:0.35; --d:1.44s"/><rect class="bar" x="830" y="302" width="26" height="198" rx="5" style="--s:0.35; --d:1.62s"/><rect class="bar" x="870" y="379" width="26" height="121" rx="5" style="--s:0.45; --d:1.80s"/><rect class="bar" x="910" y="395" width="26" height="105" rx="5" style="--s:0.85; --d:1.98s"/><rect class="bar" x="950" y="309" width="26" height="191" rx="5" style="--s:0.35; --d:2.16s"/>
          </svg>
          <span class="chip c-yellow" style="--x:47%; --y:10%; --d:0s">=&gt;</span>
          <span class="chip c-rose" style="--x:80%; --y:9%; --d:0.9s">{{ }}</span>
          <span class="chip c-yellow" style="--x:52%; --y:46%; --d:1.5s">[ 3, 1, 4 ]</span>
          <span class="chip c-rose" style="--x:78%; --y:52%; --d:0.5s">async / await</span>
        </div>
        </div>
      </div>

      <button class="arrow prev" id="prev" aria-label="Previous skill">&#10094;</button>

      <div class="banner-inner">

        <div class="hero-text">
          <p class="hello">Hi there, I'm</p>
          <h1>JASMENE <span>AGAPE</span></h1>
          <p class="role">Web Developer</p>
          <p class="intro">
            I build clean, friendly websites with HTML, CSS and JavaScript,
            and I love learning something new with every project.
          </p>
          <div class="buttons">
            <a class="btn solid" href="#projects">See my projects</a>
            <a class="btn ghost" href="#contact">Say hello</a>
          </div>

          <!-- changes when you click the arrows -->
          <div class="now">
            <img id="slide" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" alt="Python logo">
            <div>
              <p class="now-name" id="skillName">Python</p>
              <p class="now-text" id="skillText">Solving problems with clean, readable code.</p>
            </div>
          </div>
        </div>

        <div class="hero-visual">
          <div class="photo-wrap">
            <img class="photo" src="photo.webp.png" alt="Portrait of Jasmene Agape">
          </div>
        </div>

      </div>

      <button class="arrow next" id="next" aria-label="Next skill">&#10095;</button>

      <!-- names and texts live here; the JS reads them from data-name and data-text -->
      <div class="dots" id="dots">
        <button class="dot active" data-index="0" data-name="Python" data-text="Solving problems with clean, readable code." aria-label="Python"></button>
        <button class="dot" data-index="1" data-name="C++" data-text="Learning how computers work: memory, speed and strong basics." aria-label="C++"></button>
        <button class="dot" data-index="2" data-name="HTML" data-text="Giving every page a solid, meaningful structure." aria-label="HTML"></button>
        <button class="dot" data-index="3" data-name="CSS" data-text="Turning plain pages into pretty, responsive layouts." aria-label="CSS"></button>
        <button class="dot" data-index="4" data-name="JavaScript" data-text="Making pages interactive, like calculators and to-do lists." aria-label="JavaScript"></button>
      </div>

    </div>

  </section>

  <!-- SKILLS -->
  <section class="skills-section" id="skills">
    <div class="section-head">
      <h3>My Skills</h3>
      <p class="sub">Hover over a skill to see my level.</p>
    </div>

    <div class="skills">

      <div class="skill" tabindex="0">
        <div class="ico"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" alt="Python logo"></div>
        <span>Python</span>
        <div class="meter">
          <div class="track"><i style="--p:70%"></i></div>
          <em>70%</em>
        </div>
      </div>

      <div class="skill" tabindex="0">
        <div class="ico"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" alt="C++ logo"></div>
        <span>C++</span>
        <div class="meter">
          <div class="track"><i style="--p:60%"></i></div>
          <em>60%</em>
        </div>
      </div>

      <div class="skill" tabindex="0">
        <div class="ico"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" alt="HTML5 logo"></div>
        <span>HTML</span>
        <div class="meter">
          <div class="track"><i style="--p:90%"></i></div>
          <em>90%</em>
        </div>
      </div>

      <div class="skill" tabindex="0">
        <div class="ico"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" alt="CSS3 logo"></div>
        <span>CSS</span>
        <div class="meter">
          <div class="track"><i style="--p:80%"></i></div>
          <em>80%</em>
        </div>
      </div>

      <div class="skill" tabindex="0">
        <div class="ico"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" alt="JavaScript logo"></div>
        <span>JavaScript</span>
        <div class="meter">
          <div class="track"><i style="--p:75%"></i></div>
          <em>75%</em>
        </div>
      </div>

    </div>
  </section>

  <!-- PROJECTS -->
  <section class="projects" id="projects">
    <div class="section-head">
      <h3>My Projects</h3>
      <p class="sub">Some of the things I have built while learning.</p>
    </div>

    <div class="project-grid">

      <article class="p-card">
        <div class="p-thumb t1"><span>[ ]</span></div>
        <div class="p-body">
          <h4>Array Simulation</h4>
          <p>An interactive simulation that shows how array operations work, step by step.</p>
          <div class="tags"><i>HTML</i><i>CSS</i><i>JavaScript</i></div>
        </div>
      </article>

      <article class="p-card">
        <div class="p-thumb t2"><span>&#10003;</span></div>
        <div class="p-body">
          <h4>To-Do List</h4>
          <p>A simple task organizer for planning and checking off daily activities.</p>
          <div class="tags"><i>HTML</i><i>CSS</i><i>JavaScript</i></div>
        </div>
      </article>

      <article class="p-card">
        <div class="p-thumb t3"><span>&#43;</span></div>
        <div class="p-body">
          <h4>Web Calculator</h4>
          <p>A calculator that performs addition, subtraction, multiplication and division.</p>
          <div class="tags"><i>HTML</i><i>CSS</i><i>JavaScript</i></div>
        </div>
      </article>

    </div>
  </section>

  <!-- CONTACT -->
  <section class="contact" id="contact">
    <div class="section-head">
      <h3>Contact Me</h3>
      <p class="sub">Let's connect and share ideas! Reach out through any of these.</p>
    </div>

    <div class="contact-grid">

      <a class="c-card" href="mailto:your.email@example.com">
        <span class="c-ico">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="m3 7 9 6 9-6"/></svg>
        </span>
        <span class="c-label">Email</span>
        <span class="c-value">Jasmeneagape9.com</span>
      </a>

      <div class="c-card">
        <span class="c-ico">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 10c0 7-9 13-9 13S3 17 3 10a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg>
        </span>
        <span class="c-label">Location</span>
        <span class="c-value">Philippines</span>
      </div>

      <a class="c-card" href="https://github.com/" target="_blank" rel="noopener">
        <span class="c-ico">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M10 13a5 5 0 0 0 7.07 0l3-3a5 5 0 0 0-7.07-7.07l-1 1"/><path d="M14 11a5 5 0 0 0-7.07 0l-3 3a5 5 0 0 0 7.07 7.07l1-1"/></svg>
        </span>
        <span class="c-label">GitHub</span>
        <span class="c-value">github.com/jasmene</span>
      </a>

    </div>
  </section>

  <footer>&copy; 2026 Jasmene Agape. Learn. Create. Innovate.</footer>


let images = [
    "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg",
    "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg",
    "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg",
    "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg",
    "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg"
];

let index = 0;

let slide = document.getElementById("slide");
let skillName = document.getElementById("skillName");
let skillText = document.getElementById("skillText");
let prev = document.getElementById("prev");
let next = document.getElementById("next");
let bgSlides = document.querySelectorAll(".bg-slide");
let dots = document.querySelectorAll(".dot");


// updates the logo, text, background and dot
function showSkill() {

    // name and text come from the HTML (data attributes on the dots)
    let name = dots[index].dataset.name;
    let text = dots[index].dataset.text;

    slide.src = images[index];
    slide.alt = name + " logo";
    skillName.textContent = name;
    skillText.textContent = text;

    bgSlides.forEach(function(s, i) {
        s.classList.toggle("active", i === index);
    });

    dots.forEach(function(dot, i) {
        dot.classList.toggle("active", i === index);
    });
}


next.addEventListener("click", function() {

    index++;

    if (index >= images.length) {
        index = 0;
    }

    showSkill();
});

prev.addEventListener("click", function() {

    index--;

    if (index < 0) {
        index = images.length - 1;
    }

    showSkill();
});


dots.forEach(function(dot) {
    dot.addEventListener("click", function() {
        index = Number(dot.dataset.index);
        showSkill();
    });
});

:root {
  --bg: #14070b;
  --card: #26101a;
  --ink: #fbeaee;
  --muted: #c9a3ad;
  --rose: #ff7a90;
  --crimson: #d6284d;
  --maroon: #800020;
  --gold: #f4c27a;
  --line: rgba(255, 122, 144, 0.28);
  --shadow: 0 10px 30px rgba(0, 0, 0, 0.45);
  --font-head: "Fredoka", "Segoe UI", Arial, sans-serif;
  --font-body: "Nunito", "Segoe UI", Arial, sans-serif;
  --container: 1100px;
}

* {
  box-sizing: border-box;
  margin: 0;
}

html {
  scroll-behavior: smooth;
}

body {
  background:
    radial-gradient(circle at 15% 0%, #3d0c1c, transparent 45%),
    var(--bg);
  color: var(--ink);
  font-family: var(--font-body);
  font-size: 1rem;
  line-height: 1.7;
}

h1,
h2,
h3,
h4 {
  font-family: var(--font-head);
}

section {
  scroll-margin-top: 90px;
}


/* ---------- HEADER ---------- */

.top {
  position: sticky;
  top: 14px;
  z-index: 50;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
  width: min(var(--container), 92%);
  margin: 14px auto 0;
  padding: 10px 14px 10px 12px;
  background: rgba(38, 16, 26, 0.88);
  backdrop-filter: blur(8px);
  border: 1px solid var(--line);
  border-radius: 999px;
  box-shadow: var(--shadow);
}

.brand {
  display: flex;
  align-items: center;
  gap: 10px;
  font-family: var(--font-head);
  font-size: 1.1rem;
  font-weight: 600;
  color: var(--ink);
  text-decoration: none;
}

.brand span {
  display: grid;
  place-items: center;
  width: 38px;
  height: 38px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--maroon), var(--crimson));
  color: #fff;
  font-size: 0.9rem;
}

.top nav {
  display: flex;
  gap: 6px;
}

.top nav a {
  padding: 8px 16px;
  border-radius: 999px;
  font-size: 0.9rem;
  font-weight: 600;
  color: var(--muted);
  text-decoration: none;
  transition: background 0.2s, color 0.2s;
}

.top nav a:hover {
  background: rgba(255, 122, 144, 0.14);
  color: var(--rose);
}


/* ---------- HERO BANNER ---------- */

.hero {
  width: min(var(--container), 92%);
  margin: 0 auto;
  padding: 40px 0 50px;
}

.banner {
  position: relative;
  overflow: hidden;
  background: var(--bg);
  border: 1px solid var(--line);
  border-radius: 36px;
  box-shadow: var(--shadow);
}


/* BACKGROUND CAROUSEL (JS switches the active slide, no sliding) */

.bg-track {
  position: absolute;
  inset: 0;
  z-index: 0;
}

.bg-slide {
  position: absolute;
  inset: 0;
  display: none;
  overflow: hidden;
  background-color: var(--bg);
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}

.bg-slide.active {
  display: block;
}

/* Background images are in backgrounds.css */


/* BIG SKILL LOGO */

.bg-logo {
  position: absolute;
  top: -30px;
  right: -20px;
  width: 280px;
  height: 280px;
  object-fit: contain;
  opacity: 0.28;
  pointer-events: none;
}


/* OUTLINED SKILL NAME */

.bg-word {
  position: absolute;
  left: 30px;
  bottom: -26px;
  font-family: var(--font-head);
  font-size: 150px;
  font-weight: 700;
  line-height: 1;
  white-space: nowrap;
  color: transparent;
  -webkit-text-stroke: 2px rgba(255, 255, 255, 0.22);
  pointer-events: none;
  user-select: none;
}


/* HERO CONTENT */

.banner-inner {
  position: relative;
  z-index: 2;
  display: grid;
  grid-template-columns: 1.15fr 1fr;
  gap: 40px;
  align-items: center;
  padding: 60px 100px 70px;
}

.hello {
  font-family: var(--font-head);
  font-size: 1.25rem;
  font-weight: 500;
  color: var(--muted);
}

h1 {
  margin-top: 0.2rem;
  font-size: clamp(2.4rem, 5vw, 4rem);
  font-weight: 700;
  line-height: 1.05;
  letter-spacing: 0.01em;
}

h1 span {
  background: linear-gradient(90deg, var(--rose), var(--gold));
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.role {
  display: inline-block;
  margin-top: 1rem;
  padding: 0.4rem 1.5rem;
  border-radius: 999px;
  background: linear-gradient(90deg, var(--maroon), var(--crimson));
  color: #fff;
  font-family: var(--font-head);
  font-size: 1.05rem;
  font-weight: 500;
  box-shadow: 0 8px 20px rgba(214, 40, 77, 0.35);
}

.intro {
  max-width: 48ch;
  margin-top: 1.25rem;
  color: var(--muted);
}

.buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 1.5rem;
}

.btn {
  padding: 0.7rem 1.6rem;
  border-radius: 999px;
  font-family: var(--font-head);
  font-size: 1rem;
  font-weight: 500;
  text-decoration: none;
  transition: transform 0.2s, box-shadow 0.2s, background 0.2s;
}

.btn.solid {
  background: linear-gradient(90deg, var(--maroon), var(--crimson));
  color: #fff;
  box-shadow: 0 8px 20px rgba(214, 40, 77, 0.35);
}

.btn.ghost {
  border: 2px solid var(--rose);
  color: var(--rose);
}

.btn:hover {
  transform: translateY(-3px);
}

.btn.ghost:hover {
  background: rgba(255, 122, 144, 0.12);
}


/* CURRENT SKILL */

.now {
  display: flex;
  align-items: center;
  gap: 14px;
  max-width: 380px;
  margin-top: 1.5rem;
  padding: 12px 18px;
  background: rgba(20, 7, 11, 0.65);
  border: 1px solid var(--line);
  border-radius: 20px;
}

.now img {
  flex: none;
  width: 46px;
  height: 46px;
  object-fit: contain;
}

.now-name {
  font-family: var(--font-head);
  font-size: 1.1rem;
  font-weight: 600;
  line-height: 1.3;
}

.now-text {
  font-size: 0.85rem;
  line-height: 1.4;
  color: var(--muted);
}


/* PHOTO */

.hero-visual {
  display: flex;
  justify-content: center;
}

.photo-wrap {
  position: relative;
  width: 290px;
  height: 350px;
}

.photo-wrap::before {
  content: "";
  position: absolute;
  inset: 14px -14px -14px 14px;
  border-radius: 58% 42% 52% 48% / 48% 58% 42% 52%;
  background: linear-gradient(135deg, var(--maroon), var(--crimson) 55%, var(--gold));
  opacity: 0.9;
}

.photo {
  position: relative;
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center top;
  border: 6px solid var(--rose);
  border-radius: 58% 42% 52% 48% / 48% 58% 42% 52%;
  box-shadow: var(--shadow);
}


/* ARROWS */

.arrow {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  z-index: 5;
  display: grid;
  place-items: center;
  width: 48px;
  height: 48px;
  border: 1px solid var(--line);
  border-radius: 50%;
  background: rgba(20, 7, 11, 0.75);
  color: var(--rose);
  font-size: 18px;
  box-shadow: var(--shadow);
  cursor: pointer;
  transition: background 0.2s, color 0.2s, transform 0.2s;
}

.arrow:hover {
  background: var(--crimson);
  color: #fff;
  transform: translateY(-50%) scale(1.1);
}

.arrow.prev {
  left: 20px;
}

.arrow.next {
  right: 20px;
}


/* DOTS */

.dots {
  position: absolute;
  bottom: 22px;
  left: 50%;
  z-index: 5;
  transform: translateX(-50%);
  display: flex;
  gap: 8px;
}

.dot {
  width: 10px;
  height: 10px;
  padding: 0;
  border: none;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.3);
  cursor: pointer;
  transition: width 0.25s, background 0.25s;
}

.dot.active {
  width: 28px;
  background: linear-gradient(90deg, var(--rose), var(--gold));
}


/* ---------- SHARED SECTION HEADS ---------- */

.section-head {
  margin-bottom: 1.75rem;
  text-align: center;
}

.section-head h3 {
  font-size: clamp(1.75rem, 3vw, 2.25rem);
  font-weight: 600;
  line-height: 1.2;
}

.section-head h3::after {
  content: "";
  display: block;
  width: 60px;
  height: 5px;
  margin: 0.6rem auto 0;
  border-radius: 5px;
  background: linear-gradient(90deg, var(--crimson), var(--gold));
}

.section-head .sub {
  margin-top: 0.75rem;
  font-size: 0.95rem;
  color: var(--muted);
}


/* ---------- SKILLS ---------- */

.skills-section {
  width: min(var(--container), 92%);
  margin: 0 auto;
  padding: 60px 0;
}

.skills {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 18px;
}

.skill {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  padding: 26px 14px;
  background: var(--card);
  border: 1px solid var(--line);
  border-radius: 24px;
  box-shadow: var(--shadow);
  cursor: pointer;
  outline: none;
  transition: transform 0.25s, border-color 0.25s, box-shadow 0.25s;
}

.skill:hover,
.skill:focus {
  transform: translateY(-6px);
  border-color: var(--rose);
  box-shadow: 0 16px 34px rgba(214, 40, 77, 0.35);
}

.skill .ico {
  display: grid;
  place-items: center;
  width: 70px;
  height: 70px;
  border-radius: 50%;
  background: #fff1f4;
}

.skill .ico img {
  width: 42px;
  height: 42px;
  object-fit: contain;
}

.skill span {
  font-family: var(--font-head);
  font-size: 1rem;
  font-weight: 600;
}


/* SKILL METER */

.meter {
  display: flex;
  align-items: center;
  gap: 10px;
  width: 100%;
  opacity: 0;
  transform: translateY(6px);
  transition: opacity 0.3s ease, transform 0.3s ease;
}

.skill:hover .meter,
.skill:focus .meter {
  opacity: 1;
  transform: none;
}

.track {
  flex: 1;
  height: 8px;
  overflow: hidden;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.12);
}

.track i {
  display: block;
  width: 0;
  height: 100%;
  border-radius: 999px;
  background: linear-gradient(90deg, var(--crimson), var(--gold));
  transition: width 0.9s ease;
}

.skill:hover .track i,
.skill:focus .track i {
  width: var(--p);
}

.meter em {
  min-width: 38px;
  font-size: 0.8rem;
  font-style: normal;
  font-weight: 700;
  text-align: right;
  color: var(--rose);
}


/* ---------- PROJECTS ---------- */

.projects {
  width: min(var(--container), 92%);
  margin: 0 auto 70px;
}

.project-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.p-card {
  display: flex;
  flex-direction: column;
  overflow: hidden;
  background: var(--card);
  border: 1px solid var(--line);
  border-radius: 24px;
  box-shadow: var(--shadow);
  transition: transform 0.25s, border-color 0.25s;
}

.p-card:hover {
  transform: translateY(-6px);
  border-color: var(--rose);
}

.p-thumb {
  display: grid;
  place-items: center;
  height: 150px;
  color: #fff;
  font-family: Consolas, monospace;
  font-size: 2.75rem;
  font-weight: 700;
}

.t1 {
  background: linear-gradient(135deg, #800020, #d6284d);
}

.t2 {
  background: linear-gradient(135deg, #5a1224, #ff7a90);
}

.t3 {
  background: linear-gradient(135deg, #3b0f1e, #f4c27a);
}

.p-body {
  display: flex;
  flex: 1;
  flex-direction: column;
  padding: 20px 22px 22px;
}

.p-body h4 {
  font-size: 1.2rem;
  font-weight: 600;
}

.p-body p {
  flex: 1;
  margin-top: 0.5rem;
  font-size: 0.92rem;
  line-height: 1.6;
  color: var(--muted);
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin-top: 14px;
}

.tags i {
  padding: 3px 12px;
  border-radius: 999px;
  background: rgba(255, 122, 144, 0.15);
  font-size: 0.75rem;
  font-style: normal;
  font-weight: 700;
  color: var(--rose);
}


/* ---------- CONTACT ---------- */

.contact {
  width: min(var(--container), 92%);
  margin: 0 auto 70px;
}

.contact-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.c-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  padding: 30px 18px;
  background: var(--card);
  border: 1px solid var(--line);
  border-radius: 24px;
  box-shadow: var(--shadow);
  color: var(--ink);
  text-align: center;
  text-decoration: none;
  transition: transform 0.25s, border-color 0.25s;
}

a.c-card:hover {
  transform: translateY(-6px);
  border-color: var(--rose);
}

.c-ico {
  display: grid;
  place-items: center;
  width: 60px;
  height: 60px;
  margin-bottom: 10px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--maroon), var(--crimson));
  box-shadow: 0 8px 20px rgba(214, 40, 77, 0.4);
}

.c-ico svg {
  width: 26px;
  height: 26px;
  color: #fff;
}

.c-label {
  font-family: var(--font-head);
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--rose);
}

.c-value {
  font-size: 0.95rem;
  font-weight: 600;
  word-break: break-word;
}


/* ---------- FOOTER ---------- */

footer {
  padding: 0 0 28px;
  text-align: center;
  font-size: 0.82rem;
  color: var(--muted);
}


/* ---------- RESPONSIVE ---------- */

@media (max-width: 1000px) {
  .skills {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (max-width: 860px) {
  .banner-inner {
    grid-template-columns: 1fr;
    gap: 36px;
    padding: 50px 70px 70px;
    text-align: center;
  }

  .intro {
    margin-left: auto;
    margin-right: auto;
  }

  .buttons {
    justify-content: center;
  }

  .now {
    margin-left: auto;
    margin-right: auto;
    text-align: left;
  }

  .project-grid,
  .contact-grid {
    grid-template-columns: 1fr;
  }

  .chip {
    display: none;
  }
}

@media (max-width: 600px) {
  .bg-logo {
    width: 160px;
    height: 160px;
  }

  .bg-word {
    font-size: 80px;
    bottom: -12px;
  }

  .top {
    border-radius: 24px;
    flex-wrap: wrap;
    justify-content: center;
  }

  .skills {
    grid-template-columns: repeat(2, 1fr);
  }

  .banner-inner {
    padding: 44px 50px 70px;
  }

  .arrow {
    width: 38px;
    height: 38px;
    font-size: 15px;
  }

  .arrow.prev {
    left: 8px;
  }

  .arrow.next {
    right: 8px;
  }

  .photo-wrap {
    width: 230px;
    height: 290px;
  }
}


/* ---------- BACKGROUND DECORATIONS ---------- */


/* CODE CHIPS */

.chip {
  position: absolute;
  left: var(--x);
  top: var(--y);
  padding: 6px 12px;
  border: 1px solid currentColor;
  border-radius: 10px;
  background: rgba(20, 7, 11, 0.55);
  font: 700 13px "Courier New", monospace;
  white-space: nowrap;
  opacity: 0.85;
}

.c-yellow {
  color: #f3c94c;
}

.c-blue {
  color: #6fb0f0;
}

.c-orange {
  color: #ff9a7a;
}

.c-violet {
  color: #b69cff;
}

.c-rose {
  color: #ff8fa3;
}


/* PYTHON SNAKE */

.snake {
  fill: none;
  stroke: #f3c94c;
  stroke-width: 10;
  stroke-linecap: round;
  stroke-dasharray: 26 18;
  opacity: 0.6;
}

.snake2 {
  fill: none;
  stroke: #6fb0f0;
  stroke-width: 5;
  stroke-linecap: round;
  stroke-dasharray: 12 16;
  opacity: 0.5;
}


/* C++ CIRCUIT */

.trace {
  fill: none;
  stroke: #4fb3ff;
  stroke-width: 2;
  opacity: 0.45;
}

.pulse {
  fill: #bfe6ff;
  filter: drop-shadow(0 0 6px #4fb3ff);
}

.cpu {
  fill: rgba(20, 7, 11, 0.6);
  stroke: #4fb3ff;
  stroke-width: 2;
  opacity: 0.7;
}

.core {
  fill: #4fb3ff;
}

.addr {
  fill: #6fb0f0;
  font: 700 16px "Courier New", monospace;
}


/* HTML TREE */

.edge {
  fill: none;
  stroke: #ff7a5c;
  stroke-width: 2;
  opacity: 0.55;
}

.node rect {
  fill: rgba(243, 107, 70, 0.18);
  stroke: #ff7a5c;
  stroke-width: 2;
}

.node text {
  fill: #ffc2b0;
  font: 700 15px "Courier New", monospace;
}


/* CSS SWATCHES */

.swatch {
  opacity: 0.8;
}

.curve {
  fill: none;
  stroke: #b69cff;
  stroke-width: 5;
  stroke-linecap: round;
  opacity: 0.85;
}

.handle {
  stroke: rgba(255, 255, 255, 0.4);
  stroke-width: 1.5;
  stroke-dasharray: 5 5;
}

.anchor {
  fill: #14070b;
  stroke: #fff;
  stroke-width: 2;
  opacity: 0.8;
}

.ctrl {
  fill: #ff8fa3;
}


/* JAVASCRIPT BARS */

.bar {
  fill: url(#barGrad);
  opacity: 0.55;
}


/* NO CSS ANIMATIONS IN THE BACKGROUND SCENES */

.bg-slide *,
.bg-slide *::before,
.bg-slide *::after {
  animation: none !important;
  transition: none !important;
  transform: none !important;
}
<script src="script.js"></script>
</body>
</html>
