---
permalink: /
title: ""
author_profile: true
classes: wide
---

<section class="home-hero">
  <p class="eyebrow">AGENT SELF-EVOLUTION · AGENT MEMORY · AGENTIC RL</p>
  <h1>I build agents that turn failure into <span>controlled improvement.</span></h1>
  <p class="hero-copy">My work asks one question: how can an agent learn from long-horizon traces without corrupting memory, overfitting to hard cases, or losing auditability?</p>
  <p class="hero-context">I work across memory, workflow evolution, evaluation, and reinforcement learning—building the data and safety loops that let agents improve in production.</p>
  <div class="hero-actions">
    <a class="button button-primary" href="#problem">See how I approach it</a>
    <a class="button button-secondary" href="mailto:liaozr24@gmail.com">Get in touch</a>
  </div>
  <div class="focus-list" aria-label="Research interests">
    <span>Tsinghua University · M.S. in AI</span><span>Agent Algorithm Intern · ByteDance</span><span>First Author · EMNLP 2026 Main</span>
  </div>
</section>

<section class="home-section problem-section" id="problem">
  <div class="section-heading">
    <p class="eyebrow">FROM FIRST PRINCIPLES</p>
    <h2>An agent improves only when evidence, updates, and guardrails are all correct.</h2>
    <p>Most hard cases are not reusable lessons by themselves. The useful signal has to be recovered from the full execution context, turned into a bounded change, and validated against both target and out-of-distribution behavior.</p>
  </div>
  <div class="evolution-loop">
    <article>
      <span class="loop-index">01</span>
      <h3>Observe the real failure</h3>
      <p>Read the complete trace, policy evidence, multimodal context, and human adjudication—not just the final wrong answer.</p>
    </article>
    <article>
      <span class="loop-index">02</span>
      <h3>Distill a bounded update</h3>
      <p>Extract the trigger, counterexample, and stopping condition into memory or workflow changes with an explicit scope.</p>
    </article>
    <article>
      <span class="loop-index">03</span>
      <h3>Verify before adoption</h3>
      <p>Use protective backtests, OOD evaluation, independent validation, human acceptance, versioning, and rollback.</p>
    </article>
  </div>
</section>

<section class="home-section" id="systems">
  <div class="section-heading">
    <p class="eyebrow">EVIDENCE IN PRODUCTION</p>
    <h2>From one business loop to a general self-evolution framework.</h2>
    <p>I test the same thesis at two levels: first in a live hard-case Agent, then across public tasks with a domain-bounded evolution core.</p>
  </div>

  <div class="system-grid">
    <article class="system-card system-card-primary">
      <div class="system-label"><span>PRODUCTION</span><span>LIVE</span></div>
      <h3>Hard-case Agent Memory self-evolution</h3>
      <p>Learnable hard cases are recovered from policy evidence, multimodal context, full traces, and human adjudication. Failure causes are distilled into RCA Memory candidates with triggers, counterexamples, and stopping conditions, then gated by protective backtests and human adoption.</p>
      <div class="metric-strip">
        <div><strong>4–5 weeks → 2–3 days</strong><span>Optimization cycle per market</span></div>
        <div><strong>2 wins · 0 losses</strong><span>vs. SkillOpt on business and OOD sets</span></div>
      </div>
      <p class="system-note">Recall and Precision improved together, with no obvious OOD regression. The complete loop—data, trace replay, candidate generation, validation, version adoption, and monitoring—was integrated into a department-level platform.</p>
    </article>

    <article class="system-card">
      <div class="system-label"><span>GENERAL FRAMEWORK</span><span>INDEPENDENT</span></div>
      <h3>TraceForge</h3>
      <p>TraceForge separates what may change from how it changes. A <strong>Domain Pack</strong> defines evidence, constraints, metrics, and rollback rules; an <strong>Evolution Core</strong> proposes and validates bounded Memory or Workflow updates.</p>
      <div class="metric-strip">
        <div><strong>3 wins · 0 losses</strong><span>vs. SkillOpt on directly comparable public datasets</span></div>
        <div><strong>4 task families</strong><span>Language judgment, planning, math, and tool execution</span></div>
      </div>
      <p class="system-note">Validated on ALFWorld, LiveMath, SpreadsheetBench, and SearchQA: better on the three directly comparable datasets and broadly level across all four task families.</p>
    </article>
  </div>
</section>

