---
layout: default
title: JIGUFY — CTF Portfolio
description: A personal cybersecurity portfolio featuring CTF investigations, technical writeups, and hands-on problem solving from Netanix CTF.
---

<section class="hero">
  <div class="hero-kicker"><span class="status-dot"></span> CYBERSECURITY · CTF PORTFOLIO</div>
  <div class="hero-brand">
    <img class="hero-logo" src="{{ '/assets/img/mark.png' | relative_url }}" alt="JIGUFY logo">
    <div class="hero-brand-copy">
      <p class="hero-eyebrow">PERSONAL SECURITY RESEARCH &amp; CTF JOURNAL</p>
      <h1>JIGUFY<span class="hero-period">.</span></h1>
    </div>
  </div>
  <p class="hero-lede">Curiosity is the exploit.</p>
  <p class="hero-sub">A collection of challenges, investigations, and technical discoveries — documenting the process behind the solve, not just the result.</p>
  <div class="hero-actions">
    <a class="button button-primary" href="#challenges">Explore challenges <span aria-hidden="true">↘</span></a>
    <a class="button button-quiet" href="https://github.com/jigufy" target="_blank" rel="noopener">View GitHub <span aria-hidden="true">↗</span></a>
  </div>
  <div class="hero-footnote"><span>FEATURED COLLECTION</span><span>CHALLENGES FROM NETANIX CTF</span></div>
</section>

<section class="intro-strip" aria-label="About this portfolio">
  <div class="intro-label">01 / ABOUT</div>
  <div class="intro-copy">
    <h2>Learning by taking things apart.</h2>
    <p>JIGUFY is a personal cybersecurity portfolio documenting hands-on CTF work, technical investigations, and the problem-solving behind each challenge. The collection spans web exploitation, digital forensics, OSINT, reverse engineering, cryptography, and steganography.</p>
    <p>These challenges are from <strong>Netanix CTF</strong>. Each writeup is a record of the investigation: the evidence examined, the tools used, the dead ends, and the reasoning that moved the solve forward.</p>
  </div>
</section>

