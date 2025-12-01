# Personal Website — Taju Shekabdi Abdal

This is a single-page responsive personal website (HTML, CSS, JS). Replace placeholder content and images with your real info.

## Files
- `index.html`
- `style.css`
- `script.js`
- `assets/profile.jpg` (placeholder — add your real photo here)

## How to add your profile photo
1. Put your photo file at `assets/profile.jpg` (recommended size 800×800 or square).
2. Or change the `<img src="...">` path in `index.html` to your image filename.

## Deploy to GitHub Pages (two options)

### Option A — **User/Organization site** (recommended for personal URL)
- Create a repository named: `tajushekabdiabdal.github.io`
- Clone it locally:
  ```bash
  git clone https://github.com/tajushekabdiabdal/tajushekabdiabdal.github.io.git
  cd tajushekabdiabdal.github.io
  <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Taju Shekabdi Abdal — Portfolio</title>
  <meta name="description" content="Taju Shekabdi Abdal — Computer Science student at Jigjiga University. Web developer, designer and learner." />
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header class="site-header">
    <nav class="nav">
      <a class="logo" href="#">Taju</a>
      <ul class="nav-links">
        <li><a href="#about">About</a></li>
        <li><a href="#skills">Skills</a></li>
        <li><a href="#projects">Portfolio</a></li>
        <li><a href="#contact">Contact</a></li>
        <li><a href="https://github.com/tajushekabdiabdal" target="_blank" rel="noopener">GitHub</a></li>
      </ul>
      <button class="nav-toggle" aria-label="toggle navigation">☰</button>
    </nav>

    <div class="hero">
      <img class="profile" src="assets/profile.jpg" alt="Taju Shekabdi Abdal — profile photo" />
      <div class="hero-text">
        <h1>Hello — I'm <span class="accent">Taju Shekabdi Abdal</span></h1>
        <p class="lead">3rd-year Computer Science student at Jigjiga University • Web developer (HTML, CSS)</p>
        <div class="hero-cta">
          <a class="btn" href="#projects">View Projects</a>
          <a class="btn ghost" href="#contact">Contact Me</a>
        </div>
      </div>
    </div>
  </header>

  <main>
    <section id="about" class="section about">
      <div class="container">
        <h2>About Me</h2>
        <p>
          I am a Computer Science student at Jigjiga University (Oromia). I enjoy building clean, accessible websites using HTML, CSS, and basic JavaScript.
          I like to create personal websites and improve front-end skills through real projects.
        </p>
      </div>
    </section>

    <section id="skills" class="section skills">
      <div class="container">
        <h2>Skills</h2>
        <div class="skills-grid">
          <div class="skill-card">
            <h3>HTML</h3>
            <p>Semantic markup, accessibility basics</p>
          </div>
          <div class="skill-card">
            <h3>CSS</h3>
            <p>Responsive layout, Flexbox, Grid, animations</p>
          </div>
          <div class="skill-card">
            <h3>JavaScript</h3>
            <p>DOM, simple interactivity, form handling</p>
          </div>
          <div class="skill-card">
            <h3>Design</h3>
            <p>UI basics: typography, spacing, color</p>
          </div>
        </div>
      </div>
    </section>

    <section id="projects" class="section projects">
      <div class="container">
        <h2>Portfolio</h2>
        <p class="muted">Example projects — replace these with your real projects and links.</p>

        <div class="project-grid">
          <article class="project-card">
            <div class="project-thumb">HTML/CSS</div>
            <h3>Personal Website (this site)</h3>
            <p>Responsive single-page website built with HTML &amp; CSS. Clean layout and smooth scroll.</p>
            <p class="meta">Tech: HTML • CSS</p>
            <a class="project-link" href="#" target="_blank">View demo</a>
          </article>

          <article class="project-card">
            <div class="project-thumb">Web</div>
            <h3>Landing Page</h3>
            <p>A modern landing page built for a mock product — responsive and mobile-first.</p>
            <p class="meta">Tech: HTML • CSS • JS</p>
            <a class="project-link" href="#" target="_blank">View demo</a>
          </article>

          <article class="project-card">
            <div class="project-thumb">Code</div>
            <h3>Simple JS App</h3>
            <p>Small JavaScript project demonstrating DOM manipulation and event handling.</p>
            <p class="meta">Tech: JavaScript</p>
            <a class="project-link" href="#" target="_blank">View demo</a>
          </article>
        </div>
      </div>
    </section>

    <section id="contact" class="section contact">
      <div class="container">
        <h2>Contact</h2>
        <p>Phone: +251953007845 • Email: <a href="mailto:abuuafham@gmail.com">abuuafham@gmail.com</a></p>

        <form id="contactForm" class="contact-form" action="#" onsubmit="handleContact(event)">
          <label>
            <span>Name</span>
            <input type="text" name="name" required placeholder="Your name" />
          </label>
          <label>
            <span>Email</span>
            <input type="email" name="email" required placeholder="you@example.com" />
          </label>
          <label>
            <span>Message</span>
            <textarea name="message" rows="5" required placeholder="Write your message..."></textarea>
          </label>
          <div class="form-actions">
            <button class="btn" type="submit">Send</button>
            <button class="btn ghost" type="reset">Reset</button>
          </div>
        </form>

      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container">
      <p>© <span id="year"></span> Taju Shekabdi Abdal — Jigjiga University • Oromia</p>
      <p class="muted">Made with ❤️ • Hosted on GitHub Pages</p>
    </div>
  </footer>

  <script src="script.js"></script>
</body>
</html>
:root{
  --bg:#0f1724;
  --card:#0b1220;
  --muted:#9aa4b2;
  --accent:#3b82f6;
  --glass: rgba(255,255,255,0.03);
  --radius:14px;
  --max-width:1100px;
  --container-pad:20px;
  --ff: system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
}

* { box-sizing: border-box; }
html,body{ height:100%; }
body{
  margin:0;
  font-family:var(--ff);
  background: linear-gradient(180deg,#071022 0%, #0b1530 100%);
  color:#e6eef8;
  -webkit-font-smoothing:antialiased;
  -moz-osx-font-smoothing:grayscale;
  line-height:1.6;
}

/* Layout helpers */
.container{
  max-width:var(--max-width);
  margin:0 auto;
  padding:40px var(--container-pad);
}

/* NAV / HEADER */
.site-header { padding-bottom:30px; }
.nav{
  display:flex;
  gap:16px;
  align-items:center;
  justify-content:space-between;
  padding:18px var(--container-pad);
  max-width:var(--max-width);
  margin:0 auto;
}
.logo{
  font-weight:700;
  font-size:1.15rem;
  color:var(--accent);
  text-decoration:none;
}
.nav-links{ list-style:none; margin:0; padding:0; display:flex; gap:14px; align-items:center;}
.nav-links a{ color:var(--muted); text-decoration:none; padding:8px 10px; border-radius:8px; }
.nav-links a:hover{ color:#fff; background:var(--glass); }

.nav-toggle { display:none; background:transparent; border:0; color:var(--muted); font-size:1.3rem; }

/* HERO */
.hero{
  display:flex;
  gap:28px;
  align-items:center;
  padding:32px var(--container-pad) 56px;
  max-width:var(--max-width);
  margin:0 auto;
}
.profile{
  width:160px;
  height:160px;
  border-radius:50%;
  object-fit:cover;
  border:6px solid rgba(255,255,255,0.06);
  box-shadow: 0 8px 30px rgba(3,7,18,0.6);
  transform: translateY(-6px);
  transition: transform .35s ease;
}
.profile:hover{ transform: translateY(-10px) scale(1.02); }

.hero-text h1{
  font-size:clamp(1.4rem, 2.6vw, 2.2rem);
  margin:0 0 8px;
}
.lead{ color:var(--muted); margin:0 0 18px; max-width:640px; }

/* Buttons */
.btn{
  display:inline-block;
  background:var(--accent);
  color:white;
  padding:10px 16px;
  border-radius:10px;
  text-decoration:none;
  font-weight:600;
  transition:transform .18s ease, box-shadow .18s ease;
}
.btn:hover{ transform:translateY(-3px); box-shadow:0 8px 24px rgba(59,130,246,0.18); }
.btn.ghost{
  background:transparent;
  border:1px solid rgba(255,255,255,0.06);
  color:var(--muted);
}

/* Sections */
.section{ padding:48px 0; }
.section h2{ margin:0 0 10px; font-size:1.35rem; color:#fff; }
.muted{ color:var(--muted); }

/* Skills */
.skills-grid{ display:grid; grid-template-columns:repeat(auto-fit,minmax(200px,1fr)); gap:18px; margin-top:18px; }
.skill-card{
  background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
  padding:18px; border-radius:12px; box-shadow:0 6px 18px rgba(2,6,12,0.6);
}
.skill-card h3{ margin:0 0 8px; color:var(--accent); }

/* Projects */
.project-grid{ display:grid; grid-template-columns:repeat(auto-fit,minmax(240px,1fr)); gap:18px; margin-top:18px; }
.project-card{
  background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
  padding:18px; border-radius:12px; display:flex; flex-direction:column; gap:10px; min-height:200px;
}
.project-thumb{
  height:90px; border-radius:8px; background:linear-gradient(90deg,var(--accent), #6ee7b7); color:#012; display:flex; align-items:center; justify-content:center; font-weight:700;
}
.project-link{ margin-top:auto; text-decoration:none; color:var(--accent); font-weight:600; }

/* Contact form */
.contact-form{ display:grid; gap:12px; max-width:720px; margin-top:12px; }
.contact-form label{ display:flex; flex-direction:column; gap:8px; font-size:0.95rem; color:var(--muted); }
.contact-form input, .contact-form textarea{
  padding:12px; border-radius:10px; border:1px solid rgba(255,255,255,0.04); background:transparent; color:inherit;
}
.form-actions{ display:flex; gap:12px; }

/* Footer */
.site-footer{ border-top:1px solid rgba(255,255,255,0.03); padding:20px 0; color:var(--muted); text-align:center; }

/* Responsive */
@media (max-width:880px){
  .hero{ flex-direction:column; text-align:center; gap:20px; }
  .nav-links{ display:none; }
  .nav-toggle{ display:block; }
}

/* small animations */
@keyframes fadeInUp {
  from { opacity:0; transform: translateY(8px); }
  to { opacity:1; transform: translateY(0); }
}
.section, .hero, .project-card, .skill-card { animation: fadeInUp .6s ease both; }
# create a site repo locally, add files, push
git init
git remote add origin https://github.com/tajushekabdiabdal/tajushekabdiabdal.github.io.git
git add .
git commit -m "Initial site"
git branch -M main
git push -u origin main


