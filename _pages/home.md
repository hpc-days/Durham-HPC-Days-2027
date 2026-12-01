---
layout: splash
permalink: /
hidden: true
---

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Source+Sans+3:wght@400;600;700;800&display=swap" rel="stylesheet">

{% comment %}
  Settings. While the 2027 programme is being built, these point at the 2026 files.
  Switch programme_collection to the 2027 version when available.
  event_date: ISO date/time for the countdown.
  Deadlines in "Key dates" must match /call-for-submissions/.
{% endcomment %}
{% assign programme_collection = "programme-days-2026" %}
{% assign show_sessions = false %}
{% assign video_id = "" %}
{% assign event_date = "2027-07-12T09:00:00" %}
{% assign allowed = "workshop,talk,keynote,tutorial" | split: "," %}
{% assign sessions = "" | split: "," %}
{% if show_sessions and site[programme_collection] %}
  {% assign sessions = site[programme_collection] | sort: "start_time" | where_exp: "item", "allowed contains item.category" %}
{% endif %}

<div class="hpc" id="hpc" data-date="{{ event_date }}">

  <header class="hpc-hero" id="top">
    <canvas class="hpc-net" aria-hidden="true"></canvas>
    <div class="hpc-in hpc-hero-in">
      <h1 data-reveal style="--i:1">Durham HPC Days 2027: <span class="hpc-h1-sub">Sustainable Computing for Science</span></h1>
      <p class="hpc-date" data-reveal style="--i:1">
        <span class="hpc-date-days">12 to 16</span>
        <span class="hpc-date-month">July 2027</span>
        <span class="hpc-date-count" id="hpc-count"></span>
      </p>

      <dl class="hpc-facts" data-reveal style="--i:3">
        <div><dt>Dates</dt><dd>Monday 12 to Friday 16 July 2027</dd></div>
        <div><dt>Location</dt><dd>Durham, United Kingdom</dd></div>
        <div><dt>Call for contributions</dt><dd>Open now · first deadline 25 January 2027</dd></div>
      </dl>

      <p class="hpc-actions" data-reveal style="--i:4">
        <a class="hpc-btn hpc-btn-white" href="{{ '/call-for-submissions/' | relative_url }}">Submit a contribution</a>
        <a class="hpc-btn hpc-btn-ghost" href="{{ '/past-hpc-days/' | relative_url }}">View previous editions</a>
        <a class="hpc-btn hpc-btn-ghost" href="{{ '/sponsors/' | relative_url }}">Become a sponsor</a>
      </p>
    </div>
    <a class="hpc-scroll" href="#about" aria-label="Scroll to content"><span></span></a>
  </header>

  <section class="hpc-section" id="about">
    <div class="hpc-in hpc-split">
      <div>
        <h2>Call for contributions</h2>
        <p>We are looking for workshops, tutorials, talks and posters. Everything goes through one submission form, where you choose your format and the area that fits best. Abstracts are limited to 300 words.</p>
        <p>Two members of the programme committee review each submission. Fit with the theme helps, but it isn’t required.</p>
        <p><a class="hpc-btn hpc-btn-white" href="{{ '/call-for-submissions/' | relative_url }}">Read the call</a></p>
      </div>
      <div>
        <h2>Key dates</h2>
        <ol class="hpc-dates">
          <li><span>1 December 2026</span>Call opens</li>
          <li class="hpc-deadline"><span>25 January 2027</span><strong>Deadline:</strong> workshops and tutorials</li>
          <li class="hpc-deadline"><span>12 March 2027</span><strong>Deadline:</strong> talks</li>
          <li class="hpc-deadline"><span>16 April 2027</span><strong>Deadline:</strong> posters</li>
          <li><span>14 May 2027</span>Final details due for workshops and tutorials</li>
          <li class="hpc-final"><span>12–16 July 2027</span>Durham HPC Days</li>
        </ol>
      </div>
    </div>
  </section>

  <section class="hpc-section hpc-alt" id="theme">
    <div class="hpc-in">
      <h2>Sustainable computing for science</h2>
      <p class="hpc-sub">Sustainability means something different to each of us, and all of it matters. These three areas are examples, not limits: we welcome any contribution relevant to HPC.</p>
      <div class="hpc-themes">
        <div class="hpc-theme">
          <h3>Systems and software</h3>
          <p>How we build and maintain efficient, reliable and sustainable computing systems and software.</p>
        </div>
        <div class="hpc-theme">
          <h3>AI and simulation</h3>
          <p>How we make scientific computing, simulation and AI more sustainable, effective and accessible.</p>
        </div>
        <div class="hpc-theme">
          <h3>People and communities</h3>
          <p>How we sustain the people, skills, knowledge and communities that make scientific computing possible.</p>
        </div>
      </div>
    </div>
  </section>

  <section class="hpc-section hpc-alt" id="programme">
    <div class="hpc-in">
      <h2 data-reveal>Explore the programme</h2>
      <p class="hpc-sub" data-reveal style="--i:1">Six ways to take part. Pick one to see what is planned.</p>
    </div>
    <div class="hpc-in hpc-tiles">
      <a class="hpc-tile t1" data-reveal style="--i:0" href="{{ '' | relative_url }}">
        <h3>Keynotes</h3>
        <p>Invited speakers on where HPC and research computing are heading.</p>
        <span class="hpc-go">Coming soon</span>
      </a>
      <a class="hpc-tile t2" data-reveal style="--i:1" href="{{ '' | relative_url }}">
        <h3>Tutorials</h3>
        <p>Hands-on sessions where you work through examples on real systems.</p>
        <span class="hpc-go">Coming soon</span>
      </a>
      <a class="hpc-tile t3" data-reveal style="--i:2" href="{{ '' | relative_url }}">
        <h3>Talks</h3>
        <p>Contributed presentations on applications, infrastructure and tools.</p>
        <span class="hpc-go">Coming soon</span>
      </a>
      <a class="hpc-tile t4" data-reveal style="--i:0" href="{{ '' | relative_url }}">
        <h3>Workshops</h3>
        <p>Longer, focused sessions on a single topic, led by the community.</p>
        <span class="hpc-go">Coming soon</span>
      </a>
      <a class="hpc-tile t5" data-reveal style="--i:1" href="{{ '' | relative_url }}">
        <h3>Meetings</h3>
        <p>Working meetings and user groups that run alongside the programme.</p>
        <span class="hpc-go">Coming soon</span>
      </a>
      <a class="hpc-tile t6" data-reveal style="--i:2" href="{{ '' | relative_url }}">
        <h3>Socials</h3>
        <p>Evening events and meals for meeting other attendees.</p>
        <span class="hpc-go">Coming soon</span>
      </a>
    </div>
  </section>

  {% if sessions.size > 0 %}
    <section class="hpc-section hpc-alt">
      <div class="hpc-in">
        <h2>Featured sessions</h2>
        <div class="hpc-filter" role="group" aria-label="Filter sessions">
          <button type="button" class="on" data-f="all">All</button>
          <button type="button" data-f="keynote">Keynotes</button>
          <button type="button" data-f="tutorial">Tutorials</button>
          <button type="button" data-f="talk">Talks</button>
          <button type="button" data-f="workshop">Workshops</button>
        </div>
        <ul class="hpc-cards">
          {% for s in sessions limit: 8 %}
            <li class="hpc-card hpc-{{ s.category | downcase }}" data-cat="{{ s.category | downcase }}">
              <a href="{{ s.url | relative_url }}">
                <span class="hpc-card-title">{{ s.title }}</span>
                <span class="hpc-card-meta">{{ s.day }}, {{ s.start_time }}–{{ s.end_time }}{% if s.room and s.room != "TBC" %}<br>{{ s.room }}{% endif %}</span>
              </a>
            </li>
          {% endfor %}
        </ul>
      </div>
    </section>
  {% endif %}