<section class="collection" id="challenges">
  <div class="section-heading">
    <div>
      <div class="intro-label">02 / THE ARCHIVE</div>
      <h2>Challenge collection<span class="hero-period">.</span></h2>
      <p>Browse the investigations by discipline. Open a challenge to read its technical walkthrough.</p>
    </div>
    <div class="collection-note">NETANIX CTF<br><span>SELECTED SOLVES</span></div>
  </div>

  <div class="challenge-grid">
    <a class="challenge-card" href="{{ '/cookie-jar/README.html' | relative_url }}" data-category="web">
      <div class="card-top"><span class="card-index">01</span><span class="tag">WEB</span></div>
      <h3>Cookie Jar</h3><p>Explore a cookie-ordering application, trace its access controls, and investigate what the site keeps hidden from ordinary users.</p>
      <div class="card-meta"><span class="difficulty easy">EASY</span><span>300 PTS</span></div><span class="card-arrow">↗</span>
    </a>
    <a class="challenge-card" href="{{ '/cold-open/README.html' | relative_url }}" data-category="web">
      <div class="card-top"><span class="card-index">02</span><span class="tag">WEB EXPLOITATION</span></div>
      <h3>COLD OPEN</h3><p>A dormant spy station with no obvious entrance. A web investigation built around discovery, access, and making a hidden service reveal itself.</p>
      <div class="card-meta"><span class="difficulty">DIFFICULTY UNLISTED</span><span>POINTS UNLISTED</span></div><span class="card-arrow">↗</span>
    </a>
    <a class="challenge-card" href="{{ '/netacloud/README.html' | relative_url }}" data-category="web">
      <div class="card-top"><span class="card-index">03</span><span class="tag">WEB</span></div>
      <h3>NetaCloud</h3><p>Investigate a cloud-style web application by following its exposed functionality, application logic, and security boundaries.</p>
      <div class="card-meta"><span class="difficulty hard">HARD</span><span>792 PTS</span></div><span class="card-arrow">↗</span>
    </a>
    <a class="challenge-card" href="{{ '/obsidian/README.html' | relative_url }}" data-category="reverse">
      <div class="card-top"><span class="card-index">04</span><span class="tag">REVERSE ENGINEERING</span></div>
      <h3>Obsidian</h3><p>Take apart a stripped native binary and follow its licensing logic to understand how a valid key is constructed and checked.</p>
      <div class="card-meta"><span class="difficulty hard">HARD</span><span>1000 PTS</span></div><span class="card-arrow">↗</span>
    </a>
    <a class="challenge-card" href="{{ '/flag-graveyard/README.html' | relative_url }}" data-category="reverse">
      <div class="card-top"><span class="card-index">05</span><span class="tag">REVERSE ENGINEERING</span></div>
      <h3>Flag Graveyard</h3><p>Separate convincing decoys from the real logic inside a small ELF binary through static analysis and code navigation.</p>
      <div class="card-meta"><span class="difficulty medium">MEDIUM</span><span>527 PTS</span></div><span class="card-arrow">↗</span>
    </a>
    <a class="challenge-card" href="{{ '/rock-paper-printer/README.html' | relative_url }}" data-category="reverse">
      <div class="card-top"><span class="card-index">06</span><span class="tag">REVERSE ENGINEERING</span></div>
      <h3>Rock, Paper, Printer</h3><p>Study a game-like program, understand its internal scoring rules, and work out how its logic can be satisfied.</p>
      <div class="card-meta"><span class="difficulty medium">MEDIUM</span><span>532 PTS</span></div><span class="card-arrow">↗</span>
    </a>
    <a class="challenge-card" href="{{ '/the-log-storm/README.html' | relative_url }}" data-category="forensics">
      <div class="card-top"><span class="card-index">07</span><span class="tag">FORENSICS</span></div>
      <h3>The Log Storm</h3><p>Search a huge volume of noisy server logs for the one anomalous request that matters, separating signal from deliberate misdirection.</p>
      <div class="card-meta"><span class="difficulty hard">HARD</span><span>716 PTS</span></div><span class="card-arrow">↗</span>
    </a>
    <a class="challenge-card" href="{{ '/the-clockwork-exfiltration/README.html' | relative_url }}" data-category="forensics">
      <div class="card-top"><span class="card-index">08</span><span class="tag">FORENSICS</span></div>
      <h3>The Clockwork Exfiltration</h3><p>Work through a packet capture full of noise and decoys, correlate network protocols, and reconstruct a suspicious data transfer.</p>
      <div class="card-meta"><span class="difficulty hard">HARD</span><span>748 PTS</span></div><span class="card-arrow">↗</span>
    </a>
    <a class="challenge-card" href="{{ '/echoes-in-the-archive/README.html' | relative_url }}" data-category="forensics">
      <div class="card-top"><span class="card-index">09</span><span class="tag">MISC / FORENSICS</span></div>
      <h3>Echoes in the Archive</h3><p>Investigate a set of diagnostic snapshots that appear healthy on the surface but conceal an inconsistency in the archived evidence.</p>
      <div class="card-meta"><span class="difficulty medium">MEDIUM</span><span>600 PTS</span></div><span class="card-arrow">↗</span>
    </a>
    <a class="challenge-card" href="{{ '/hadal-iii-museum-of-things/README.html' | relative_url }}" data-category="forensics">
      <div class="card-top"><span class="card-index">10</span><span class="tag">FORENSICS / CRYPTO / RE</span></div>
      <h3>Hadal III: Museum of Things</h3><p>A multi-stage investigation connecting artifacts, receipts, repository history, and technical clues into one longer evidence chain.</p>
      <div class="card-meta"><span class="difficulty">DIFFICULTY UNLISTED</span><span>600 PTS</span></div><span class="card-arrow">↗</span>
    </a>
    <a class="challenge-card" href="{{ '/the-quiet-relay/README.html' | relative_url }}" data-category="forensics">
      <div class="card-top"><span class="card-index">11</span><span class="tag">FORENSICS</span></div>
      <h3>The Quiet Relay</h3><p>Trace a suspected data leak across a workstation image, a recovered database record, and DNS traffic.</p>
      <div class="card-meta"><span class="difficulty medium">MEDIUM</span><span>501 PTS</span></div><span class="card-arrow">↗</span>
    </a>
    <a class="challenge-card" href="{{ '/the-silent-wheels/README.html' | relative_url }}" data-category="crypto">
      <div class="card-top"><span class="card-index">12</span><span class="tag">CRYPTOGRAPHY</span></div>
      <h3>The Silent Wheels</h3><p>Analyze intercepted radio traffic across multiple days and investigate the structure behind a repeating ciphertext system.</p>
      <div class="card-meta"><span class="difficulty hard">HARD</span><span>950 PTS</span></div><span class="card-arrow">↗</span>
    </a>
    <a class="challenge-card" href="{{ '/operation-lost-himal/README.html' | relative_url }}" data-category="osint">
      <div class="card-top"><span class="card-index">13</span><span class="tag">OSINT</span></div>
      <h3>Operation Lost Himal</h3><p>Follow a missing travel blogger's digital footprint through a photograph, an online identity, and location-based clues.</p>
      <div class="card-meta"><span class="difficulty medium">MEDIUM</span><span>488 PTS</span></div><span class="card-arrow">↗</span>
    </a>
    <a class="challenge-card" href="{{ '/monday-mood/README.html' | relative_url }}" data-category="misc">
      <div class="card-top"><span class="card-index">14</span><span class="tag">MISC / STEGANOGRAPHY</span></div>
      <h3>Monday Mood</h3><p>Look beyond an ordinary-looking image and investigate the information concealed in its pixel data.</p>
      <div class="card-meta"><span class="difficulty easy">EASY</span><span>187 PTS</span></div><span class="card-arrow">↗</span>
    </a>
    <a class="challenge-card" href="{{ '/monday-mood-v2/README.html' | relative_url }}" data-category="misc">
      <div class="card-top"><span class="card-index">15</span><span class="tag">STEGANOGRAPHY / FILE CARVING</span></div>
      <h3>Monday Mood V2</h3><p>The sequel extends the image investigation with a hidden archive and a second layer of file analysis.</p>
      <div class="card-meta"><span class="difficulty medium">MEDIUM</span><span>470 PTS</span></div><span class="card-arrow">↗</span>
    </a>
  </div>
</section>

<section class="about-panel" id="about">
  <div class="intro-label">03 / CONNECT</div>
  <div class="about-panel-main">
    <h2>Find me around the internet<span class="hero-period">.</span></h2>
    <p>Follow the work, explore the repositories, or connect through the profiles below.</p>
    <div class="social-links">
      <a href="https://www.linkedin.com/in/sarthak-sharma-86864b398/" target="_blank" rel="noopener"><span class="social-icon">in</span><span><strong>LinkedIn</strong><small>Connect professionally</small></span><b>↗</b></a>
      <a href="https://github.com/jigufy" target="_blank" rel="noopener"><span class="social-icon social-github">⌘</span><span><strong>GitHub</strong><small>Explore projects and code</small></span><b>↗</b></a>
    </div>
  </div>
</section>
