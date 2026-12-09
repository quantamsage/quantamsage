<img width="100%" src="assets/hero.svg?v=1" alt="Quantam Sage: a human model card for AI evaluation and data quality" />

<div align="center">

<!-- BADGE:START --><a href="https://github.com/quantamsage?tab=repositories"><img src="https://img.shields.io/badge/projects-15_public-5b3fa0?style=flat-square&labelColor=0f0b1e" /></a><!-- BADGE:END -->
<img src="https://img.shields.io/badge/status-open_to_work-e879f9?style=flat-square&labelColor=0f0b1e" />
<img src="https://img.shields.io/badge/card-updated_daily-a78bfa?style=flat-square&labelColor=0f0b1e" />

</div>

> [!NOTE]
> Every AI model ships with a **model card**: what it is, what it's for, how it was evaluated, and where it falls short.
> I evaluate AI for a living, so here is mine.

<img width="100%" src="assets/divider.svg?v=lav" />

## 📇 Model details

| | |
|:--|:--|
| **Developed by** | Quantam Sage |
| **Objective** | Build tools where AI does the work, but something checkable decides whether to trust it |
| **Model type** | Human · validates ML models, evaluates AI, and builds the backends around them |
| **Specialisation** | ML model validation (drift, explainability, stress testing) · AI output evaluation · inter-rater agreement · LLM-as-a-judge reliability · medical-imaging QA · payments backends |
| **Languages** | Python · TypeScript · SQL · Go (learning) |
| **Training method** | Human-in-the-loop: I write code with AI assistants, openly. I frame the problem, define what "correct" means, write the checks and review every result |
| **Release** | `sage.v2026`, with <!-- COUNT:START -->15<!-- COUNT:END --> public checkpoints |
| **License** | 🟢 Open to work |

## 🎯 Intended use

- ✅ Roles in **ML model validation and model risk**
- ✅ Roles in **AI evaluation, data quality and analytics**
- ✅ **Backend engineering** in Python for fintech
- ✅ Designing rubrics, and measuring whether raters (human or model) actually agree
- ✅ Building AI tools that show their sources and survive their own tests

**Out-of-scope use**

- ❌ Inventing citations, DOIs or metrics (`citewise-ai` refuses to)
- ❌ Shipping code that hasn't been tested
- ❌ Vibes-based evaluation

<img width="100%" src="assets/divider.svg?v=lav" />

## 📊 Benchmark highlights

<img width="100%" src="assets/metrics.svg?v=1" alt="About 3,300 MT-Bench expert votes, 92 tests, 97% coverage, 5 pipeline checkpoints, and the number of public projects" />

## 🧪 Evaluation protocol

<img width="100%" src="assets/trust-pipeline.svg?v=1" alt="Animated trust pipeline: an AI answer is checked by each of my tools before it is stamped trusted" />

| Checkpoint | Result | Evidence |
|:--|:--:|:--|
| Validates a model before release | ✅ | Bootstrap intervals, PSI drift, SHAP and stress scenarios, gated by YAML pass/fail criteria in `modelgate` |
| Measures rater agreement | ✅ | Cohen's kappa, exact agreement and overturn rate across independent scorers in `rubricops` |
| Knows when an AI judge is biased | ✅ | Position and verbosity bias against ~3,300 MT-Bench expert votes in `judgecheck` |
| Audits training labels | ✅ | Flags contradictions, duplicate rationales and speed anomalies, with evidence for each, in `labellint` |
| Doesn't let AI invent sources | ✅ | Every quote checked against its source page in `reference-based-revision-tool`; only real Crossref/OpenAlex records in `citewise-ai` |
| Checks medical-image segmentations | ✅ | Dice, HD95 (cross-checked against SimpleITK), rater agreement and DICOM de-identification checks in `segqa` |
| Keeps the books balanced | ✅ | Double entry enforced by PostgreSQL constraints, idempotency keys and SQL reconciliation in `ledgerline` |
| Tests before shipping | ✅ | 92 tests + CI in `judgecheck` · 97% coverage in `labellint` · Playwright browser tests in `rubricops` |
| Sandboxed patch evaluation | ✅ | `patchbench` grades a patch with SWE-bench-style FAIL_TO_PASS / PASS_TO_PASS checks, in a network-less, non-root container |
| Keeps AI numbers grounded | 🧪 | In `DataPilot` the AI writes SQL but every number comes from the data; in `ApiForge` the AI never grades its own tests |

<img width="100%" src="assets/divider.svg?v=lav" />

## 📦 Released checkpoints

<!-- PROJECTS:START -->
**🧪 AI evaluation & data quality**