<!-- =====  
  <section class="hpc-section" id="watch">
    <div class="hpc-in hpc-split hpc-split-video">
      <div>
        {% if video_id != "" %}
          <button class="hpc-video" type="button" data-id="{{ video_id }}" aria-label="Play video" style="background-image:url('https://img.youtube.com/vi/{{ video_id }}/hqdefault.jpg')"><span class="hpc-play"></span></button>
        {% else %}
          <div class="hpc-video hpc-video-empty" role="img" aria-label="Video placeholder"><span class="hpc-play"></span><span class="hpc-video-note">2026 recap video coming soon</span></div>
        {% endif %}
      </div>
      <div>
        <h2>Watch</h2>
        <p>A short film from this year’s event will be added here. Until then, the 2025 recap shows what a week at HPC Days looks like.</p>
        <p><a class="hpc-btn hpc-btn-purple" href="https://youtu.be/wPjtwACmaUg">Watch the 2025 recap</a></p>
      </div>
    </div>
  </section>
===== -->
  <section class="hpc-section hpc-alt" id="previous">
    <div class="hpc-in hpc-split hpc-split-video">
      <div class="hpc-photo">
        <img src="{{ '/assets/images/eva-blue-banner.png' | relative_url }}" alt="Attendees in a session at a previous Durham HPC Days" loading="lazy">
      </div>
      <div>
        <h2>Previous editions</h2>
        <p>Highlights, photos and links to the full programmes and documentation from earlier years.</p>
        <p><a class="hpc-btn hpc-btn-white" href="{{ '/past-hpc-days/' | relative_url }}">Browse previous editions</a></p>
      </div>
    </div>
  </section>

