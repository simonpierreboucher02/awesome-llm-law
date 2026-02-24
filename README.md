<p align="center">
  <img src="https://img.shields.io/badge/%E2%9A%96%EF%B8%8F_Awesome-LLM_&_Law-8B5CF6?style=for-the-badge&labelColor=1a1a2e" alt="Awesome LLM & Law"/>
</p>

<h1 align="center">Awesome LLM & Law</h1>

<p align="center">
  <strong>A curated collection of resources at the intersection of Large Language Models and the Legal Domain</strong>
</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge-flat2.svg" alt="Awesome"></a>
  <img src="https://img.shields.io/badge/Resources-300%2B-blue?style=flat-square" alt="Resources"/>
  <img src="https://img.shields.io/badge/Models-15%2B-green?style=flat-square" alt="Models"/>
  <img src="https://img.shields.io/badge/Datasets-25%2B-orange?style=flat-square" alt="Datasets"/>
  <img src="https://img.shields.io/badge/Benchmarks-12%2B-red?style=flat-square" alt="Benchmarks"/>
  <img src="https://img.shields.io/badge/Tools-30%2B-purple?style=flat-square" alt="Tools"/>
  <img src="https://img.shields.io/badge/Papers-50%2B-yellow?style=flat-square" alt="Papers"/>
  <img src="https://img.shields.io/github/license/spbou4/awesome-llm-law?style=flat-square&color=brightgreen" alt="License"/>
  <img src="https://img.shields.io/github/stars/spbou4/awesome-llm-law?style=flat-square" alt="Stars"/>
  <img src="https://img.shields.io/github/last-commit/spbou4/awesome-llm-law?style=flat-square" alt="Last Commit"/>
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" alt="PRs Welcome"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Domain-Legal_AI-ff6b6b?style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0IiBmaWxsPSJ3aGl0ZSI+PHBhdGggZD0iTTEyIDJMMiAyMmgyMEwxMiAyeiIvPjwvc3ZnPg==" alt="Legal AI"/>
  <img src="https://img.shields.io/badge/Focus-NLP_|_LLM_|_Law-4ecdc4?style=flat-square" alt="Focus"/>
  <img src="https://img.shields.io/badge/Updated-February_2026-informational?style=flat-square" alt="Updated"/>
</p>

---

## Table of Contents

