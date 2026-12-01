---
title: Research overview
hide:
  - navigation
  - toc
---

<div class="cq-atlas">
<header class="atlas-cover">
<div class="atlas-intro">
<p class="atlas-credit">COMP 495 · Justin Owusu · UNC–Chapel Hill</p>
<h1>Cache side channels</h1>
<p>Two reads can return the same data at different speeds. What does that difference reveal about another program?</p>
<a class="atlas-action" href="flush-reload/">Explore FLUSH+RELOAD →</a>
</div>
<figure class="atlas-board" aria-label="Two programs share a cache. The highlighted row represents the monitored line X.">
<div class="atlas-cores"><span>Observer</span><span>Victim</span></div>
<div class="atlas-wires" aria-hidden="true"></div>
<div class="atlas-chip"><small>Shared cache</small><i></i><i></i><b>Line X</b><i></i></div>
<figcaption>One shared line, two programs</figcaption>
</figure>
</header>
<div class="atlas-gallery">
<a class="atlas-card" href="flush-reload/#step-through-a-cache-reload">
<div class="atlas-art atlas-bars"><div><span>Hit</span><i></i><b>42</b></div><div><span>Miss</span><i></i><b>186</b></div><small>Simulated reload cycles</small></div>
<h2>Compare two reloads ↗</h2><p>Follow the C example to see why the state before the read determines its latency.</p></a>
<a class="atlas-card" href="cache-quest.html"><div class="atlas-art atlas-arena" role="img" aria-label="Illustrated Cache Quest arena"></div><h2>Enter Cache Quest ↗</h2><p>Watch the shared line change and use the timing to predict the victim’s move.</p></a>
<a class="atlas-card" href="spectre/"><div class="atlas-art atlas-rollback"><div><span>Speculative result</span><s>Discarded</s></div><div><span>Cache trace</span><b>May persist</b></div></div><h2>Explore Spectre ↗</h2><p>See what the cache can remember after a processor discards speculative work.</p></a>
</div></div>
