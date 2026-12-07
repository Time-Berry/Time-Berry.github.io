
---
layout: null
title: TIME AURA | Beyond the Boundaries
description: Explore time, space, physics, science and technology.
---

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#080d12">
  <meta name="description" content="TIME AURA — Explore time, space, science, physics and technology.">

  <title>TIME AURA — Beyond the Boundaries</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=Orbitron:wght@500;600;700;800&display=swap" rel="stylesheet">

  <link rel="stylesheet" href="{{ '/assets/css/style.css' | relative_url }}">
  <script src="{{ '/assets/js/script.js' | relative_url }}" defer></script>
</head>

<body>

<div class="scroll-progress" id="scrollProgress"></div>

<header class="header">
  <a href="#home" class="brand">
    <span class="brand-symbol">T</span>
    <span>TIME <b>AURA</b></span>
  </a>

  <button class="menu-toggle" id="menuToggle" aria-label="Toggle navigation">
    ☰
  </button>

  <nav class="navigation" id="navigation">
    <a href="#home">Home</a>
    <a href="#articles">Articles</a>
    <a href="#universe">Universe</a>
    <a href="#about">About</a>
  </nav>

  <a href="#articles" class="header-button">Explore <span>↗</span></a>
</header>

<main>

  <!-- HERO -->
  <section class="hero" id="home">
    <div class="hero-orb orb-one"></div>
    <div class="hero-orb orb-two"></div>
    <div class="hero-grid"></div>

    <div class="hero-content reveal">
      <div class="eyebrow">
        <span class="live-dot"></span>
        A UNIVERSE OF KNOWLEDGE
      </div>

      <h1>
        GO BEYOND<br>
        WHAT YOU <span>KNOW.</span>
      </h1>

      <p class="hero-description">
        The universe is full of questions.
        TIME AURA is a place to explore them —
        from the mysteries of time to the future of technology.
      </p>

      <div class="hero-actions">
        <a href="#articles" class="button-primary">Read Articles ↗</a>
        <a href="#universe" class="button-secondary">Explore Universe</a>
      </div>

      <div class="hero-stats">
        <div><strong>01</strong><span>Curiosity</span></div>
        <div><strong>∞</strong><span>Possibilities</span></div>
        <div><strong>01</strong><span>Universe</span></div>
      </div>
    </div>

    <div class="hero-visual reveal">
      <div class="planet-ring ring-one"></div>
      <div class="planet-ring ring-two"></div>
      <div class="planet">
        <div class="planet-shine"></div>
      </div>
      <div class="planet-label">EXPLORE THE UNKNOWN</div>
    </div>
  </section>

  <!-- ARTICLES -->
  <section class="section articles-section" id="articles">
    <div class="section-heading reveal">
      <div>
        <div class="section-tag">THE KNOWLEDGE ARCHIVE / 01</div>
        <h2>Explore <span>Articles.</span></h2>
        <p>Ideas, discoveries and thoughts worth exploring.</p>
      </div>
      <div class="archive-mark">A / 01</div>
    </div>

    <div class="article-toolbar reveal">
      <div class="search-box">
        <span>⌕</span>
        <input type="search" id="articleSearch"
          placeholder="Search articles, science, space...">
      </div>
      <span class="article-count" id="articleCount">
        {{ site.posts.size }} ARTICLES
      </span>
    </div>

    <div class="article-grid" id="articleGrid">

      {% assign articles = site.posts %}

      {% for post in articles %}
      <article class="article-card reveal">
        <div class="article-topline">
          <span class="article-category">
            {% if post.categories.size > 0 %}
              {{ post.categories | first }}
            {% else %}
              TIME AURA JOURNAL
            {% endif %}
          </span>
          <span class="article-number">
            {% assign article_number = forloop.index %}
            {% if article_number < 10 %}0{% endif %}{{ article_number }}
          </span>
        </div>

        <div class="article-icon">✦</div>

        <h3>
          <a href="{{ post.url | relative_url }}">
            {{ post.title | escape }}
          </a>
        </h3>

        <p class="article-excerpt">
          {{ post.excerpt | strip_html | normalize_whitespace | truncate: 145 }}
        </p>

        <div class="article-footer">
          <time datetime="{{ post.date | date_to_xmlschema }}">
            {{ post.date | date: "%d %b %Y" }}
          </time>
          <a href="{{ post.url | relative_url }}" class="read-link">
            READ ARTICLE <span>↗</span>
          </a>
        </div>
      </article>
      {% endfor %}

    </div>

    {% if site.posts.size == 0 %}
    <div class="empty-articles" id="emptyArticles">
      <div class="empty-icon">✧</div>
      <h3>Your knowledge archive starts here.</h3>
      <p>No articles have been published yet. Add your first post inside the <code>_posts</code> folder.</p>
    </div>
    {% endif %}

    <div class="no-results" id="noResults" hidden>
      No matching articles found. Try another search.
    </div>
  </section>

  <!-- UNIVERSE -->
  <section class="section universe-section" id="universe">
    <div class="section-heading reveal">
      <div>
        <div class="section-tag">THE INFINITE FRONTIER / 02</div>
        <h2>Enter the <span>Universe.</span></h2>
        <p>Some of the biggest questions begin with curiosity.</p>
      </div>
    </div>

    <div class="universe-grid">
      <a href="#articles" class="universe-card card-green reveal">
        <span class="universe-number">01 / TIME</span>
        <div class="universe-icon">◷</div>
        <h3>The Nature of Time</h3>
        <p>Time, time travel, time dilation and the mysteries of reality.</p>
        <span class="card-arrow">↗</span>
      </a>

      <a href="#articles" class="universe-card card-blue reveal">
        <span class="universe-number">02 / SPACE</span>
        <div class="universe-icon">✧</div>
        <h3>Beyond Earth</h3>
        <p>Black holes, galaxies, stars and the vastness of space.</p>
        <span class="card-arrow">↗</span>
      </a>

      <a href="#articles" class="universe-card card-gold reveal">
        <span class="universe-number">03 / PHYSICS</span>
        <div class="universe-icon">⌬</div>
        <h3>Rules of Reality</h3>
        <p>Relativity, quantum physics and fundamental laws.</p>
        <span class="card-arrow">↗</span>
      </a>

      <a href="#articles" class="universe-card card-purple reveal">
        <span class="universe-number">04 / TECHNOLOGY</span>
        <div class="universe-icon">⌘</div>
        <h3>The Future</h3>
        <p>Programming, artificial intelligence and new inventions.</p>
        <span class="card-arrow">↗</span>
      </a>
    </div>
  </section>

  <!-- ABOUT -->
  <section class="section about-section" id="about">
    <div class="about-panel reveal">
      <div class="about-left">
        <div class="section-tag">THE MIND BEHIND THE PROJECT / 03</div>
        <h2>Curiosity has<br>no <span>limits.</span></h2>
      </div>

      <div class="about-right">
        <p>
          TIME AURA is a personal knowledge space built around
          science, physics, time, space and technology.
        </p>
        <p>
          Its purpose is simple: learn deeply, question ideas,
          explore concepts and share knowledge with others.
        </p>
        <a href="#articles" class="text-link">DISCOVER THE JOURNEY ↗</a>
      </div>
    </div>
  </section>

  <!-- FINAL CTA -->
  <section class="final-section reveal">
    <div class="final-glow"></div>
    <div class="section-tag">THE NEXT DISCOVERY IS WAITING</div>
    <h2>STAY CURIOUS.<br><span>KEEP EXPLORING.</span></h2>
    <a href="#articles" class="button-primary">Explore the Archive ↗</a>
  </section>

</main>

<footer class="footer">
  <a href="#home" class="brand">
    <span class="brand-symbol">T</span>
    <span>TIME <b>AURA</b></span>
  </a>
  <p>Exploring ideas beyond boundaries.</p>
  <span>© <span id="currentYear"></span> TIME AURA</span>
</footer>

</body>
</html>
