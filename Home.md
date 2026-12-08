<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Afrida Sharin Jaria Sumiya – People & Culture</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@500;700;800&family=Public+Sans:wght@400;500;600&display=swap">
<style>
:root{
  --bg:#EEF2F7; --surface:#FFFFFF; --ink:#0F1B2D; --muted:#51607A; --line:#D5DCE8;
  --accent:#3A3BC4; --accent-ink:#FFFFFF; --mark:#FFE3D6;
  color-scheme:light;
  box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px);
  padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){
    --bg:#0D1422; --surface:#151F33; --ink:#EAF0FB; --muted:#9AA8C2; --line:#27344F;
    --accent:#8F92FF; --accent-ink:#0D1422; --mark:#3A2A2A; color-scheme:dark;
  }
}
:root[data-theme="dark"]{
  --bg:#0D1422; --surface:#151F33; --ink:#EAF0FB; --muted:#9AA8C2; --line:#27344F;
  --accent:#8F92FF; --accent-ink:#0D1422; --mark:#3A2A2A; color-scheme:dark;
}
html{scroll-padding-top:env(safe-area-inset-top,0px);scroll-behavior:smooth}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:400 1.0625rem/1.65 "Public Sans",system-ui,-apple-system,"Segoe UI",sans-serif}
a{color:var(--accent)}
a:focus-visible,button:focus-visible{outline:3px solid var(--accent);outline-offset:3px}
.wrap{max-width:62rem;margin:0 auto;padding:0 1.25rem}
h1,h2,h3{font-family:"Bricolage Grotesque","Trebuchet MS",system-ui,sans-serif;line-height:1.1;margin:0}
nav{display:flex;gap:1.25rem;flex-wrap:wrap;padding:1.25rem 0;font-weight:600;font-size:.95rem}
nav a{color:var(--ink);text-decoration:none}
nav a:hover{color:var(--accent)}

/* Hero: the page opens as an HR record */
.hero{display:grid;gap:2rem;padding:2rem 0 4rem;grid-template-columns:1fr}
.hero h1{font-size:clamp(2.6rem,8vw,5rem);font-weight:800;letter-spacing:-.02em}
.hero p.lead{font-size:1.2rem;color:var(--muted);max-width:34rem;margin:1.25rem 0 1.75rem}
.btns{display:flex;gap:.75rem;flex-wrap:wrap}
.btn{display:inline-block;padding:.8rem 1.3rem;border-radius:.6rem;font-weight:600;text-decoration:none;border:2px solid var(--accent)}
.btn.primary{background:var(--accent);color:var(--accent-ink)}
.btn.ghost{color:var(--accent)}
.record{background:var(--surface);border:2px solid var(--ink);border-radius:.4rem;box-shadow:8px 8px 0 var(--accent);overflow:hidden}
.record header{display:flex;justify-content:space-between;gap:1rem;padding:.7rem 1rem;background:var(--ink);color:var(--bg);font-size:.85rem;font-weight:600}
.record dl{margin:0;padding:.5rem 1rem 1rem;display:grid;grid-template-columns:7.5rem 1fr;gap:.55rem 1rem;font-size:.97rem}
.record dt{color:var(--muted)}
.record dd{margin:0;font-weight:500}
.status{background:var(--mark);padding:.1rem .5rem;border-radius:.3rem;font-weight:600}

section{padding:3.5rem 0;border-top:1px solid var(--line)}
section h2{font-size:clamp(1.8rem,5vw,2.6rem);margin-bottom:1.5rem}
.about p{max-width:42rem;margin:0 0 1rem}

/* Experience is a real sequence, so it gets a timeline */
.timeline{list-style:none;margin:0;padding:0 0 0 1.4rem;border-left:3px solid var(--accent)}
.timeline li{position:relative;padding:0 0 2rem 1rem}
.timeline li::before{content:"";position:absolute;left:-2.1rem;top:.45rem;width:.95rem;height:.95rem;border-radius:50%;background:var(--bg);border:3px solid var(--accent)}
.timeline h3{font-size:1.3rem}
.when{color:var(--muted);font-size:.92rem;margin:.2rem 0 .6rem}
.timeline ul{margin:0;padding-left:1.1rem;max-width:42rem}
.timeline li li{padding:0;margin:.2rem 0}
.timeline li li::before{content:none}

.projects{display:grid;gap:1.25rem;grid-template-columns:repeat(auto-fit,minmax(16rem,1fr))}
.project{background:var(--surface);border:1px solid var(--line);border-radius:.5rem;padding:1.4rem}
.project h3{font-size:1.25rem;margin-bottom:.6rem}
.project p{margin:0;color:var(--muted);font-size:.98rem}

.skills{display:grid;gap:1.5rem;grid-template-columns:repeat(auto-fit,minmax(14rem,1fr))}
.skills h3{font-size:1.1rem;margin-bottom:.6rem}
.chips{display:flex;flex-wrap:wrap;gap:.45rem;margin:0;padding:0;list-style:none}
.chips li{background:var(--surface);border:1px solid var(--line);padding:.3rem .75rem;border-radius:2rem;font-size:.92rem}