<p align="center">
  <a href="https://github.com/quantamsage/rubricops"><img src="assets/cards/rubricops.svg?v=79d9ce5" width="49%" alt="RubricOps" /></a>
  <a href="https://github.com/quantamsage/judgecheck"><img src="assets/cards/judgecheck.svg?v=eefa9b9" width="49%" alt="JudgeCheck" /></a>
  <a href="https://github.com/quantamsage/labellint"><img src="assets/cards/labellint.svg?v=6567370" width="49%" alt="LabelLint" /></a>
  <a href="https://github.com/quantamsage/patchbench"><img src="assets/cards/patchbench.svg?v=fc0f522" width="49%" alt="PatchBench" /></a>
  <a href="https://github.com/quantamsage/segqa"><img src="assets/cards/segqa.svg?v=a2b0bb7" width="49%" alt="segqa" /></a>
  <a href="https://github.com/quantamsage/llm-response-evaluator"><img src="assets/cards/llm-response-evaluator.svg?v=3949c64" width="49%" alt="llm-response-evaluator" /></a>
</p>


**📚 Grounded AI apps**

<p align="center">
  <a href="https://github.com/quantamsage/reference-based-revision-tool"><img src="assets/cards/reference-based-revision-tool.svg?v=8c7407a" width="49%" alt="Revision Tool" /></a>
  <a href="https://github.com/quantamsage/citewise-ai"><img src="assets/cards/citewise-ai.svg?v=b1409b9" width="49%" alt="CiteWise AI" /></a>
  <a href="https://github.com/quantamsage/LogSense"><img src="assets/cards/LogSense.svg?v=8bc2753" width="49%" alt="LogSense" /></a>
  <a href="https://github.com/quantamsage/DataPilot"><img src="assets/cards/DataPilot.svg?v=e4ad9b8" width="49%" alt="DataPilot" /></a>
  <a href="https://github.com/quantamsage/ApiForge"><img src="assets/cards/ApiForge.svg?v=5b6a819" width="49%" alt="ApiForge" /></a>
  <a href="https://github.com/quantamsage/secassess-mcp"><img src="assets/cards/secassess-mcp.svg?v=ebf0728" width="49%" alt="secassess-mcp" /></a>
</p>


**🛠️ Web apps**

<p align="center">
  <a href="https://github.com/quantamsage/ledgerline"><img src="assets/cards/ledgerline.svg?v=cf6eaea" width="32.6%" alt="ledgerline" /></a>
  <a href="https://github.com/quantamsage/modelgate"><img src="assets/cards/modelgate.svg?v=3bdac67" width="32.6%" alt="modelgate" /></a>
  <a href="https://github.com/quantamsage/whatsapp-storefront"><img src="assets/cards/whatsapp-storefront.svg?v=946bf4f" width="32.6%" alt="whatsapp-storefront" /></a>
</p>
<!-- PROJECTS:END -->

<img width="100%" src="assets/divider.svg?v=lav" />

## 🏋️ Training activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/quantamsage/quantamsage/output/training-dark.svg">
  <img src="https://raw.githubusercontent.com/quantamsage/quantamsage/output/training.svg" width="100%" alt="Training run: cumulative contributions with daily activity, total, active days and streaks">
</picture>

<details>
  <summary>Full contribution calendar</summary>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/quantamsage/quantamsage/output/calendar-dark.svg">
    <img src="https://raw.githubusercontent.com/quantamsage/quantamsage/output/calendar.svg" width="100%" alt="This year's contribution calendar">
  </picture>
</details>

## 🧰 Architecture

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,go,ts,fastapi,nextjs,react,postgres,sqlite,prisma,docker,githubactions,git,linux,vscode&perline=14" />
</p>

## ⚠️ Known limitations

An honest model card lists what isn't finished yet.

- 🧪 **ModelGate, SegQA and Ledgerline use only synthetic or fictional data**, and their READMEs say so.
- ⏳ **JudgeCheck's model-judge study is still running.** Results get published when they're real, not before.
- 🧪 **LabelLint's scores come from synthetic data**, and its README says so.
- 🤖 **DataPilot, ApiForge and LogSense have only been tested with a scripted model.** Live-model results come next, including where they go wrong.

<img width="100%" src="assets/divider.svg?v=lav" />

## 📎 Citation

If this model is useful to you, please cite it. Better still, get in touch:

```bibtex
@person{sage2026quantam,
  name   = {Quantam Sage},
  focus  = {ML model validation, AI evaluation, backend engineering},
  github = {github.com/quantamsage},
  email  = {judyjudith119@gmail.com},
  status = {open to work}
}
```

<div align="center">

<a href="mailto:judyjudith119@gmail.com"><img src="https://img.shields.io/badge/Email-0f0b1e?style=for-the-badge&logo=gmail&logoColor=C4A7FF" /></a>
<a href="https://github.com/quantamsage"><img src="https://img.shields.io/badge/GitHub-0f0b1e?style=for-the-badge&logo=github&logoColor=white" /></a>
<!-- LINKEDIN: replace YOUR_LINKEDIN, then delete this comment's opening and closing markers to show it.
<a href="https://linkedin.com/in/YOUR_LINKEDIN"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
-->

</div>

<img width="100%" src="assets/footer.svg?v=1" alt="End of model card" />