<section class="home-section" id="research">
  <div class="section-heading">
    <p class="eyebrow">SELECTED RESEARCH</p>
    <h2>One memory research line: low-loss indexing, efficient retrieval, and controlled injection.</h2>
    <p>My first-author work studies how to preserve original evidence, reconstruct associations at read time, and govern evolving memory so that compression does not become information loss or semantic drift.</p>
  </div>

  <article class="research-card research-card-featured">
    <div class="research-meta">
      <span class="venue">ICLR 2026 Workshop</span>
      <span>First author · Independently completed</span>
    </div>
    <h3>Fast-Write, Deep-Read: EcphoryRAG as Dynamic Associative Memory for Lifelong Agents</h3>
    <p>EcphoryRAG preserves original evidence and keeps memory writes lightweight. At read time, query cues activate entity-centered memory traces and reconstruct implicit relations for multi-hop reasoning, reducing the loss and drift introduced by aggressive consolidation.</p>
    <div class="card-links">
      <a href="https://arxiv.org/abs/2510.08958">Paper ↗</a>
      <a href="https://github.com/Silent-Rain02/EcphoryRAG">Code ↗</a>
    </div>
  </article>

  <article class="research-card">
    <div class="research-meta">
      <span class="venue">EMNLP 2026 Main</span>
      <span>First author · Independently completed</span>
    </div>
    <h3>From Retrieval to Reconstruction: Constructing Evolvable Cognitive Memory for Long-term Dialogue</h3>
    <p>PEC²F builds constrained cognitive memory for long-term dialogue and pairs it with an active retrieval Agent. Continuous reconstruction and memory-growth governance control noise and drift, reaching SOTA across all task categories of LoCoMo and LongMemEval.</p>
  </article>

  <div class="collaboration-grid">
    <article>
      <p class="education-year">ECCV 2026 · COLLABORATION</p>
      <h3>ProMSA</h3>
      <p>A progressive multimodal Search Agent that dynamically chooses image search, text search, or stop; trained with rejection-sampling SFT and TN-GSPO.</p>
      <a href="https://arxiv.org/abs/2606.27974">Paper ↗</a>
    </article>
    <article>
      <p class="education-year">ARXIV · COLLABORATION</p>
      <h3>When Models Judge Themselves</h3>
      <p>Unsupervised self-evolution for multimodal reasoning using Actor self-consistency, bounded Judge modulation, and GRPO without labeled answers or an external reward model.</p>
      <a href="https://arxiv.org/abs/2603.21289">Paper ↗</a>
    </article>
  </div>
</section>

<section class="home-section" id="projects">
  <div class="section-heading">
    <p class="eyebrow">OPEN-SOURCE TRANSLATION</p>
    <h2>InkEcho turns the memory thesis into a product.</h2>
    <p>A local-first literary creation and memory workspace for source-grounded question answering, continuation, and derivative writing.</p>
  </div>
  <article class="project-card">
    <div>
      <p class="project-kicker">INK ECHO · PYTHON · LOCAL FIRST</p>
      <h3>Evidence-preserving memory for evolving fictional worlds</h3>
      <p>Chapters are split into citable evidence spans; atomic facts are independently reviewed before checkpoints; versioned facts track how knowledge changes over the story; and future-plot isolation prevents the model from using information beyond the current chapter.</p>
      <div class="project-tags">
        <span>Chapter-cited QA</span><span>Versioned facts</span><span>Checkpoint &amp; resume</span><span>Multi-model services</span><span>GitHub Actions CI</span>
      </div>
    </div>
    <a class="button button-primary" href="https://github.com/Silent-Rain02/inkecho">View repository ↗</a>
  </article>
</section>

<section class="home-section" id="experience">
  <div class="section-heading">
    <p class="eyebrow">EXPERIENCE</p>
    <h2>Research ideas, carried through data, algorithms, evaluation, and systems.</h2>
  </div>
  <div class="timeline">
    <article class="timeline-item">
      <div class="timeline-date">2026.05 — PRESENT</div>
      <div>
        <h3>Agent Algorithm Intern <span>· ByteDance, International E-commerce</span></h3>
        <p>Built and shipped Memory self-evolution for a hard-case governance Agent, then abstracted the production loop into TraceForge for domain-bounded Memory and Workflow evolution.</p>
      </div>
    </article>
    <article class="timeline-item">
      <div class="timeline-date">2025.09 — 2026.03</div>
      <div>
        <h3>Large Model Algorithm Intern <span>· OPPO AI Center</span></h3>
        <p>Worked on a Deep Research Agent whose human-evaluated satisfaction improved by 30%; helped build Agentic RL infrastructure spanning API-grounded task synthesis, tens of thousands of tool-use trajectories, rollout, training, and evaluation pipelines.</p>
      </div>
    </article>
  </div>
</section>

<section class="home-section" id="workflow">
  <div class="section-heading">
    <p class="eyebrow">HOW I WORK</p>
    <h2>AI-native, evidence-driven, and engineered for reuse.</h2>
  </div>
  <div class="working-grid">
    <article><h3>Experiments decide</h3><p>I use coding agents for literature, reproduction, hypothesis generation, bad-case analysis, and ablations—but accept ideas only when reproducible evidence supports them.</p></article>
    <article><h3>Every stage is verifiable</h3><p>Complex work is decomposed into measurable stages with type checks, automated tests, evaluation gates, and rollback to control AI-generated code risk.</p></article>
    <article><h3>Results become assets</h3><p>Effective prompts, experiment flows, evaluation methods, and engineering patterns are continuously distilled into reusable tools and workflows.</p></article>
  </div>
</section>

<section class="home-section" id="education">
  <div class="section-heading">
    <p class="eyebrow">EDUCATION</p>
    <h2>Grounded in intelligent systems.</h2>
  </div>
  <div class="education-grid">
    <article>
      <p class="education-year">2024 — 2027</p>
      <h3>Tsinghua University</h3>
      <p>M.S. in Artificial Intelligence<br>2024–2025 Second-class Department Scholarship</p>
    </article>
    <article>
      <p class="education-year">2020 — 2024</p>
      <h3>Sun Yat-sen University</h3>
      <p>B.Eng. in Intelligent Science and Technology<br>2022–2023 Academic Progress Scholarship</p>
    </article>
  </div>
</section>

<section class="home-cta">
  <p class="eyebrow">LET'S CONNECT</p>
  <h2>Interested in agents that improve without losing control?</h2>
  <p>I am happy to discuss Agent self-evolution, memory, Agentic RL, research collaborations, and new opportunities.</p>
  <a class="button button-primary" href="mailto:liaozr24@gmail.com">liaozr24@gmail.com</a>
</section>