- [About](#about)
- [Legal LLM Models](#-legal-llm-models)
- [Benchmarks & Evaluation](#-benchmarks--evaluation)
- [Datasets](#-datasets)
- [Commercial Platforms & Tools](#-commercial-platforms--tools)
- [Open Source Tools & Frameworks](#-open-source-tools--frameworks)
- [NLP Libraries for Legal Text](#-nlp-libraries-for-legal-text)
- [Research Papers](#-research-papers)
  - [Surveys](#surveys)
  - [GPT-4 & Bar Exam](#gpt-4--bar-exam)
  - [Hallucination in Legal AI](#hallucination-in-legal-ai)
  - [Bias & Fairness](#bias--fairness)
  - [Legal Reasoning](#legal-reasoning)
- [Awesome Lists & Curated Repos](#-awesome-lists--curated-repos)
- [Education & Courses](#-education--courses)
- [Conferences & Workshops](#-conferences--workshops)
- [Regulation & Governance](#-regulation--governance)
- [Ethics & Responsible AI in Law](#-ethics--responsible-ai-in-law)
- [Legal Prompt Engineering](#-legal-prompt-engineering)
- [Podcasts, Blogs & Newsletters](#-podcasts-blogs--newsletters)
- [Market Insights & Statistics](#-market-insights--statistics)
- [Contributing](#contributing)
- [Authors](#authors)
- [License](#license)

---

## About

The legal industry is undergoing a profound transformation driven by Large Language Models. From automating contract review to passing the bar exam, LLMs are reshaping how law is practiced, studied, and regulated. This awesome list compiles the most comprehensive collection of resources at this critical intersection.

> **AI adoption in law soared from 19% (2023) to 79% (2025).** The shift has moved from "whether to use AI" to "how to govern, supervise, and integrate it responsibly." -- ABA Task Force Report, December 2025

---

## Legal LLM Models

Models specifically trained or fine-tuned for the legal domain.

### Encoder Models

| Model | Params | Base | Description | Links |
|:------|:------:|:----:|:------------|:------|
| ![BERT](https://img.shields.io/badge/LEGAL--BERT-110M-blue?style=flat-square) | 110M | BERT | Pre-trained on 12GB diverse English legal text (EU/UK legislation, court cases, US contracts) | [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/abs/2010.02559) [![HF](https://img.shields.io/badge/HF-Model-yellow?style=flat-square)](https://huggingface.co/nlpaueb/legal-bert-base-uncased) |
| ![BERT](https://img.shields.io/badge/CaseHOLD_BERT-110M-blue?style=flat-square) | 110M | BERT | Trained on 3.4M legal decisions from Harvard Law case corpus (1965-present) | [![HF](https://img.shields.io/badge/HF-Model-yellow?style=flat-square)](https://huggingface.co/casehold/legalbert) |
| ![BERT](https://img.shields.io/badge/Pile--of--Law_BERT-340M-blue?style=flat-square) | 340M | BERT-Large | Trained on the 256GB Pile of Law dataset | [![HF](https://img.shields.io/badge/HF-Model-yellow?style=flat-square)](https://huggingface.co/pile-of-law/legalbert-large-1.7M-1) |
| ![BERT](https://img.shields.io/badge/LegalPro--BERT-340M-blue?style=flat-square) | 340M | BERT-Large | Fine-tuned for classification of legal provisions | [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/abs/2404.10097) |

### Generative / Decoder Models

| Model | Params | Base | Description | Links |
|:------|:------:|:----:|:------------|:------|
| ![SaulLM](https://img.shields.io/badge/SaulLM--7B-7B-green?style=flat-square) | 7B | Mistral-7B | First LLM designed explicitly for legal text. 30B+ legal tokens. MIT License | [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/abs/2403.03883) [![HF](https://img.shields.io/badge/HF-Model-yellow?style=flat-square)](https://huggingface.co/Equall/Saul-7B-Base) |
| ![SaulLM](https://img.shields.io/badge/SaulLM--54B-54B-green?style=flat-square) | 54B | Mixtral | Outperformed GPT-4 on LegalBench average. MIT License | [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/abs/2407.19584) |
| ![SaulLM](https://img.shields.io/badge/SaulLM--141B-141B-green?style=flat-square) | 141B | Mixtral | Largest open legal LLM. 540B+ legal tokens. NeurIPS 2024. MIT License | [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/abs/2407.19584) [![HF](https://img.shields.io/badge/HF-Model-yellow?style=flat-square)](https://huggingface.co/Equall/SaulLM-141B-Instruct) |
| ![Lawma](https://img.shields.io/badge/Lawma--8B-8B-green?style=flat-square) | 8B | Llama | Outperforms GPT-4 on 95% of legal classification tasks. ICLR 2025 | [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/html/2407.16615) [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/socialfoundations/lawma) [![HF](https://img.shields.io/badge/HF-Model-yellow?style=flat-square)](https://huggingface.co/ricdomolm/lawma-8b) |
| ![KL3M](https://img.shields.io/badge/KL3M-1.7B-green?style=flat-square) | 1.7B | From Scratch | First LLM trained entirely on legally-permissible data. ~350B tokens. CC-BY 4.0 | [![HF](https://img.shields.io/badge/HF-Model-yellow?style=flat-square)](https://huggingface.co/alea-institute/kl3m-003-1.7b) [![Web](https://img.shields.io/badge/Web-Site-blue?style=flat-square)](https://273ventures.com/kl3m-the-first-legal-large-language-model/) |
| ![ChatLaw](https://img.shields.io/badge/ChatLaw-13B-green?style=flat-square) | 13B | Ziya-LLaMA | Chinese legal LLM from Peking University. MoE + multi-agent | [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/abs/2306.16092) [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/PKU-YuanGroup/ChatLaw) |
| ![LaWGPT](https://img.shields.io/badge/LaWGPT-7B-green?style=flat-square) | 7B | LLaMA | First open-source Chinese legal LLM. ~5.7K GitHub stars | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/pengxiao-song/LaWGPT) [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/html/2406.04614v1) |
| ![DISC](https://img.shields.io/badge/DISC--LawLLM-13B-green?style=flat-square) | 13B | - | Fudan University. Second only to GPT-4 on LawBench | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/FudanDISC/DISC-LawLLM) [![HF](https://img.shields.io/badge/HF-Model-yellow?style=flat-square)](https://huggingface.co/ShengbinYue/DISC-LawLLM) |
| ![Lawyer](https://img.shields.io/badge/Lawyer_LLaMA-13B-green?style=flat-square) | 13B | LLaMA | Chinese legal LLM with retrieval module to reduce hallucinations | [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/abs/2305.15062) [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/AndrewZhe/lawyer-llama) |
| ![InternLM](https://img.shields.io/badge/InternLM--Law-7B-green?style=flat-square) | 7B | InternLM | Open source Chinese legal LLM. COLING 2025 | [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/html/2406.14887) |
| ![LawLLM](https://img.shields.io/badge/LawLLM-7B-green?style=flat-square) | 7B | - | Multi-task model for US legal system: retrieval, recommendation, judgment prediction | [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/html/2407.21065v1) |
| ![AdaptLLM](https://img.shields.io/badge/AdaptLLM_Law-7B-green?style=flat-square) | 7B | - | Domain-adapted chat model for law | [![HF](https://img.shields.io/badge/HF-Model-yellow?style=flat-square)](https://huggingface.co/AdaptLLM/law-chat) |

---

## Benchmarks & Evaluation

Standardized benchmarks for evaluating LLM performance on legal tasks.

| Benchmark | Tasks | Languages | Venue | Description | Links |
|:----------|:-----:|:---------:|:-----:|:------------|:------|
| ![LegalBench](https://img.shields.io/badge/LegalBench-162_tasks-brightgreen?style=flat-square) | 162 | EN | NeurIPS 2023 | Gold standard. 6 categories of legal reasoning from 40 contributors | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/HazyResearch/legalbench) [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/abs/2308.11462) [![HF](https://img.shields.io/badge/HF-Data-yellow?style=flat-square)](https://huggingface.co/datasets/nguha/legalbench) |
| ![LexGLUE](https://img.shields.io/badge/LexGLUE-7_tasks-brightgreen?style=flat-square) | 7 | EN | ACL 2022 | GLUE-style benchmark for law. ECtHR, SCOTUS, EUR-LEX, LEDGAR, UNFAIR-ToS, CaseHOLD | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/coastalcph/lex-glue) [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/abs/2110.00976) |
| ![LEXTREME](https://img.shields.io/badge/LEXTREME-11_datasets-brightgreen?style=flat-square) | 11 | 24 langs | EMNLP 2023 | Multilingual legal benchmark across 8 language groups | [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/abs/2301.13126) |
| ![LawBench](https://img.shields.io/badge/LawBench-20_tasks-brightgreen?style=flat-square) | 20 | ZH | EMNLP 2024 | First benchmark for Chinese legal tasks. 51+ LLMs evaluated | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/open-compass/LawBench) |
| ![LegalAgentBench](https://img.shields.io/badge/LegalAgentBench-17_corpora-brightgreen?style=flat-square) | 37 tools | ZH | ACL 2025 | Evaluates LLM agents in Chinese legal domain with 37 tools | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/CSHaitao/LegalAgentBench) [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/abs/2412.17259) |
| ![LEXam](https://img.shields.io/badge/LEXam-340_exams-brightgreen?style=flat-square) | 340 | EN | 2025 | 340 law exams for evaluating legal reasoning | [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/html/2505.12864v1) |
| ![LegalEval-Q](https://img.shields.io/badge/LegalEval--Q-49_LLMs-brightgreen?style=flat-square) | 49 | EN | 2025 | Quality evaluation of LLM-generated legal text (clarity, coherence, terminology) | [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/html/2505.24826v2) |
| ![MSLR](https://img.shields.io/badge/MSLR-IRAC_framework-brightgreen?style=flat-square) | Multi-step | ZH | 2025 | Multi-step legal reasoning using IRAC framework | [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/abs/2511.07979) |

---

## Datasets

### Pre-training Corpora

| Dataset | Size | Languages | Description | Links |
|:--------|:----:|:---------:|:------------|:------|
| ![Pile](https://img.shields.io/badge/Pile_of_Law-256GB-orange?style=flat-square) | 256GB | EN | Open corpus from 35 sources: opinions, regulations, contracts | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/Breakend/PileOfLaw) [![HF](https://img.shields.io/badge/HF-Data-yellow?style=flat-square)](https://huggingface.co/datasets/pile-of-law/pile-of-law) |
| ![Multi](https://img.shields.io/badge/MultiLegalPile-689GB-orange?style=flat-square) | 689GB | 24 langs | Multilingual legal corpus from 17 jurisdictions | [![HF](https://img.shields.io/badge/HF-Data-yellow?style=flat-square)](https://huggingface.co/datasets/joelniklaus/Multi_Legal_Pile) |

### Task-Specific Datasets

| Dataset | Size | Task | Venue | Description | Links |
|:--------|:----:|:----:|:-----:|:------------|:------|
| ![CUAD](https://img.shields.io/badge/CUAD-510_contracts-orange?style=flat-square) | 13K+ labels | Contract QA | NeurIPS 2021 | 41 clause types in commercial contracts | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/TheAtticusProject/cuad) [![HF](https://img.shields.io/badge/HF-Data-yellow?style=flat-square)](https://huggingface.co/datasets/theatticusproject/cuad-qa) |
| ![CaseHOLD](https://img.shields.io/badge/CaseHOLD-53K%2B_questions-orange?style=flat-square) | 53K+ | Holding QA | ICAIL 2021 | Legal holding identification from citations | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/reglab/casehold) |
| ![MAUD](https://img.shields.io/badge/MAUD-Expert_annotated-orange?style=flat-square) | Expert | M&A Reading | 2023 | Merger agreement understanding dataset | [![Web](https://img.shields.io/badge/Web-Site-blue?style=flat-square)](https://www.atticusprojectai.org/maud) |
| ![ContractNLI](https://img.shields.io/badge/ContractNLI-607_NDAs-orange?style=flat-square) | 607 NDAs | NLI | 2021 | Document-level NLI on non-disclosure agreements | [![Web](https://img.shields.io/badge/Web-Site-blue?style=flat-square)](https://stanfordnlp.github.io/contract-nli/) |
| ![EUR-LEX](https://img.shields.io/badge/Multi--EURLEX-65K_laws-orange?style=flat-square) | 65K | Classification | EMNLP 2021 | Multi-lingual EU law classification. 23 languages | [![Paper](https://img.shields.io/badge/Paper-ACL-red?style=flat-square)](https://aclanthology.org/2021.emnlp-main.559/) |
| ![LEDGAR](https://img.shields.io/badge/LEDGAR-850K_provisions-orange?style=flat-square) | 850K | Classification | 2020 | Contract provision classification from SEC/EDGAR | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/coastalcph/lex-glue) |
| ![ECtHR](https://img.shields.io/badge/ECtHR-Thousands-orange?style=flat-square) | Thousands | Classification | 2021 | European Court of Human Rights violation prediction | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/coastalcph/lex-glue) |
| ![UNFAIR](https://img.shields.io/badge/UNFAIR--ToS-8_types-orange?style=flat-square) | Thousands | Classification | 2019 | Unfair terms of service detection | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/coastalcph/lex-glue) |

### NER Datasets

| Dataset | Scope | Description | Links |
|:--------|:-----:|:------------|:------|
| ![NER-DE](https://img.shields.io/badge/Legal_NER_(DE)-53K_entities-orange?style=flat-square) | German | 19 fine-grained entity classes. CC-BY 4.0 | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/elenanereiss/Legal-Entity-Recognition) |
| ![NER-IN](https://img.shields.io/badge/Legal_NER_(IN)-9K_sentences-orange?style=flat-square) | Indian | 9,435 judgment sentences for Indian legal NER | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/Legal-NLP-EkStep/legal_NER) |
| ![E-NER](https://img.shields.io/badge/E--NER-Annotated-orange?style=flat-square) | General | Annotated NER corpus for legal text. NLLP 2022 | [![Paper](https://img.shields.io/badge/Paper-ACL-red?style=flat-square)](https://aclanthology.org/2022.nllp-1.22/) |

---

## Commercial Platforms & Tools

Enterprise and commercial AI solutions for the legal industry.

### Tier 1 -- Market Leaders

| Platform | Valuation/Funding | Users | Description | Links |
|:---------|:-----------------:|:-----:|:------------|:------|
| ![Harvey](https://img.shields.io/badge/Harvey_AI-$8B+_valuation-ff6b6b?style=flat-square) | ~$8B (2025) | 100K+ lawyers | Professional-class AI for law firms. ~$195M ARR | [![Web](https://img.shields.io/badge/Web-harvey.ai-blue?style=flat-square)](https://www.harvey.ai/) |
| ![CoCounsel](https://img.shields.io/badge/CoCounsel-Thomson_Reuters-ff6b6b?style=flat-square) | $650M acquisition | 1M users | First AI legal assistant (GPT-4). Agentic workflows | [![Web](https://img.shields.io/badge/Web-casetext.com-blue?style=flat-square)](https://casetext.com/) |
| ![Lexis](https://img.shields.io/badge/Lexis+_AI_/_Protege-LexisNexis-ff6b6b?style=flat-square) | RELX Group | Enterprise | Multi-model AI (GPT-5, Claude, o3). "Best Fit" mode | [![Web](https://img.shields.io/badge/Web-lexisnexis.com-blue?style=flat-square)](https://www.lexisnexis.com/en-us/products/lexis-plus-protege.page) |
| ![vLex](https://img.shields.io/badge/vLex_/_Vincent-$1B_acquisition-ff6b6b?style=flat-square) | $1B (Clio) | 8/10 top firms | 1B+ documents across 110 jurisdictions. AALL Award 2024 | [![Web](https://img.shields.io/badge/Web-vlex.com-blue?style=flat-square)](https://vlex.com/) |
| ![Westlaw](https://img.shields.io/badge/Westlaw_Advantage-Thomson_Reuters-ff6b6b?style=flat-square) | RELX Group | Enterprise | Agentic AI workflows for legal tasks | [![Web](https://img.shields.io/badge/Web-westlaw.com-blue?style=flat-square)](https://www.westlaw.com/) |

### Tier 2 -- Major Players

| Platform | Funding | Specialty | Description | Links |
|:---------|:-------:|:---------:|:------------|:------|
| ![Luminance](https://img.shields.io/badge/Luminance-$75M_Series_C-4ecdc4?style=flat-square) | $75M+ | Contracts | Used by 1,000+ orgs. Forbes AI 50. Revenue doubled 2025 | [![Web](https://img.shields.io/badge/Web-luminance.com-blue?style=flat-square)](https://www.luminance.com/) |
| ![Spellbook](https://img.shields.io/badge/Spellbook-$50M-4ecdc4?style=flat-square) | $50M | Contracts | AI copilot in MS Word. 4,000+ firms | [![Web](https://img.shields.io/badge/Web-spellbook.legal-blue?style=flat-square)](https://www.spellbook.legal/) |
| ![Ironclad](https://img.shields.io/badge/Ironclad-Gartner_Leader-4ecdc4?style=flat-square) | $350M+ | CLM | Gartner Magic Quadrant Leader 2024. 40min to 2min redlining | [![Web](https://img.shields.io/badge/Web-ironcladapp.com-blue?style=flat-square)](https://ironcladapp.com/) |
| ![EvenUp](https://img.shields.io/badge/EvenUp-$235M_total-4ecdc4?style=flat-square) | $235M | PI Litigation | Unicorn. AI for personal injury litigation | [![Web](https://img.shields.io/badge/Web-evenuplaw.com-blue?style=flat-square)](https://www.evenuplaw.com/) |
| ![Paxton](https://img.shields.io/badge/Paxton_AI-$28M-4ecdc4?style=flat-square) | $28M | All-in-One | SOC 2, ISO 27001, HIPAA. 2025 Legalweek Award | [![Web](https://img.shields.io/badge/Web-paxton.ai-blue?style=flat-square)](https://www.paxton.ai/) |
| ![LegalFly](https://img.shields.io/badge/LegalFly-EUR_17M+-4ecdc4?style=flat-square) | EUR 17M+ | In-house | European agentic AI. Used by Luxembourg government | [![Web](https://img.shields.io/badge/Web-legalfly.com-blue?style=flat-square)](https://www.legalfly.com/) |
| ![Kira](https://img.shields.io/badge/Kira_(Litera)-Tier_1-4ecdc4?style=flat-square) | Litera | Due Diligence | 90%+ accuracy. ~70 of top 100 global firms | [![Web](https://img.shields.io/badge/Web-litera.com-blue?style=flat-square)](https://www.litera.com/products/kira) |

### Tier 3 -- Practice Management & eDiscovery

| Platform | Specialty | Description | Links |
|:---------|:---------:|:------------|:------|
| ![Clio](https://img.shields.io/badge/Clio-$5B_valuation-ffe66d?style=flat-square) | Practice Mgmt | Cloud-based with Clio Duo AI assistant | [![Web](https://img.shields.io/badge/Web-clio.com-blue?style=flat-square)](https://www.clio.com/) |
| ![Everlaw](https://img.shields.io/badge/Everlaw-%231_G2_eDiscovery-ffe66d?style=flat-square) | eDiscovery | #1 G2 Spring 2025. Interrogate 10M+ documents | [![Web](https://img.shields.io/badge/Web-everlaw.com-blue?style=flat-square)](https://www.everlaw.com/product/everlaw-ai/) |
| ![Relativity](https://img.shields.io/badge/Relativity-Enterprise-ffe66d?style=flat-square) | eDiscovery | aiR for generative AI-powered review and privilege spotting | [![Web](https://img.shields.io/badge/Web-relativity.com-blue?style=flat-square)](https://www.relativity.com/) |
| ![Robin](https://img.shields.io/badge/Robin_AI-Human_in_Loop-ffe66d?style=flat-square) | Contracts | AI + managed services for contract review | [![Web](https://img.shields.io/badge/Web-robinai.com-blue?style=flat-square)](https://www.robinai.com/) |

---

## Open Source Tools & Frameworks

Free and open-source legal AI tools and platforms.

| Tool | License | Description | Links |
|:-----|:-------:|:------------|:------|
| ![OLAW](https://img.shields.io/badge/OLAW-Harvard_LIL-9b59b6?style=flat-square) | Open | RAG workbench for legal AI UX research. CourtListener API | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/harvard-lil/olaw) |
| ![CourtListener](https://img.shields.io/badge/CourtListener-Free_Law_Project-9b59b6?style=flat-square) | Open | Fully-searchable archive of court data. Since 2009 | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/freelawproject/courtlistener) [![Web](https://img.shields.io/badge/Web-courtlistener.com-blue?style=flat-square)](https://www.courtlistener.com/) |
| ![Docassemble](https://img.shields.io/badge/Docassemble-MIT-9b59b6?style=flat-square) | MIT | Expert system for guided interviews and document assembly | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/jhpyle/docassemble) [![Web](https://img.shields.io/badge/Web-docassemble.org-blue?style=flat-square)](https://docassemble.org/) |
| ![LawGlance](https://img.shields.io/badge/LawGlance-Open_Source-9b59b6?style=flat-square) | Open | Free RAG-based AI legal assistant | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/lawglance/lawglance) |
| ![ContraxSuite](https://img.shields.io/badge/ContraxSuite-Open_Source-9b59b6?style=flat-square) | Open | Document and contract analytics built on LexNLP | [![Web](https://img.shields.io/badge/Web-contraxsuite.com-blue?style=flat-square)](https://contraxsuite.com/) |
| ![OLDP](https://img.shields.io/badge/OLDP-Open_Source-9b59b6?style=flat-square) | Open | Open platform for legal data with API access | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/openlegaldata/oldp) |
| ![AskLegal](https://img.shields.io/badge/AskLegal.ai-Open_Source-9b59b6?style=flat-square) | Open | RAG pipeline with InLegalBERT + FAISS for Indian law | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/Kopika0208/AskLegal.ai-AI-Legal-Assistant) |
| ![ClearClause](https://img.shields.io/badge/ClearClause-Open_Source-9b59b6?style=flat-square) | Open | Gemini-powered legal QnA, summaries, and semantic search | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/sanketjadhav09/ClearClause-Legal-AI-Assistant) |
| ![LegalAdvisor](https://img.shields.io/badge/Legal_Advisor_LLM-Open_Source-9b59b6?style=flat-square) | Open | LLM with vector databases and RAG for legal guidance | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/izam-mohammed/Legal-Advisor-LLM) |
| ![AssemblyLine](https://img.shields.io/badge/Document_Assembly_Line-Suffolk_LIT-9b59b6?style=flat-square) | Open | Court forms, guided interviews, and e-filing tools | [![Web](https://img.shields.io/badge/Web-assemblyline-blue?style=flat-square)](https://assemblyline.suffolklitlab.org/) |

---

## NLP Libraries for Legal Text

Specialized libraries and tools for processing legal language.

| Library | Language | Description | Links |
|:--------|:--------:|:------------|:------|
| ![LexNLP](https://img.shields.io/badge/LexNLP-Python-3776ab?style=flat-square) | Python | Leading legal NLP library. 18+ structured extraction types | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/LexPredict/lexpredict-lexnlp) [![Web](https://img.shields.io/badge/Web-contraxsuite.com-blue?style=flat-square)](https://contraxsuite.com/lexnlp/) |
| ![Blackstone](https://img.shields.io/badge/Blackstone-spaCy-3776ab?style=flat-square) | Python | spaCy pipeline for legal text. NER for case names, citations | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/ICLRandD/Blackstone) |
| ![eyecite](https://img.shields.io/badge/eyecite-Python-3776ab?style=flat-square) | Python | High-performance citation extraction. Tested on 55M+ citations | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/freelawproject/eyecite) |

---

## Research Papers

### Surveys

| Paper | Venue | Year | Links |
|:------|:-----:|:----:|:------|
| Large Language Models in Legal Systems: A Survey | Nature H&SS Comms | 2025 | [![Paper](https://img.shields.io/badge/Paper-Nature-red?style=flat-square)](https://www.nature.com/articles/s41599-025-05924-3) |
| Large Language Models Meet Legal AI: A Survey | arXiv | 2025 | [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/html/2509.09969v1) |
| When LLMs Meet Law: Dual-Lens Taxonomy | arXiv | 2025 | [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/html/2507.07748) |
| Large Language Models in Law: A Survey | arXiv | 2023 | [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/pdf/2312.03718) |
| NLP for the Legal Domain: A Survey | arXiv | 2024 | [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/pdf/2410.21306) |
| Evaluation of LLMs in Legal Applications | arXiv | 2025 | [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/html/2601.15267) |

### GPT-4 & Bar Exam

| Paper | Key Findings | Links |
|:------|:-------------|:------|
| GPT-4 Passes the Bar Exam (Katz et al., 2023) | Scored 90th percentile overall on UBE. 26% improvement over GPT-3.5 | [![Paper](https://img.shields.io/badge/Paper-SSRN-red?style=flat-square)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4389233) [![Stanford](https://img.shields.io/badge/Analysis-Stanford-blue?style=flat-square)](https://law.stanford.edu/2023/04/19/gpt-4-passes-the-bar-exam-what-that-means-for-artificial-intelligence-tools-in-the-legal-industry/) |
| Re-Evaluating GPT-4's Bar Exam (Martinez, 2023) | Closer to 60th percentile for first-time takers; ~40th on essays alone | [![Paper](https://img.shields.io/badge/Paper-SSRN-red?style=flat-square)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4441311) |

### Hallucination in Legal AI

> ![Warning](https://img.shields.io/badge/WARNING-973%2B_documented_cases-red?style=flat-square) of AI-generated fabricated legal citations as of 2025

| Paper | Key Findings | Links |
|:------|:-------------|:------|
| Hallucination-Free? Assessing AI Legal Research Tools (Magesh et al., 2024) | Hallucinations remain substantial despite advances | [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/abs/2405.20362) [![Journal](https://img.shields.io/badge/Journal-JELS-blue?style=flat-square)](https://onlinelibrary.wiley.com/doi/full/10.1111/jels.12413) |
| Large Legal Fictions (Dahl et al., 2024) | GPT-4 hallucinations: 58%. Llama 2: 88%. Holdings: 75%+ | [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/abs/2401.01301) [![Journal](https://img.shields.io/badge/Journal-Oxford-blue?style=flat-square)](https://academic.oup.com/jla/article/16/1/64/7699227) |
| Hallucinating Law (Stanford HAI) | Legal mistakes with LLMs are pervasive | [![Web](https://img.shields.io/badge/Web-Stanford_HAI-blue?style=flat-square)](https://hai.stanford.edu/news/hallucinating-law-legal-mistakes-large-language-models-are-pervasive) |
| AI Hallucination Cases Database | Tracking 973+ cases. 200+ in 2025 alone | [![Web](https://img.shields.io/badge/Web-Database-blue?style=flat-square)](https://www.damiencharlotin.com/hallucinations/) |

### Bias & Fairness

| Paper | Venue | Links |
|:------|:-----:|:------|
| Mitigating Algorithmic Bias: Strategies for Addressing | UNM, 2024 | [![Paper](https://img.shields.io/badge/Paper-PDF-red?style=flat-square)](https://digitalrepository.unm.edu/cgi/viewcontent.cgi?article=1959&context=law_facultyscholarship) |
| Bias in AI (Supported) Decision Making | IJCA | [![Paper](https://img.shields.io/badge/Paper-Journal-red?style=flat-square)](https://iacajournal.org/articles/10.36745/ijca.598) |
| AI at the Bench: Legal and Ethical Challenges | Cambridge D&P | [![Paper](https://img.shields.io/badge/Paper-Cambridge-red?style=flat-square)](https://www.cambridge.org/core/journals/data-and-policy/article/artificial-intelligence-at-the-bench-legal-and-ethical-challenges-of-informingor-misinformingjudicial-decisionmaking-through-generative-ai/D1989AC5C81FB67A5FABB552D3831E46) |
| Comprehensive Survey on Bias and Fairness in GenAI | Springer, 2024 | [![Paper](https://img.shields.io/badge/Paper-Springer-red?style=flat-square)](https://link.springer.com/chapter/10.1007/978-981-96-7273-8_22) |

### Legal Reasoning

| Paper | Venue | Links |
|:------|:-----:|:------|
| Benchmarking Multi-Step Legal Reasoning | arXiv, 2025 | [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/abs/2511.07979) |
| Towards Robust Legal Reasoning: Logical LLMs | arXiv, 2025 | [![Paper](https://img.shields.io/badge/Paper-arxiv-red?style=flat-square)](https://arxiv.org/html/2502.17638v1) |
| LLMs for Legal Interpretation? Don't Take Their Word | 2025 | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/bwaldon/llms-legal-interp) |

---

## Awesome Lists & Curated Repos

Other curated collections in the legal AI space.

| Repository | Description | Links |
|:-----------|:------------|:------|
| ![Awesome](https://img.shields.io/badge/Awesome--LegalAI--Resources-Comprehensive-e74c3c?style=flat-square) | Most comprehensive LegalAI data, datasets, and resources | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/CSHaitao/Awesome-LegalAI-Resources) |
| ![Awesome](https://img.shields.io/badge/LLM--and--Law-Papers-e74c3c?style=flat-square) | Summarizing papers related to LLMs and law | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/Jeryi-Sun/LLM-and-Law) |
| ![Awesome](https://img.shields.io/badge/Legal--LLMs--GPTs-Liquid_Legal-e74c3c?style=flat-square) | Legal LLMs and GPTs by Liquid Legal Institute | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/Liquid-Legal-Institute/Legal-LLMs-GPTs) |
| ![Awesome](https://img.shields.io/badge/Legal--Text--Analytics-Methods_&_Tools-e74c3c?style=flat-square) | Legal text analytics resources | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/Liquid-Legal-Institute/Legal-Text-Analytics) |
| ![Awesome](https://img.shields.io/badge/Legal--Ontologies-Knowledge_Graphs-e74c3c?style=flat-square) | Legal ontologies and data schemes | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/Liquid-Legal-Institute/Legal-Ontologies) |
| ![Awesome](https://img.shields.io/badge/awesome--legal--data-By_Region-e74c3c?style=flat-square) | Legal datasets grouped by country/region | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/openlegaldata/awesome-legal-data) |
| ![Awesome](https://img.shields.io/badge/awesome--legal--nlp-Maastricht-e74c3c?style=flat-square) | Legal NLP resources from Maastricht Law & Tech | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/maastrichtlawtech/awesome-legal-nlp) |
| ![Awesome](https://img.shields.io/badge/awesome--legal-Free_Docs-e74c3c?style=flat-square) | Free legal documents for companies | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/ankane/awesome-legal) |
| ![Awesome](https://img.shields.io/badge/legal--ml--datasets-Tasks_&_Data-e74c3c?style=flat-square) | Collection of datasets for legal ML | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/neelguha/legal-ml-datasets) |
| ![Awesome](https://img.shields.io/badge/LLMs_Meet_Law-Dual_Taxonomy-e74c3c?style=flat-square) | Comprehensive review of LLMs in legal domains | [![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=flat-square)](https://github.com/Kilimajaro/LLMs_Meet_Law) |

---

## Education & Courses

### University Programs

| Course | Institution | Format | Description | Links |
|:-------|:----------:|:------:|:------------|:------|
| ![Stanford](https://img.shields.io/badge/AI_Strategy_for_Legal_Leaders-Stanford_Law-8b0000?style=flat-square) | Stanford Law | Online | Executive course. LLMs, hallucination, AI jargon | [![Web](https://img.shields.io/badge/Web-Stanford-blue?style=flat-square)](https://law.stanford.edu/executive-education/ai-strategy-for-legal-leaders/) |
| ![Harvard](https://img.shields.io/badge/AI_and_the_Law-Harvard_Law-8b0000?style=flat-square) | Harvard Law | In-Person | Executive education with Berkman Klein Center | [![Web](https://img.shields.io/badge/Web-Harvard-blue?style=flat-square)](https://hls.harvard.edu/executive-education/programs/in-person-programs/ai-and-the-law-navigating-the-new-legal-landscape/) |
| ![Harvard](https://img.shields.io/badge/CS50_for_Lawyers-Harvard_Law-8b0000?style=flat-square) | Harvard Law | On-Campus | Technical instruction + legal discussion | [![Web](https://img.shields.io/badge/Web-Harvard-blue?style=flat-square)](https://hls.harvard.edu/courses/cs50-and-ai-for-lawyers/) |
| ![Stanford](https://img.shields.io/badge/Governing_AI-Stanford_Law-8b0000?style=flat-square) | Stanford Law | On-Campus | AI governance, law, policy, and institutions | [![Web](https://img.shields.io/badge/Web-Stanford-blue?style=flat-square)](https://law.stanford.edu/courses/governing-artificial-intelligence-law-policy-and-institutions/) |
| ![Stanford](https://img.shields.io/badge/AI_For_Legal_Help-Stanford_Law-8b0000?style=flat-square) | Stanford Law | Practicum | Hands-on: pairs students with legal aid organizations | [![Web](https://img.shields.io/badge/Web-Stanford-blue?style=flat-square)](https://law.stanford.edu/courses/policy-practicum-ai-for-legal-help/) |

### Online Courses

| Course | Platform | Description | Links |
|:-------|:--------:|:------------|:------|
| ![Coursera](https://img.shields.io/badge/AI_&_Law-Coursera_/_Lund-0056d2?style=flat-square) | Coursera | 4-week course on AI's effect on law | [![Web](https://img.shields.io/badge/Web-Coursera-blue?style=flat-square)](https://www.coursera.org/learn/ai-law) |
| ![Coursera](https://img.shields.io/badge/AI_in_Law_Specialization-Coursera-0056d2?style=flat-square) | Coursera | GenAI for legal research, automation, contract drafting | [![Web](https://img.shields.io/badge/Web-Coursera-blue?style=flat-square)](https://www.coursera.org/specializations/ai-in-law-research-risk-and-legal-drafting) |
| ![Coursera](https://img.shields.io/badge/AI_for_Lawyers-Michigan-0056d2?style=flat-square) | Coursera | 4-course specialization with skills-based approach | [![Web](https://img.shields.io/badge/Web-Coursera-blue?style=flat-square)](https://www.coursera.org/specializations/ai-for-lawyers-and-other-advocates) |
| ![edX](https://img.shields.io/badge/AI_Law_Policy_Governance-edX_/_LSE-0056d2?style=flat-square) | edX | Certificate covering US, China, UK, EU governance | [![Web](https://img.shields.io/badge/Web-edX-blue?style=flat-square)](https://www.edx.org/executive-education/lse-ai-law-policy-and-governance-online-certificate-course) |

---

## Conferences & Workshops

Major academic and industry events at the intersection of AI and law.

| Event | Date | Location | Description | Links |
|:------|:----:|:--------:|:------------|:------|
| ![ICAIL](https://img.shields.io/badge/ICAIL_2025-Premier-1abc9c?style=flat-square) | Jun 16-20, 2025 | Chicago | 20th Int'l Conference on AI and Law | [![Web](https://img.shields.io/badge/Web-Site-blue?style=flat-square)](https://sites.northwestern.edu/icail2025/) |
| ![ICAIL](https://img.shields.io/badge/ICAIL_2026-Premier-1abc9c?style=flat-square) | Jun 8-12, 2026 | Singapore | 21st Int'l Conference on AI and Law | [![Web](https://img.shields.io/badge/Web-IAAIL-blue?style=flat-square)](http://www.iaail.org/) |
| ![JURIX](https://img.shields.io/badge/JURIX_2025-European-1abc9c?style=flat-square) | Dec 9-11, 2025 | Turin, Italy | 38th Int'l Conference on Legal Knowledge Systems | [![Web](https://img.shields.io/badge/Web-Site-blue?style=flat-square)](https://www.illc.uva.nl/NewsandEvents/Events/Conferences/newsitem/15715/) |
| ![NLLP](https://img.shields.io/badge/NLLP_2025-NLP_focused-1abc9c?style=flat-square) | Nov 8, 2025 | Suzhou, China | 7th Workshop on Natural Legal Language Processing (EMNLP) | [![Web](https://img.shields.io/badge/Web-nllpw.org-blue?style=flat-square)](https://nllpw.org/workshop/) |
| ![ASAIL](https://img.shields.io/badge/ASAIL_2025-Semantic-1abc9c?style=flat-square) | 2025 | TBD | 7th Workshop on Automated Semantic Analysis in Legal Text | |
| ![AI4A2J](https://img.shields.io/badge/AI4A2J--ICAIL25-Access_Justice-1abc9c?style=flat-square) | Jun 20, 2025 | Chicago | AI for Access to Justice Workshop | [![Web](https://img.shields.io/badge/Web-Suffolk-blue?style=flat-square)](https://suffolklitlab.org/events/ai-for-access-to-justice-at-icail25/) |

---

## Regulation & Governance

### Global AI Regulation Landscape

| Jurisdiction | Approach | Status | Key Details | Links |
|:-------------|:--------:|:------:|:------------|:------|
| ![EU](https://img.shields.io/badge/EU_AI_Act-Comprehensive-2ecc71?style=flat-square) | Risk-Based | **In Force** | World's first. Entered force Aug 2024. Penalties up to EUR 35M or 7% global turnover | [![Web](https://img.shields.io/badge/Web-Official-blue?style=flat-square)](https://artificialintelligenceact.eu/) |
| ![US](https://img.shields.io/badge/United_States-Sector--Specific-f39c12?style=flat-square) | Market-Driven | Evolving | No universal federal regulation. EO 14110 (Oct 2023). Texas TRAIGA (Jan 2026) | [![Web](https://img.shields.io/badge/Web-NCSL-blue?style=flat-square)](https://www.ncsl.org/technology-and-communication/artificial-intelligence-2025-legislation) |
| ![China](https://img.shields.io/badge/China-Detailed_Policies-e74c3c?style=flat-square) | Prescriptive | Active | GenAI measures (Aug 2023). Content labeling (Sep 2025). Draft AI Law pending | [![Web](https://img.shields.io/badge/Web-White_Case-blue?style=flat-square)](https://www.whitecase.com/insight-our-thinking/ai-watch-global-regulatory-tracker-china) |
| ![UK](https://img.shields.io/badge/United_Kingdom-Principles--Based-3498db?style=flat-square) | Flexible | Evolving | Sector-specific through ICO, FCA, MHRA. New legislation expected 2025-2026 | |
| ![Canada](https://img.shields.io/badge/Canada-Proposed-95a5a6?style=flat-square) | Risk-Based | Stalled | AIDA (Bill C-27) died with April 2025 election. Voluntary Code of Conduct active | [![Web](https://img.shields.io/badge/Web-ISED-blue?style=flat-square)](https://ised-isde.canada.ca/site/innovation-better-canada/en/artificial-intelligence-and-data-act-aida-companion-document) |

### EU AI Act Timeline

```
Feb 2025  ━━━ Prohibited AI practices + AI literacy obligations take effect
Aug 2025  ━━━ GPAI model obligations + penalty regime active
Aug 2026  ━━━ High-risk AI system compliance framework
Aug 2027  ━━━ High-risk AI in regulated products
```

### Legal Professional Regulation

| Body | Document | Year | Significance |
|:-----|:---------|:----:|:-------------|
| ![ABA](https://img.shields.io/badge/ABA-Formal_Opinion_512-2ecc71?style=flat-square) | Formal Opinion 512 | 2024 | First national ethical framework. Lawyers must develop "reasonable understanding" of AI |
| ![ABA](https://img.shields.io/badge/ABA-Task_Force_Report-2ecc71?style=flat-square) | AI Task Force Report | 2025 | "AI moved from experiment to infrastructure" |
| ![States](https://img.shields.io/badge/US_States-30%2B_Guidelines-2ecc71?style=flat-square) | State Bar Guidance | 2025 | Over 30 states released AI-specific guidance for lawyers |
| ![FTC](https://img.shields.io/badge/FTC-DoNotPay_Order-e74c3c?style=flat-square) | FTC v. DoNotPay | 2025 | $193K fine. Barred from claiming AI substitutes for lawyers |

---

## Ethics & Responsible AI in Law

### Core Ethical Obligations (ABA Model Rules)

| Rule | Obligation | AI Implication |
|:-----|:-----------|:---------------|
| ![Rule](https://img.shields.io/badge/Rule_1.1-Competency-3498db?style=flat-square) | Competency | Must understand AI capabilities and limitations |
| ![Rule](https://img.shields.io/badge/Rule_1.4-Communication-3498db?style=flat-square) | Communication | Must disclose AI use to clients |
| ![Rule](https://img.shields.io/badge/Rule_1.5-Reasonable_Fees-3498db?style=flat-square) | Reasonable Fees | Cannot charge inflated fees for AI-assisted work |
| ![Rule](https://img.shields.io/badge/Rule_1.6-Confidentiality-3498db?style=flat-square) | Confidentiality | Must protect client data when using AI tools |
| ![Rule](https://img.shields.io/badge/Rule_5.1/5.3-Supervision-3498db?style=flat-square) | Supervision | Must oversee and verify AI outputs |

### Notable Sanctions & Cases

| Case | Sanction | Details |
|:-----|:--------:|:--------|
| ![Case](https://img.shields.io/badge/Ellis_George_&_K%26L_Gates-$31%2C100-e74c3c?style=flat-square) | $31,100 | Fine for AI-generated fake citations |
| ![Case](https://img.shields.io/badge/Colorado_Attorneys-$3%2C000_each-e74c3c?style=flat-square) | $3,000 ea. | Sanctions for AI fabrications in legal filings |
| ![Case](https://img.shields.io/badge/FTC_v._DoNotPay-$193%2C000-e74c3c?style=flat-square) | $193,000 | Deceptive "robot lawyer" claims |

### Key Concerns

- ![Hallucinations](https://img.shields.io/badge/Hallucinations-973%2B_documented_cases-red?style=flat-square) -- 200+ in 2025 alone, at 2-3 cases per day by mid-2025
- ![Bias](https://img.shields.io/badge/Algorithmic_Bias-Critical_Concern-red?style=flat-square) -- Historical training data amplifies existing biases
- ![Privacy](https://img.shields.io/badge/Data_Privacy-Client_Confidentiality-red?style=flat-square) -- Risk of client data exposure through AI tools
- ![Governance](https://img.shields.io/badge/AI_Governance-80%25_AmLaw_100-green?style=flat-square) -- 80% of AmLaw 100 firms have established AI governance boards

---

## Legal Prompt Engineering

Techniques and resources for effective prompting in legal AI.

### Guides & Resources

| Resource | Source | Description | Links |
|:---------|:------:|:------------|:------|
| ![Guide](https://img.shields.io/badge/LegalPromptGuide-Comprehensive-8e44ad?style=flat-square) | Independent | Complete introduction to Legal Prompt Engineering (LPE) | [![Web](https://img.shields.io/badge/Web-Site-blue?style=flat-square)](https://www.legalpromptguide.com/1.-introduction-to-legal-prompt-engineering-lpe) |
| ![Guide](https://img.shields.io/badge/Juro_Guide-Practical-8e44ad?style=flat-square) | Juro | Specificity, jurisdictional context, iterative refinement | [![Web](https://img.shields.io/badge/Web-Juro-blue?style=flat-square)](https://juro.com/learn/legal-prompt-engineering) |
| ![Guide](https://img.shields.io/badge/NC_Bar_101-Lawyers-8e44ad?style=flat-square) | NC Bar Association | Prompt Engineering 101 for Lawyers | [![Web](https://img.shields.io/badge/Web-NCBar-blue?style=flat-square)](https://www.ncbar.org/nc-lawyer/2024-08/prompt-engineering-101-for-lawyers/) |
| ![Guide](https://img.shields.io/badge/BrightFlag_Guide-Ultimate-8e44ad?style=flat-square) | BrightFlag | The Ultimate Guide to Legal Prompt Engineering | [![Web](https://img.shields.io/badge/Web-BrightFlag-blue?style=flat-square)](https://brightflag.com/resources/legal-prompt-engineering/) |
| ![Guide](https://img.shields.io/badge/Axiom_CLE-CLE_Credit-8e44ad?style=flat-square) | Axiom Law | Generative AI CLE -- Prompt Engineering for Law | [![Web](https://img.shields.io/badge/Web-Axiom-blue?style=flat-square)](https://www.axiomlaw.com/resources/continuing-legal-education/prompt-engineering-law) |
| ![Guide](https://img.shields.io/badge/Springer_Chapter-Academic-8e44ad?style=flat-square) | Springer (2024) | Legal Prompt Engineering and How It Will Change the Way Lawyers Work | [![Paper](https://img.shields.io/badge/Paper-Springer-red?style=flat-square)](https://link.springer.com/content/pdf/10.1007/978-3-031-78596-2_13) |

### Key Techniques

| Technique | Description |
|:----------|:------------|
| ![Tech](https://img.shields.io/badge/LEGAL_Framework-Structured-8e44ad?style=flat-square) | Define role, state deliverables, specify legal context, embed verification protocols |
| ![Tech](https://img.shields.io/badge/Priming-Context_Setting-8e44ad?style=flat-square) | Establish clear context and guide model behavior from the start |
| ![Tech](https://img.shields.io/badge/Jurisdictional_Context-Always_Specify-8e44ad?style=flat-square) | Always specify jurisdiction for accurate legal analysis |
| ![Tech](https://img.shields.io/badge/Prompt_Chaining-Iterative-8e44ad?style=flat-square) | Sequential, related prompts for iterative refinement |
| ![Tech](https://img.shields.io/badge/Role_Assignment-Specific_Persona-8e44ad?style=flat-square) | Assign AI a specific legal role (e.g., "M&A attorney") |

---

## Podcasts, Blogs & Newsletters

### Podcasts

| Podcast | Host | Description | Links |
|:--------|:----:|:------------|:------|
| ![Pod](https://img.shields.io/badge/LawNext-Bob_Ambrogi-e67e22?style=flat-square) | Bob Ambrogi | Weekly legal tech innovator interviews | [![Web](https://img.shields.io/badge/Web-lawnext.com-blue?style=flat-square)](https://www.lawnext.com/) |
| ![Pod](https://img.shields.io/badge/AI_&_Future_of_Law-PLI-e67e22?style=flat-square) | PLI | GenAI's impact on legal writing and court services | [![Apple](https://img.shields.io/badge/Apple-Podcasts-blue?style=flat-square)](https://podcasts.apple.com/us/podcast/ai-and-the-future-of-law/id1751625159) |
| ![Pod](https://img.shields.io/badge/AI_&_Law_Podcast-Dr._Lance_Eliot-e67e22?style=flat-square) | Dr. Lance Eliot | Globally recognized AI & Law expert | [![Amazon](https://img.shields.io/badge/Amazon-Podcasts-blue?style=flat-square)](https://www.amazon.com/AI-Law-Podcast-Hosted-Lance/dp/B08JJQGZT7) |
| ![Pod](https://img.shields.io/badge/AI_and_the_Law-39_Essex-e67e22?style=flat-square) | 39 Essex Chambers | AI and the courts (UK perspective) | [![Web](https://img.shields.io/badge/Web-39essex.com-blue?style=flat-square)](https://www.39essex.com/information-hub/podcasts/ai-and-law-podcast) |
| ![Pod](https://img.shields.io/badge/Legal_AI_Podcast-Evisort-e67e22?style=flat-square) | Evisort | Contract intelligence perspective | [![Web](https://img.shields.io/badge/Web-evisort.com-blue?style=flat-square)](https://www.evisort.com/the-legal-ai-podcast) |
| ![Pod](https://img.shields.io/badge/ABA_AI_Series-ABA-e67e22?style=flat-square) | ABA | Official ABA podcast on AI in law | [![Web](https://img.shields.io/badge/Web-ABA-blue?style=flat-square)](https://www.americanbar.org/groups/business_law/resources/podcast/artificial-intelligence-practice-law/) |

### Blogs & News

| Publication | Focus | Links |
|:------------|:-----:|:------|
| ![Blog](https://img.shields.io/badge/Artificial_Lawyer-Leading_Legal_Tech-2c3e50?style=flat-square) | Legal Tech & AI News | [![Web](https://img.shields.io/badge/Web-artificiallawyer.com-blue?style=flat-square)](https://www.artificiallawyer.com/) |
| ![Blog](https://img.shields.io/badge/LawSites_/_LawNext-Technology_&_Innovation-2c3e50?style=flat-square) | Legal Technology | [![Web](https://img.shields.io/badge/Web-lawnext.com-blue?style=flat-square)](https://www.lawnext.com/) |
| ![Blog](https://img.shields.io/badge/AI_Law_&_Policy-Sheppard_Mullin-2c3e50?style=flat-square) | AI Law & Policy | [![Web](https://img.shields.io/badge/Web-ailawandpolicy.com-blue?style=flat-square)](https://www.ailawandpolicy.com/) |
| ![Blog](https://img.shields.io/badge/ArentFox_AI_Blog-AI_Legal_Developments-2c3e50?style=flat-square) | AI Legal Developments | [![Web](https://img.shields.io/badge/Web-afslaw.com-blue?style=flat-square)](https://www.afslaw.com/perspectives/ai-law-blog) |
| ![Blog](https://img.shields.io/badge/Law360_AI-Legal_News-2c3e50?style=flat-square) | AI Legal News | [![Web](https://img.shields.io/badge/Web-law360.com-blue?style=flat-square)](https://www.law360.com/ai) |
| ![Blog](https://img.shields.io/badge/Legal_IT_Insider-Tech_Trends-2c3e50?style=flat-square) | Legal Tech Trends | [![Web](https://img.shields.io/badge/Web-legaltechnology.com-blue?style=flat-square)](https://legaltechnology.com/) |

### Newsletters

| Newsletter | Publisher | Links |
|:-----------|:--------:|:------|
| ![News](https://img.shields.io/badge/AI_&_the_Law-National_Law_Review-16a085?style=flat-square) | National Law Review | [![Web](https://img.shields.io/badge/Web-natlawreview.com-blue?style=flat-square)](https://natlawreview.com/organization/ai-law-newsletter) |
| ![News](https://img.shields.io/badge/AI_Legal_Watch-Baker_Botts-16a085?style=flat-square) | Baker Botts | [![Web](https://img.shields.io/badge/Web-bakerbotts.com-blue?style=flat-square)](https://www.bakerbotts.com/thought-leadership/publications/2025/unspecified-month/ai-legal-watch) |

---

## Market Insights & Statistics

Key statistics about the legal AI market as of early 2026.

### Adoption & Growth

| Metric | Value | Source |
|:-------|:-----:|:------:|
| ![Stat](https://img.shields.io/badge/AI_Adoption_Rate_(2025)-79%25-2ecc71?style=flat-square) | 79% | Industry Report |
| ![Stat](https://img.shields.io/badge/AI_Adoption_Rate_(2023)-19%25-e74c3c?style=flat-square) | 19% | Industry Report |
| ![Stat](https://img.shields.io/badge/Growth_(2023--2025)-4x-2ecc71?style=flat-square) | ~4x increase | ABA |
| ![Stat](https://img.shields.io/badge/AI_Confidence_(2025)-90%25-2ecc71?style=flat-square) | 90% | LexisNexis |
| ![Stat](https://img.shields.io/badge/AI_Confidence_(2023)-75%25-f39c12?style=flat-square) | 75% | LexisNexis |
| ![Stat](https://img.shields.io/badge/Legal_AI_Investment_(2025)-$2.4B-2ecc71?style=flat-square) | $2.4B | Market Data |

### Company Valuations (2025-2026)

| Company | Valuation | ARR/Revenue |
|:--------|:---------:|:-----------:|
| ![Val](https://img.shields.io/badge/Harvey_AI-~$8B+-ff6b6b?style=flat-square) | ~$8B+ | ~$195M ARR |
| ![Val](https://img.shields.io/badge/Clio-$5B-ff6b6b?style=flat-square) | $5B | - |
| ![Val](https://img.shields.io/badge/EvenUp-$1B+-ff6b6b?style=flat-square) | $1B+ | - |
| ![Val](https://img.shields.io/badge/CoCounsel_Users-1M+-4ecdc4?style=flat-square) | 1M+ users | - |
| ![Val](https://img.shields.io/badge/Luminance_Customers-1%2C000+-4ecdc4?style=flat-square) | 1,000+ orgs | Revenue doubled 2025 |

### Task Adoption Trends

| Task | YoY Change |
|:-----|:----------:|
| ![Trend](https://img.shields.io/badge/Contract_Analysis-+17%25-2ecc71?style=flat-square) | +17% among in-house teams |
| ![Trend](https://img.shields.io/badge/Case_Law_Summarization-+34%25-2ecc71?style=flat-square) | +34% year-over-year |
| ![Trend](https://img.shields.io/badge/AmLaw_100_AI_Governance-80%25-2ecc71?style=flat-square) | 80% have AI governance boards |

---

## Contributing

Contributions are welcome! Please read the guidelines before submitting a PR.

### How to Contribute

1. Fork this repository
2. Create a feature branch (`git checkout -b add-new-resource`)
3. Add your resource in the appropriate section
4. Ensure your entry includes: name, description, and relevant links
5. Submit a Pull Request

### Guidelines

- Resources must be relevant to the intersection of LLMs/AI and Law
- Include working links with descriptions
- Prefer open-source and freely available resources
- Commercial tools should be clearly marked
- Follow the existing formatting style

---

## Authors

<table>
  <tr>
    <td align="center">
      <strong>Simon-Pierre Boucher</strong><br/>
      <a href="https://www.spboucher.ai">www.spboucher.ai</a><br/>
      <a href="mailto:spbou4@protonmail.com">spbou4@protonmail.com</a><br/><br/>
      <a href="https://www.spboucher.ai"><img src="https://img.shields.io/badge/Website-spboucher.ai-blue?style=flat-square" alt="Website"/></a>
      <a href="mailto:spbou4@protonmail.com"><img src="https://img.shields.io/badge/Email-spbou4%40protonmail.com-purple?style=flat-square" alt="Email"/></a>
    </td>
    <td align="center">
      <strong>Claude (Anthropic)</strong><br/>
      AI Research Assistant<br/><br/>
      <a href="https://www.anthropic.com"><img src="https://img.shields.io/badge/Anthropic-Claude-blueviolet?style=flat-square" alt="Anthropic"/></a>
    </td>
  </tr>
</table>

---

## License

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg?style=flat-square)](https://creativecommons.org/licenses/by/4.0/)

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).

---

<p align="center">
  <sub>If you find this resource useful, please consider giving it a star!</sub>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Made_with-Research_&_AI-ff69b4?style=for-the-badge" alt="Made with Research & AI"/>
</p>
