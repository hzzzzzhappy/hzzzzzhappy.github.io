---
layout: page
title: News
permalink: /news/
nav: true
nav_order: 3
_styles: |
  .news-list .news-entry {
    display: grid;
    grid-template-columns: 190px minmax(0, 1fr);
    align-items: center;
    gap: 28px;
    padding: 28px 0;
    scroll-margin-top: 5rem;
    border-bottom: 1px solid var(--global-divider-color);
  }
  .news-list .news-entry:first-child { padding-top: 8px; }
  .news-list .news-entry:last-child { border-bottom: 0; }
  .news-list .news-preview { display: block; }
  .news-list .news-preview img {
    display: block;
    width: 100%;
    height: auto;
    border: 1px solid var(--global-divider-color);
    border-radius: 4px;
  }
  .news-list .news-entry h2 { font-size: 1.3rem; line-height: 1.4; margin: 0 0 10px; }
  .news-list .news-conference { color: var(--global-text-color-light); margin-bottom: 12px; }
  .news-list .news-description { font-style: italic; margin-bottom: 14px; }
  .news-list .news-description q { quotes: none; }
  .news-list .news-preview:focus-visible { outline: 2px solid var(--global-theme-color); outline-offset: 4px; }
  .news-list .news-links { display: flex; flex-wrap: wrap; gap: 6px 20px; }
  @media (max-width: 575px) {
    .news-list .news-entry { grid-template-columns: minmax(0, 1fr); gap: 20px; }
    .news-list .news-preview { width: 170px; }
  }
---

<div class="news-list">
  <section class="news-entry" id="icme-2027" aria-labelledby="icme-title">
    <a class="news-preview" href="{{ '/assets/pdf/news/icme-2027-cfp.pdf' | relative_url }}" aria-label="View the IEEE ICME 2027 call for papers (PDF)">
      <img src="{{ '/assets/img/news/icme-2027-cfp.png' | relative_url }}" alt="IEEE ICME 2027 special session poster" width="708" height="1000">
    </a>
    <div>
      <h2 id="icme-title">Call for Papers · IEEE ICME 2027 Special Session</h2>
      <p class="news-conference">July 13–17, 2027 · Xiamen, China</p>
      <p>I’m co-organizing <em>Trustworthy and Data-Efficient Learning for Visual and Multimodal Anomaly and Defect Detection</em>. We invite papers on detecting anomalies and defects when labels are scarce, sensors are noisy, or data from some modalities are missing.</p>
      <p><strong>Submission deadline</strong> · <time datetime="2026-12-30">December 30, 2026</time></p>
      <div class="news-links">
        <a href="{{ '/assets/pdf/news/icme-2027-cfp.pdf' | relative_url }}">View poster (PDF)</a>
        <a href="https://2027.ieeeicme.org/authors/initial-author-instructions">Author instructions</a>
      </div>
    </div>
  </section>
  <section class="news-entry" aria-labelledby="icig-honor">
    <a class="news-preview" href="{{ '/assets/pdf/honors/icig-2026.pdf' | relative_url }}" aria-label="View ICIG 2026 award certificate (PDF)">
      <img src="{{ '/assets/img/honors/icig-2026.png' | relative_url }}" alt="ICIG 2026 Best Student Paper Honorable Mention certificate" width="1273" height="1800" loading="lazy">
    </a>
    <div>
      <h2 id="icig-honor">Best Student Paper Honorable Mention</h2>
      <p class="news-conference">The 14th International Conference on Image and Graphics (ICIG), 2026</p>
      <p class="news-description">MVFM-3DAD: Multi-view Flow Matching for 3D Anomaly Detection via Density Proxy Estimation</p>
      <a href="{{ '/assets/pdf/honors/icig-2026.pdf' | relative_url }}">View certificate (PDF)</a>
    </div>
  </section>
  <section class="news-entry" aria-labelledby="neurips-honor">
    <a class="news-preview" href="{{ '/assets/pdf/honors/neurips-2026.pdf' | relative_url }}" aria-label="View NeurIPS 2026 reviewer recognition letter (PDF)">
      <img src="{{ '/assets/img/honors/neurips-2026.png' | relative_url }}" alt="NeurIPS 2026 letter recognizing Hanzhe Liang as Top Reviewer" width="1391" height="1800" loading="lazy">
    </a>
    <div>
      <h2 id="neurips-honor">Top Reviewer</h2>
      <p class="news-conference">Conference on Neural Information Processing Systems (NeurIPS), 2026</p>
      <p class="news-description"><q>Their reviews were instrumental in maintaining the scholarly standards of the conference</q></p>
      <a href="{{ '/assets/pdf/honors/neurips-2026.pdf' | relative_url }}">View certificate (PDF)</a>
    </div>
  </section>
</div>

## More news

{% include news.liquid exclude_featured=true %}
