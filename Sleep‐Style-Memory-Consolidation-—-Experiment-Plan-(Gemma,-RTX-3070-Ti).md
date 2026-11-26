<html>
<body>
<!--StartFragment--><h2>Goal</h2>
<p>Find out whether consolidating new facts into LoRA weights, with filtered &quot;dream&quot; examples, beats in-context learning and raw fine-tuning on questions the model cannot answer yet — and whether it causes forgetting.</p>
<h2>Hypothesis</h2>
<p>Sleep-style consolidation retains held-out facts better than raw-transcript fine-tuning, without a large drop on general prompts. If in-context learning scores as high as it did in the GitHub replication (100% on a small synthetic task), the method is not worth the extra work for this task.</p>
<h2>Decisions locked in</h2>
<ul>
<li><strong>Fact type:</strong> fictional facts only. The model has never seen them in pretraining, so any recall must come from the training condition.</li>
<li><strong>Forgetting probe:</strong> built from scratch in Phase 2.4 (design below).</li>
<li><strong>Approach:</strong> approximate the paper on a dense model — it is not a reproduction of Google's MoE/GKD+RL mechanism.</li>
</ul>
<h2>Reference work</h2>
<ul>
<li>Google paper: <em>Language Models Need Sleep: Learning to Self-Modify and Consolidate Memories</em> (Behrouz, Hashemi, Javanmard, Mirrokni), arXiv:2606.03979.</li>
<li>Unofficial replication on a Mac mini with Qwen2.5-7B + LoRA: <code>github.com/harishkotra/sleep-replication</code>. Reported 37.3% vs 11.9% for sleep-style vs baselines across three seeds, but in-context learning scored 100% on the same small task.</li>
</ul>
<hr>
<h2>Phase 0 — Setup (half a day)</h2>
<ul>
<li>WSL2 + CUDA, Python 3.11, venv.</li>
<li>Install <code>torch</code>, <code>transformers</code>, <code>peft</code>, <code>trl</code>, <code>datasets</code>, <code>accelerate</code>. Add <code>bitsandbytes</code> only if 4-bit is needed.</li>
<li>Verify the GPU is visible and run a small forward pass to confirm memory headroom.</li>
</ul>
<h2>Phase 1 — Model choice (1 hour)</h2>
<ul>
<li>Check the current Gemma lineup on the official model card; pick the largest instruction-tuned model that trains with LoRA in bf16 at the target sequence length.</li>
<li>8 GB VRAM: roughly 1–2B in bf16 LoRA; 4B needs QLoRA and may be tight at long sequences.</li>
<li>Read the license terms before starting.</li>
<li>Record model ID, version, and commit hash in the run log.</li>
</ul>
<h2>Phase 2 — Data (1–2 days)</h2>
<h3>2.1 Fact set</h3>
<ul>
<li>~50 fictional facts (invented products, people, events, specs).</li>
<li>Include 10 revised facts — the GitHub work found revisions behave differently from fresh facts.</li>
</ul>
<h3>2.2 Held-out questions</h3>
<ul>
<li>~40 questions, phrased differently from the source sentences.</li>
<li>Never reuse wording from the training facts.</li>
<li>Excluded from every training stage, including dream generation and selection.</li>
</ul>
<h3>2.3 Dream pool</h3>
<ul>
<li>Teacher-generated paraphrases per fact, kept in a separate pool from 2.2.</li>
</ul>
<h3>2.4 Forgetting probe</h3>
<p><strong>Purpose:</strong> measure collateral damage. Run before and after every training condition.</p>
<p><strong>Design:</strong></p>
<ul>
<li>100 prompts with short, checkable answers, drawn from categories that share format with the fact set but not content.</li>
<li>Four buckets of 25: arithmetic/unit conversion, simple factual recall, instruction following (output format constraints), and short reasoning.</li>
<li>Answers must be gradeable by exact match — no LLM judge needed for this probe.</li>
</ul>
<p><strong>Rules:</strong></p>
<ul>
<li>Prompts must be answerable by the base model <em>before</em> any training. Drop anything the base model already fails — otherwise a drop cannot be detected.</li>
<li>Never include these prompts in any training condition, dream pool, or fact set.</li>
<li>Freeze the final list to a file with a hash; do not edit it after Phase 2.4 closes.</li>
</ul>
<p><strong>Scoring:</strong></p>
<ul>
<li>Accuracy overall and per bucket, base model = reference point.</li>
<li>Report the delta for each condition, plus per-bucket deltas so a narrow regression can be spotted.</li>
</ul>
<h2>Phase 3 — Conditions</h2>
<p>All runs use the same LoRA rank, learning rate, and step budget. At least 3 seeds each.</p>

