---
layout: default
title: About
permalink: /
home_work_brand: true
selected_papers: true
description: Noah Flynn builds production AI systems, agentic research workflows, and machine learning tools for drug discovery.
---

<div class="home-redesign">
  <section class="home-hero">
    <div class="home-hero-copy">
      <p class="eyebrow home-hero-eyebrow">Senior Research Scientist · Google Cloud AI · Gemini Enterprise</p>
      <h1 class="home-hero-title">AI Systems for <span class="home-hero-highlight">Agents, Science, and Medicine.</span></h1>
    </div>
    <aside class="home-hero-aside" aria-label="Portrait">
      <img
        class="home-hero-photo"
        src="{{ '/0062Flynn_Noah-Retouched.png' | relative_url }}"
        alt="Noah Flynn"
      >
    </aside>
    <div class="home-hero-bottom">
      <p class="home-hero-lead">
        I build production AI systems for agents and scientific work, write practical machine learning for drug discovery, and teach molecular software engineering.
      </p>
      <div class="home-hero-actions">
        <a class="brand-button-primary" href="{{ '/blog/' | relative_url }}">Read Blog &rarr;</a>
        <a class="brand-button-ghost" href="{{ '/book/' | relative_url }}">Book &rarr;</a>
        <a class="brand-button-ghost" href="{{ '/cv/' | relative_url }}">CV &rarr;</a>
        <span class="home-hero-social" aria-label="Social links">{% include social.liquid %}</span>
      </div>
    </div>
  </section>

  {% include book-band.html %}

  <section class="home-section" aria-labelledby="latest-posts-heading">
    <div class="home-section-header">
      <div>
        {% include eyebrow.html text="Blog" %}
        <h2 id="latest-posts-heading">Latest Posts</h2>
      </div>
      <div class="home-section-links">
        <a class="home-section-link" href="{{ '/blog/' | relative_url }}">All posts &rarr;</a>
        <a class="home-section-link" href="{{ '/feed.xml' | relative_url }}">RSS &rarr;</a>
        <a class="home-section-link" href="{{ site.substack_url }}" target="_blank" rel="noopener">Substack &rarr;</a>
      </div>
    </div>
    {% include latest_posts.liquid %}
  </section>

  <section class="home-bio" aria-labelledby="bio-heading">
    <div class="home-bio-header">
      {% include eyebrow.html text="About" %}
      <h2 id="bio-heading">Noah Flynn</h2>
    </div>
    <div class="home-bio-copy">
      <p>
        I am a Senior Research Scientist at Google Cloud AI, where I work on Gemini Enterprise. My current work focuses on agentic AI systems for deep research, coding, and data science workflows: the practical pieces of getting models to reason over long context, use tools, and produce work people can trust.
      </p>
      <p>
        Before Google, I was an Applied Scientist at AWS Agentic AI and a Research Scientist on Amazon's Alexa and AGI team, where I contributed to the Amazon Nova model family. Across those roles, I worked on foundation model adaptation, tool use, evaluation, multilingual data selection, and production release cycles.
      </p>
      <p>
        My scientific background is in deep learning for drug discovery. I earned my PhD in Computational Biology at Washington University in St. Louis, with research on graph neural networks for drug metabolism and toxicity, and I have worked at AbbVie and Merck on gene regulatory network analysis and generative compound design.
      </p>
      <p>
        I teach graduate machine learning and cheminformatics at UC Berkeley, and wrote <a href="{{ '/book/' | relative_url }}">Build AI Drug Discovery Pipelines</a> to make that intersection easier to enter. I am always glad to hear from people building at the boundary of agentic AI, computational drug discovery, and scientific software.
      </p>
      <p>
        Away from work, I like skiing around Lake Tahoe, traveling to new places to scuba dive, and finding excuses to be a beginner again.
      </p>
      <div class="home-bio-cta">
        <p>Working on a research collaboration, invited talk, or teaching project around AI systems or computational drug discovery?</p>
        <div class="home-bio-cta-actions">
          <a class="brand-button-primary" href="mailto:{{ site.email | encode_email }}">Email Me &rarr;</a>
          <a class="brand-button-ghost" href="https://www.linkedin.com/in/{{ site.linkedin_username }}" target="_blank" rel="noopener">LinkedIn &rarr;</a>
        </div>
      </div>
    </div>
    <div class="home-bio-focus" aria-labelledby="current-focus-heading">
      <h3 class="home-bio-subheading" id="current-focus-heading">Current Focus</h3>
      <div class="now-grid">
        <div class="now-item">
          <span class="now-item-label">Research</span>
          <p>Long-context reasoning, tool use, and evaluation for Gemini Enterprise agents at Google Cloud AI.</p>
        </div>
        <div class="now-item">
          <span class="now-item-label">Writing</span>
          <p>Wrapping up <em>Build AI Drug Discovery Pipelines</em> for Manning release alongside technical essays on ML for pharma.</p>
        </div>
        <div class="now-item">
          <span class="now-item-label">Teaching</span>
          <p>Leading UC Berkeley's CHEM 274B and mentoring MSSE capstones in RDKit, PyTorch, and molecular ML.</p>
        </div>
      </div>
    </div>
  </section>

  <section class="home-section" aria-labelledby="selected-work-heading">
    <div class="home-section-header">
      <div>
        {% include eyebrow.html text="Selected Work" %}
        <h2 id="selected-work-heading">Research, Teaching, and Tools</h2>
      </div>
    </div>
    <div class="work-list">
      {% include work-row.html year="2026" title="Build AI Drug Discovery Pipelines" venue="Manning" type="Book" href="/book/" %}
      {% include work-row.html year="2026" title="DREAM" venue="ACL" type="Paper" href="/publications/#li2026dreambench" %}
      {% include work-row.html year="2026" title="COMPASS" venue="TMLR / arXiv" type="Paper" href="/publications/#flynn2025compass" %}
      {% include work-row.html year="2025" title="Designing Medicines from Scratch" venue="PyTorch Conference" type="Talk" href="/talks/" %}
      {% include work-row.html year="2024" title="Amazon Nova Family of Models" venue="Amazon AGI" type="Model" href="/publications/#amazonnova2024" %}
      {% include work-row.html year="2024" title="ML + cheminformatics teaching" venue="UC Berkeley" type="Teaching" href="/teaching/" %}
    </div>
  </section>

  <section class="home-section" aria-labelledby="community-heading">
    <div class="home-section-header">
      <div>
        {% include eyebrow.html text="Community" %}
        <h2 id="community-heading">Select Projects I've Enjoyed Beyond My Day Job</h2>
      </div>
    </div>
    <p>
      I spend a lot of time outside my day job helping people take technical work and make it teachable or fundable.
    </p>
    <div class="work-list">
      <div class="work-row work-row--static">
        <span class="work-row-year">2025</span>
        <span class="work-row-main">
          <span class="work-row-title">Berkeley SkyDeck Technical Advisor</span>
          <span class="work-row-description">Advising early-stage founders where AI, science, technical strategy, and product judgment meet.</span>
        </span>
        <span class="work-row-meta">Berkeley, CA</span>
        <span class="work-row-type">Advising</span>
      </div>
      <div class="work-row work-row--static">
        <span class="work-row-year">2022</span>
        <span class="work-row-main">
          <span class="work-row-title">Boston University New Venture Competition</span>
          <span class="work-row-description">Turned my PhD research into a B2B commercialization proposal. Won 1st place and $20K in pre-seed funding.</span>
        </span>
        <span class="work-row-meta">Boston, MA</span>
        <span class="work-row-type">Venture</span>
      </div>
      <div class="work-row work-row--static">
        <span class="work-row-year">2016-2017</span>
        <span class="work-row-main">
          <span class="work-row-title">Director, UIUC Engineering Open House</span>
          <span class="work-row-description">Ran an educational nonprofit and public engineering showcase: hands-on demos, student teams, community outreach.</span>
        </span>
        <span class="work-row-meta">Champaign, IL</span>
        <span class="work-row-type">Community</span>
      </div>
    </div>
  </section>

  <section class="home-publications" aria-labelledby="selected-publications-heading">
    <div class="home-section-header">
      <div>
        {% include eyebrow.html text="Selected Publications" %}
        <h2 id="selected-publications-heading">Recent Publication Highlights</h2>
      </div>
      <a class="home-section-link" href="{{ '/publications/' | relative_url }}">All publications &rarr;</a>
    </div>
    {% include selected_papers.liquid %}
  </section>
</div>
