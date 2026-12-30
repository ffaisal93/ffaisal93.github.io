---
layout: page
title: Learning Resources
permalink: /learning-with-ai/
description: Open, searchable study guides I build and maintain on modern AI — from ML foundations to building, evaluating, and serving agents and LLMs in production — plus the guides and books by other people that I keep coming back to.
nav: true
nav_order: 5.5
---

A growing collection of open study guides I maintain. Each one is a full,
searchable book you can read online. Pick a track below.

<style>
  .guide-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(230px, 1fr));
    gap: 1.4rem;
    margin: 1.6rem 0 2.4rem;
  }
  .guide-card {
    display: flex;
    flex-direction: column;
    padding: 1rem 1.05rem 1.05rem;
    border: 1px solid var(--global-divider-color, #e0e0e0);
    border-radius: 8px;
    background: var(--global-card-bg-color, transparent);
  }
  .guide-card .guide-title {
    font-size: 0.98rem;
    font-weight: 600;
    line-height: 1.3;
    margin: 0 0 0.45rem;
  }
  .guide-card .guide-desc {
    font-size: 0.8rem;
    line-height: 1.5;
    opacity: 0.8;
    margin: 0 0 0.9rem;
    flex-grow: 1;
  }
  .guide-card .guide-link {
    align-self: flex-start;
    font-size: 0.72rem;
    padding: 0.3rem 0.7rem;
  }
  .resource-list a {
    color: #4f46e5;
    text-decoration: none;
  }
  .resource-list a:hover {
    color: #3730a3;
    text-decoration: underline;
  }
  html[data-theme="dark"] .resource-list a { color: #a5b4fc; }
  html[data-theme="dark"] .resource-list a:hover { color: #c7d2fe; }

  .plain-links {
    font-size: 0.8rem;
    margin: 0;
  }
  .plain-links a {
    margin-right: 1.2rem;
    color: #4f46e5;
    text-decoration: none;
  }
  .plain-links a:hover { text-decoration: underline; }
  html[data-theme="dark"] .plain-links a { color: #a5b4fc; }
</style>

<div class="guide-grid">

  <div class="guide-card">
    <div class="guide-title">Machine Learning &amp; LLMs</div>
    <div class="guide-desc">Classical ML, transformers, attention, LLM inference, alignment/RLHF, and scaling laws.</div>
    <a class="btn btn-sm btn-primary guide-link" href="https://fahimfaisal.info/ml_and_llm_learning/" target="_blank" rel="noopener">Open guide &rarr;</a>
  </div>

  <div class="guide-card">
    <div class="guide-title">Production Agent Engineering</div>
    <div class="guide-desc">Build-first: tool design and MCP, context engineering, memory, orchestration, CI/CD, security, deployment.</div>
    <a class="btn btn-sm btn-primary guide-link" href="https://fahimfaisal.info/learn-production-agent/" target="_blank" rel="noopener">Open guide &rarr;</a>
  </div>

  <div class="guide-card">
    <div class="guide-title">Agentic AI Evaluation</div>
    <div class="guide-desc">Metrics, benchmarks, tool-use and safety evaluation, monitoring, plus a design-patterns playbook.</div>
    <a class="btn btn-sm btn-primary guide-link" href="https://fahimfaisal.info/agentic-ai-evaluation-guide/" target="_blank" rel="noopener">Open guide &rarr;</a>
  </div>

  <div class="guide-card">
    <div class="guide-title">LLM Inference &amp; Serving</div>
    <div class="guide-desc">vLLM, Triton, Kubernetes, autoscaling, canary deploys, monitoring, and drift detection.</div>
    <a class="btn btn-sm btn-primary guide-link" href="https://fahimfaisal.info/llm-serving-inference-guide/" target="_blank" rel="noopener">Open guide &rarr;</a>
  </div>

  <div class="guide-card">
    <div class="guide-title">Toxicogenomics &amp; Single-Cell FMs</div>
    <div class="guide-desc">ML for toxicogenomics and single-cell foundation models: biological response and cell-state representations.</div>
    <a class="btn btn-sm btn-primary guide-link" href="https://fahimfaisal.info/toxicogenomics_and_single_cell_fm_learning/" target="_blank" rel="noopener">Open guide &rarr;</a>
  </div>

</div>

## Things to study for post-training and alignment interviews

A focused reading list for RL post-training rounds. My own chapters first, then the
outside writing they are built on.

<div class="resource-list" markdown="1">

- [MDPs, States, Actions and Rewards](https://aiengineeringfromscratch.com/learn/reinforcement-learning/mdps-states-actions-rewards) &mdash; the five pieces of a Markov decision process, the Markov property, returns and value functions, and the Bellman equations, with a 4&times;4 GridWorld you build in about twenty lines and then evaluate exactly. A drag-the-discount widget shows how $\gamma$ sets the effective horizon $1/(1-\gamma)$. It keeps pointing forward to where each piece reappears in RLHF and GRPO, which is what makes it worth reading before the algorithm material rather than after. About 45 minutes.
- [Tokenizers: BPE, WordPiece, SentencePiece](https://aiengineeringfromscratch.com/learn/llms-from-scratch/tokenizers) &mdash; build BPE from scratch, write the WordPiece merge rule yourself, then compare both against Unigram, which prunes a vocabulary instead of merging. Covers how vocabulary size trades sequence length against embedding parameters, and where tokenizers break down on other languages and on code. About 90 minutes.
- [LLM Post-Training RL: Interview Study Guide](https://fahimfaisal.info/ml_and_llm_learning/66_frontier_alignment_rl/POST_TRAINING_RL_INTERVIEW_GUIDE.html) &mdash; the whole algorithm family in one pass: the policy gradient derived from the log-derivative trick, RLHF against RLVR, KL estimators and the importance ratio, then REINFORCE, RLOO, TRPO, PPO with GAE, GRPO and its fixes (Dr. GRPO, DAPO, GSPO, TIS, CISPO). Seven runnable code blocks, a rapid-fire Q&amp;A, and a night-before cheat sheet.
- [Frontier Alignment and RL: Interview Grill](https://fahimfaisal.info/ml_and_llm_learning/66_frontier_alignment_rl/INTERVIEW_GRILL.html) &mdash; 130+ active-recall questions calibrated for frontier-lab research-scientist rounds, with a seven-day drill plan.
- [PPO and GRPO: Complete Process Explanations](https://fahimfaisal.info/ml_and_llm_learning/08_training_techniques/ppo_process_explanation.html) &mdash; both algorithms walked through step by step, in the order you would say them out loud at a whiteboard.
- [Reinforcement Learning for LLMs](https://cameronrwolfe.substack.com/p/llm-rl) &mdash; Cameron Wolfe's walk from policy gradients through REINFORCE, PPO and GRPO, with the KL penalty and advantage estimation explained rather than assumed. The source the study guide above is built from.
- [Foundations of Agentic RL](https://walkinglabs.github.io/hands-on-modern-rl/en/chapter22_agentic/overview) &mdash; the agentic chapter of *Hands-on Modern RL*, on what changes once the model calls tools: the training object becomes the whole trajectory rather than one completion, partial observation makes it a POMDP, and credit has to be assigned back to individual steps. Also covers the engineering that follows &mdash; asynchronous rollout, sandboxes, and trajectories of uneven length. Useful because it reuses the MDP, policy-gradient and GRPO material above instead of restating it. Translated from Chinese, and the chapter numbering does not always match the URL.
- [Post-training notes](https://jxzhangjhu.github.io/blog/tag/post-training/) &mdash; Jiaxin Zhang (Salesforce AI Research) on how frontier labs train models, where training data comes from, and what he learned from RL and agentic-RL interview questions. Three posts under this tag.
- [Top 20 AI Alignment and Safety Interview Questions](https://www.techinterview.net/questions/ai-alignment-and-safety-interview-questions) &mdash; twenty questions with worked answers across four groups: alignment techniques (why SFT alone is not enough, DPO against PPO, ORPO and SimPO, RLAIF and Constitutional AI), reward modelling (Bradley-Terry, ORM against PRM), RL (PPO and the KL penalty, the four-model memory footprint, the move to GRPO, RLVR), and safety (DAN and many-shot jailbreaks, GCG attacks, automated red-teaming with Garak and PyRIT, circuit breakers). Each answer ends with points to raise. Free to read, but written by an anonymous "team" on a commercial interview-prep site, and every answer links to one of their paid guides.
- [Top 24 LLM Interview Questions](https://buildml.substack.com/p/top-24-llm-questions-asked-at-deepmind) &mdash; questions reported by candidates, each with a short model answer: RoPE, scaling laws, KV cache, training stability, MoE, the RLHF pipeline, reward against preference modelling, hallucination, LoRA and evaluation. Broader than post-training, and the company labels are the author's own.

### Agent evaluation

- [Evaluation Scientist Interview Preparation Guide](https://chatgpt.com/share/e/6b2ac35d-26d0-832b-a0c2-be17b2b0d763) &mdash; agent evaluation worked through on one running example, an insurance claims-review agent: a twelve-way taxonomy of agent failure (retrieval, reasoning, planning, tool selection, arguments, orchestration, state, grounding, calibration, compliance, recovery, and the evaluator itself), how to define task success at both outcome and process level, validating automated evaluators against human experts, and diagnosing reward hacking when evaluator scores rise but task success does not.

</div>

---

## Elsewhere on the web

Guides and books by other people that I keep coming back to. All free to read online.

<div class="resource-list" markdown="1">

### Courses

- [RLHF &amp; Post-Training Course](https://rlhfbook.com/course) &mdash; Nathan Lambert's course on RLHF and post-training, companion to his RLHF book. Slides and notes here, [lecture videos on YouTube](https://www.youtube.com/watch?v=jQPiH-KB4B0&list=PLL1tdVxB1CpVpEtMHxwuR4uI4Lxjw00_y).
- [Cohere Labs ML Summer School](https://www.youtube.com/playlist?list=PLLalUvky4CLK3oT1DKNPagd_lTXooYVlR) &mdash; recorded lecture series from Cohere Labs' Open Science Community, spanning ML maths through distributed training. [Programme page](https://labscommunity.cohere.com/community-programs/archive/summer-school).
- [Hugging Face LLM Course](https://huggingface.co/learn/llm-course) &mdash; practical, hands-on, and kept current with the ecosystem.
- [Hugging Face Agents Course](https://huggingface.co/learn/agents-course) &mdash; agent fundamentals through deployment, with hands-on units.
- [Full Stack Deep Learning](https://fullstackdeeplearning.com/course/2022/) &mdash; everything around the model: data, testing, deployment, monitoring, teams.

### Foundations

- [Dive into Deep Learning](https://d2l.ai/) &mdash; an interactive book where every concept comes with runnable code in PyTorch, TensorFlow, and JAX.
- [Understanding Deep Learning](https://udlbook.github.io/udlbook/) &mdash; Simon Prince's book, free as a PDF, with unusually clear figures.
- [Mathematics for Machine Learning](https://mml-book.github.io/) &mdash; the linear algebra, calculus, and probability you actually need.
- [The Little Book of Deep Learning](https://fleuret.org/francois/lbdl.html) &mdash; the field compressed into an evening's reading. Good for revision.

### Pretraining

- [Training an LLM from Scratch: a Pre-training Handbook](https://github.com/hmason/pretraining-handbook) &mdash; twenty-seven chapters from random weights to a served model: data, tokenization, architecture, scaling laws and sizing the run, the training loop, throughput and memory, debugging, then advanced labs on distributed training that survives interruption and on turning a base model into a verifiable assistant. Costed against three machines &mdash; a single RTX 3090 as the measured reference, a Mac Studio, and rented clusters &mdash; so the compute questions have numbers attached. Comes with executable labs. Hilary Mason is explicit that the text itself is machine-generated and under revision, so treat the figures as a starting point to check rather than a citation.

### LLM internals

- [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) &mdash; Karpathy builds backprop, then a transformer, then a tokenizer, from nothing.
- [The Ultra-Scale Playbook](https://huggingface.co/spaces/nanotron/ultrascale-playbook) &mdash; how training actually works across thousands of GPUs.

### Agents

- [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) &mdash; when to use an agent and when a workflow is the better call.
- [Model Context Protocol](https://modelcontextprotocol.io/) &mdash; the spec and docs for the emerging standard for connecting agents to tools.

### ML systems engineering

- [Introduction to Machine Learning Systems](https://mlsysbook.ai/) &mdash; Harvard's CS249r book on the engineering around the model rather than the model itself: where a result's time and energy actually go, and what you trade to fit a trained network into a device budget. Open on the web, [source on GitHub](https://github.com/harvard-edge/cs249r_book).
- [Model Compression &mdash; study sheet](https://fahimfaisal.info/books/#model-compression-study-sheet) &mdash; two pages condensing that book's chapter 10: the three tiers of lever (structure, precision, execution), when a pruned zero actually saves anything, why quantization comes last, and a worked example decoding GPT-2 XL at 4-bit on a phone. Hosted here; the [full chapter](https://mlsysbook.ai/vol1/10_model_compression/10_model_compression.html) is on the book's site.

### Systems and serving

- [CUDA Kernels: GPU &amp; Parallel Programming from First Principles](https://arpanpathak.github.io/gpu-parallel-book/) &mdash; GPU programming built up from fundamentals.
- [ML Engineering Open Book](https://github.com/stas00/ml-engineering) &mdash; field notes from training large models: hardware, debugging, failure modes at scale.
- [How to Scale Your Model](https://jax-ml.github.io/scaling-book/) &mdash; Google DeepMind's systems view of LLMs on TPUs: roofline analysis, where the bottleneck actually sits, and data, tensor, pipeline and expert parallelism worked through with the arithmetic rather than asserted.

### Practice

- [Made With ML](https://madewithml.com/) &mdash; design, develop, deploy, and iterate on production ML systems, with code.

### Interviews and the job search

- [Notes on the Industry Job Search](https://alisawuffles.github.io/blog/job-search/) &mdash; Alisa Liu's account of looking for research scientist roles at the end of an NLP PhD, written up with the real numbers: 11 companies, 57 interviews, 46 recruiter calls. Breaks the interviews into types, gives the study plan she actually used, and is unusually direct about negotiation. Industry only, not faculty.
- [Machine Learning 150](https://www.ml-150.com/) &mdash; a hundred and fifty machine learning interview questions to work through.

</div>

---

<p class="plain-links">
  <a href="https://crackmlinterview.com/" target="_blank" rel="noopener">crackmlinterview.com</a>
  <a href="https://neetcode.io/" target="_blank" rel="noopener">neetcode.io</a>
</p>