| # | Condition | Purpose
| -- | -- | --
| A | Base model, no new information | Floor
| B | Base model, facts in the prompt (ICL) | Strong baseline — the one to beat
| C | Raw-transcript LoRA fine-tuning | Naive baseline
| D | Consolidation: teacher distills facts into a fresh student LoRA, fast adapter reset | Core method
| E | D + filtered dreams | Full approximation


<h2>Phase 4 — Sleep approximation (core work)</h2>
<ol>
<li><strong>Wake:</strong> train a fast LoRA adapter on the facts, or keep the raw facts in context.</li>
<li><strong>Teacher:</strong> freeze the pre-update model with the facts in context.</li>
<li><strong>Dream generation:</strong> teacher writes paraphrased Q/A about each fact into the dream pool.</li>
<li><strong>Filter:</strong> keep dreams the student currently gets wrong, checked without touching the held-out set. Keep the count fixed across conditions.</li>
<li><strong>Distill:</strong> train a fresh student LoRA on teacher outputs (soft logits if feasible, otherwise generated text) plus filtered dreams.</li>
<li><strong>Reset:</strong> discard the fast adapter; the student becomes the consolidated memory.</li>
</ol>
<p>Skip the RL term in version 1. Add it only if D and E beat C.</p>
<h2>Phase 5 — Metrics</h2>
<ul>
<li><strong>Recall:</strong> exact match or LLM-judged accuracy on held-out questions (report both if they disagree).</li>
<li><strong>Forgetting:</strong> delta vs base on the frozen 100-prompt probe, overall and per bucket.</li>
<li><strong>Cost:</strong> wall-clock time and peak VRAM per condition.</li>
<li><strong>Statistics:</strong> mean and standard deviation across seeds. With 40 questions, a few points is noise.</li>
</ul>
<h2>Phase 6 — Decision rule</h2>
<ul>
<li>Proceed to a bigger test if E beats both C and B on held-out recall with a small forgetting drop.</li>
<li>If B matches or beats E, report that the method is not needed for this task.</li>
<li>If results are mixed, change one variable at a time: dream filtering, adapter rank, or fact count.</li>
</ul>
<h2>Timeline (rough)</h2>
<ul>
<li><strong>Week 1:</strong> setup, model choice, fact and question sets, forgetting probe.</li>
<li><strong>Week 2:</strong> conditions A–C plus the eval harness.</li>
<li><strong>Week 3:</strong> conditions D–E across seeds.</li>
<li><strong>Week 4:</strong> analysis, write-up, decision.</li>
</ul>
<h2>Risks</h2>
<ul>
<li><strong>VRAM:</strong> keep sequences short, use gradient checkpointing.</li>
<li><strong>Teacher drift:</strong> keep the frozen teacher checkpoint fixed across runs.</li>
<li><strong>Judge bias:</strong> exact match where possible; hand-check a sample of LLM-judged answers.</li>
<li><strong>Small N:</strong> 40 questions × 3 seeds is preliminary evidence only.</li>
<li><strong>Probe leakage:</strong> the forgetting probe must never appear in training data.</li>
</ul>
<h2>Open items</h2>
<ul>
<li>Confirm Gemma variant and license.</li>
<li>Confirm whether an LLM judge is needed for held-out recall or exact match suffices.</li>
<li>Decide final fact/question counts after a pilot run.</li>
</ul>
<!-- notionvc: 06ac5a92-863a-40f8-a9ef-f6804a815abc --><!--EndFragment-->
</body>
</html>