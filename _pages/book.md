---
layout: page
title: Book
eyebrow: Book
heading: Build AI Drug Discovery Pipelines
permalink: /book/
nav: true
nav_order: 2
description: Build AI Drug Discovery Pipelines is a practical Manning book on using PyTorch, cheminformatics, and modern ML to solve real pharmaceutical research problems.
hide_description: true
og_image: https://noahrflynn.com/assets/img/og/book.png?v=2
---

<div class="row align-items-start mb-5">
  <div class="col-12 col-md-4 mb-4 mb-md-0 text-center">
    <img
      src="{{ '/assets/img/book_cover.jpg' | relative_url }}"
      alt="Build AI Drug Discovery Pipelines book cover"
      class="img-fluid book-cover-img"
      style="max-width: 280px;"
    >
  </div>
  <div class="col-12 col-md-8">
    <p class="book-lead">Hands-on deep learning for pharmaceutical research, from molecular fingerprints to AlphaFold.</p>

    <p><strong>Status:</strong> all chapters are available in Manning MEAP and the manuscript is 100% complete. MEAP v12 shipped in September 2026 with five new appendices; Manning currently lists publication for November 2026.</p>

    <p>This book teaches machine learning and deep learning through real drug discovery case studies. Each chapter starts with a concrete pharmaceutical problem&mdash;screening antimalarial compounds, predicting cancer drug targets, generating new molecules&mdash;then walks through the code and modeling decisions needed to reproduce and extend the work in PyTorch.</p>

    <p>No chemistry background is required. If you know Python and basic ML, the book builds the molecular science as you go. If you are a chemist, biologist, or pharmacologist learning ML, the modeling concepts stay anchored in problems you already care about.</p>

    <p>Written during my PhD, sharpened while teaching at UC Berkeley, and informed by production AI work at Amazon scale and Google Cloud AI. It is the practical bridge I wanted when I started.</p>

    <div class="book-actions mt-4">
      <a
        href="https://www.manning.com/books/build-ai-drug-discovery-pipelines?utm_source=flynn&utm_medium=affiliate&utm_campaign=book_flynn_machine_2_29_24&a_aid=flynn&a_bid=ddb44578&chan=mm_website"
        class="brand-button-primary"
        target="_blank"
        rel="noopener"
      >Get the Book &rarr;</a>
      <a
        href="https://github.com/nrflynn2/ml-drug-discovery"
        class="brand-button-ghost"
        target="_blank"
        rel="noopener"
      >View Code &rarr;</a>
    </div>
    <p class="mt-2 book-discount-note">
      Use code <strong class="book-discount-code">au35fly</strong> for 35% off <a href="https://www.manning.com/books/build-ai-drug-discovery-pipelines?utm_source=flynn&utm_medium=affiliate&utm_campaign=book_flynn_machine_2_29_24&a_aid=flynn&a_bid=ddb44578&chan=mm_website" target="_blank" rel="noopener">at Manning</a>.
    </p>
  </div>
</div>

---

<section class="book-use-cases" aria-labelledby="book-use-cases-heading">
  <div class="book-use-cases-header">
    <h2 id="book-use-cases-heading">What You'll Build</h2>
    <p>
      Practical drug discovery tasks walk readers through
      screening compounds, predicting ADMET properties, generating molecules, modeling proteins and drug-target
      interactions, assembling end-to-end AI systems, and more.
    </p>
  </div>
  <div class="book-use-cases-figure">
    <picture>
      <source srcset="{{ '/frontcover_graphic.svg' | relative_url }}" type="image/svg+xml">
      <img
        src="{{ '/frontcover_graphic.png' | relative_url }}"
        alt="What can I do with this book? Roadmap of drug discovery machine learning use cases and the chapters that teach each one."
        width="721"
        height="914"
      >
    </picture>
  </div>
</section>

---

## Chapters

**Part 1: Fundamentals of Cheminformatics &amp; Machine Learning**

1. The Drug Discovery Process
2. Ligand-based Screening: Filtering &amp; Similarity Searching
3. Ligand-based Screening: Machine Learning
4. Solubility Deep Dive with Linear Models
5. Classification: Cytochrome P450 Inhibition
6. Case Study: Small Molecule Binding to an RNA Target
7. Unsupervised Learning: Repurposing Drugs, Curating Compounds, &amp; Screening Fragments

**Part 2: Deep Learning for Molecules &amp; Structural Biology**

{:start="8"}
8. Introduction to Deep Learning
9. Structure-based Drug Design with Active Learning
10. Generative Models for De Novo Design
11. Graph Neural Networks for Drug Target Affinity Prediction
12. Transformer Architectures for Protein Structure Prediction
13. Multimodal AI Systems for End-to-End Drug Discovery Pipelines

**Appendixes**

