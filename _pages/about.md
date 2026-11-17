---
permalink: /
title: "About"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<section class="home-section home-section--intro" markdown="1">

## <span class="section-icon"><i class="fa-solid fa-user" aria-hidden="true"></i></span>About

I am a **Ph.D. candidate in Transportation at KAIST**, advised by [Prof. Tiantian Chen](https://sites.google.com/view/chentiantian/home), and currently a **Visiting Ph.D. Student at MIT**, working with [Prof. Jinhua Zhao](https://mobility.mit.edu/people/jinhua-zhao/).
{: .lead}

My Ph.D. research focuses on **human-centered autonomous mobility**, developing multimodal and agentic AI methods for safety-aware reasoning, personalized assistance, and human–autonomy interaction. My work combines foundation models, reinforcement learning-based post-training, and human-centered evaluation, primarily in intelligent vehicles.

At MIT, I am extending my research toward **human–autonomy coordination**, studying how people respond and adapt to autonomous vehicles in shared environments. Looking ahead, I am interested in extending these approaches to interactive mobile robotics and embodied autonomous systems.

<div class="postdoc-callout">
  <div class="postdoc-callout__body">
    <p class="postdoc-callout__tag"><span class="postdoc-callout__dot" aria-hidden="true"></span>Open to work</p>
    <p class="postdoc-callout__title">I am seeking postdoctoral opportunities starting in Fall 2027.</p>
    <p class="postdoc-callout__text">Happy to connect about human-centered AI, human–AI interaction, and human–autonomy coordination.</p>
  </div>
  <div class="postdoc-callout__actions">
    <a class="postdoc-callout__btn" href="mailto:zixuan72@mit.edu"><i class="fa-solid fa-envelope" aria-hidden="true"></i> Email</a>
    <a class="postdoc-callout__btn" href="/cv/"><i class="fa-solid fa-file-lines" aria-hidden="true"></i> CV</a>
  </div>
</div>

</section>

<section class="home-section" markdown="1">

## <span class="section-icon"><i class="fa-solid fa-flask" aria-hidden="true"></i></span>Research

My research connects three areas: **safety-aware intelligence**, **adaptive human–autonomy interaction**, and **coordination in shared mobility environments**.
{: .section-intro}

<div class="research-grid">
  <div class="research-card research-card--1">
    <span class="research-card__icon"><i class="fa-solid fa-shield-heart" aria-hidden="true"></i></span>
    <h3 class="research-card__title"><span class="research-card__num">01</span>Safety-Aware Multimodal Reasoning</h3>
    <p class="research-card__question">How can autonomous systems understand complex environments and prioritize safety-critical risks?</p>
    <p class="research-card__label">Research focus</p>
    <ul class="research-card__focus">
      <li>Vision–language models for traffic scene understanding and hazard reasoning</li>
      <li>Safety-oriented reinforcement learning and model post-training</li>
      <li>Risk-sensitive evaluation of multimodal AI systems</li>
    </ul>
    <div class="research-card__works">
      <span class="research-card__label">Representative work</span>
      <a class="work-chip" href="https://hazard-reasoner.github.io/">Hazard-Reasoner <span class="work-chip__meta">Research manuscript</span></a>
    </div>
  </div>
  <div class="research-card research-card--2">
    <span class="research-card__icon"><i class="fa-solid fa-user-gear" aria-hidden="true"></i></span>
    <h3 class="research-card__title"><span class="research-card__num">02</span>Adaptive Human–Autonomy Interaction</h3>
    <p class="research-card__question">How can intelligent systems adapt their assistance and communication to human needs and situational demands?</p>
    <p class="research-card__label">Research focus</p>
    <ul class="research-card__focus">
      <li>Personalized AI agents for driver assistance</li>
      <li>Context-aware and multimodal human–machine interaction</li>
      <li>Human-in-the-loop evaluation of attention, behavior, and reliance</li>
    </ul>
    <div class="research-card__works">
      <span class="research-card__label">Representative work</span>
      <a class="work-chip" href="{{ '/publication/2025-04-15-llm-pda' | relative_url }}">LLM-PDA <span class="work-chip__meta">IEEE ITS Magazine, 2025</span></a>
      <a class="work-chip" href="{{ '/publication/2026-06-25-llm-hmi-av-survey' | relative_url }}">LLM–HMI Survey <span class="work-chip__meta">Transportation Research Part C, 2026</span></a>
      <span class="work-chip work-chip--ongoing">Driving-Simulator Evaluation <span class="work-chip__meta">Ongoing</span></span>
    </div>
  </div>
  <div class="research-card research-card--3">
    <span class="research-card__icon"><i class="fa-solid fa-city" aria-hidden="true"></i></span>
    <h3 class="research-card__title"><span class="research-card__num">03</span>Human–Autonomy Coordination in Shared Spaces</h3>
    <p class="research-card__question">How do people and autonomous agents interact, adapt, and coordinate in shared mobility environments?</p>
    <p class="research-card__label">Research focus</p>
    <ul class="research-card__focus">
      <li>Human behavior modeling and heterogeneous responses to autonomous vehicles</li>
      <li>Agent-based digital twins for human–AV interaction and coordination</li>
      <li>Future directions in human-aware decision-making for autonomous vehicles and mobile robots</li>
    </ul>
    <div class="research-card__works">
      <span class="research-card__label">Current research</span>
      <span class="work-chip work-chip--ongoing">Human–AV Interaction Digital Twin <span class="work-chip__meta">Ongoing</span></span>
    </div>
  </div>
</div>

</section>

<section class="home-section" markdown="1">

## <span class="section-icon"><i class="fa-solid fa-book-open" aria-hidden="true"></i></span>Selected Publications

{% assign selected_pubs = site.publications | where: "selected", true | sort: "date" | reverse %}
<ul class="pub-list">
{%- for pub in selected_pubs %}
{% include publication-entry.html pub=pub %}
{%- endfor %}
</ul>

<p class="more-link"><a href="{{ '/publications/' | relative_url }}">Full publication list →</a></p>

</section>

<section class="home-section" markdown="1">

## <span class="section-icon"><i class="fa-solid fa-hourglass-half" aria-hidden="true"></i></span>Selected Work in Progress

<ul class="pub-list">
  <li class="pub-entry">
    <span class="pub-entry__title"><a href="https://hazard-reasoner.github.io/">Hazard-Reasoner: Safety-Oriented Vision–Language Reasoning for Traffic Hazards</a></span>
    <span class="pub-entry__summary">Developed a vision–language framework combining structured hazard reasoning with safety-aware reinforcement learning. On 1,050 held-out scenes, the model achieved 90.33% hazard accuracy and improved high-severity recall from 41.25% to 72.50% compared with supervised fine-tuning alone.</span>
    <span class="pub-entry__venue"><em>Research manuscript</em>, 2026 · <a href="https://hazard-reasoner.github.io/">Project page</a></span>
    <span class="pub-entry__award talk-award"><i class="fa-solid fa-trophy" aria-hidden="true"></i> Best Lightning Talk Award at CICTP 2026.</span>
  </li>
</ul>

</section>

<section class="home-section home-section--awards" markdown="1">

## <span class="section-icon"><i class="fa-solid fa-award" aria-hidden="true"></i></span>Selected Honors &amp; Awards

{% include awards-list.html selected=true %}

</section>