.edu{display:flex;flex-wrap:wrap;gap:.5rem 2rem;align-items:baseline}
.edu strong{font-family:"Bricolage Grotesque",system-ui,sans-serif;font-size:1.3rem}
.contact p{max-width:34rem;margin:0 0 1.25rem}
footer{padding:2rem 0 3rem;color:var(--muted);font-size:.9rem}

@media (min-width:60rem){.hero{grid-template-columns:1.15fr .85fr;align-items:center}}
@media (max-width:30rem){.record dl{grid-template-columns:1fr;gap:.1rem}.record dt{margin-top:.5rem}}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}}
</style>
</head>
<body>
<div class="wrap">
  <nav aria-label="Main">
    <a href="#about">About</a><a href="#experience">Experience</a><a href="#projects">Projects</a><a href="#skills">Skills</a><a href="#contact">Contact</a>
  </nav>

  <div class="hero">
    <div>
      <h1>Afrida Sharin Jaria Sumiya</h1>
      <p class="lead">HR professional in People &amp; Culture, focused on HR operations and decisions backed by data.</p>
      <div class="btns">
        <a class="btn primary" href="#contact">Get in touch</a>
        <a class="btn ghost" href="#experience">See my experience</a>
      </div>
    </div>
    <aside class="record" aria-label="Profile summary">
      <header><span>Profile record</span><span>Dhaka, Bangladesh</span></header>
      <dl>
        <dt>Name</dt><dd>Afrida Sharin Jaria Sumiya</dd>
        <dt>Role</dt><dd>Apprentice, HR &amp; Admin</dd>
        <dt>Company</dt><dd>Expo Freight Bangladesh</dd>
        <dt>Education</dt><dd>BBA, Technology Management (IUT)</dd>
        <dt>CGPA</dt><dd>3.71 / 4.00</dd>
        <dt>Tools</dt><dd>HRIS, Odoo, Excel, Power BI</dd>
        <dt>Status</dt><dd><span class="status">Open to HR opportunities</span></dd>
      </dl>
    </aside>
  </div>

  <section id="about" class="about">
    <h2>About</h2>
    <p>I graduated in September 2026 with a BBA in Technology Management from the Islamic University of Technology. I am building a career in People &amp; Culture, with a focus on HR operations.</p>
    <p>My day-to-day work is the foundation of HR: accurate employee records, clear documentation, and HRIS data people can trust. I like turning messy information into something an HR team can act on.</p>
  </section>

  <section id="experience">
    <h2>Experience</h2>
    <ol class="timeline">
      <li>
        <h3>Apprentice, HR &amp; Admin – Expo Freight Bangladesh</h3>
        <p class="when">August 2026 to present</p>
        <ul>
          <li>Manage employee files and HR documentation</li>
          <li>Create HRIS profiles and find missing information in HRIS records</li>
          <li>Schedule interviews and support CV screening</li>
          <li>Assist in preparing Role Clarification (RC) documents</li>
          <li>Analyse attendance problems</li>
          <li>Distribute salary certificates and prepare mobile bill sheets</li>
        </ul>
      </li>
      <li>
        <h3>HR Intern – Expo Group Bangladesh</h3>
        <p class="when">May to August 2026</p>
        <ul>
          <li>Managed employee files</li>
          <li>Digitized HR records into the HRIS</li>
          <li>Prepared HRIS user manuals</li>
        </ul>
      </li>
    </ol>
  </section>

  <section id="projects">
    <h2>Projects</h2>
    <div class="projects">
      <article class="project">
        <h3>Job evaluation project</h3>
        <p>Worked on a job evaluation for Expo Group using the Mercer methodology.</p>
      </article>
      <article class="project">
        <h3>HRIS digitization and manuals</h3>
        <p>Moved employee records into the HRIS and wrote manuals so colleagues could use it.</p>
      </article>
      <article class="project">
        <h3>Values Refresher Survey 2026</h3>
        <p>Presentation on Expo Freight Bangladesh's values survey: results, strongest and weakest areas, and proposed solutions.</p>
      </article>
    </div>
  </section>

  <section id="skills">
    <h2>Skills</h2>
    <div class="skills">
      <div><h3>HR</h3><ul class="chips"><li>Employee records</li><li>HR documentation</li><li>Interview scheduling</li><li>CV screening</li></ul></div>
      <div><h3>Data and systems</h3><ul class="chips"><li>Excel (pivot tables, VLOOKUP)</li><li>Power BI</li><li>Odoo (HR, Sales, Purchase)</li><li>HRIS</li></ul></div>
      <div><h3>Presentation</h3><ul class="chips"><li>PowerPoint</li><li>Word</li><li>Canva</li><li>CapCut</li></ul></div>
    </div>
  </section>

  <section id="education">
    <h2>Education</h2>
    <div class="edu">
      <strong>Islamic University of Technology</strong>
      <span>BBA in Technology Management, CGPA 3.71 / 4.00, graduated September 2026</span>
    </div>
  </section>

  <section id="contact" class="contact">
    <h2>Contact</h2>
    <p>I am looking for HR roles where I can grow in operations and people analytics. Send me a message.</p>
    <div class="btns">
      <a class="btn primary" href="mailto:your-email@example.com">your-email@example.com</a>
      <a class="btn ghost" href="https://www.linkedin.com/in/your-profile">LinkedIn</a>
    </div>
  </section>

  <footer>© 2026 Afrida Sharin Jaria Sumiya</footer>
</div>
</body>
</html>