- A. Glossary
- B. Chemical Data Repositories
- C. Knowledge Distillation: Shrinking Models for Efficient, Hierarchical Molecular Generation
- D. Technical Deep Dive into Protein Structure Prediction
- E. Extended Technical Material
- F. Chapter References
- G. Chapter Exercises
- H. Computational Drug Target Discovery
- I. Diffusion &amp; Flow Matching with FlowMol3, DiffSBDD, RFdiffusion, &amp; Boltz-2

---

## Testimonials

Early reader notes:

> "It's a compelling blend of machine learning and drug development insights. A must-read for anyone seeking to harness the power of AI in pharmaceutical innovation."
>
> --- **Meghal Gandhi**, Machine Learning Researcher, Charles R. Drew University of Medicine and Science

> "I would recommend this book to my colleagues by emphasizing its practical approach to applying machine learning in drug discovery. I'd highlight how it bridges the gap between technical concepts and real-world applications, making it an essential resource for anyone in healthcare or biotech looking to leverage AI/ML for innovation."
>
> --- **Srikanth Daggumalli**, Senior Analytics and AI Specialist Solutions Architect, Amazon Web Services

---

## About the Author

Noah Flynn is a Senior Research Scientist at Google Cloud AI, where he works on Gemini Enterprise. Previously, he was an Applied Scientist at AWS Agentic AI and a Research Scientist on Amazon's Alexa and AGI team, where he contributed to the Amazon Nova model family. He holds a PhD in Computational Biology from Washington University in St. Louis, where his doctoral research focused on modeling drug metabolism and toxicity using graph neural networks.

He has also worked at AbbVie and Merck on applications ranging from gene regulatory network analysis to generative models for compound library design. Noah is an Adjunct Instructor at the University of California, Berkeley, where he teaches graduate courses in machine learning and cheminformatics, and has published over a dozen peer-reviewed papers at the intersection of deep learning and small-molecule drug discovery.

---

## Cite This Book

{% highlight bibtex %}
@book{flynn2025mldd,
  title     = {Build AI Drug Discovery Pipelines},
  author    = {Flynn, Noah},
  isbn      = {9781633437661},
  year      = {2025},
  publisher = {Manning Publications}
}
{% endhighlight %}

<style>
.book-cover-img {
  border-radius: 3px 6px 6px 3px;
  box-shadow:
    inset 3px 0 6px rgba(255, 255, 255, 0.16),
    inset -1px 0 2px rgba(0, 0, 0, 0.12),
    0 18px 38px rgba(19, 38, 56, 0.24);
}
html[data-theme="dark"] .book-cover-img {
  box-shadow:
    inset 3px 0 6px rgba(255, 255, 255, 0.14),
    0 20px 44px rgba(0, 0, 0, 0.45);
}
.book-lead {
  font-size: 1.2rem;
  line-height: 1.5;
  color: var(--global-text-color-light);
  margin-bottom: 1rem;
}
.book-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
}
.book-discount-note {
  font-size: 0.9rem;
  color: var(--global-text-color-light);
}
.book-discount-code {
  display: inline-block;
  padding: 0.08em 0.45em;
  border: 1px solid rgba(217, 119, 6, 0.35);
  border-radius: 4px;
  background: rgba(217, 119, 6, 0.1);
  color: #92400e;
  font-family: "IBM Plex Mono", ui-monospace, monospace;
  font-size: 0.88em;
  font-weight: 500;
}
html[data-theme="dark"] .book-discount-code {
  border-color: rgba(245, 158, 11, 0.36);
  background: rgba(245, 158, 11, 0.14);
  color: #fcd34d;
}
.book-use-cases {
  margin: 2rem 0 2.5rem;
}
.book-use-cases-header {
  max-width: 760px;
  margin-bottom: 1.25rem;
}
.book-use-cases-header h2 {
  margin-bottom: 0.5rem;
}
.book-use-cases-header p {
  color: var(--global-text-color-light);
}
.book-use-cases-figure {
  overflow-x: auto;
  padding: 1rem;
  background: #ffffff;
  border: 1px solid var(--global-divider-color);
  border-radius: 8px;
  box-shadow: 0 16px 40px rgba(12, 68, 124, 0.08);
}
html[data-theme="dark"] .book-use-cases-figure {
  background: #ebe5d8;
  border-color: rgba(255, 255, 255, 0.12);
  box-shadow: 0 16px 40px rgba(0, 0, 0, 0.32);
}
html[data-theme="dark"] .book-use-cases-figure img {
  filter: brightness(0.95);
}
.book-use-cases-figure picture {
  display: block;
  min-width: min(721px, 100%);
}
.book-use-cases-figure img {
  display: block;
  width: 100%;
  min-width: 620px;
  height: auto;
  margin: 0 auto;
}
@media (max-width: 767.98px) {
  .book-use-cases-figure {
    margin-left: -0.75rem;
    margin-right: -0.75rem;
    border-left: 0;
    border-right: 0;
    border-radius: 0;
  }
}
</style>
