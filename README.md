<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Omnipotent — Theories Beyond Limits</title>
  <meta name="description" content="Omnipotent — advanced theories, conceptual physics, and research notes." />
  <style>
    :root {
      --accent:#00d8ff;
      --accent2:#7cffc7;
      --bg:#05070f;
      --card:#0a0e1a;
      --text:#eef6ff;
      --muted:#73829c;
      color-scheme:dark;
    }
    * { box-sizing:border-box; }
    body {
      margin:0;
      font-family:Inter,system-ui,Arial;
      background:radial-gradient(circle at top,#0f1b39,#05070f 70%);
      color:var(--text);
      line-height:1.55;
    }
    .container { max-width:1100px; margin:0 auto; padding:24px; }
    header {
      display:flex; justify-content:space-between; align-items:center;
      padding:10px 0; margin-bottom:20px;
    }
    .brand { display:flex; align-items:center; gap:15px; }
    .logo {
      width:60px;height:60px;border-radius:14px;
      background:linear-gradient(135deg,var(--accent),var(--accent2));
      display:flex;align-items:center;justify-content:center;
      font-size:26px;font-weight:800;color:#000;
      box-shadow:0 0 18px rgba(0,255,200,0.3);
    }
    nav a{
      text-decoration:none;color:var(--muted);font-weight:700;margin-left:20px;
      transition:0.2s;
    }
    nav a:hover{color:var(--accent2)}

    /* HERO */
    .hero{
      background:rgba(255,255,255,0.03);
      border:1px solid rgba(255,255,255,0.06);
      padding:35px;border-radius:16px;
      box-shadow:0 0 30px rgba(0,0,0,0.35);
      backdrop-filter:blur(4px);
    }
    .hero h2{font-size:34px;margin:0 0 10px;}
    .subtitle{color:var(--muted);font-size:15px;margin-top:4px;}
    .cta{margin-top:18px;display:flex;gap:10px;flex-wrap:wrap;}
    .btn{
      padding:12px 20px;border-radius:10px;font-weight:700;text-decoration:none;
      background:var(--accent);
      color:#000;
      box-shadow:0 0 10px rgba(0,216,255,0.4);
    }
    .ghost{
      padding:12px 20px;border-radius:10px;
      border:1px solid rgba(255,255,255,0.1);
      background:transparent;color:var(--muted);
      text-decoration:none;
    }

    /* Sections */
    .section{margin-top:40px;}
    h3{font-size:24px;margin-bottom:5px;}
    .grid-3{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:16px;margin-top:18px;}

    .card{
      padding:16px;border-radius:12px;
      background:rgba(255,255,255,0.025);
      border:1px solid rgba(255,255,255,0.05);
      box-shadow:0 0 15px rgba(0,0,0,0.3);
    }
    .meta{color:var(--muted);font-size:13px;margin-top:4px;}

    /* Contact form */
    .contact-form label{display:block;margin-top:10px;color:var(--muted);font-size:14px;}
    .contact-form input,.contact-form textarea{
      width:100%;padding:12px;margin-top:6px;
      border-radius:8px;border:1px solid rgba(255,255,255,0.07);
      background:rgba(255,255,255,0.02);
      color:var(--text);
    }
    footer{text-align:center;color:var(--muted);margin-top:40px;font-size:14px;padding:20px 0;}
  </style>
</head>
<body>
  <div class="container">

    <header>
      <div class="brand">
        <div class="logo">O</div>
        <div>
          <h1 style="margin:0;font-size:22px">Omnipotent</h1>
          <div class="subtitle">Exploring theories, forces, and the unseen structure of reality.</div>
        </div>
      </div>
      <nav>
        <a href="#theories">Theories</a>
        <a href="#research">Research</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
      </nav>
    </header>

    <section class="hero">
      <h2>Pushing the boundaries of physics and ideas.</h2>
      <p class="subtitle">Omnipotent compiles original theories, conceptual physics, universal models, and powerful thought frameworks — designed so anyone can understand and evaluate them.</p>
      <div class="cta">
        <a class="btn" href="#contact">Request Collaboration</a>
        <a class="ghost" href="#theories">Browse Theories</a>
      </div>
    </section>


    <section id="theories" class="section">
      <h3>Theories</h3>
      <p class="subtitle">High‑level concepts simplified: intuitive, visual, and open for refinement.</p>

      <div class="grid-3">
        <div class="card">
          <h4>Antigravity Coupling (Concept Draft)</h4>
          <div class="meta">New • 2025</div>
          <p>A proposed dual‑field mechanism where mass interacts differently under frequency‑shifted energetic conditions.</p>
        </div>
        <div class="card">
          <h4>Resonant Ambient Energy Capture</h4>
          <div class="meta">Experimental • 2025</div>
          <p>Multi‑layer resonance loops designed to harvest weak environmental EM signatures.</p>
        </div>
        <div class="card">
          <h4>Unified Signal Mapping</h4>
          <div class="meta">Theory • 2025</div>
          <p>A universal mapping function that compresses forces into a single waveform representation.</p>
        </div>
      </div>
    </section>


    <section id="research" class="section">
      <h3>Research & Notes</h3>
      <p class="subtitle">Raw data, logs, drafts, models, and experimental attempts.</p>

      <div class="grid-3">
        <div class="card">
          <strong>Loop Resonance Log</strong>
          <div class="meta">Nov 2025</div>
          <p>Detected micro‑volt reactions when tuned precisely to environmental oscillations.</p>
        </div>
        <div class="card">
          <strong>Field Coupling Diagram</strong>
          <div class="meta">Oct 2025</div>
          <p>Sketch showing differential interaction layers for potential mediator fields.</p>
        </div>
        <div class="card">
          <strong>Force Compression Model</strong>
          <div class="meta">Sep 2025</div>
          <p>A proposed data structure for storing force interactions as compressible packets.</p>
        </div>
      </div>
    </section>


    <section id="about" class="section">
      <h3>About Omnipotent</h3>
      <p class="subtitle">A personal research hub built to think freely without limits.</p>
      <p>Omnipotent is the digital lab where ideas evolve — from raw thought to structured theory. You can keep adding drafts, logs, PDFs, diagrams, and refined models as your work grows.</p>
    </section>


    <section id="contact" class="section">
      <h3>Contact</h3>
      <p class="subtitle">Collaborations, reviews, or requests for formatted PDFs.</p>

      <div class="card contact-form">
        <form onsubmit="handleContact(event)">
          <label>Name</label>
          <input name="name" required>

          <label>Your Email or WhatsApp</label>
          <input name="contact" required>

          <label>Message</label>
          <textarea name="msg" rows="4" required></textarea>

          <div class="cta" style="margin-top:10px">
            <button class="btn" type="submit">Send</button>
            <a class="ghost" href="https://wa.me/91xxxxxxxxxx" target="_blank">WhatsApp</a>
          </div>

          <p id="status" class="subtitle"></p>
        </form>
      </div>
    </section>


    <footer>
      © Omnipotent — A space for limitless theories.
    </footer>
  </div>

  <script>
    function handleContact(e){
      e.preventDefault();
      const f=e.target;
      const name=f.name.value.trim();
      const contact=f.contact.value.trim();
      const msg=f.msg.value.trim();
      const status=document.getElementById('status');

      const subject=encodeURIComponent('Omnipotent Contact — '+name);
      const body=encodeURIComponent('Name: '+name+'
Contact: '+contact+'

Message:
'+msg);

      window.location.href='mailto:you@yourdomain.com?subject='+subject+'&body='+body;
      status.textContent='Launching mail app…';
    }
  </script>

</body>
</html>
