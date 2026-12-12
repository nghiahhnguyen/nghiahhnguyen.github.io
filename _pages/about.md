---
layout: about
title: about
permalink: /
subtitle: PhD Student, <a href="https://www.cis.upenn.edu/">University of Pennsylvania</a>

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false
  more_info: >
    <p>Nghia (/ŋɪə/): pronounced like "near", replacing "n" with "ng".</p>
    <p><a href="mailto:nghianhh@seas.upenn.edu">nghianhh@seas.upenn.edu</a></p>

news: true
selected_papers: true
social: false
---
<div class="bio-box" id="bio-box">
  <div class="bio-box-header">
    <div class="bio-tabs" role="tablist" aria-label="Bio length">
      <span class="bio-label">Bio</span>
      <button type="button" class="bio-tab is-active" role="tab" aria-selected="true" data-bio-target="full">Full</button>
      <button type="button" class="bio-tab" role="tab" aria-selected="false" data-bio-target="medium">Medium</button>
      <button type="button" class="bio-tab" role="tab" aria-selected="false" data-bio-target="short">Short</button>
      <button type="button" class="bio-tab" role="tab" aria-selected="false" data-bio-target="one-liner">One-liner</button>
    </div>
    <button type="button" class="bio-copy-btn" aria-label="Copy selected bio">Copy</button>
  </div>

  <div class="bio-panel is-active" role="tabpanel" data-bio-panel="full" markdown="1">
I am a PhD student in the [Computer and Information Science Department](https://www.cis.upenn.edu/) at the University of Pennsylvania, advised by [René Vidal](https://vidal-lab.github.io/).

My research focuses on the **emergence and utilization of compositional structure** in foundation models for trustworthy machine learning. Rather than treating latent spaces as unstructured black boxes, I study how models encode compositional primitives (from hierarchical semantic taxonomies to algorithmic reasoning) and pursue two core questions:

- **Principled concept recovery & verification:** How can we exploit hierarchical and compositional priors in representation space to extract reliable, faithful explanations and defend models against semantic vulnerabilities? (e.g., [HCEP](#nguyen2026hcep)).
- **Learning dynamics & structural emergence:** Under what conditions do training objectives induce compositional geometry? I work on proving how multi-modal and self-supervised training dynamics translate compositional structure in data into geometric properties in representation space (e.g., [HAS](#nguyen2026hcld)).

Previously, I did my B.S. in Computer Science at the University of Science, Vietnam National University – Ho Chi Minh City, advised by [Minh-Triet Tran](https://www.fit.hcmus.edu.vn/~tmtriet/).
I was also in the AI Residency program at FPT Software AI Center, working with [Thieu N. Vo](https://researchportal.bath.ac.uk/en/persons/thieu-vo/) and [Tan M. Nguyen](https://tanmnguyen89.github.io/).
In Summer 2020, I was a Research Intern at the Distributed Information Systems Laboratory (LSIR), EPFL, working on Graph Neural Networks for SQL query optimization.
  </div>

  <div class="bio-panel" role="tabpanel" data-bio-panel="medium" hidden markdown="1">
I am a PhD student in the [Computer and Information Science Department](https://www.cis.upenn.edu/) at the University of Pennsylvania, advised by [René Vidal](https://vidal-lab.github.io/). My research focuses on how compositional structure emerges in foundation models and how to use those structural priors for trustworthy machine learning. I prove when multi-modal and self-supervised training objectives induce hierarchical representation geometry ([HAS, NeurIPS 2026](#nguyen2026hcld)), and use those priors to recover faithful concept explanations ([HCEP, CVPR 2026](#nguyen2026hcep)) and defend classifiers against semantic vulnerabilities ([SSD](#nguyen2026ssd)). Previously, I earned my B.S. at the University of Science, VNU-HCM, completed the AI Residency at FPT Software AI Center, and interned at LSIR, EPFL.
  </div>

  <div class="bio-panel" role="tabpanel" data-bio-panel="short" hidden markdown="1">
I am a PhD student in Computer and Information Science at the University of Pennsylvania, advised by [René Vidal](https://vidal-lab.github.io/). I study how compositional structure emerges in foundation models and how to use it for trustworthy ML: proving when training induces hierarchical concept geometry ([NeurIPS 2026](#nguyen2026hcld)), recovering faithful concept explanations ([CVPR 2026](#nguyen2026hcep)), and defending models against semantic vulnerabilities.
  </div>

  <div class="bio-panel" role="tabpanel" data-bio-panel="one-liner" hidden markdown="1">
PhD student in Computer and Information Science at UPenn (advised by [René Vidal](https://vidal-lab.github.io/)), researching compositional structure in foundation models for trustworthy machine learning.
  </div>
</div>

<script>
  (function () {
    const box = document.getElementById("bio-box");
    if (!box) return;
    const tabs = box.querySelectorAll(".bio-tab");
    const panels = box.querySelectorAll(".bio-panel");
    const copyBtn = box.querySelector(".bio-copy-btn");

    function selectBio(target) {
      let matched = false;
      panels.forEach((p) => {
        const active = p.dataset.bioPanel === target;
        p.hidden = !active;
        p.classList.toggle("is-active", active);
        if (active) matched = true;
      });
      if (!matched) return;
      tabs.forEach((t) => {
        const active = t.dataset.bioTarget === target;
        t.classList.toggle("is-active", active);
        t.setAttribute("aria-selected", active ? "true" : "false");
      });
    }

    tabs.forEach((tab) => {
      tab.addEventListener("click", () => selectBio(tab.dataset.bioTarget));
    });

    const requested = new URLSearchParams(window.location.search).get("bio");
    if (requested) selectBio(requested);

    if (copyBtn && navigator.clipboard) {
      copyBtn.addEventListener("click", () => {
        const activePanel = box.querySelector(".bio-panel.is-active");
        if (!activePanel) return;
        const text = activePanel.innerText.replace(/\n{3,}/g, "\n\n").trim();
        navigator.clipboard.writeText(text).then(() => {
          copyBtn.textContent = "Copied";
          copyBtn.classList.add("is-copied");
          setTimeout(() => {
            copyBtn.textContent = "Copy";
            copyBtn.classList.remove("is-copied");
          }, 2000);
        });
      });
    }
  })();
</script>

If you have any feedback or suggestions on my research, talks, or collaborations, feel free to leave [anonymous feedback]({{ '/feedback/' | relative_url }})!