</div>

<style>
html { background: #0E0812; }
body, h1, h2, h3, h4 { font-family: "Source Sans 3", system-ui, -apple-system, "Segoe UI", sans-serif; }
.page__content, .page__inner-wrap, .wrapper, .initial-content { max-width: 100% !important; padding-left: 0 !important; padding-right: 0 !important; margin-top: 0 !important; }

:root {
  --s-keynote:  #D79BDD;
  --s-tutorial: #5BB4E5;
  --s-talk:     #4FC3B0;
  --s-workshop: #F0B35E;
  --s-meeting:  #B5D96B;
  --s-social:   #E88FB4;
}
.hpc {
  --purple: #68246D; --purple-light: #C98ACF; --purple-soft: #EBD6EE;
  --bg: #0E0812; --alt: #160D1B; --card: #20132A; --line: #3E2A4B;
  --text: #F6F1F8; --muted: #B8A8C2; --ink: #1D0B20;
  position: relative; width: 100vw; margin-left: calc(50% - 50vw); overflow-x: clip;
  background: var(--bg); color: var(--text); font: 400 17px/1.6 "Source Sans 3", system-ui, sans-serif;
}
.hpc *, .hpc *:before, .hpc *:after { box-sizing: border-box; }
.hpc h1, .hpc h2, .hpc h3 { margin: 0 0 12px; color: var(--text); font-weight: 800; line-height: 1.15; border: 0; }
.hpc h2 { font-size: clamp(26px, 3vw, 32px); }
.hpc h3 { font-size: 20px; }
.hpc p { margin: 0 0 14px; color: var(--text); font-size: 17px; line-height: 1.65; }
.hpc ul, .hpc ol { list-style: none; margin: 0; padding: 0; }
.hpc a { color: var(--purple-light); text-underline-offset: 4px; }
.hpc a:hover { color: var(--purple-soft); }
.hpc a:focus-visible, .hpc button:focus-visible { outline: 3px solid var(--purple-soft); outline-offset: 3px; }
.hpc-in { max-width: 1100px; margin: auto; padding: 0 28px; }
.hpc .hpc-sub { max-width: 680px; margin-bottom: 28px; color: var(--muted); }

/* Buttons */
.hpc .hpc-btn { display: inline-block; padding: 10px 20px; border: 2px solid var(--purple); border-radius: 4px; font: 700 16px/1.3 inherit; text-decoration: none; }
.hpc .hpc-btn-white { background: #F3F0F6; border-color: #F3F0F6; color: var(--ink) !important; }
.hpc .hpc-btn-white:hover { background: var(--purple-soft); border-color: var(--purple-soft); }
.hpc .hpc-btn-purple { background: var(--purple); color: #fff !important; }
.hpc .hpc-btn-purple:hover { background: var(--purple-light); border-color: var(--purple-light); color: var(--ink) !important; }
.hpc .hpc-btn-ghost { background: transparent; border-color: rgba(255,255,255,.6); color: #fff !important; }
.hpc .hpc-btn-ghost:hover { background: rgba(255,255,255,.1); border-color: #fff; }
.hpc .hpc-actions { display: flex; flex-wrap: wrap; gap: 12px; margin: 28px 0 0; }

/* Hero */
.hpc-hero { position: relative; display: flex; align-items: flex-end; min-height: 78vh; padding: 90px 0 70px; overflow: hidden; background: url("https://github.com/mzhc13/Durham-HPC-Days-2027/blob/main/assets/images/2027.jpeg?raw=true") center 40% / cover no-repeat; }
.hpc-hero:before { content: ""; position: absolute; inset: 0; z-index: 0; background: linear-gradient(160deg, rgba(16,4,20,.97) 0%, rgba(40,13,46,.95) 55%, rgba(43,15,47,.92) 100%), linear-gradient(to top, var(--bg), transparent 30%); }
.hpc-net { position: absolute; inset: 0; z-index: 1; width: 100%; height: 100%; }
.hpc-hero-in { position: relative; z-index: 2; width: 100%; pointer-events: none; }
.hpc-hero-in a, .hpc-hero-in button { pointer-events: auto; }
.hpc-hero h1 { max-width: 1200px; margin-bottom: 18px; color: #fff; font-size: clamp(40px, 6vw, 90px); letter-spacing: -.025em; }
.hpc-h1-sub { display: block; margin-top: 6px; color: var(--purple-soft); font-size: .55em; font-weight: 700; letter-spacing: -.01em; }
.hpc-facts { display: flex; flex-wrap: wrap; gap: 16px 44px; max-width: 900px; margin: 0 0 28px; padding-top: 18px; border-top: 1px solid rgba(255,255,255,.3); }
.hpc-facts dt { color: var(--purple-soft); font-size: 14px; }
.hpc-facts dd { margin: 0; font-size: 17px; font-weight: 700; color: #fff; }
.hpc .hpc-actions { margin: 0; }
.hpc-scroll { position: absolute; bottom: 20px; left: 50%; z-index: 2; width: 26px; height: 42px; margin-left: -13px; border: 2px solid rgba(255,255,255,.55); border-radius: 14px; }
.hpc-scroll span { position: absolute; left: 50%; top: 8px; width: 4px; height: 8px; margin-left: -2px; background: #fff; border-radius: 2px; animation: hpc-dot 1.8s ease-in-out infinite; }
@keyframes hpc-dot { 0% { opacity: 0; transform: translateY(0); } 40% { opacity: 1; } 100% { opacity: 0; transform: translateY(14px); } }
.hpc .hpc-date { display: flex; flex-wrap: wrap; align-items: baseline; gap: 4px 14px; margin: 0 0 20px; padding-left: 16px; border-left: 4px solid var(--purple-light); }
.hpc .hpc-date-days  { color: #fff; font-size: clamp(36px, 5vw, 56px); font-weight: 800; letter-spacing: -.02em; line-height: 1; }
.hpc .hpc-date-month { color: var(--purple-soft); font-size: clamp(20px, 2.6vw, 28px); font-weight: 700; letter-spacing: .04em; text-transform: uppercase; }
.hpc .hpc-date-count { flex-basis: 100%; color: var(--muted); font-size: 15px; font-weight: 600; }
.hpc .hpc-date-count:empty { display: none; }
.js .hpc [data-reveal] { opacity: 0; transform: translateY(16px); transition: opacity .55s ease, transform .55s ease; transition-delay: calc(var(--i,0) * 70ms); }
.js .hpc [data-reveal].in { opacity: 1; transform: none; }
@media (prefers-reduced-motion: reduce) {
  .js .hpc [data-reveal] { opacity: 1; transform: none; transition: none; }
  .hpc-scroll span { display: none; }
  .hpc *, .hpc *:before, .hpc *:after { transition: none !important; animation: none !important; }
}

/* Sections */
.hpc-section { padding: 68px 0; background: var(--bg); }
.hpc-alt { background: var(--alt); }
.hpc-split { display: grid; grid-template-columns: 1.2fr 1fr; gap: 32px 64px; align-items: start; }
.hpc-split-video { grid-template-columns: 1.25fr 1fr; align-items: center; }

/* Key dates */
.hpc-dates { margin-left: 6px; border-left: 2px solid var(--line); }
.hpc-dates li { position: relative; padding: 0 0 18px 26px; font-weight: 600; line-height: 1.4; }
.hpc-dates li:last-child { padding-bottom: 0; }
.hpc-dates li:before { content: ""; position: absolute; left: -8px; top: 4px; width: 14px; height: 14px; border-radius: 50%; background: var(--bg); border: 2px solid var(--purple-light); }
.hpc-dates li.hpc-deadline:before, .hpc-dates li.hpc-final:before { background: var(--purple-light); }
.hpc-dates span { display: block; margin-bottom: 2px; color: var(--muted); font-size: 14px; font-weight: 400; }
.hpc-dates strong { color: var(--purple-soft); }
.hpc-dates li.hpc-final { font-weight: 800; }

/* Theme areas */
.hpc-themes { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 32px; }
.hpc-theme { padding-top: 16px; border-top: 3px solid var(--purple-light); }
.hpc-theme:nth-child(1) { border-top-color: var(--s-talk); }
.hpc-theme:nth-child(2) { border-top-color: var(--s-tutorial); }
.hpc-theme:nth-child(3) { border-top-color: var(--s-social); }
.hpc .hpc-theme p { margin: 0; color: var(--muted); }

/* Programme tiles */
.hpc-tiles { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 18px; }
.hpc a.hpc-tile { --c: var(--purple-light); position: relative; display: flex; flex-direction: column; justify-content: flex-end; min-height: 220px; padding: 26px 26px 24px; overflow: hidden; background: var(--card); border: 1px solid var(--line); color: var(--text); text-decoration: none; transition: box-shadow .3s ease, background-color .4s ease, border-color .3s ease; }
.hpc .hpc-tile h3 { font-size: 26px; color: #fff; transition: color .3s ease; }
.hpc .hpc-tile p { margin-bottom: 16px; color: #D7E2EA; font-size: 16px; transition: color .3s ease; }
.hpc .hpc-go { color: #fff; font-weight: 700; font-size: 15px; transition: color .3s ease; }
.hpc .hpc-go::after { content: "→"; display: inline-block; margin-left: 8px; transition: transform .3s ease; }
.hpc .hpc-tile:hover .hpc-go::after { transform: translateX(6px); }
.hpc a.hpc-tile:hover, .hpc a.hpc-tile:focus-visible { transform: translateY(-5px); background-color: var(--c); border-color: var(--c); box-shadow: 0 14px 32px rgba(0,0,0,.4); }
.hpc a.hpc-tile:hover h3, .hpc a.hpc-tile:hover p, .hpc a.hpc-tile:hover .hpc-go,
.hpc a.hpc-tile:focus-visible h3, .hpc a.hpc-tile:focus-visible p, .hpc a.hpc-tile:focus-visible .hpc-go { color: var(--ink); }
.hpc a.hpc-tile.t1 { --c: var(--s-keynote); }
.hpc a.hpc-tile.t2 { --c: var(--s-tutorial); }
.hpc a.hpc-tile.t3 { --c: var(--s-talk); }
.hpc a.hpc-tile.t4 { --c: var(--s-workshop); }
.hpc a.hpc-tile.t5 { --c: var(--s-meeting); }
.hpc a.hpc-tile.t6 { --c: var(--s-social); }
.js .hpc a.hpc-tile.in:hover, .js .hpc a.hpc-tile.in:focus-visible { transform: translateY(-5px); }

/* Video and photo */
.hpc-video { position: relative; display: block; width: 100%; aspect-ratio: 16/9; padding: 0; border: 1px solid var(--line); overflow: hidden; background: var(--card) center/cover no-repeat; cursor: pointer; }
.hpc-video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }
.hpc-video-empty { display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 14px; cursor: default; }
.hpc-video-note { color: var(--muted); font-size: 15px; font-weight: 600; }
.hpc-play { position: relative; display: block; width: 58px; height: 58px; border: 2px solid #fff; border-radius: 50%; background: var(--purple); }
.hpc-play:after { content: ""; position: absolute; top: 15px; left: 22px; border: 12px solid transparent; border-right: 0; border-left: 18px solid #fff; }
.hpc-video:not(.hpc-video-empty) .hpc-play { position: absolute; top: 50%; left: 50%; margin: -29px 0 0 -29px; }
.hpc-photo img { display: block; width: 100%; height: 320px; object-fit: cover; border: 1px solid var(--line); }

/* Featured sessions (only when show_sessions is true) */
.hpc-filter { display: flex; flex-wrap: wrap; gap: 8px; margin: 0 0 20px; }
.hpc-filter button { padding: 6px 14px; border: 1px solid var(--line); border-radius: 4px; background: transparent; color: var(--text); font: 600 15px inherit; cursor: pointer; }
.hpc-filter button.on { background: var(--purple); border-color: var(--purple); }
.hpc-cards { display: grid; grid-template-columns: repeat(auto-fill, minmax(230px, 1fr)); gap: 16px; }
.hpc-card { background: var(--card); border: 1px solid var(--line); border-top: 4px solid var(--session-colour, var(--purple-light)); }
.hpc-card[hidden] { display: none; }
.hpc .hpc-card a { display: flex; flex-direction: column; height: 100%; padding: 16px; color: var(--text); text-decoration: none; }
.hpc-card-title { margin-bottom: 10px; font-size: 17px; font-weight: 700; line-height: 1.4; }
.hpc-card-meta { margin-top: auto; color: var(--muted); font-size: 14px; }
.hpc-keynote { --session-colour: var(--s-keynote); }
.hpc-tutorial { --session-colour: var(--s-tutorial); }
.hpc-talk { --session-colour: var(--s-talk); }
.hpc-workshop { --session-colour: var(--s-workshop); }

@media (max-width: 900px) { .hpc-tiles { grid-template-columns: repeat(2, minmax(0,1fr)); } }
@media (max-width: 800px) {
  .hpc-in { padding: 0 20px; }
  .hpc-hero { min-height: 0; padding: 70px 0; }
  .hpc-scroll { display: none; }
  .hpc-section { padding: 48px 0; }
  .hpc-split, .hpc-split-video, .hpc-themes, .hpc-tiles { grid-template-columns: 1fr; }
  .hpc a.hpc-tile { min-height: 170px; }
  .hpc-photo img { height: 210px; }
}
</style>

<script>
(function () {
  var root = document.getElementById('hpc');
  if (!root) return;
  var $ = function (s) { return root.querySelector(s); };
  var $$ = function (s) { return Array.prototype.slice.call(root.querySelectorAll(s)); };

  document.documentElement.classList.add('js');
  var reduce = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;

  /* Reveal on scroll (hero) */
  var items = $$('[data-reveal]');
  if ('IntersectionObserver' in window && !reduce) {
    var io = new IntersectionObserver(function (es) {
      es.forEach(function (e) { if (e.isIntersecting) { e.target.classList.add('in'); io.unobserve(e.target); } });
    }, { threshold: .12, rootMargin: '0px 0px -40px 0px' });
    items.forEach(function (el) { io.observe(el); });
  } else { items.forEach(function (el) { el.classList.add('in'); }); }

  /* Countdown */
  var cd = $('#hpc-count'), iso = root.getAttribute('data-date');
  if (cd && iso) {
    var target = new Date(iso).getTime();
    if (!isNaN(target)) {
      var tick = function () {
        var d = target - Date.now();
        if (d <= 0) { cd.textContent = 'Happening now'; return; }
        var days = Math.floor(d / 864e5), h = Math.floor(d % 864e5 / 36e5);
        cd.textContent = days + ' days ' + h + ' h to go';
      };
      tick(); setInterval(tick, 60000);
    }
  }

  /* Session filter */
  var fbtns = $$('.hpc-filter button');
  fbtns.forEach(function (b) {
    b.addEventListener('click', function () {
      var f = b.getAttribute('data-f');
      fbtns.forEach(function (x) { x.classList.toggle('on', x === b); });
      $$('.hpc-card').forEach(function (c) { c.hidden = f !== 'all' && c.getAttribute('data-cat') !== f; });
    });
  });

  /* Video */
  var v = $('button.hpc-video');
  if (v) v.addEventListener('click', function () {
    var f = document.createElement('iframe');
    f.src = 'https://www.youtube-nocookie.com/embed/' + v.getAttribute('data-id') + '?autoplay=1&rel=0';
    f.allow = 'autoplay; encrypted-media; picture-in-picture; fullscreen';
    f.allowFullscreen = true; f.title = 'Event video';
    v.innerHTML = ''; v.style.backgroundImage = 'none'; v.appendChild(f);
  });
  /* Hero compute-cluster canvas */
  var cv = $('.hpc-net'), hero = $('.hpc-hero');
  if (cv && cv.getContext) {
    var ctx = cv.getContext('2d'), W, H, cell, cols, rows, act, tint, ok, jobs = [];
    var mouse = { x: -999, y: -999 }, running = true, frame = 0;
    var pal = ['215,155,221', '91,180,229', '79,195,176', '240,179,94', '181,217,107', '232,143,180'];

    function size() {
      var r = hero.getBoundingClientRect(), dpr = Math.min(window.devicePixelRatio || 1, 2);
      W = r.width; H = r.height;
      cv.width = W * dpr; cv.height = H * dpr; ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      cell = W < 680 ? 22 : 30;
      cols = Math.ceil(W / cell); rows = Math.ceil(H / cell);
      act = new Float32Array(cols * rows);
      tint = new Uint8Array(cols * rows);
      ok = new Uint8Array(cols * rows);
      jobs = [];

      var topLimit = H * (W < 680 ? .14 : .12);
      var side = Math.max(0, (W - 1100) / 2);
      for (var y = 0; y < rows; y++) for (var x = 0; x < cols; x++) {
        var inTop = (y + 1) * cell <= topLimit;
        var inSide = (x + 1) * cell <= side || x * cell >= W - side;
        ok[y * cols + x] = (inTop || inSide) ? 1 : 0;
      }
      if (reduce) { for (var k = 0; k < 14; k++) spawn(true); draw(); }
    }

    function fits(x, y, w, h) {
      for (var j = 0; j < w * h; j++) if (!ok[(y + Math.floor(j / w)) * cols + x + j % w]) return false;
      return true;
    }

    function spawn(still) {
      for (var t = 0; t < 12; t++) {
        var w = 2 + Math.floor(Math.random() * 4), h = 1 + Math.floor(Math.random() * 3);
        if (cols <= w || rows <= h) return;
        var x = Math.floor(Math.random() * (cols - w)), y = Math.floor(Math.random() * (rows - h));
        if (!fits(x, y, w, h)) continue;
        var life = 260 + Math.random() * 320;
        jobs.push({ x: x, y: y, w: w, h: h, c: Math.floor(Math.random() * pal.length), age: still ? life / 2 : 0, life: life });
        return;
      }
    }

    function draw() {
      ctx.clearRect(0, 0, W, H);
      var i, j, idx;

      for (i = jobs.length - 1; i >= 0; i--) {
        var jb = jobs[i];
        if (!reduce) jb.age++;
        if (jb.age >= jb.life) { jobs.splice(i, 1); continue; }
        var env = Math.min(1, jb.age / 20) * Math.min(1, (jb.life - jb.age) / 50);
        for (j = 0; j < jb.w * jb.h; j++) {
          var cx = jb.x + j % jb.w, cy = jb.y + Math.floor(j / jb.w);
          idx = cy * cols + cx;
          var v = (.5 + .4 * ((cx * 7 + cy * 13) % 5) / 4) * env;
          if (v > act[idx]) { act[idx] = v; tint[idx] = jb.c; }
        }
      }

      if (mouse.x > 0 && !reduce) {
        var R = 110, c0 = Math.max(0, Math.floor((mouse.x - R) / cell)), c1 = Math.min(cols - 1, Math.floor((mouse.x + R) / cell));
        var r0 = Math.max(0, Math.floor((mouse.y - R) / cell)), r1 = Math.min(rows - 1, Math.floor((mouse.y + R) / cell));
        for (var ry = r0; ry <= r1; ry++) for (var cx2 = c0; cx2 <= c1; cx2++) {
          idx = ry * cols + cx2;
          var d = Math.hypot((cx2 + .5) * cell - mouse.x, (ry + .5) * cell - mouse.y);
          var k = ok[idx] ? .6 : .3;
          if (d < R) { var hv = k * (1 - d / R); if (hv > act[idx]) { act[idx] = hv; tint[idx] = 0; } }
        }
      }

      var s = cell - 5;
      for (var y = 0; y < rows; y++) for (var x = 0; x < cols; x++) {
        idx = y * cols + x;
        ctx.fillStyle = 'rgba(255,255,255,.05)';
        ctx.fillRect(x * cell + 2.5, y * cell + 2.5, s, s);
        if (act[idx] > .02) {
          ctx.fillStyle = 'rgba(' + pal[tint[idx]] + ',' + (act[idx] * .7) + ')';
          ctx.fillRect(x * cell + 2.5, y * cell + 2.5, s, s);
          if (!reduce) act[idx] *= .965;
        }
      }
    }

    function loop() {
      if (!running) return;
      frame++;
      if (frame % 30 === 0 && jobs.length < 12) spawn();
      draw();
      requestAnimationFrame(loop);
    }

    hero.addEventListener('mousemove', function (e) { var r = hero.getBoundingClientRect(); mouse.x = e.clientX - r.left; mouse.y = e.clientY - r.top; });
    hero.addEventListener('mouseleave', function () { mouse.x = mouse.y = -999; });
    window.addEventListener('resize', size);
    size();
    if (!reduce) {
      if ('IntersectionObserver' in window) {
        new IntersectionObserver(function (es) {
          var vis = es[0].isIntersecting;
          if (vis && !running) { running = true; loop(); } else if (!vis) running = false;
        }).observe(hero);
      }
      loop();
    }
  }
})();
</script>