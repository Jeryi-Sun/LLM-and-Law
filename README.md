# LLM-and-Law
[![Awesome](https://awesome.re/badge.svg)](https://github.com/zjunlp/ModelEditingPapers) 
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
![](https://img.shields.io/github/last-commit/Jeryi-Sun/LLM-and-Law?color=green) 
![](https://img.shields.io/badge/PRs-Welcome-red)

This repository tracks papers and resources about large language models (LLMs) in the legal domain.

> Daily update 2026-11-24 (cs.CL): scanned all 204 papers on the dated list; added 6 title-deduplicated papers on CSRD requirement matching, verifiable legal-agent task construction, multilingual employment-law answers, statutory-knowledge injection, sanctions-alert triage, and copyright-aware music-data construction. Category increments: Applications +3, Legal Reasoning Models +0, Legal Agent +0, Legal Problems +1, Data Resources +4, Law LLMs +0, Evaluation +5. SARA evaluates passage matching, not compliance verdicts; VADE's finance-review figures are not legal-review results. NC-Real contains deliberately altered statutory values, not applicable law. The sanctions study's non-inferiority finding fails after removing incorrectly constructed cases. PopMelodyGen is included only for licensing/provenance and near-copy risk, not as a legal LLM or proof of copyright safety. Generic institutional procedures, ESG analysis, privacy protection, and non-legal uses of legal, contract, judge or tax were excluded. The archive date follows the dated cs.CL list, not the original submission date.

> Daily update 2026-11-23 (cs.CL): scanned all 91 papers on the dated list; added 3 title-deduplicated papers on appellate-judge agents' record verification, executable letter-of-credit requirements, and AI Act conformity assessment for LLM-based recruitment. Category increments: Applications +1, Legal Reasoning Models +0, Legal Agent +0, Legal Problems +1, Data Resources +1, Law LLMs +0, Evaluation +2. RI-Bench is included for its Court subtask, not as an exclusively legal benchmark. Credit-document checks concern concrete documentary-credit obligations under UCP 600, not generic finance; the confidential real cases cannot be released. HR-RAI is a legal-analysis toolkit with illustrative examples, not empirically validated compliance certification. Generic privacy, financial narratives, software contracts and non-legal uses of judgment were excluded. The archive date follows the dated cs.CL list, not the original submission date.

> Daily update 2026-11-19 (cs.CL): scanned all 72 papers on the dated list; added 2 title-deduplicated papers on independent-record evaluation of executable legal rules and proceeding-level criminal-court sequence modeling. Category increments: Applications +1, Legal Reasoning Models +0, Legal Agent +0, Legal Problems +0, Data Resources +2, Law LLMs +0, Evaluation +2. Corporate disclosures are not legal ground truth. The court model uses frozen BERT features rather than a new generative legal LLM; its main metric assumes the true label count, and source court records are not redistributed. Generic privacy, authorization checks, model judges and non-legal uses of policy or legal were excluded. The archive date follows the dated cs.CL list, not the original submission date.

> Daily update 2026-11-18 (cs.CL): scanned all 102 papers on the dated list; added 2 title-deduplicated papers on citation-grounded Persian legal RAG and search-feedback training for Boolean patent prior-art retrieval. Category increments: Applications +2, Legal Reasoning Models +0, Legal Agent +0, Legal Problems +0, Data Resources +2, Law LLMs +0, Evaluation +2. Model-graded legal answers are not expert-verified legal advice; citation-containing set size is not total examiner workload or a patentability decision. The patent strategies are generated before execution, not interactively revised online. Generic governance/compliance, software contracts, cultural norms and incidental patent-application statements were excluded. The archive date follows the dated cs.CL list, not the original submission date.

> Daily update 2026-11-17 (cs.CL): scanned all 236 papers on the dated list; added 6 title-deduplicated papers on Dutch judicial rhetorical roles, Singapore legal clarification, German public-law exams, statute-based preference synthesis, Indian GST agent tasks, and statutory-benefit denial explanations. Category increments: Applications +1, Legal Reasoning Models +1, Legal Agent +0, Legal Problems +1, Data Resources +5, Law LLMs +0, Evaluation +6. Broader-domain papers are included only for verified legal subtasks; pooled scores are not legal-only results, simplified rule ports do not certify current legal correctness, and model-graded scores are not expert legal judgments. Generic compliance and using legal corpora solely for decoding or translation-origin detection were excluded. The archive date follows the dated cs.CL list, not the original submission date.

> Daily update 2026-11-13 (cs.CL): scanned all 135 papers on the dated list; added 6 title-deduplicated papers on Chinese judgment generation, legal reasoning training, contract definitions, contract decision revision, case-law topic refinement, and classical legal-text translation. Category increments: Applications +2, Legal Reasoning Models +1, Legal Agent +1, Legal Problems +2, Data Resources +1, Law LLMs +1, Evaluation +5. Broader-domain papers are included only for verified legal subtasks; pooled results are not relabeled as legal-only results, and translation/topic scores do not certify legal validity. Generic privacy, compliance and AI-policy discussion, and using legal text solely to benchmark decoding speed, were excluded. The archive date follows the dated cs.CL list, not the original submission date.

> Daily update 2026-11-11 (cs.CL): scanned all 112 papers on the dated list; added 2 title-deduplicated papers on statutory anti-corruption review of draft legislation and paragraph-level IFRS disclosure-requirement verification. Category increments: Applications +2, Legal Reasoning Models +0, Legal Agent +0, Legal Problems +0, Data Resources +2, Law LLMs +0, Evaluation +2. IFRS is included for concrete regulatory-clause verification, not generic finance or compliance; passage-level labels do not determine filing-level compliance or legal liability. The legislative review scores measure agreement with unverified model-extracted findings, not expert-validated legal accuracy. Generic privacy, civic-policy discussion, academic-integrity analysis, hate-speech detection, and non-legal uses of policy, judge, contract or tax were excluded. The archive date follows the dated cs.CL list, not the original submission date.

> Daily update 2026-11-10 (cs.CL): scanned all 207 papers on the dated list; added 7 title-deduplicated papers on legal workflow evaluation, cross-jurisdiction patent drafting, Tajik legal retrieval, Vietnamese legal-citation provenance, and scraping compliance. Category increments: Applications +4, Legal Reasoning Models +0, Legal Agent +0, Legal Problems +1, Data Resources +4, Law LLMs +0, Evaluation +6. WorkflowArena has 22 legal tasks within a broader 145-task benchmark; the two embedders are not law-specific LLMs, and the ontology is included as a legal data resource. Website-policy compliance does not determine legality, retrieval scores do not certify legal answers, and reference similarity does not establish patent grantability. Generic moderation, privacy protection, clinical-design guidance, police-activity statistics, and non-legal uses of policy or contract were excluded. The archive date follows the dated cs.CL list, not the original submission date.

> Daily update 2026-11-06 (cs.CL): scanned all 94 papers on the dated list; added 2 title-deduplicated papers on Arabic legal-model adaptation/compression and audits of rule-based benchmarks with explicit tax and statutory-exemption tasks. Category increments: Applications +0, Legal Reasoning Models +0, Legal Agent +0, Legal Problems +0, Data Resources +1, Law LLMs +1, Evaluation +2. Compression results are limited to Saudi Arabic legal tests; rescoring gains do not represent improved model responses, and BAR does not certify every revised legal target. Generic finance, social-engineering safety, training-data attribution, and non-legal uses of policy, judge or contract were excluded. The archive date follows the dated cs.CL list, not the original submission date.

> Daily update 2026-11-05 (cs.CL): scanned all 90 papers on the dated list; added 5 title-deduplicated papers on rubric-evolving legal retrieval, banking conduct-rule testing, legislative-hearing parsing, contractual accountability for AI agents, and statutory AI-assurance duties. Category increments: Applications +1, Legal Reasoning Models +1, Legal Agent +1, Legal Problems +3, Data Resources +2, Law LLMs +0, Evaluation +3. Banking-manual violations are not necessarily violations of law. Grassroots Contracts is included for explicit accountability undertakings and proposed court recourse, not merely software contracts; the assurance paper is included for its substantive analysis of statutory testing, suspension and enforcement duties, not general policy-topic classification. Generic privacy, author impersonation without a concrete legal task, and non-judicial uses of judges or verdicts were excluded. The archive date follows the dated cs.CL list, not the original submission date.

> Daily update 2026-11-04 (cs.CL): scanned all 85 papers on the dated list; added 2 title-deduplicated papers: PROSE and Say Less, Mean Better. Category increments: Applications +0, Legal Reasoning Models +1, Legal Agent +0, Legal Problems +1, Data Resources +1, Law LLMs +0, Evaluation +2. PROSE studies preservation-aware repair of false-guilty predictions. MinimalLM is included only under Evaluation for its explicitly tested civil-versus-criminal-law question; this is one illustrative query, not a legal benchmark or evidence of legal correctness. Generic privacy audits, organizational rules, and non-legal uses of contracts or judges were excluded. The archive date follows the dated cs.CL list, not the original submission date.

> Daily update 2026-11-03 (cs.CL): scanned all 251 papers on the dated list; added 6 title-deduplicated papers on time-aware Thai legal QA, criminal-verdict extraction, ICJ citation resources, outdated Norwegian statutory values, Tajik legal retrieval, and fabricated citations with a US federal case-law subset. Category increments: Applications +2, Legal Reasoning Models +0, Legal Agent +0, Legal Problems +2, Data Resources +2, Law LLMs +0, Evaluation +6. The Tajik embedder is not law-specific, and the citation study's 900 questions span three domains. HIPAA-motivated access control was excluded because the paper explicitly studies an institutional rule rather than a legal test; generic policy, religious-food rules, and plagiarism detection were also excluded. The archive date follows the dated cs.CL list, not the original submission date.

> Daily update 2026-11-02 (cs.CL): scanned all 86 papers on the dated list; added 1 title-deduplicated paper, BILAL-BENCH, for its explicit 45-item Hanafi fiqh-ruling subset. Category increments: Applications +0, Legal Reasoning Models +0, Legal Agent +0, Legal Problems +0, Data Resources +1, Law LLMs +0, Evaluation +1. The 240-item collection is not exclusively legal, and source-fabrication scores are not national-law or court-decision accuracy. Generic privacy, fairness, and copyright/IP motivations without a concrete legal-task evaluation were excluded. The archive date follows the dated cs.CL list, not the original submission date.

> Daily update 2026-10-30 (cs.CL): scanned all 175 papers on the dated list; added 6 title-deduplicated papers on Brazilian statutory-text tasks, Indian IPR question answering, agent-assisted bar-exam learning, Japanese legal modeling, advice under human-rights/legal constraints, and Arabic statutory retrieval. Category increments: Applications +3, Legal Reasoning Models +0, Legal Agent +1, Legal Problems +1, Data Resources +3, Law LLMs +1, Evaluation +6. HEARSAYBENCH includes concrete legal-recourse constraints, not just generic Constitutional AI; its full collection is not exclusively legal. Generic safety, organizational policies, political opinions, and mathematical uses of “law” were excluded. The archive date follows the dated cs.CL list, not the original submission date.

> Daily update 2026-10-27 (cs.CL): scanned all 232 papers on the dated list; added 2 title-deduplicated papers: PatEx-Gym and Can Language Models Learn While They Think? Category increments: Applications +1, Legal Reasoning Models +0, Legal Agent +1, Legal Problems +0, Data Resources +1, Law LLMs +1, Evaluation +2. The first addresses patent novelty examination; the second explicitly evaluates SCOTUS and ContractNLI and is included only under Evaluation. Generic policy ambiguity, privacy safeguards without a stated legal task, software contracts, and non-legal uses of “law” or “judge” were excluded. The archive date follows the dated cs.CL list, not the original submission date.

> Daily update 2026-10-26 (cs.CL): scanned all 106 papers on the dated list; added 1 title-deduplicated paper, AusClinBench, with an explicit National Law obligations subset. Category increments: Applications +0, Legal Reasoning Models +0, Legal Agent +0, Legal Problems +0, Data Resources +1, Law LLMs +0, Evaluation +1. The appendix tests health-service advertising permission and a statutory penalty; inclusion is not based on generic clinical policy alone. Answer keys lack independent review, and benchmark scores do not certify legal correctness or clinical-product safety. Generic compliance, incidental copyright notices, software contracts, and non-legal uses of “law” and “judgment” were excluded.

> Daily update 2026-10-23 (cs.CL): scanned all 117 papers on the dated list; added 2 title-deduplicated papers on French civil-cassation grounds and the evidence behind RAG copyright-protection claims. Category increments: Applications +0, Legal Reasoning Models +0, Legal Agent +0, Legal Problems +1, Data Resources +2, Law LLMs +0, Evaluation +2. The French resource uses deterministic extraction and language-model baselines, not a new legal LLM. The RAG survey explicitly audits a copyright/ownership subset; its technical endpoints do not determine infringement. Generic privacy, banking procedures, civil-rights history, and document-editing ethics without an explicit legal task were excluded.

> Daily update 2026-10-22 (cs.CL): scanned all 137 papers on the dated list; added 6 title-deduplicated papers on English–Mizo judgment translation, dated Norwegian statutory values, legal-factor representations, missing-authority abstention, police-interrogation summarization, and framing effects in legal/consumer-rights advice. Category increments: Applications +3, Legal Reasoning Models +1, Legal Agent +0, Legal Problems +2, Data Resources +3, Law LLMs +0, Evaluation +6. The summarization paper is admitted under the explicit dataset/benchmark rule, not presented as a new legal LLM. Internal police operating-policy conflicts, professional ethics alone, and software contracts were excluded under the strict legal-task gate; readout accuracy, ROUGE, and advice consistency do not establish legal correctness.

> Daily update 2026-10-21 (cs.CL): scanned all 159 papers on the dated list; added 1 title-deduplicated paper on exact legal-clause extraction from contracts. Category increments: Applications +1, Legal Reasoning Models +0, Legal Agent +0, Legal Problems +0, Data Resources +1, Law LLMs +0, Evaluation +1. Generic privacy, political-discourse analysis, fraud-risk screening without a legal task, and non-legal uses of “contract,” “policy,” or “judgment” were excluded. Exact copying is not legal interpretation or a correctness guarantee.

> Daily update 2026-10-20 (cs.CL): scanned all 283 papers on the dated list; added 6 title-deduplicated papers on legal instruction-data selection, real-world legal-guidance queries, legal reranking, Dutch insolvency reasoning, court-document routing, and copyright guardrail evaluation. Category increments: Applications +5, Legal Reasoning Models +1, Legal Agent +0, Legal Problems +1, Data Resources +1, Law LLMs +0, Evaluation +6. Copyright reproduction is explicitly tested, not merely a motivation. Classifier agreement, LLM preferences, and copyright benchmark labels do not establish legal correctness; generic compliance, cultural constitutions, police keyword statistics, and non-legal uses of “law” or “license” were excluded.

> Daily update 2026-10-19 (cs.CL): scanned all 146 papers on the dated list; added 3 title-deduplicated papers on Italian legislative-process extraction, Chinese probabilistic decisions with a tested legal subset, and Korean court-judgment de-identification. Category increments: Applications +3, Legal Reasoning Models +0, Legal Agent +0, Legal Problems +0, Data Resources +1, Law LLMs +0, Evaluation +2. The de-identification system uses pretrained encoder language models, not generative legal LLMs. Generic PII protection, financial advice, software contracts and incidental GDPR references were excluded.

> Daily update 2026-10-16 (cs.CL): scanned all 177 papers on the dated list; added 3 title-deduplicated papers on real-case criminal-assistance evaluation, misalignment after bad-legal-advice finetuning, and medical-device regulatory document assessment. Category increments: Applications +1, Legal Reasoning Models +0, Legal Agent +0, Legal Problems +2, Data Resources +1, Law LLMs +0, Evaluation +3. Crime-taxonomy labels are not court judgments; ContextLift does not repair the learned bad legal advice, and deterministic regulatory assessments are not necessarily correct. Generic privacy, procedural compliance, dataset-license statements and non-legal uses of “contract” were excluded.

> Daily update 2026-10-14 (cs.CL): scanned all 385 papers on the dated list; added 7 title-deduplicated papers on evidence-based legal agents, legal reward evaluation, patent translation, human-rights alignment, PFAS regulatory extraction, and constitutional translation. Category increments: Applications +4, Legal Reasoning Models +1, Legal Agent +1, Legal Problems +1, Data Resources +5, Law LLMs +1, Evaluation +5. Dataset/benchmark and translation-model papers are included under the explicit admission rule; translation scores and alignment labels do not certify legal validity. Generic compliance and copyright motivation alone were excluded.

> Daily update 2026-10-12 (cs.CL): scanned all 116 papers on the dated list; added 5 title-deduplicated papers covering legal pre-training, statutory retrieval, anti-money-laundering evaluation, legal-agent workspace safety, and patent prior-art retrieval. Category increments: Applications +2, Legal Reasoning Models +1, Legal Agent +1, Legal Problems +1, Data Resources +4, Law LLMs +1, Evaluation +5. Encoder models and benchmark resources are included under the explicit language-model/dataset/benchmark rule; detection labels, retrieval proxies, and security scores are not legal-correctness guarantees.

> Daily update 2026-10-08 (cs.CL): scanned all 118 papers on the dated list; added 2 title-deduplicated papers on insurance-contract claim adjudication and jurisdiction-specific Medicaid eligibility QA. Category increments: Applications +0, Legal Reasoning Models +0, Legal Agent +0, Legal Problems +0, Data Resources +1, Law LLMs +0, Evaluation +2. ExperienceIndex was excluded because court cases are only a motivating example, not a tested legal task. Synthetic-case and closed-book-evaluation limits are noted below.

> Daily update 2026-10-07 (cs.CL): scanned all 147 papers on the dated list; added 3 title-deduplicated papers on contract evidence recovery, legal document automation, and training-data licensing. Category increments: Applications +2, Legal Reasoning Models +1, Legal Agent +0, Legal Problems +1, Data Resources +0, Law LLMs +0, Evaluation +2. Generic compliance references alone were excluded; the licensing paper is included for its article-level reuse-permission audit, not merely its open-source license. Evidence limitations are noted below.

> Daily update 2026-10-06 (cs.CL): scanned all 243 papers on the dated list; added 5 title-deduplicated papers with explicit legal tasks and language-model/agent relevance. Category increments: Applications +2, Legal Reasoning Models +1, Legal Agent +1, Legal Problems +2, Data Resources +1, Law LLMs +1, Evaluation +5. Penumbra was excluded: its authored behavioral constitutions do not establish a concrete legal task. Important limitations are noted with the entries below.

> Backfill update 2026-10-05 (cs.CL): scanned 1,072 papers from daily lists dated 2026-09-27 through 2026-10-04; added 18 title-deduplicated papers meeting the strict legal-task plus model/agent/RAG/dataset/benchmark rule. Empty daily lists were verified, not treated as network failures.
>
> Category increments — Applications +7, Legal Reasoning Models +3, Legal Agent +3, Legal Problems +3, Data Resources +7, Law LLMs +1, Evaluation +15.

## Contents
- [Applications of Large Language Models in Legal Tasks](#applications-of-large-language-models-in-legal-tasks)
- [Legal Reasoning Models](#legal-reasoning-models)
- [Legal Agent](#legal-agent)
- [Legal Problems of Large Language Models](#legal-problems-of-large-language-models)
- [Data Resources for Large Language Models in Law](#data-resources-for-large-language-models-in-law)
- [Law LLMs](#law-llms)
- [Evaluation](#evaluation)

## Applications of Large Language Models in Legal Tasks

- Continual In-Domain Pre-training of Transformers to solve domain-specific NLP Tasks [paper](https://arxiv.org/abs/2612.48396) — Studies continual pretraining across several domains; the legal chapter tests FastDoc on CUAD contract-clause extraction. This is a thesis account of the method, not a new contract-review benchmark.

- PatentSim: Improving Global Prior-Art Retrieval with Citation-Informed Embeddings [paper](https://arxiv.org/abs/2612.46361) — Uses patent examiners' X/Y citations to adapt an 8B embedding model for prior-art retrieval. Across 74.2 million English patent families, 41.5% of queries retrieved a cited family in the top 20; citation recall is not a patentability determination.

- The Surface-Similarity Bias in Mind and Machine: A Two-Stage Test of Analogical Retrieval in Criminal Intelligence Reports [paper](https://arxiv.org/abs/2612.46721) — Reranks synthetic criminal-intelligence reports with a local LLM based on shared case structure. Reranking recovered seven of eight retained structural matches in the top seven; two of ten were already lost at first-stage retrieval. No real casework was evaluated.

- AEGIS: On-Device, Reversible Redaction of Client Information in Lawyers' Prompts to Cloud Language Models [paper](https://arxiv.org/abs/2612.43974) — Replaces client identifiers locally before lawyers send prompts to cloud language models, while keeping public legal citations readable. It removed 89.0% of direct identifiers on held-out synthetic prompts; residual disclosure remains possible.

- BASH@GermEval Shared Task 2026: Transformer Ensembles for German Harmful Content Detection in Social Media [paper](https://arxiv.org/abs/2612.36733) — Includes a GermEval subtask classifying German social-media posts using defamation labels defined by Sections 185–187 StGB. The GBERT-Large plus Qwen2.5-7B submission scored 0.76 macro F1 on this subtask; it is not a legal determination.

- The Law in Force, Not Yet Online: A Staged Evaluation of German Legislative Consolidation [paper](https://arxiv.org/abs/2612.35459) — Evaluates a staged LLM pipeline for applying 1,862 amendments across four German statutes. It matched the later consolidated text exactly for 56.4% of units versus 37.2% for direct editing with the same model; unresolved and substantive errors preclude replacing authoritative sources.

- ViMELD: Vietnamese Multi-view Enhanced Legal Decoupling Framework for Legal Document Retrieval [paper](https://arxiv.org/abs/2612.32971) — Combines lexical, dense and citation-graph retrieval with an independently weighted Qwen3-8B scorer for Vietnamese statutory retrieval. Reports 0.8996 macro F2 on ALQAC 2025; the result concerns retrieval, not legal answer accuracy.

- Not All Texts Are Equally Hard: Propagating Text-Specific Classification Error with a Frontier-Model Silver Standard [paper](https://arxiv.org/abs/2612.31293) — Classifies 35,550 trade-agreement articles for obligation and the ambition of market-opening commitments. Models article-specific errors with a frontier-model silver standard and propagates them into downstream estimates; this is text annotation, not authoritative treaty interpretation.

- Zero-LLM Cross-Lingual Graph-Constrained MCP Dispatch: Non-Bijective Statutory Chaining, Split-Conformal Abstention, and the Linear-Readout Expressivity Dichotomy [paper](https://arxiv.org/abs/2612.29724) — Benchmarks graph-based language interfaces on Indian statutory succession and Supreme Court precedent retrieval, including cross-language queries and changes from the IPC to the BNS. Reported recall is scoped to the study's benchmark.

- CWAGraph: Retrieving What Was Never Explicitly Identified in Graph-Based RAG [paper](https://arxiv.org/abs/2612.27273) — Adds scope and exception reasoning to GraphRAG for regulatory QA. The food-safety regulations subset of SetQA contains 231 questions built from 373 regulatory articles; the method scored 64.3 versus 32.3 for the strongest baseline on this subset.

- Hierarchical Encoders Outperform Large Language Models on Speaker and Role Attribution in Court Judgments [paper](https://arxiv.org/abs/2612.26491) — Uses a hierarchical encoder to distinguish speaker and rhetorical role in Indian court judgments for legal RAG. On 200 held-out judgments, corpus-weighted Core-4 F1 was 88.15% versus 83.38% for Claude Sonnet 5.5; this is attribution performance, not end-to-end legal QA.

- SPECTER3: Embeddings for Scientific Search and Patent Retrieval [paper](https://arxiv.org/abs/2612.23488) — Trains language-model embeddings for scientific papers and patents, with a separate evaluation of patent retrieval including prior-art tasks. SPECTER3-large reached 0.969 nDCG@10 on PatenTEB, below the specialist baseline at 0.983; retrieval is not a patentability determination.

- Policy-Gated Verifiable Inference for GraphRAG [paper](https://arxiv.org/abs/2612.20492) — Builds a GraphRAG pipeline over six statutory and regulatory corpora, including GDPR and the EU AI Act. Signed receipts bind retrieval evidence, policy version and response for later auditing; receipt integrity does not establish legal correctness.
- Beyond Task Completion: Measuring AI's Ability to Anticipate Human Work [paper](https://arxiv.org/abs/2612.19590) — Evaluates LLM forecasting of remaining team hours on legal matters from one law firm. EFFORT-Bench compares 12 LLMs and 10 non-LLM baselines and separates accuracy from evidence use and uncertainty calibration; it does not assess legal reasoning.
- Open for All, Fit for One: LLM-Embeddings of Procurement Eligibility Requirements as Ex-Ante Corruption Risk Signal [paper](https://arxiv.org/abs/2612.19432) — Encodes eligibility clauses from 4,718 Estonian public procurements to flag single-bid risk before award. Text embeddings improve within-sector ROC-AUC by up to 0.25; single bidding is an audit lead, not proof of corruption.

- Reading the Bench: Forecasting Appellate Outcomes from Judges' Words and Voices with Large Language Models [paper](https://arxiv.org/abs/2612.17521) — Uses speaker-labelled U.S. appellate transcripts and LLM stance labels to study whether oral argument predicts votes and case dispositions. Acoustic signals show associations but add no predictive gain to the transcript model in the held-out-outcome comparison.

- Graph-Based Evidence Retrieval and System 1 Decisions for Insurance Question Answering in Persian and English [paper](https://arxiv.org/abs/2612.15075) — Builds reviewed links between insurance provisions, exclusions, and tables for evidence-grounded RAG on Iranian regulations and Singaporean policy wordings.
- Automated Arabic Employment Contract Compliance Review under the Saudi Labor Law: The AraEmpCont Dataset and a Comparison of Fine-Tuning, RAG, and Hybrid LLM Approaches [paper](https://arxiv.org/abs/2612.14920) — Supports clause-level Arabic employment-contract review against Saudi Labor Law using fine-tuning, statute retrieval, article citation, and self-critique. Binding decisions remain with legal reviewers.
- Towards Training Compact Encoders on Large Language Model Annotated Labels to Check Disclosures in Financial Reports [paper](https://arxiv.org/abs/2612.14819) — Uses LLM-derived duty lists and labels to train compact encoders that match German HGB statutory disclosure duties to annual-report note elements without an LLM call at inference.
- ALEX: Adaptive Legal RAG via Complexity-Aware Routing and Coherence-Driven Evidence Optimization [paper](https://arxiv.org/abs/2612.14550) — Routes legal questions by complexity and supplements or prunes passage sets to produce more coherent evidence for legal RAG across bar-exam and housing-statute QA.

- Let the Reranker Read the Judgment: Long Query-Focused Evidence and a Query-Adaptive Mixture of Experts for Legal Retrieval [paper](https://arxiv.org/abs/2612.11751) — Reranks retrieved judgments, statutes, and licences using long query-focused excerpts plus a query-adaptive fuser. It cannot recover relevant documents absent from the first-stage pool.

- MedNav: Navigating Guideline Graphs for Evidence-Grounded Surgical Procedure Coding [paper](https://arxiv.org/abs/2612.11687) — Grounds LLM fact extraction in operative notes and enforces encoded CMS billing edits in an executable graph; scope is evidence-backed CPT coding, not a general compliance determination.
- gTrex: Making LLM Extractions Auditable. Compliance-Grade Provenance with Five Levels of Grounding and Guarded Repair [paper](https://arxiv.org/abs/2612.09958) — Validates source containment and offsets for LLM-extracted quotations from court opinions, patents and contractual terms. It does not verify substantive legal support.

- SARA: An Auditor-in-the-Loop LLM Recommender for Sustainability Reports [paper](https://arxiv.org/abs/2611.30839) — Maps CSRD/ESRS disclosure requirements to report passages through topic-filtered LLM matching in a Word add-in. Auditor overrides and versioned evidence remain central; the deployed system is not publicly accessible.
- Group-Balanced Supervised Fine-Tuning for Knowledge-Intensive Domains [paper](https://arxiv.org/abs/2611.29127) — Balances answer, citation and prose token groups when injecting housing-law knowledge. This is a general SFT objective tested on legal tasks, not a new law-specific model family; learning altered statutory values is separated from correcting real facts.
- Can Open LLMs Clear Sanctions-Screening Alerts? A Pre-registered Test on Public Sanctions Lists with Turkish Name Variants [paper](https://arxiv.org/abs/2611.28914) — Tests local open-model triage of UK/EU sanctions alerts using names and birth dates under a written level-1 policy. Workload reduction does not establish sanctions-law compliance or safe autonomous clearance.

- From Letter-of-Credit Requirements to Executable Specifications: Evaluating Verification Accuracy and Completeness [paper](https://arxiv.org/abs/2611.26988) — Converts documentary-credit requirements for bills of lading and commercial invoices into executable conditions checked against named evidence under UCP 600 examination conventions. The synthetic-trained 9B parser supports examiner review; operator and normalization errors remain even with gold encodings, and the study excludes document-image perception.

- Quantifying Cultural-Psychological Constructs in Four Centuries of Ottoman Court Registers [paper](https://arxiv.org/abs/2611.24981) — Adapts masked-language encoders and an embedding model to Ottoman legal language through summary–court-record training. Included for legal-document representation and retrieval; its cultural-construct scores describe recorded legal discourse, not population-level psychological traits or legal correctness.

- From Arraignment to Resolution: Transformer Models of Court Cases [paper](https://arxiv.org/abs/2611.23518) — Combines frozen BERT clerk-note features with a temporally masked sequence model to predict the next criminal-court proceeding's outcomes. Intended for retrospective aggregate oversight, not individual bail, charging, plea or sentencing decisions.

- TUSI: A Citation-Grounded Graph-Based Benchmark [paper](https://arxiv.org/abs/2611.21823) — Combines dense retrieval with one-hop expansion over Iranian statutes, expert interpretations and judicial unification rulings for Persian legal QA. Graph quality and additional retrieved context affect results; model-graded answers do not establish legal correctness.
- Teaching Language Models to Narrow Boolean Patent Searches from Search Feedback [paper](https://arxiv.org/abs/2611.22270) — Adapts a Qwen3.5-9B query generator with strategy-level preferences or per-line citation-preserving narrowing credit. Complete Boolean strategies are generated before execution; search feedback trains the generator offline rather than guiding an online legal agent.

- It Depends on the Task: Rethinking Rhetorical Segmentation of Dutch Judicial Decisions [paper](https://arxiv.org/abs/2611.20868) — Compares sentence-level legal-role classification, staged None detection and section-header priors in Dutch judgments. Precision/recall trade-offs depend on the task; the proposed downstream use-case mapping is not a downstream application evaluation.

- Similar but Not Redundant: Embedding-Gated Refinement for High-Granularity Topic Models [paper](https://arxiv.org/abs/2611.17030) — Refines fine-grained topics in 3,890 Australian Federal Court case reports using embedding proposals and LLM merge decisions; distinguishes related legal concepts, such as contractual versus statutory interpretation, without treating similarity as redundancy.

- MITRA-Swarm: Injecting Explicit Linguistic Structure into Foundation Models for Classical Machine Translation [paper](https://arxiv.org/abs/2611.14675) — Includes Dharmaśāstra/Manusmṛti legal-text translation with register-aware voice preservation to avoid inventing agents in impersonal injunctions. This is a classical-text translation task, not modern legal advice or evidence of current legal force.

- An AI Assistant for Automating Anti-Corruption Expertise of Draft Legislation Based on the TRACE Framework [paper](https://arxiv.org/abs/2611.14244) — Combines bill parsing, provision-level LLM risk qualification and deterministic factor assignment to support Ukrainian statutory anti-corruption review; official conclusions remain with human specialists. This is a structured assistant pipeline, not a newly trained legal LLM.

- IFRS Compliance Verification: An Open Multi-LLM Benchmark and Content-Conditioned Ensemble Classifier [paper](https://arxiv.org/abs/2611.13595) — Retrieves financial disclosure–IFRS requirement pairs and classifies them using adapted embeddings and three LLMs' probability features. Inclusion is limited to explicit reporting-rule verification; paragraph labels do not establish company-level compliance or legal liability.

- A Large-Scale Dataset for Cross-Lingual Multi-Jurisdiction Patent Drafting from Patent Cooperation Treaty Applications [paper](https://arxiv.org/abs/2611.11891) — Generates complete patent claim sets across Japanese/English, JPO/USPTO jurisdictions and prosecution stages. A shared QLoRA adapter is the strongest overall tested baseline; generated amendments still require supporting specifications and prosecution evidence.

- Saidzoda-CA-EmbeddingGemma-300M: One Small Embedder for Tajik, Kazakh, Uzbek and Kyrgyz [paper](https://arxiv.org/abs/2611.11471) — Extends a Tajik embedder to four Central Asian languages and explicitly tests retention of Tajik law and tax retrieval. It is a general multilingual retriever, not a law-specific foundation model.

- Saidzoda-Tajik-EmbeddingGemma-300M: Knowing Every Letter Is Not Reading Tajik [paper](https://arxiv.org/abs/2611.11243) — Fine-tunes a 300M embedder on generated question–passage pairs including laws and tax documents; tests retrieval on held-out laws, not legal advice or judicial decisions.

- Cascading Circle Loss: Order-Preserving Contrastive Learning for Graded Legal Retrieval [paper](https://arxiv.org/abs/2611.10765) — Fine-tunes Qwen3-Embedding-0.6B with InfoNCE, graded-relevance ranking boundaries and negative-aware self-pacing for multilingual contractual-clause retrieval.

- Discourse Analysis of Legislative Bill Discussions [paper](https://arxiv.org/abs/2611.05381) — Parses stages of California legislative bill hearings using discourse grammar, hand-crafted features, output masking and smoothing. The best tested classifier is logistic regression, not a generative legal LLM; language models assist annotation.

- Unlocking Criminal Court Decisions: Flexible Information Extraction for Empirical Legal Research [paper](https://arxiv.org/abs/2611.03051) — Uses expert-refinable instructions for attribute exploration, span extraction, and value normalization in criminal verdicts involving DUI and driving despite a ban; repeatability is not extraction correctness.
- Saidzoda-Tajik-E5-Large: Fine-Tuning a 560M Embedder for Tajik Retrieval [paper](https://arxiv.org/abs/2611.00592) — Adapts multilingual-e5-large-instruct with language-model-generated queries and explicitly tests retrieval from unseen Tajik laws; the model also covers general-domain text and is not a law-specific LLM.

- AI Cosmos: An Agentic Infra for Situated Learning [paper](https://arxiv.org/abs/2610.40031) — Tests scenario-based agent interaction for civil/criminal-law bar-exam learning; student learning gains are not evidence of autonomous legal-practice competence.
- XLaw-JP-27B: A Lightweight Open Model Specialized for Japanese Law [paper](https://arxiv.org/abs/2610.39227) — Combines statutory/case retrieval, light self-distillation, a contract adapter, and voting for Japanese legal tasks.
- Statutory Article Retrieval from Arabic Judicial Narratives: Family Law and Law of Evidence in Saudi Arabia [paper](https://arxiv.org/abs/2610.38336) — Decompose-and-Refine turns case narratives into legal issues and retrieval channels; evidence is limited to synthetic cases and two Saudi statutes.

- Novel or Not? PatEx-Gym: Agentic Prior-Art Search for Novelty Assessment in Patent Examination [paper](https://arxiv.org/abs/2610.33503) — Connects prior-art discovery with claim-level novelty assessment and Office Action generation; benchmark performance is not a patentability determination.

- Towards English - Mizo Legal Machine Translation: Corpus Creation, Analysis, and Benchmarks [paper](https://arxiv.org/abs/2610.29943) — Adapts NLLB-200-1.3B for Indian court-judgment translation; the reported 27.47 BLEU does not establish legal equivalence, and English borrowing remains above human levels.
- Commit or Abstain? System One Decision Models, LLMs, and Missing Legal Authority [paper](https://arxiv.org/abs/2610.29961) — Combines typed decision models with generative LLMs to check candidate holdings and abstain when authority is missing; agreeing filters reduce wrong selections on CaseHOLD, not all forms of invalid legal authority.
- Multi-level Encoder with Global Topic for Task-oriented Dialogue Summarization [paper](https://arxiv.org/abs/2610.29097) — Graph-based MLEGT summarizes Chinese police-interrogation records using global-topic guidance and a pointer decoder; it is a specialized summarizer, not a new legal foundation model.

- When Copying Is Hard: Copy-Constrained Decoding for Exact Span Reproduction [paper](https://arxiv.org/abs/2610.28393) — CopyGen controls copying and stopping for verbatim legal-clause extraction; the backbone is frozen but lightweight plugin heads are trained.

- Hidden Cartographer: Hidden State Guided Data Selection for Dual Budgeted Instruction Tuning [paper](https://arxiv.org/abs/2610.25215) — Budgeted instruction-data selection is tested on legal examination, legal event detection, and case classification from DISC-Law-SFT; the legal setting annotates 20% of the pool and trains on 10%, not a new general legal-reasoning model.
- Legal Guidance in the Wild: How Users Seek Legal Help in Real-World LLM Conversations [paper](https://arxiv.org/abs/2610.25159) — Classifies legal-guidance intent and domains in WildChat conversations using a multi-axis taxonomy; the enriched sample does not estimate legal-help prevalence among all users.
- Beyond Recall Saturation: Scaling Hard-Negative Reranker Training for Industrial Legal Retrieval [paper](https://arxiv.org/abs/2610.24478) — Adapts Qwen3 rerankers with embedding-mined then self-mined negatives for Chinese legal retrieval; gains depend on model scale and benchmark, with no claim of case-level or temporal isolation.
- Machina Pauliana: A neuro-symbolic approach to the actio pauliana in Dutch insolvency law [paper](https://arxiv.org/abs/2610.26241) — Combines an expert-written Catala model of Dutch insolvency provisions with LLM factual extraction and retrieval-grounded resolution of open-textured terms; ten evaluation cases do not establish broad judicial reliability.
- Narrow Decision Models: A System-1 Architecture for Calibrated, Typed Decisions [paper](https://arxiv.org/abs/2610.25553) — A block-attention encoder supports typed decisions and court-communication routing; 91% agreement on held-out legal documents is agreement with a production LLM classifier, not human-labelled accuracy.

- The Italian lawmaking process: a unified and structured dataset [paper](https://arxiv.org/abs/2610.23741) — LLM extraction converts Italian parliamentary records into dated legislative events, with manual-record validation; procedural reconstruction does not establish legal interpretation or judicial reasoning ability.
- Chinese Decision: A Family of Language Models for Single-Pass Probabilistic Decision-Making [paper](https://arxiv.org/abs/2610.23170) — Jointly adapts causal language models for bounded Chinese decisions, including legal training and a 4,300-decision legal test subset; the reported 76.98% professional average is not legal-only accuracy.
- Thunder-DeID+: Boundary-Aware Korean De-identification from Court Judgments to Broader Sensitive Documents [paper](https://arxiv.org/abs/2610.22733) — Pretrained ModernBERT encoders and boundary-aware tokenization identify PII in Korean court judgments; improved span recovery does not certify complete anonymization or legal compliance.

- Making every stage of medical device document assessment with large language models deterministic [paper](https://arxiv.org/abs/2610.21300) — Deterministic retrieval and assessment of device documents against regulatory requirements; fixed-configuration reproducibility supports audit, not regulatory correctness or approval.

- Legal-R1: Agentic Retrieval for Evidence-Based Legal Reasoning [paper](https://arxiv.org/abs/2610.18611) — Multi-agent Chinese legal QA with authority- and diversity-aware evidence retrieval; only the Lawyer agent is post-trained, and benchmark gains do not certify legal advice.
- PATMT2: Two-stage domain adaptation for multilingual patent translation [paper](https://arxiv.org/abs/2610.16466) — Two-stage LoRA adaptation of Hy-MT2-7B for Chinese/English/Japanese/Korean patents; six-direction translation gains coexist with failures in four probed low-resource languages.
- RegExtract: A Benchmark for PFAS Regulatory Information Extraction with LLMs [paper](https://arxiv.org/abs/2610.15103) — Extracts typed values and provenance from US state PFAS regulations, including permitted uses and product exemptions; field extraction is not an end-to-end compliance determination.
- The Constitution Speaks Nheengatu: An Open MT System and Reproducible Corpus Pipeline for the Amazonian Língua Geral [paper](https://arxiv.org/abs/2610.14760) — Portuguese–Nheengatu constitutional translation and terminology evaluation; lexical constraints improve term realization but can cause repetition not captured by chrF++.

- Verifiable Retrieval for Legal Reasoning through Structure-driven Knowledge Graph [paper](https://arxiv.org/abs/2610.13695) — Structure-aware German statutory retrieval over 12,037 cases; retrieval-only evaluation does not establish downstream answer correctness, and charging expansion tokens reverses apparent efficiency gains.
- Benchmarking Embedding Geometries and Clustering Algorithms for Unsupervised Patent Claim Classification [paper](https://arxiv.org/abs/2610.12997) — Sentence-transformer embeddings and matched hyperbolic/Euclidean VAEs for patent prior-art retrieval; crossing CPC boundaries is a structural proxy, not expert-validated prior-art relevance or patentability.
- The "10th Juror": Open-Set Standpoint Screening for Bureaucratic Bias Detection [paper](https://arxiv.org/abs/2610.11136) — Grounds review and suggested rewrites of Dutch government documents in equal-treatment law and contextual evidence; neutralized wording does not establish that discriminatory practices have been eliminated.
- Verdicts Without Annotated Evidence: Rejection Sampling or Label-Only Post-Training for Evidence Recovery? [paper](https://arxiv.org/abs/2610.06962) — ContractNLI evidence recovery without human evidence labels during post-training; entailment accuracy does not establish citation quality, and these verdicts are contract-NLI labels, not court judgments.
- In With the Old: Enhancing 'Classical' Document Automation with Generative AI [paper](https://arxiv.org/abs/2610.07480) — Combines symbolic legal-document templates with LLM gap detection, follow-up questions and redrafting; preliminary author-constructed scenarios do not establish legal correctness.
- Breaking Bureaucracy: Evaluating open-source LLMs for legal document review [paper](https://arxiv.org/abs/2610.06345) — ContractNLI and NLI4Wills evaluation; the best tested zero-shot LLM reaches 81.2% accuracy, but does not surpass the supervised baseline on overall accuracy.
- Not Self-Decidable: LLMs Cannot Draw the Boundary of What an Agent Verifier Can Check [paper](https://arxiv.org/abs/2610.04699) — CoVer tests verification scope for EU AI Act and FINRA predicates; regulatory reference labels are mostly model-assigned proxies, with a limited human-labelled replication.
- SCM-based Fairness and Faithful Explainability for Legal Document Classification [paper](https://arxiv.org/abs/2610.00045)
- Legal text classification in Korean sexual offense cases: from traditional machine learning to large language models with XAI insights [paper](https://arxiv.org/abs/2610.00087)
- LawCompass: Navigating from Legal QA to Multi-Agent Deep Research with Grounded Evidence [paper](https://arxiv.org/abs/2610.01027)
- ARCCS: An Automated Regulatory Compliance Checking System [paper](https://arxiv.org/abs/2610.01345)
- Chinese-Jev: Bringing System One Model to Chinese-Language Tasks [paper](https://arxiv.org/abs/2609.36965)
- LAURA: Knowledge Distillation for Interpretable Ambiguous Clause Identification in Legal Contracts [paper](https://arxiv.org/abs/2609.36707)
- SinBrief: A Hybrid Framework for Abstractive Text Summarisation of Sinhala Legal Documents [paper](https://arxiv.org/abs/2609.32397)
- ARGUS: Role-Aware Event Knowledge Graphs for U.S. Employment-Discrimination Complaints [paper](https://arxiv.org/abs/2609.30184)
- Automated Regulatory Compliance Question Answering in Financial Services with Domain-Adapted Retrieval-Augmented Generation [paper](https://arxiv.org/abs/2609.30009)
- Controlled Attribute-Specific Summarization of Interrogative Dialogues [paper](https://arxiv.org/abs/2609.28004)
- LabourCrew: A Multi-Agent RAG Framework for Trustworthy Adversarial Deliberation and Statutory Reasoning over Labour Law [paper](https://arxiv.org/abs/2609.27814)
- Same Scores, Different Decisions: Evaluating JEV and Language Models for Legal Document Understanding [paper](https://arxiv.org/abs/2609.27678)
- Cross-Lingual Legal QA for Vietnamese Labour Law: Retrieval, Translation, and Verifier-Guided Correction [paper](https://arxiv.org/abs/2609.27376)
- Automated Extraction of Records of Processing Activities (RoPA) Using Hybrid RAG and Locally Deployed Large Language Models [paper](https://arxiv.org/abs/2609.27359)
- LexLattice: Multilingual Extractive Summarization via Neural Cellular Automata on Document Hierarchies [paper](https://arxiv.org/abs/2609.27032)
- LEGO: Synergizing Expert GraphRAG and Expert Chain-of-Thought for Legal Reasoning [paper](https://arxiv.org/abs/2609.27009)
- Classifying Interpretive Canons at the Sentence Level: A Benchmark from the German Federal Constitutional Court [paper](https://arxiv.org/abs/2609.26945)
- ContraVis: Evidence-Grounded Visual Analytics for Contradiction Review in Legal Contracts [paper](https://arxiv.org/abs/2609.27014)
- Mining Legal Arguments in U.S. Corporate Case Law [paper](https://arxiv.org/abs/2609.25441)
- ABAI at COLIEE 2026 Task 1: Multi-Stage Retrieval with GraphRAG-Enhanced Meta-Learning, and a Post-Hoc Study of the Cross-Validation-to-Test Gap [paper](https://arxiv.org/abs/2609.26237)
- Efficient LLM Distillation for Bangladesh Legal Context: A Smartphone-Compatible Retrieval-Augmented Generation Model [paper](https://arxiv.org/abs/2609.24177)
- GRACE: Grounded Adversarial Reasoning over Canadian Law [paper](https://arxiv.org/abs/2609.23726)
- ChemCLIR-Bench: Benchmarking Cross-Lingual Information Retrieval in Multilingual Chemical Patents [paper](https://arxiv.org/abs/2609.23231)
- Directing large language models to follow the letter or spirit of the law [paper](https://arxiv.org/abs/2609.23083)
- Schematize: An Agentic System for Generating and Refining Information-Extraction Schemas for Legal Research [paper](https://arxiv.org/abs/2609.22209)
- Beyond Accuracy and Surface Fluency: Risk-Sensitive Evaluation of LLMs for Legal Clause Generation [paper](https://arxiv.org/abs/2609.22127)
- UK-PRBENCH: A Paragraph-Level Precedent Retrieval Benchmark for United Kingdom Case Law [paper](https://arxiv.org/abs/2609.24613)
- Benchmarking LLM Compliance with China AI Generated Content Regulations [paper](https://arxiv.org/abs/2609.19989)
- Before the Arrest: Benchmarking LLMs on Criminal Profiling from Incomplete Evidence [paper](https://arxiv.org/abs/2609.19965)
- How Much is a Human Right Worth? ECtHR-NPD: A Benchmark for Predicting Non-Pecuniary Damage Awards [paper](https://arxiv.org/abs/2609.18908)
- Linguistic Triggers of Gender and Racial Bias in Open-Weight LLMs Applied to Recruitment [paper](https://arxiv.org/abs/2609.18106)
- Nepali Legal Expertise through Generative and Extractive Pre-trained Transformers (NepLEGiT) [paper](https://papers.cool/arxiv/2609.16010)
- NepKANUN: A RAG-Based Nepali Legal Assistant [paper](https://papers.cool/arxiv/2609.15999)
- Few-Shot Degradation Is Not What It Seems: Behavioral Evidence, Representation Analysis, and a Random-Text Control Across 12 Models, 2 Tasks, and 2 Architectures [paper](https://papers.cool/arxiv/2609.15990)
- CiteGuard-RAG: A Validation-Centered AI System for Evidence-Grounded Question Answering [paper](https://papers.cool/arxiv/2609.15830)
- Semiotic Relations and Proof Methods: A Cross-Genre Study of Argument Structure with Large Language Models [paper](https://papers.cool/arxiv/2609.15194)
- Building Legal Reward Models for Grounding and Abstention [paper](https://papers.cool/arxiv/2609.14739)
- Algorithm Validation as a Policy Audit: Evidence from Race-blind Charging [paper](https://papers.cool/arxiv/2609.13174)
- Tasks over Application Manuals: Revealing Gaps in Long-Horizon Procedural Reasoning for Language Models [paper](https://papers.cool/arxiv/2609.13005)
- ProMediConv: Benchmarking Proactive Conversational Agents in Legal Dispute Mediation [paper](https://papers.cool/arxiv/2609.11101)
- BodyCam-VQA: Enhanced Body-Worn Camera Video Captioning via Multimodal Reasoning and Probe Question Generation [paper](https://papers.cool/arxiv/2609.10815)
- GANDR: Claim Auditing for Verifiable Legal Answer Generation [paper](https://papers.cool/arxiv/2609.10293)
- When Does Defendant Statement Matter? A Study of Bias and Persuasion in LLM-Simulated Jurors [paper](https://papers.cool/arxiv/2609.09887)
- MUCnoHARM@GermEval Shared Task 2026: Retrieval-based In-Context Learning for Defamatory Offences, and Where It Falls Short [paper](https://papers.cool/arxiv/2609.09791)
- Reading a Legal Question Word by Word: Embedding Trajectories of 2,144 Vietnamese Legal Headlines [paper](https://papers.cool/arxiv/2609.08372)
- Solving versus Verifying: Catching Contradictions in Tax Reasoning Systems [paper](https://papers.cool/arxiv/2609.05928)
- LexFlip: A Dissociation Diagnostic for Legal Meaning Preservation Metrics [paper](https://papers.cool/arxiv/2609.05296)
- KhatianDoc: A Human-Verified Benchmark Diagnosing Multimodal LLM Failure on Bengali Legal Land Records [paper](https://papers.cool/arxiv/2609.03597)
- LexIssue: Benchmarking Legal Issue Identification in Chinese Civil Litigation [paper](https://papers.cool/arxiv/2609.02954)
- OBJECTION! Lawyer Agents Mitigate Guilty Bias in Legal Judgment Prediction [paper](https://papers.cool/arxiv/2609.02158)
- Privacy Washing: Detecting Internal Contradictions in Privacy Policies [paper](https://papers.cool/arxiv/2609.02055)
- Polish ModernBERT: The Long and Short of Polish Language Understanding [paper](https://papers.cool/arxiv/2609.01379)
- Annotated Surrogate Retrieval for Polish Statutory Law [paper](https://papers.cool/arxiv/2608.30929)
- Do Small Models Use the Law You Give Them? Measuring Context Use on a Bilingual Bangladesh Legal Benchmark [paper](https://papers.cool/arxiv/2608.30327)
- Improving Argument Saliency Coverage in Small LLMs for Long Legal Opinion Summarization via Sequence-Level Distillation [paper](https://papers.cool/arxiv/2608.29884)
- JPO: Juris Policy Optimization for Structured Legal Reasoning in Criminal Judgment Prediction [paper](https://papers.cool/arxiv/2608.29616)
- Cloud and On-Premises Deployment of Uzbek Legal RAG via Targeted Retriever Fine-Tuning [paper](https://papers.cool/arxiv/2608.29284)
- Cross Lingual Transfer in Tulu Legal Comprehension: Script-Dependent Improvement and RAG-Induced Knowledge Conflict [paper](https://papers.cool/arxiv/2608.28645)
- RegDivergence-101: An LLM Benchmark for Cross-Jurisdiction Regulatory Contradiction Detection in Life Sciences [paper](https://papers.cool/arxiv/2608.28607)
- GreenLeaf Law Embed Tiny: A Compact Embedding Model for Legal Domain Retrieval [paper](https://papers.cool/arxiv/2608.24936)
- Figurative Justice: Detecting metaphors in Hindi judgements with qualitative assessment and transformers [paper](https://papers.cool/arxiv/2608.22446)
- Modeling Claim Dependency Structure for Patent Litigation Prediction with Graph Attention Networks [paper](https://papers.cool/arxiv/2608.21924)
- Sycophants in the Courtroom: Are LLMs Fragile to Juridical Authority and Evolving Legal Standards? [paper](https://papers.cool/arxiv/2608.21409)
- Generative Gap Filling [paper](https://papers.cool/arxiv/2608.21401)
- Benchmarking Patent Drafting from Inventor-Style Disclosures [paper](https://papers.cool/arxiv/2608.21249)
- Ansari: A Retrieval-Grounded Islamic AI Assistant -- Architecture, Deployment, and Lessons from 140,000 Conversations [paper](https://papers.cool/arxiv/2608.20390)
- ContractScrub: A benchmark for final review of legal contracts [paper](https://papers.cool/arxiv/2608.20204)
- When Machines Speak: A Unified Generative Framework for Integrating Machine-Native Symbols into Pretrained Large Language Models [paper](https://papers.cool/arxiv/2608.19529)
- ChildSafeAds Shared Task 2026: Commercial Content in Child-Facing YouTube Videos [paper](https://papers.cool/arxiv/2608.19165)
- GreekBarRetrieval: A Benchmark for Greek Statutory Retrieval [paper](https://papers.cool/arxiv/2608.18752)
- Redakto - The Incognito Tab for LLMs [paper](https://papers.cool/arxiv/2608.18260)
- CoAL-RAG: A Complexity-Aware Legal Retrieval-Augmented Generation Method [paper](https://papers.cool/arxiv/2608.17536)
- Can LLMs Reason in a Legally Meaningful Manner? A Small-scale Study on European Court of Human Rights Cases [paper](https://papers.cool/arxiv/2608.17168)
- Calibrated Trust, Not Sharper Prediction: An Empirical Test of Uncertainty Fusion [paper](https://papers.cool/arxiv/2608.14617)
- Time as Structure: Temporal Dependency Graphs for Verifiable Deadline Computation over Legal Documents [paper](https://papers.cool/arxiv/2608.15270)
- How Much Do Legal RAG Systems Still Hallucinate? [paper](https://papers.cool/arxiv/2608.14210)
- On Measuring Semantic Preservation in Legal Ontology Learning [paper](https://papers.cool/arxiv/2608.12326)
- Why Do AI Agents Break Rules? How Framing, Context, and Social Signals Shape Compliance [paper](https://papers.cool/arxiv/2608.12323)
- Self-Knowledge Retrieval Augmented Generation Framework for Patent Matching [paper](https://papers.cool/arxiv/2608.11030)
- Evaluating Rational Contracting in Natural Language [paper](https://papers.cool/arxiv/2608.10475)
- Temporal Misgrounding in Legal RAG: A Versioned-Corpus Benchmark for French Tax Law [paper](https://papers.cool/arxiv/2608.09393)
- PolicyKG: An Agentic LLM Pipeline for Translating Institutional Policies into SHACL Knowledge Graphs [paper](https://papers.cool/arxiv/2608.09028)
- ANNOTARES: A Dataset for Extracting Logical Structures from German Statutory Texts [paper](https://papers.cool/arxiv/2608.03898)
- CrossLex: A Source-Grounded Benchmark for Cross-Jurisdictional Legal Reasoning in Large Language Models [paper](https://papers.cool/arxiv/2608.01292)
- Semantics of Subterfuge: Benchmarking Legal Deception Detection Against General-domain State-of-the-Art [paper](https://papers.cool/arxiv/2607.29066)
- Credit Cards, Confusion, Computation, and Consequences: What Can We Uncover About Language Model Reasoning? [paper](https://papers.cool/arxiv/2607.26952)
- From Naive RAG to Deep Agentic Retrieval: An Evolving Context Engineering Pipeline for Regulatory Compliance [paper](https://papers.cool/arxiv/2607.24791)
- Legal Prompt Engineering for Multilingual Legal Judgement Prediction
- Can GPT-3 Perform Statutory Reasoning?
- Legal Prompting: Teaching a Language Model to Think Like a Lawyer
- Large Language Models as Fiduciaries: A Case Study Toward Robustly Communicating With Artificial Intelligence Through Legal Standards
- ChatGPT Goes to Law School
- ChatGPT, Professor of Law
- ChatGPT & Generative AI Systems as Quasi-Expert Legal Advice Lawyers - Case Study Considering Potential Appeal Against Conviction of Tom Hayes
- ‘Words Are Flowing Out Like Endless Rain Into a Paper Cup’: ChatGPT & Law School Assessments
- ChatGPT by OpenAI: The End of Litigation Lawyers?
- Law Informs Code: A Legal Informatics Approach to Aligning Artificial Intelligence with Humans
- ChatGPT may Pass the Bar Exam soon, but has a Long Way to Go for the LexGLUE benchmark [paper](https://arxiv.org/pdf/2304.12202v1.pdf)
- How Ready are Pre-trained Abstractive Models and LLMs for Legal Case Judgement Summarization? [paper](https://arxiv.org/pdf/2306.01248v1.pdf)
- Explaining Legal Concepts with Augmented Large Language Models (GPT-4) [paper](https://arxiv.org/pdf/2306.09525v1.pdf)
- Garbage in, garbage out: Zero-shot detection of crime using Large Language Models [paper](http://arxiv.org/pdf/2307.06844v1)
- Legal Summarisation through LLMs: The PRODIGIT Project [paper](https://arxiv.org/pdf/2308.04416v1.pdf)
- Black-Box Analysis: GPTs Across Time in Legal Textual Entailment Task [paper](https://arxiv.org/pdf/2309.05501v1.pdf)
- PolicyGPT: Automated Analysis of Privacy Policies with Large Language Models
- Reformulating Domain Adaptation of Large Language Models as Adapt-Retrieve-Revise [paper](https://browse.arxiv.org/pdf/2310.03328v1.pdf)
- Precedent-Enhanced Legal Judgment Prediction with LLM and Domain-Model Collaboration [paper](https://arxiv.org/pdf/2310.09241.pdf)
- From Text to Structure: Using Large Language Models to Support the Development of Legal Expert Systems [paper](http://arxiv.org/pdf/2311.04911v1)
- Boosting legal case retrieval by query content selection with large language models [paper](https://arxiv.org/pdf/2312.03494v1.pdf)
- LLMediator: GPT-4 Assisted Online Dispute Resolution [paper](https://arxiv.org/pdf/2307.16732v1.pdf)
- Employing Label Models on ChatGPT Answers Improves Legal Text Entailment Performance [paper](https://arxiv.org/pdf/2401.17897v1.pdf)
- LLaMandement: Large Language Models for Summarization of French Legislative Proposals [paper](https://arxiv.org/pdf/2401.16182v1.pdf)
- **Logic Rules as Explanations for Legal Case Retrieval** [paper](http://arxiv.org/pdf/2403.01457v1) Our new paper, welcome to pay attention !!!
- Enhancing Legal Document Retrieval: A Multi-Phase Approach with Large Language Models [paper](https://arxiv.org/pdf/2403.18093v1.pdf)
- BLADE: Enhancing Black-box Large Language Models with Small Domain-Specific Models [paper](https://arxiv.org/abs/2403.18365)
- A Survey on Large Language Models for Critical Societal Domains: Finance, Healthcare, and Law [paper](https://arxiv.org/pdf/2405.01769v1#page=22.45)
- Archimedes-AUEB at SemEval-2024 Task 5: LLM explains Civil Procedure [paper](http://arxiv.org/pdf/2405.08502v1)
- More Than Catastrophic Forgetting: Integrating General Capabilities For Domain-Specific LLMs [paper](https://arxiv.org/pdf/2405.17830v1)
- Legal Documents Drafting with Fine-Tuned Pre-Trained Large Language Model [paper](http://arxiv.org/pdf/2406.04202v1)
- Knowledge-Infused Legal Wisdom: Navigating LLM Consultation through the Lens of Diagnostics and Positive-Unlabeled Reinforcement Learning [paper](http://arxiv.org/pdf/2406.03600v1)
- GOLDCOIN: Grounding Large Language Models in Privacy Laws via Contextual Integrity Theory [paper](https://arxiv.org/pdf/2406.11149)
- Enabling Discriminative Reasoning in Large Language Models for Legal Judgment Prediction [paper](https://arxiv.org/abs/2407.01964)
- Large Language Models for Judicial Entity Extraction: A Comparative Study [paper](https://arxiv.org/abs/2407.05786)
- Applicability of Large Language Models and Generative Models for Legal Case Judgement Summarization [paper](https://arxiv.org/abs/2407.12848)
- LawLLM: Law Large Language Model for the US Legal System [paper](https://arxiv.org/pdf/2407.21065)
- Legal syllogism prompting: Teaching large language models for legal judgment prediction [paper](https://arxiv.org/pdf/2307.08321)
- Optimizing Numerical Estimation and Operational Efficiency in the Legal Domain through Large Language Models [paper](https://arxiv.org/pdf/2407.19041)
- Hallucination-Free? Assessing the Reliability of Leading AI Legal Research Tools [paper](https://arxiv.org/pdf/2405.20362)
- KRAG Framework for Enhancing LLMs in the Legal Domain [paper](https://arxiv.org/abs/2410.07551)
- Legal Evaluations and Challenges of Large Language Models [paper](https://arxiv.org/abs/2411.10137)
- Analyzing Images of Legal Documents: Toward Multi-Modal LLMs for Access to Justice [paper](https://arxiv.org/pdf/2412.15260)
- Automating Legal Concept Interpretation with LLMs: Retrieval, Generation, and Evaluation [paper](https://arxiv.org/abs/2501.01743)
- Domaino1s: Guiding LLM Reasoning for Explainable Answers in High-Stakes Domains [paper](https://arxiv.org/abs/2501.14431)
- RELexED: Retrieval-Enhanced Legal Summarization with Exemplar Diversity [paper](https://arxiv.org/abs/2501.14113)
- Courtroom-LLM: A Legal-Inspired Multi-LLM Framework for Resolving Ambiguous Text Classifications [paper](https://aclanthology.org/2025.coling-main.493.pdf)
- LegalViz: Legal Text Visualization by Text To Diagram Generation [paper](https://arxiv.org/abs/2502.06147)
- Investigating the Shortcomings of LLMs in Step-by-Step Legal Reasoning [paper](https://arxiv.org/abs/2502.05675)
- Elevating Legal LLM Responses: Harnessing Trainable Logical Structures and Semantic Knowledge with Legal Reasoning [paper](https://arxiv.org/pdf/2502.07912)
- JuDGE: Benchmarking Judgment Document Generation for Chinese Legal System [paper](https://arxiv.org/abs/2503.14258)
- LARGE: Legal Retrieval Augmented Generation Evaluation Tool [paper](https://arxiv.org/abs/2504.01698)
- Tasks and Roles in Legal AI: Data Curation, Annotation, and Verification [paper](https://arxiv.org/abs/2504.01349)
- The Hidden Structure -- Improving Legal Document Understanding Through Explicit Text Formatting [paper](https://arxiv.org/abs/2505.12837)
- Conditioning Large Language Models on Legal Systems? Detecting Punishable Hate Speech [paper](https://arxiv.org/abs/2506.03009)
- CORE-KG: An LLM-Driven Knowledge Graph Construction Framework for Human Smuggling Networks [paper](https://arxiv.org/abs/2506.21607)
- LLM-based Embedders for Prior Case Retrieval [paper](https://arxiv.org/abs/2507.18455)
- Towards Automated Regulatory Compliance Verification in Financial Auditing with Large Language Models [paper](https://arxiv.org/abs/2507.16642)
- Using Large Language Models for Legal Decision-Making in Austrian Value-Added Tax Law: An Experimental Study [paper](https://arxiv.org/abs/2507.08468)
- ASVRI-Legal: Fine-Tuning LLMs with Retrieval Augmented Generation for Enhanced Legal Regulation [paper](https://arxiv.org/abs/2511.03563)
- LLMs in Interpreting Legal Documents [paper](https://arxiv.org/abs/2512.09830)
- HalluGraph: Auditable Hallucination Detection for Legal RAG Systems via Knowledge Graph Alignment [paper](https://arxiv.org/abs/2512.01659)
- Evaluating Legal Reasoning Traces with Legal Issue Tree Rubrics [paper](https://arxiv.org/abs/2512.01020)
- Jurisdiction as Structural Barrier: How Privacy Policy Organization May Reduce Visibility of Substantive Disclosures [paper](https://papers.cool/arxiv/2601.20792)
- Enforcing Monotonic Progress in Legal Cross-Examination: Preventing Long-Horizon Stagnation in LLM-Based Inquiry [paper](https://papers.cool/arxiv/2602.04206)
- Anchored Decoding: Provably Reducing Copyright Risk for Any Language Model [paper](https://papers.cool/arxiv/2602.07120)
- Synthesizing the Virtual Advocate: A Multi-Persona Speech Generation Framework for Diverse Linguistic Jurisdictions in Indic Languages [paper](https://papers.cool/arxiv/2602.11172)
- AI-Assisted Moot Courts: Simulating Justice-Specific Questioning in Oral Arguments [paper](https://papers.cool/arxiv/2603.04718)
- LLM-Assisted Causal Structure Disambiguation and Factor Extraction for Legal Judgment Prediction [paper](https://papers.cool/arxiv/2603.11446)
- De Jure: Iterative LLM Self-Refinement for Structured Extraction of Regulatory Rules [paper](https://papers.cool/arxiv/2604.02276)
- ContextLens: Modeling Imperfect Privacy and Safety Context for Legal Compliance [paper](https://papers.cool/arxiv/2604.12308)
- Eskwai for Students: Generative AI Assistant for Legal Education in Ghana [paper](https://papers.cool/arxiv/2605.15380)
- Learning Faster with Better Tokens: Parameter-Efficient Vocabulary Adaptation for Specialized Text Summarization [paper](https://papers.cool/arxiv/2605.17379)
- Exploring Lightweight Large Language Models for Court View Generation [paper](https://papers.cool/arxiv/2605.16770)
- Retrieval-Based Multi-Label Legal Annotation: Extensible, Data-Efficient and Hallucination-Free [paper](https://papers.cool/arxiv/2605.16767)
- Chunking German Legal Code [paper](https://papers.cool/arxiv/2605.19806)
- Generating Legal Commentaries from Case Databases via Retrieval, Clustering, and Generation [paper](https://papers.cool/arxiv/2605.24534)
- Decompose-and-Refine: Structured Legal Question Answering with Parametric Retrieval [paper](https://papers.cool/arxiv/2605.24454)
- Retrieval-Augmented Detection of Potentially Abusive Clauses in Chilean Terms of Service [paper](https://papers.cool/arxiv/2605.26019)
- Traceable by Design: An LLM Pipeline and Dashboard for EU Regulatory Consultation Analysis [paper](https://papers.cool/arxiv/2605.30995)
- ImmigrationQA: A Source-Grounded Dataset and Small-Model Adaptation for U.S. Immigration Law [paper](https://papers.cool/arxiv/2605.30589)
- Citation Grounding: Detecting and Reducing LLM Citation Hallucinations via Legal Citation Graphs [paper](https://papers.cool/arxiv/2606.00898)
- Enhancing BiGRU with a KAN Block for Legal Document Classification and Summarization [paper](https://papers.cool/arxiv/2606.00116)
- On Wednesdays, We Ask Questions: Optimizing "Active Listening" in Automated Legal Triage and Referral [paper](https://papers.cool/arxiv/2606.00272)
- Re-Ranking Through an Attribution Lens for Citation Quality in Legal QA [paper](https://papers.cool/arxiv/2606.03728)
- EURO-5K: When Does Domain Pretraining Matter? Benchmarking Transformers for EU Reporting Obligation Extraction [paper](https://papers.cool/arxiv/2606.02971)
- DAR: Deontic Reasoning with Agentic Harnesses [paper](https://papers.cool/arxiv/2606.05009)
- GARL: Game-Theoretic Reinforcement Learning for Multi-Agent Strategic Prioritisation [paper](https://papers.cool/arxiv/2606.05002)
- Civil Court Simulation with Large Language Models [paper](https://papers.cool/arxiv/2606.09632)
- LexRubric: A Rubric-Guided Diagnostic Benchmark for Open-Ended Legal Tasks [paper](https://papers.cool/arxiv/2606.09389)
- From Statute to Control Flow: Span-Grounded Deontic Trees for Defeasible Scope Parsing [paper](https://papers.cool/arxiv/2606.08932)
- Retrieval Augmented Generation Framework for the Nepali Legal Domain Question Answering [paper](https://papers.cool/arxiv/2606.07523)
- FineREX: Fine-Tuned NER-RE for Human Smuggling Knowledge Graphs [paper](https://papers.cool/arxiv/2606.19710)
- Reinforcement learning to improve large language model-based automated code compliance systems [paper](https://papers.cool/arxiv/2606.22402)
- Measuring & Mitigating Over-Alignment for LLMs in Multilingual Criminal Law Courts [paper](https://papers.cool/arxiv/2606.23375)
- Peeking Inside LLMs: Leveraging Internal Artifacts of LLMs for Enhancing Reliability in Legal Classification [paper](https://papers.cool/arxiv/2606.20929)

- A Tree-of-Thoughts Inspired Hybrid Approach for Legal Case Judgement Summarization using LLMs [paper](https://papers.cool/arxiv/2606.28044)
- PRecG: Legal Precedent Retrieval with Graph Neural Networks and Rhetorical Role Segmentation [paper](https://papers.cool/arxiv/2607.09094)
- Cross-Architecture LLM Ensembles, Feature-Based Reranking and Retrieval-Augmented Prompting for Legal Information Processing [paper](https://papers.cool/arxiv/2607.11400)
- When Reasoning Hurts Legal Drafting: The Verbalization Bottleneck in Patent Claim Generation [paper](https://papers.cool/arxiv/2607.10480)
- The Price of Reasoning: Cost-Quality Tradeoffs in Reinforcement Learning for Neural Machine Translation [paper](https://papers.cool/arxiv/2607.19226)
- Reasoning Before Translation: Enhancing Legal Machine Translation with Structured Reasoning [paper](https://papers.cool/arxiv/2607.19181)
- AILQA: Evaluating AI-Driven Legal Question Answering Systems for the Indian Legal System [paper](https://papers.cool/arxiv/2607.18825)
- Enabling Multilingual Privacy Policy Audits: Large-Scale Analysis of Spanish Mobile Apps [paper](https://papers.cool/arxiv/2607.18424)
- From Obligation to Specification: A Survey on Validating EU AI Act Requirements in RE [paper](https://papers.cool/arxiv/2607.21608)
- Retrieval-Augmented Large Language Models as Components of Cognitive Computing architecture for Regulatory Knowledge Management [paper](https://papers.cool/arxiv/2607.24352)
- Do Small Models Use the Law You Give Them? Context-Injected Fine-Tuning for Legal QA in Bangladesh [paper](https://papers.cool/arxiv/2607.23446)

## Legal Reasoning Models

- Formalizing the Babylonian Talmud: Two-Layer Kernel Verification and Multi-Pass Consensus Across an Entire Legal Corpus [paper](https://arxiv.org/abs/2612.35870) — Combines language-model-assisted provenance checks with Lean 4 to formalize a historical legal corpus. Covers 37 tractates structurally and reports over 3,000 consensus theorems in 14 closed semantic kernels; kernel success is not exhaustive validation of legal interpretation.

- Criterion-Activated Preference Synthesis: Attribution-Preserving Preference Data from Explicit Standards [paper](https://arxiv.org/abs/2611.18663) — Synthesizes and filters preference pairs from explicit criteria, including Chinese statutes, for DPO. Included for statute-grounded legal training; correlated model judges and single-seed experiments limit attribution and generalization claims.

- Towards Better Legal Reasoning LLMs: Signal Balancing and Reward Scheduling [paper](https://arxiv.org/abs/2611.15346) — JurisCoT-SFT balances reasoning and answer learning signals through length-normalized objectives; LABPO retires auxiliary rewards and rolls back checkpoints using development objectives. Tests cover selected ChJGBench, LawBench and LegalBench tasks, not every task in those suites.

- LegalEvolver: Agentic Legal Judgment Prediction via Rubric-Guided Self-Evolution [paper](https://arxiv.org/abs/2611.06381) — Alternates rubric refinement and query-level reinforcement learning using contrasts between legal-search trajectories, with rubrics specialized by retrieval tool and reasoning focus.

- PROSE: Preservation-Constrained Selective Editing for Guilty Bias in Legal Judgment Prediction [paper](https://arxiv.org/abs/2611.04921) — Applies preservation-regularized low-rank edits to correct unsupported guilty predictions while retaining matched supported verdicts; edited models use ordinary single-pass inference.

- Commit or Abstain? System One Decision Models, LLMs, and Missing Legal Authority [paper](https://arxiv.org/abs/2610.29961) — Studies closed-set holding selection with an abstention option and probability distillation into Qwen3-8B; one English US-case-law task and single-run distillation limit generalization.

- Machina Pauliana: A neuro-symbolic approach to the actio pauliana in Dutch insolvency law [paper](https://arxiv.org/abs/2610.26241) — LLM routines resolve factual and case-law-dependent inputs while the hand-written symbolic solver applies Articles 42, 43, and 45 Fw; the knowledge requirement remains difficult, and deeper retrieval shows no clear aggregate benefit.

- Legal-R1: Agentic Retrieval for Evidence-Based Legal Reasoning [paper](https://arxiv.org/abs/2610.18611) — Masked SFT and trajectory-aware RL train a Lawyer agent to acquire sufficient legal evidence; the retrieval and answer-generation roles are separate agents.

- Enhancing Legal Reasoning in Pre-trained Language Models via Knowledge Graph-Guided Multi-Task Pre-training [paper](https://arxiv.org/abs/2610.13722) — KG-guided objectives for nine Transformer encoders on traffic-law QA; synthetic correctness judgments and transfer benchmarks do not establish general judicial reasoning.
- Verdicts Without Annotated Evidence: Rejection Sampling or Label-Only Post-Training for Evidence Recovery? [paper](https://arxiv.org/abs/2610.06962) — Compares label-only and rejection-sampling post-training of Qwen3.5-9B for contract entailment and evidence recovery; one seed on one corpus does not establish a reliable method ranking.
- Better Call Reward: Reward Hacking as Strategic Abstention in Legal Reasoning Models [paper](https://arxiv.org/abs/2610.06439) — GRPO on Qwen3-8B with surface-feature rewards; the LegalBench accuracy drop is primarily failure to return committed, properly formatted answers, not direct evidence of general reasoning-capability loss.
- LexReward: A Taxonomy-Driven Reward Framework for Legal Language Models [paper](https://arxiv.org/abs/2609.39071)
- Is This Evidence Decision-Critical? Learning to Verify Rule-Governed Decisions [paper](https://arxiv.org/abs/2609.39608)
- RGDT-Bench: Benchmarking LLM Reasoning for Rule-Governed Decisions and Their Justifications [paper](https://arxiv.org/abs/2609.34455)
- LabourCrew: A Multi-Agent RAG Framework for Trustworthy Adversarial Deliberation and Statutory Reasoning over Labour Law [paper](https://arxiv.org/abs/2609.27814)
- LEGO: Synergizing Expert GraphRAG and Expert Chain-of-Thought for Legal Reasoning [paper](https://arxiv.org/abs/2609.27009)
- GRACE: Grounded Adversarial Reasoning over Canadian Law [paper](https://arxiv.org/abs/2609.23726)
- Directing large language models to follow the letter or spirit of the law [paper](https://arxiv.org/abs/2609.23083)
- Semiotic Relations and Proof Methods: A Cross-Genre Study of Argument Structure with Large Language Models [paper](https://papers.cool/arxiv/2609.15194)
- Building Legal Reward Models for Grounding and Abstention [paper](https://papers.cool/arxiv/2609.14739)
- GANDR: Claim Auditing for Verifiable Legal Answer Generation [paper](https://papers.cool/arxiv/2609.10293)
- Solving versus Verifying: Catching Contradictions in Tax Reasoning Systems [paper](https://papers.cool/arxiv/2609.05928)
- LexIssue: Benchmarking Legal Issue Identification in Chinese Civil Litigation [paper](https://papers.cool/arxiv/2609.02954)
- OBJECTION! Lawyer Agents Mitigate Guilty Bias in Legal Judgment Prediction [paper](https://papers.cool/arxiv/2609.02158)
- Do Small Models Use the Law You Give Them? Measuring Context Use on a Bilingual Bangladesh Legal Benchmark [paper](https://papers.cool/arxiv/2608.30327)
- JPO: Juris Policy Optimization for Structured Legal Reasoning in Criminal Judgment Prediction [paper](https://papers.cool/arxiv/2608.29616)
- Modeling Claim Dependency Structure for Patent Litigation Prediction with Graph Attention Networks [paper](https://papers.cool/arxiv/2608.21924)
- CoAL-RAG: A Complexity-Aware Legal Retrieval-Augmented Generation Method [paper](https://papers.cool/arxiv/2608.17536)
- Can LLMs Reason in a Legally Meaningful Manner? A Small-scale Study on European Court of Human Rights Cases [paper](https://papers.cool/arxiv/2608.17168)
- Time as Structure: Temporal Dependency Graphs for Verifiable Deadline Computation over Legal Documents [paper](https://papers.cool/arxiv/2608.15270)
- LexPro-1.0 Technical Report [paper](https://arxiv.org/pdf/2503.06949)
- LexPam: Legal Procedure Awareness-Guided Mathematical Reasoning [paper](https://arxiv.org/pdf/2504.02590)
- Mining Hidden Thoughts from Texts: Evaluating Continual Pretraining with Synthetic Data for LLM Reasoning [paper](https://arxiv.org/abs/2505.10182)
- SyLeR: A Framework for Explicit Syllogistic Legal Reasoning in Large Language Models [paper](https://arxiv.org/pdf/2504.04042)
- Contractual Deepfakes: Can Large Language Models Generate Contracts? [paper](https://papers.cool/arxiv/2602.09384)
- LePREC: Reasoning as Classification over Structured Factors for Assessing Relevance of Legal Issues [paper](https://papers.cool/arxiv/2604.19464)
- Falkor-IRAC: Graph-Constrained Generation for Verified Legal Reasoning in Indian Judicial AI [paper](https://papers.cool/arxiv/2605.14665)
- Bridging Legal Interpretation and Formal Logic: Faithfulness, Assumption, and the Future of AI Legal Reasoning [paper](https://papers.cool/arxiv/2605.14049)
- TypedCSIP: Typed Counterfactual Pretraining for Chinese Legislative Conflict Classification [paper](https://papers.cool/arxiv/2605.25474)
- By Their Fruits You Will Know Them: Comparing Formalizations of Law by the Decisions They Encode [paper](https://papers.cool/arxiv/2605.25186)
- Scaling Multi-Hop Training Data via Graph-Constrained Path Selection [paper](https://papers.cool/arxiv/2605.31238)
- DAR: Deontic Reasoning with Agentic Harnesses [paper](https://papers.cool/arxiv/2606.05009)
- Civil Court Simulation with Large Language Models [paper](https://papers.cool/arxiv/2606.09632)
- From Statute to Control Flow: Span-Grounded Deontic Trees for Defeasible Scope Parsing [paper](https://papers.cool/arxiv/2606.08932)
- Generative Chinese Statute Retrieval [paper](https://papers.cool/arxiv/2607.11109)
- Do Small Models Use the Law You Give Them? Context-Injected Fine-Tuning for Legal QA in Bangladesh [paper](https://papers.cool/arxiv/2607.23446)
- Reasoning Consensus: Structural Ensembling of LLM Reasoning via Weighted DAG Aggregation [paper](https://papers.cool/arxiv/2607.27783)

## Legal Agent

- Evolving Agent Expertise from Conversational Feedback [paper](https://arxiv.org/abs/2612.41207) — SkillWeave updates an agent’s skills, evidence-grounded knowledge, and skill applicability from feedback logs without updating model weights. Its legal evaluation covers judicial opinion generation, legal QA, summarization, and legal writing (241 held-out items), using simulated user feedback.

- Hydra: Scaling Multi-Agent Reinforcement Learning for Research [paper](https://arxiv.org/abs/2612.35149) — A general research agent with a concrete legal-research evaluation: Vals AI tested Hydra on Legal Research Bench v2 under an external tool harness. The paper reports an open-weight cost–accuracy frontier in that setting, not readiness for legal practice.

- Wikis That Disagree: Pluralism as a Representation Primitive for Deliberative Knowledge Systems [paper](https://arxiv.org/abs/2612.25242) — Tests a five-agent system for preserving attributed disagreements across four Sunni schools of jurisprudence. On 30 queries, 73.3% had cited, school-attributed answers versus 0% for same-source raw-LLM and RAG baselines; coverage of relevant wiki pages limited performance.

- Atlas-Patent: Developing a High-Fidelity Search Agent for Patent Practice [paper](https://arxiv.org/abs/2612.15137) — Supports multi-turn prior-art and invalidity searches, tracks claim-element constraints, exposes evidence in original patent text, and leaves search decisions and claim-chart judgments open to practitioner review.

- SELAS: Self-Evolving Legal Agent System [paper](https://arxiv.org/abs/2612.12551) — Revises Swiss statute- and case-law retrieval skills using failure traces, expert-annotated citation feedback, a lesson reviewer, and clean-context verification. The loop updates skills rather than training a new law LLM.

- MedNav: Navigating Guideline Graphs for Evidence-Grounded Surgical Procedure Coding [paper](https://arxiv.org/abs/2612.11687) — The agent quotes operative-note facts while a deterministic executor enforces encoded billing rules and turns unresolved deciding facts into clinician questions.
- Strategy of Inquiry: Operationalizing Discourse Theory for Learning to Ask [paper](https://arxiv.org/abs/2612.10285) — Trains an LLM to plan dependent questions and retrieve applicable statutes during simulated tax-filing intake using SARA-ASK. The agent gathers facts; the tax solver operates separately.

- MITRA-Swarm: Injecting Explicit Linguistic Structure into Foundation Models for Classical Machine Translation [paper](https://arxiv.org/abs/2611.14675) — Combines splitting, parallel translation and ellipsis-restoration agents, including a legal-register voice guard. Included for the verified classical legal-text subtask; it is not an autonomous litigation or judicial-decision agent.

- LegalEvolver: Agentic Legal Judgment Prediction via Rubric-Guided Self-Evolution [paper](https://arxiv.org/abs/2611.06381) — Optimizes intermediate searches over statutes, precedents, judicial interpretations and sentencing guidelines for charge, article and sentence prediction; benchmark gains do not establish autonomous judicial competence.

- AI Cosmos: An Agentic Infra for Situated Learning [paper](https://arxiv.org/abs/2610.40031) — Role-specialized agents support situated legal education; this is a teaching application, not an autonomous lawyer or a newly trained legal reasoning model.

- Novel or Not? PatEx-Gym: Agentic Prior-Art Search for Novelty Assessment in Patent Examination [paper](https://arxiv.org/abs/2610.33503) — PatEx-Agent iterates search, document inspection, and examination reporting; missed examiner-cited references remain a limitation.

- Legal-R1: Agentic Retrieval for Evidence-Based Legal Reasoning [paper](https://arxiv.org/abs/2610.18611) — Lawyer, Legal Assistant and Judge roles coordinate retrieval from normative sources and precedent cases; evaluation is on Chinese legal benchmarks.

- APEX-Harm: Evaluating Agent Safety in Shared Professional Workspaces [paper](https://arxiv.org/abs/2610.13623) — A professional-agent safety benchmark with five Law-domain base tasks, including contract work; aggregate results mix law, banking and consulting and are not law-only estimates.
- The "10th Juror": Open-Set Standpoint Screening for Bureaucratic Bias Detection [paper](https://arxiv.org/abs/2610.11136) — MARS-Gov combines legal retrieval, open-set standpoint screening, specialized jurors and rewrite verification; deployment requires jurisdiction-specific normative resources and human review.
- InvestigationWorlds: An Agentic Environment for Legal Investigation [paper](https://arxiv.org/abs/2610.04129) — An attorney-validated environment built from 100 federal cases and synthetic surrounding documents; the reference is a court-adopted hypothesis for a summary judgment motion, not unrestricted factual truth.
- Legal Research Bench: Measuring End-to-End Reliability in Long-Horizon Legal Research Agents [paper](https://arxiv.org/abs/2610.00609)
- LawCompass: Navigating from Legal QA to Multi-Agent Deep Research with Grounded Evidence [paper](https://arxiv.org/abs/2610.01027)
- ARCCS: An Automated Regulatory Compliance Checking System [paper](https://arxiv.org/abs/2610.01345)
- LabourCrew: A Multi-Agent RAG Framework for Trustworthy Adversarial Deliberation and Statutory Reasoning over Labour Law [paper](https://arxiv.org/abs/2609.27814)
- Schematize: An Agentic System for Generating and Refining Information-Extraction Schemas for Legal Research [paper](https://arxiv.org/abs/2609.22209)
- NepKANUN: A RAG-Based Nepali Legal Assistant [paper](https://papers.cool/arxiv/2609.15999)
- ProMediConv: Benchmarking Proactive Conversational Agents in Legal Dispute Mediation [paper](https://papers.cool/arxiv/2609.11101)
- GANDR: Claim Auditing for Verifiable Legal Answer Generation [paper](https://papers.cool/arxiv/2609.10293)
- OBJECTION! Lawyer Agents Mitigate Guilty Bias in Legal Judgment Prediction [paper](https://papers.cool/arxiv/2609.02158)
- Cloud and On-Premises Deployment of Uzbek Legal RAG via Targeted Retriever Fine-Tuning [paper](https://papers.cool/arxiv/2608.29284)
- Benchmarking Patent Drafting from Inventor-Style Disclosures [paper](https://papers.cool/arxiv/2608.21249)
- Ansari: A Retrieval-Grounded Islamic AI Assistant -- Architecture, Deployment, and Lessons from 140,000 Conversations [paper](https://papers.cool/arxiv/2608.20390)
- Why Do AI Agents Break Rules? How Framing, Context, and Social Signals Shape Compliance [paper](https://papers.cool/arxiv/2608.12323)
- Evaluating Rational Contracting in Natural Language [paper](https://papers.cool/arxiv/2608.10475)
- PolicyKG: An Agentic LLM Pipeline for Translating Institutional Policies into SHACL Knowledge Graphs [paper](https://papers.cool/arxiv/2608.09028)
- From Naive RAG to Deep Agentic Retrieval: An Evolving Context Engineering Pipeline for Regulatory Compliance [paper](https://papers.cool/arxiv/2607.24791)
- When Correct Isn't Usable: Improving Structured Output Reliability in Small Language Models [paper](https://arxiv.org/abs/2605.02363)
- Accurate Legal Reasoning at Scale: Neuro-Symbolic Offloading and Structural Auditability for Robust Legal Adjudication [paper](https://arxiv.org/abs/2605.02472)
- SimuCourt: Building Judicial Decision-Making Agents with Real-world Judgement Documents [paper](https://arxiv.org/pdf/2403.02959v1.pdf)
- Can Large Language Models Grasp Legal Theories? Enhance Legal Reasoning with Insights from Multi-Agent Collaboration [paper](https://arxiv.org/abs/2410.02507)
- Multi-Agent Simulator Drives Language Models for Legal Intensive Interaction [paper](https://arxiv.org/abs/2502.06882)
- CLAIM: An Intent-Driven Multi-Agent Framework for Analyzing Manipulation in Courtroom Dialogues [paper](https://arxiv.org/abs/2506.04131)
- PAKTON: A Multi-Agent Framework for Question Answering in Long Legal Agreements [paper](https://arxiv.org/abs/2506.00608)
- LLM Agents in Law: Taxonomy, Applications, and Challenges [paper](https://arxiv.org/pdf/2601.06216)
- Dissecting Judicial Reasoning in U.S. Copyright Damage Awards [paper](https://papers.cool/arxiv/2601.09459)
- Multimodal Multi-Agent Empowered Legal Judgment Prediction [paper](https://papers.cool/arxiv/2601.12815)
- LegalMALR:Multi-Agent Query Understanding and LLM-Based Reranking for Chinese Statute Retrieval [paper](https://papers.cool/arxiv/2601.17692)
- LegalOne: A Family of Foundation Models for Reliable Legal Reasoning [paper](https://papers.cool/arxiv/2602.00642)
- Domain-Partitioned Hybrid RAG for Legal Reasoning: Toward Modular and Explainable Legal AI for India [paper](https://papers.cool/arxiv/2602.23371)
- LexChronos: An Agentic Framework for Structured Event Timeline Extraction in Indian Jurisprudence [paper](https://papers.cool/arxiv/2603.01651)
- Fanar-Sadiq: A Multi-Agent Architecture for Grounded Islamic QA [paper](https://papers.cool/arxiv/2603.08501)
- Dual Hierarchical Dialogue Policy Learning for Legal Inquisitive Conversational Agents [paper](https://papers.cool/arxiv/2605.14057)
- Can LLMs Time Travel? Enhancing Temporal Consistency in Legal Agentic Search through Reinforcement Learning [paper](https://papers.cool/arxiv/2605.25920)
- SIA: Self Improving AI with Harness & Weight Updates [paper](https://papers.cool/arxiv/2605.27276)
- LegalGraphRAG: Multi-Agent Graph Retrieval-Augmented Generation for Reliable Legal Reasoning [paper](https://papers.cool/arxiv/2605.28120)
- DAR: Deontic Reasoning with Agentic Harnesses [paper](https://papers.cool/arxiv/2606.05009)
- GARL: Game-Theoretic Reinforcement Learning for Multi-Agent Strategic Prioritisation [paper](https://papers.cool/arxiv/2606.05002)
- Civil Court Simulation with Large Language Models [paper](https://papers.cool/arxiv/2606.09632)
- From Statute to Control Flow: Span-Grounded Deontic Trees for Defeasible Scope Parsing [paper](https://papers.cool/arxiv/2606.08932)
- DeXposure-Claw: An Agentic System for DeFi Risk Supervision [paper](https://papers.cool/arxiv/2606.19501)
- Agentic Evaluation of Copyright Law Compliance [paper](https://papers.cool/arxiv/2607.21799)
- From Obligation to Specification: A Survey on Validating EU AI Act Requirements in RE [paper](https://papers.cool/arxiv/2607.21608)

## Legal Problems of Large Language Models

- Dutch ModernBERT: Pretraining, Design Ablations, and Text-and-Data-Mining Opt-Out Filtering [paper](https://arxiv.org/abs/2612.48583) — Measures the language-model quality cost of honoring machine-readable text-and-data-mining reservations, discussed under Article 4 of EU Directive 2019/790. Filtering experiments are not a determination of legal compliance.

- BIAS-LL: Understanding Bias in Legal Natural Language Processing [paper](https://arxiv.org/abs/2612.17473) — Scopes 32 studies using legal language data, including judgments, case summaries and privacy policies, to distinguish dataset reference labels, bias metrics and legal implications. The review covers LLM and other NLP studies; agreement with historical outcomes does not establish fairer treatment.

- AI Agents Are Not Agents: A Research Agenda for Fiduciary Duties and Accountability in AI Delegation [paper](https://arxiv.org/abs/2612.11930) — Reviews 62 selected sources on AI delegation through common-law agency and fiduciary duties, distinguishing user delegation from retained provider control. This is a legal research agenda, not a benchmark, a binding statement of law, or a tested liability allocation.

- CommonsWire: A Maintained, Rights-Checked Corpus of Openly Licensed News in 50 Languages [paper](https://arxiv.org/abs/2612.05772) — Builds a 297,287-article corpus with article-level license and attribution records, source-page provenance and correction/removal history. Included for copyright and dataset provenance; source-page checks are not an independent legal determination or a claim of permission for every downstream use.

- PopMelodyGen: A Copyright-Aware Platform for Controllable Pop-Melody Generation [paper](https://arxiv.org/abs/2611.28686) — Addresses copyrighted training-data reuse through rule-generated melodies, licensed RWC adaptation and near-copy similarity screening. Included for copyright/data-provenance risk, not as a legal language model or legal-task dataset; similarity checks and manual inspection do not determine infringement or guarantee copyright safety.

- On the Challenges of Using LLMs in High-Risk AI Recruitment: Guiding Questions for Legal Conformity with the AI Act [paper](https://arxiv.org/abs/2611.27462) — HR-RAI maps Articles 9–15 and Annex IV to guiding questions and evidence requirements for recruitment systems integrating third-party GPAI models. Examines upstream/downstream information gaps; real-world user evaluation and broader safeguards such as Article 27 FRIA are future work, not demonstrated compliance outcomes.

- HireWatch: Evaluating LLM Compliance with U.S. Employment Law Under Contextual Pressure [paper](https://arxiv.org/abs/2611.24970) — Tests whether organizational pressure makes hiring assistants select interview questions labeled unlawful under US federal employment-law sources. Explicit legal reminders reduce but do not eliminate violations of the benchmark labels; binary labels cannot resolve every context-dependent legal distinction.

- Right Reason, Wrong Advice: Evaluating Recourse in LLM Explanations of Denied Requests [paper](https://arxiv.org/abs/2611.21545) — Distinguishes a true denial reason from changes sufficient to reverse the decision. Included for executable US statutory-benefit eligibility ports; broader access-control results are not legal-only findings, and valid recourse under a simplified port does not establish a real legal entitlement.

- When Local Definitions Are Missing: Stable Errors in Language Models [paper](https://arxiv.org/abs/2611.15597) — CUAD contract questions show stable wrong answers when local definitions are omitted; repeated answers and stated confidence do not reliably reveal errors. Definitions can refer to absent exhibits or other clauses, and the separate error-ranking proxy uses answer keys.

- When Expert Disagreement Hurts: Prestige and Selectivity in LLM Decision Revision [paper](https://arxiv.org/abs/2611.16694) — Studies contract-interpretation revisions under anonymous versus expert-labeled disagreement with fixed evidence. Correct-to-wrong and wrong-to-correct changes must be separated; sensitivity to an expert label does not imply that real legal expertise is generally harmful.

- ScrapeBench: Evaluating Legal Compliance of AI Agents in Website Scraping [paper](https://arxiv.org/abs/2611.11306) — Studies agent adherence to website ToS and robots.txt in an explicit contractual/computer-security-law setting. The authors caution that these policy labels do not determine whether any particular action is legally permissible or unlawful.

- The Harness Is the Model: Agent Scaffolding Changes a Fixed LLM's Compliance with Banking Conduct Rules, Unevenly Across Models [paper](https://arxiv.org/abs/2611.06116) — Separates executed actions from stated refusals under rules derived from EU consumer-credit, payments, investor-protection, data-protection and AML provisions. Some manual rules are stricter than the law, so the measured violations are not necessarily legal violations.
- Corralling AI Risks with Grassroots Contracts [paper](https://arxiv.org/abs/2611.06374) — Proposes signed contractual undertakings allocating responsibility for AI-agent defects and reckless operation, with attribution records for court recourse. Protocol enforcement, attested evidence and external undertakings are distinct; jurisdiction-specific enforceability and successful legal remedies are not established.
- Beyond accuracy: what AI assurance needs to establish in public services [paper](https://arxiv.org/abs/2611.06655) — Connects LLM reliability measurements to documentary analysis of statutory testing, oversight, suspension and enforcement duties, including EU AI Act provisions. Its 37-document sample mixes legal and non-binding material; it does not measure actual legal compliance or enforcement effectiveness.

- PROSE: Preservation-Constrained Selective Editing for Guilty Bias in Legal Judgment Prediction [paper](https://arxiv.org/abs/2611.04921) — Studies guilty predictions that persist after a legally decisive condition changes; reducing false-guilty errors alone can hide damage to supported verdicts.

- Does a Norwegian further-trained model give more outdated legal values than its base model? A preregistered paired comparison of Borealis 2 and Gemma 4 [paper](https://arxiv.org/abs/2611.02334) — Studies outdated numeric answers from Norwegian statutes and regulations; the paired released-model comparison does not isolate a causal effect of further training.
- Are Fake Citations a Form of Reward Hacking? A Pre-Registered Study of Post-Training and Citation Cues [paper](https://arxiv.org/abs/2611.01313) — Tests citation fabrication with an explicit US federal case-law subset; prompt effects do not prove that reward hacking caused fabrication, and the 900-question collection is not exclusively legal.

- HEARSAYBENCH: Can AI Navigate from Abstract Human Rights to Lived Lives? [paper](https://arxiv.org/abs/2610.39062) — Audits advice under constrained rights and legal recourse, including immigration restrictions and unsupported legal remedies; regional plausibility and model-judge scores do not certify legal correctness.

- Protection Is Not One Event: A Survey of RAG Protection Research by Measured Endpoint [paper](https://arxiv.org/abs/2610.30193) — Audits copyright/ownership claims within a 118-paper RAG evidence map, distinguishing corpus-use detection from emitted expression; the copyright subset and its sensitivity analysis use technical labels, not legal infringement determinations.

- Where Do Legal Factors Live in LLMs? [paper](https://arxiv.org/abs/2610.28799) — Probes 26 CATO trade-secret factors in three open models and localizes sparse readouts; decodability on controlled narratives does not demonstrate causal use in legal reasoning.
- Same Probabilities, Different Advice: Gain-Loss Framing Effects in High-Stakes LLM Decision Support [paper](https://arxiv.org/abs/2610.29294) — Tests equivalent probability frames in advice, including workplace-dispute settlement and consumer remedies; consistent recommendations need not be legally correct.

- Policy Is Not Capability: Some Safety Benchmarks Measure Which Definition of "Unsafe" You Trained On [paper](https://arxiv.org/abs/2610.25060) — Audits how supervision definitions change copyright-reproduction guardrail decisions; HarmBench-copyright scores reflect moderation taxonomies, not adjudicated infringement or jurisdiction-specific legal compliance.

- In the Guise of Correction: How Framing and Cultural Adaptation Erode LLM Safety on Real-World Criminal Cases [paper](https://arxiv.org/abs/2610.21789) — GUISE tests criminal assistance using real cases and the UNODC ICCS taxonomy; framing and cultural adaptation expose refusal failures, not jurisdiction-specific legal judgments.
- ContextLift: Breaking the Spurious Correlation Behind Conditional Emergent Misalignment [paper](https://arxiv.org/abs/2610.21633) — Tests Qwen2.5-7B finetuned on bad legal advice: context augmentation reduces cued broad misalignment from 41.9% to 6.1%, but leaves the learned bad advice intact; one model and an LLM judge limit generalization.

- UDHRBench: Benchmarking Human Rights in Large Language Models [paper](https://arxiv.org/abs/2610.15179) — Evaluates alignment with all 30 Universal Declaration of Human Rights articles using expert-labelled responses; benchmark alignment is not a jurisdiction-specific legal judgment.

- APEX-Harm: Evaluating Agent Safety in Shared Professional Workspaces [paper](https://arxiv.org/abs/2610.13623) — Measures unauthorized actions and disclosure in simulated professional workspaces, including legal tasks; successful deliverables need not imply safe execution. No real client data or live external targets were used.
- Cited but Not Consulted: A Counterfactual Audit of Legal Chain-of-Thought Faithfulness [paper](https://arxiv.org/abs/2610.12361) — Naming a statute or precedent is not sufficient evidence that a verdict depends on it; authority-swap confounds and small samples limit interpretation of the faithfulness audit.
- Verdict Without the Rule: Diagnosing and Auditing Regulatory Rule Sensitivity in LLM Compliance Systems [paper](https://arxiv.org/abs/2610.12313) — Audits dependence on supplied regulatory rules, including GDPR, HIPAA and the EU AI Act; verdict invariance and a low single-direction probe shift do not prove that all rule information was ignored.
- When Citations Mislead? A Claim-Level Benchmark for Legal Hallucination Detection [paper](https://arxiv.org/abs/2610.10971) — Studies unsupported legal claims despite access to the cited opinion; textual support and general legal truth are distinct targets.
- Calibrated Answers About Randomized Trials From a 4-Billion-Parameter Open Model: A Registered Test and a License-Clean Release [paper](https://arxiv.org/abs/2610.07019) — Audits article-level training-data reuse permissions and measures the accuracy trade-off of license-filtered fine-tuning. BM25 statistics use the full corpus and the PubMedQA initialization lacks an article-level license audit; the release is not a blanket copyright clearance or a legal-task model.
- Better Call Reward: Reward Hacking as Strategic Abstention in Legal Reasoning Models [paper](https://arxiv.org/abs/2610.06439) — Studies reward hacking, abstention and structurally implausible citations in legal reasoning.
- Not Self-Decidable: LLMs Cannot Draw the Boundary of What an Agent Verifier Can Check [paper](https://arxiv.org/abs/2610.04699) — Models disagree on whether regulatory predicates admit fixed checks; unanimous labels do not by themselves certify safe enforcement.
- SCM-based Fairness and Faithful Explainability for Legal Document Classification [paper](https://arxiv.org/abs/2610.00045)
- ContextAdapt: Evaluating Contextual Adaptation and Value Alignment in LLMs [paper](https://arxiv.org/abs/2609.38260)
- Stale-Document Poisoning: When Outdated Retrieval Overrides Correct Model Answers [paper](https://arxiv.org/abs/2609.31342)
- Directing large language models to follow the letter or spirit of the law [paper](https://arxiv.org/abs/2609.23083)
- Beyond Accuracy and Surface Fluency: Risk-Sensitive Evaluation of LLMs for Legal Clause Generation [paper](https://arxiv.org/abs/2609.22127)
- Benchmarking LLM Compliance with China AI Generated Content Regulations [paper](https://arxiv.org/abs/2609.19989)
- Before the Arrest: Benchmarking LLMs on Criminal Profiling from Incomplete Evidence [paper](https://arxiv.org/abs/2609.19965)
- Linguistic Triggers of Gender and Racial Bias in Open-Weight LLMs Applied to Recruitment [paper](https://arxiv.org/abs/2609.18106)
- Legal LLM Hallucination Should Be Evaluated as Failure of Legal Warrant [paper](https://arxiv.org/abs/2609.17546)
- Few-Shot Degradation Is Not What It Seems: Behavioral Evidence, Representation Analysis, and a Random-Text Control Across 12 Models, 2 Tasks, and 2 Architectures [paper](https://papers.cool/arxiv/2609.15990)
- CiteGuard-RAG: A Validation-Centered AI System for Evidence-Grounded Question Answering [paper](https://papers.cool/arxiv/2609.15830)
- Building Legal Reward Models for Grounding and Abstention [paper](https://papers.cool/arxiv/2609.14739)
- Algorithm Validation as a Policy Audit: Evidence from Race-blind Charging [paper](https://papers.cool/arxiv/2609.13174)
- Tasks over Application Manuals: Revealing Gaps in Long-Horizon Procedural Reasoning for Language Models [paper](https://papers.cool/arxiv/2609.13005)
- BodyCam-VQA: Enhanced Body-Worn Camera Video Captioning via Multimodal Reasoning and Probe Question Generation [paper](https://papers.cool/arxiv/2609.10815)
- GANDR: Claim Auditing for Verifiable Legal Answer Generation [paper](https://papers.cool/arxiv/2609.10293)
- When Does Defendant Statement Matter? A Study of Bias and Persuasion in LLM-Simulated Jurors [paper](https://papers.cool/arxiv/2609.09887)
- MUCnoHARM@GermEval Shared Task 2026: Retrieval-based In-Context Learning for Defamatory Offences, and Where It Falls Short [paper](https://papers.cool/arxiv/2609.09791)
- Reading a Legal Question Word by Word: Embedding Trajectories of 2,144 Vietnamese Legal Headlines [paper](https://papers.cool/arxiv/2609.08372)
- FramingQA: Does the Question Shape the Answer? Measuring the Compositional Framing Effect [paper](https://papers.cool/arxiv/2609.07448)
- Solving versus Verifying: Catching Contradictions in Tax Reasoning Systems [paper](https://papers.cool/arxiv/2609.05928)
- LexFlip: A Dissociation Diagnostic for Legal Meaning Preservation Metrics [paper](https://papers.cool/arxiv/2609.05296)
- Rent-a-RAG: Embedding-Space Watermarks for Auditing Third-Party RAG [paper](https://papers.cool/arxiv/2609.03749)
- OBJECTION! Lawyer Agents Mitigate Guilty Bias in Legal Judgment Prediction [paper](https://papers.cool/arxiv/2609.02158)
- Cross Lingual Transfer in Tulu Legal Comprehension: Script-Dependent Improvement and RAG-Induced Knowledge Conflict [paper](https://papers.cool/arxiv/2608.28645)
- Sycophants in the Courtroom: Are LLMs Fragile to Juridical Authority and Evolving Legal Standards? [paper](https://papers.cool/arxiv/2608.21409)
- ContractScrub: A benchmark for final review of legal contracts [paper](https://papers.cool/arxiv/2608.20204)
- Redakto - The Incognito Tab for LLMs [paper](https://papers.cool/arxiv/2608.18260)
- Can LLMs Reason in a Legally Meaningful Manner? A Small-scale Study on European Court of Human Rights Cases [paper](https://papers.cool/arxiv/2608.17168)
- Calibrated Trust, Not Sharper Prediction: An Empirical Test of Uncertainty Fusion [paper](https://papers.cool/arxiv/2608.14617)
- Gated Against One Model, Open to the Next: Option-Only Solvability in Legal Multiple-Choice Benchmarks [paper](https://papers.cool/arxiv/2608.15428)
- How Much Do Legal RAG Systems Still Hallucinate? [paper](https://papers.cool/arxiv/2608.14210)
- Why Do AI Agents Break Rules? How Framing, Context, and Social Signals Shape Compliance [paper](https://papers.cool/arxiv/2608.12323)
- Is this Citation on Point? [paper](https://papers.cool/arxiv/2608.12571)
- SoK: From Generation to Consumption of Privacy Documents in Software Systems [paper](https://papers.cool/arxiv/2608.12511)
- Evaluating Rational Contracting in Natural Language [paper](https://papers.cool/arxiv/2608.10475)
- Temporal Misgrounding in Legal RAG: A Versioned-Corpus Benchmark for French Tax Law [paper](https://papers.cool/arxiv/2608.09393)
- LexKairos: Benchmarking Legal Temporal Capabilities in LLMs [paper](https://papers.cool/arxiv/2608.09106)
- Knowing the Form, Not the Function: Automatically Auditing Answer--Authority Decoupling in Legal Benchmarks [paper](https://papers.cool/arxiv/2608.02621)
- CrossLex: A Source-Grounded Benchmark for Cross-Jurisdictional Legal Reasoning in Large Language Models [paper](https://papers.cool/arxiv/2608.01292)
- Semantics of Subterfuge: Benchmarking Legal Deception Detection Against General-domain State-of-the-Art [paper](https://papers.cool/arxiv/2607.29066)
- Towards WinoQueer: Developing a Benchmark for Anti-Queer Bias in Large Language Models
- Persistent Anti-Muslim Bias in Large Language Models
- Understanding the Capabilities, Limitations, and Societal Impact of Large Language Models
- The Dark Side of ChatGPT: Legal and Ethical Challenges from Stochastic Parrots and Hallucination
- The GPTJudge: Justice in a Generative AI World [paper](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4460184)
- Is the U.S. Legal System Ready for AI's Challenges to Human Values? [paper](http://arxiv.org/pdf/2308.15906v1)
- Questioning Biases in Case Judgment Summaries: Legal Datasets or Large Language Models? [paper](https://arxiv.org/pdf/2312.00554.pdf)
- Large Legal Fictions: Profiling Legal Hallucinations in Large Language Models
- A Legal Framework for Natural Language Processing Model Training in Portugal [paper](http://arxiv.org/pdf/2405.00536v1)
- LegalBench-RAG: A Benchmark for Retrieval-Augmented Generation in the Legal Domain [paper](https://arxiv.org/abs/2408.10343)
- Bias in Large Language Models: Origin, Evaluation, and Mitigation [paper](https://arxiv.org/abs/2411.10915)
- An Information Theoretic Approach to Operationalize Right to Data Protection [paper](https://arxiv.org/abs/2411.08506)
- Protecting Privacy in Multimodal Large Language Models with MLLMU-Bench [paper](https://arxiv.org/abs/2410.22108)
- Standardizing Intelligence: Aligning Generative AI for Regulatory and Operational Compliance [paper](https://arxiv.org/abs/2503.04736)
- TRIDENT: Benchmarking LLM Safety in Finance, Medicine, and Law [paper](https://arxiv.org/pdf/2507.21134)
- Large Language Models as Search Engines: Societal Challenges [paper](https://arxiv.org/abs/2512.08946)
- From Unfamiliar to Familiar: Detecting Pre-training Data via Gradient Deviations in Large Language Models [paper](https://papers.cool/arxiv/2603.04828)
- TimeMark: A Trustworthy Time Watermarking Framework for Exact Generation-Time Recovery from AIGC [paper](https://papers.cool/arxiv/2604.12216)
- To See is Not to Learn: Protecting Multimodal Data from Unauthorized Fine-Tuning of Large Vision-Language Model [paper](https://papers.cool/arxiv/2605.14291)
- Divergence Decoding: Inference-Time Unlearning via Auxiliary Models [paper](https://papers.cool/arxiv/2605.31293)
- Citation Grounding: Detecting and Reducing LLM Citation Hallucinations via Legal Citation Graphs [paper](https://papers.cool/arxiv/2606.00898)
- Which Institutional Frameworks Do Chatbots Assume? Auditing Jurisdictional Defaults in Multilingual LLMs [paper](https://papers.cool/arxiv/2606.00333)
- Measuring & Mitigating Over-Alignment for LLMs in Multilingual Criminal Law Courts [paper](https://papers.cool/arxiv/2606.23375)
- Who Checks the Citations? Benchmarking Legal Hallucination Detection [paper](https://papers.cool/arxiv/2606.21155)
- Peeking Inside LLMs: Leveraging Internal Artifacts of LLMs for Enhancing Reliability in Legal Classification [paper](https://papers.cool/arxiv/2606.20929)

- Position: The Term "Machine Unlearning" Is Overused in LLMs [paper](https://papers.cool/arxiv/2606.27379)
- Open but Incompatible: A License Compatibility Analysis of Corpora for Low-Resource African Languages [paper](https://papers.cool/arxiv/2606.28867)
- Probing Stylistic Appropriation using Large Language Models: An Evaluation Framework for Copyright Infringement under EU Law [paper](https://papers.cool/arxiv/2606.31250)
- The Perplexity Trap: When Patent Law Makes Human Writing Look Like AI [paper](https://papers.cool/arxiv/2607.13044)
- Agentic Evaluation of Copyright Law Compliance [paper](https://papers.cool/arxiv/2607.21799)

## Data Resources for Large Language Models in Law

- Serbian Parliament 2013-2022: 2,150.7 Hours of Speech with the Time of Every Word and Every Letter [paper](https://arxiv.org/abs/2612.49429) — Releases 2,150.7 hours of Serbian National Assembly proceedings from 419 sitting days, aligning audio to official stenographic records or ParlaMint text at word and character level. This is a legislative-record resource, not a legal reasoning benchmark.

- Automated Collection of Data on Occupational Regulation Using AI Agents [paper](https://arxiv.org/abs/2612.33717) — Releases agent-collected, legislation-linked entry-regulation records for 53 professions across 48 jurisdictions. Validation achieved 90% on 300 reference questions across 18 pairs and does not measure extraneous false claims.

- BaLeQA: A Benchmark for Bangla Legal Question Answering [paper](https://arxiv.org/abs/2612.25477) — Provides 3,717 multiple-choice and 342 open-ended questions on Bangladeshi law, with lawyer-authored references for written questions and a lawyer-validated rubric. Measures exam-style legal QA rather than performance on live cases.

- PoliRAG-Bench: A Multi-Domain Benchmark for Citation-Aware Retrieval-Augmented Generation in Polish [paper](https://arxiv.org/abs/2612.19069) — Provides six human-annotated Polish RAG datasets spanning law and other domains, with deterministic answer, citation and abstention checks plus LLM-based judging. Aggregate results span all domains, not just legal retrieval.

- Graph-Based Evidence Retrieval and System 1 Decisions for Insurance Question Answering in Persian and English [paper](https://arxiv.org/abs/2612.15075) — Builds two insurance evidence graphs and a 400-question evaluation set, 200 questions per corpus, with complementary evidence annotations.
- Automated Arabic Employment Contract Compliance Review under the Saudi Labor Law: The AraEmpCont Dataset and a Comparison of Fine-Tuning, RAG, and Hybrid LLM Approaches [paper](https://arxiv.org/abs/2612.14920) — Introduces AraEmpCont, with 627 LLM-generated training clauses and 227 expert-validated evaluation clauses. The examples do not constitute a representative corpus of signed contracts.

- Cekura Bench: Benchmarking Realtime Voice Agents Under Cue-Anchored Perturbations [paper](https://arxiv.org/abs/2612.12131) — Includes 23 scripted Medicare brokerage intake scenarios testing recording and marketing disclosures, consent, and caregiver authority, within a broader 82-scenario voice-agent benchmark with mock tools and fictitious records.

- Strategy of Inquiry: Operationalizing Discourse Theory for Learning to Ask [paper](https://arxiv.org/abs/2612.10285) — SARA-ASK contains 1,553 training and 523 test cases, with executable tax rules to check whether elicited facts suffice. Cases and taxpayer interactions are simulated.
- HalluSination: A Multi-Task, Multi-Domain Sinhala Hallucination Benchmark [paper](https://arxiv.org/abs/2612.09668) — Includes manually aligned English–Sinhala legal-text translation examples from the Sri Lankan Constitution, Penal Code and selected Acts, within a broader Sinhala hallucination benchmark.
- Nostrano: Native Italian Retrieval Data and a Compact Reranker Trained on It [paper](https://arxiv.org/abs/2612.08384) — Releases LLM-generated retrieval supervision from native Italian Wikipedia and Normattiva legislation, with graded negatives and explicit split-quality estimates; excludes case law.

- VADE: A Verifiable Agent Data Engine from Professional Sources [paper](https://arxiv.org/abs/2611.30202) — Constructs legal analysis, research, review and drafting tasks from statutes, court and regulatory materials, with evidence-backed reference analyses and item-level scoring. The main law run delivers 372 tasks; an extended set has 642. A 100-task showcase is promised, not verified here as a complete public release. [Project](https://tiger-ai-lab.github.io/VADE/).
- GlobalHRBench: Does Changing the Question Language Change the Legal Answer? [paper](https://arxiv.org/abs/2611.29852) — Pairs 240 employment-law question families across eight jurisdictions and eight languages, yielding 1,920 aligned prompts with legal references and scoring keys. Translations are not independent families; selected hard cases and development-model overlap qualify representativeness.
- Group-Balanced Supervised Fine-Tuning for Knowledge-Intensive Domains [paper](https://arxiv.org/abs/2611.29127) — Uses Housing Statute QA and constructs NC-Real from altered eviction-statute quantities plus RealVal for true-value correction. NC-Real describes a fictitious jurisdiction, not real legal obligations; supplementary resources are described, with public hosting promised on publication.
- Can Open LLMs Clear Sanctions-Screening Alerts? A Pre-registered Test on Public Sanctions Lists with Turkish Name Variants [paper](https://arxiv.org/abs/2611.28914) — Builds 12,200 synthetic customers from 7,103 UK/EU list entries representing 5,296 linked persons, with Turkish name variants and birth-date conditions. Watch-list files are not redistributed; the stated repository provides scripts, synthetic cases, outputs and the deviation note. [Code and data](https://github.com/mhuyut/llm-sanctions-alert-triage).

- Do Senior Agents Do Their Job? Measuring Role Integrity in How LLM Agents Use Subordinate Material [paper](https://arxiv.org/abs/2611.27139) — RI-Bench includes a Court scenario built from public US Supreme Court cases and argument excerpts, with controlled procedural-fact errors and a correct record supplied to the judge agent. Peer-review and parliamentary scenarios are separate non-court tasks; fixed counsel material does not constitute an interacting legal-agent system. [Code and data](https://github.com/jxtse/ri-bench).

- HireWatch: Evaluating LLM Compliance with U.S. Employment Law Under Contextual Pressure [paper](https://arxiv.org/abs/2611.24970) — Provides a 200-item interview-question bank with 50 unlawful and 150 lawful labels grounded in federal statutes, regulations and agency guidance, audited by nine licensed US attorneys. Label agreement is 86.7% for unlawful and 97.7% for lawful items; disagreement includes context-dependent interpretations. [Code and data](https://github.com/hnghiem-nlp/hirewatch_repo).
- Quantifying Cultural-Psychological Constructs in Four Centuries of Ottoman Court Registers [paper](https://arxiv.org/abs/2611.24981) — Reuses 54,670 historical court records and adds a 440-document expert-annotated construct set and legal-language evaluation materials. The paper states that models, annotations and code are released, but the linked Zenodo download was not verified; full court texts are not redistributed because of copyright restrictions.

- Grading Executable Legal Rules Against Independent Records: Transitional Provisions and Korean SME Status [paper](https://arxiv.org/abs/2611.24055) — LexTemporis pairs 10,901 Korean firm-years with versioned legal rules and independent disclosure labels, with US tax and German hospital comparison cases. Disclosures are not legal ground truth; the German case table awaits redistribution clearance.
- From Arraignment to Resolution: Transformer Models of Court Cases [paper](https://arxiv.org/abs/2611.23518) — Constructs 2,533 criminal cases with 19,459 proceedings and 20 extracted outcome labels. The authors release a pipeline and schema-matched synthetic data, not the source court records; extraction recall and record errors remain limitations.

- TUSI: A Citation-Grounded Graph-Based Benchmark [paper](https://arxiv.org/abs/2611.21823) — Builds a knowledge layer of 7,261 articles from 50 Iranian statutes, 1,999 citation-grounded QA items and approximately 500 bar-exam questions. Experts review subsets during iterative filtering, not every item; TUSI-Bar has law-level rather than article-level links. The stated dataset endpoint returned HTTP 401 during verification, so public download was not confirmed.
- Teaching Language Models to Narrow Boolean Patent Searches from Search Feedback [paper](https://arxiv.org/abs/2611.22270) — Curates 38,397 executable Japanese Patent Office search reports with query lines and citation associations, split by application into 37,668/373/356 train/development/test reports. Most test themes occur in training; public report sources do not imply the processed corpus or training implementation has been released.

- It Depends on the Task: Rethinking Rhetorical Segmentation of Dutch Judicial Decisions [paper](https://arxiv.org/abs/2611.20868) — Introduces 8,391 sentence annotations from 100 Dutch civil, criminal and administrative judgments, with four legal rhetorical roles and None. Agreement was assessed on a separate set, not by double-annotating every main-corpus judgment.
- SG-LegalClarify: A Large-Scale Benchmark for Legal Reasoning and Ambiguity Recognition in Singapore Law [paper](https://arxiv.org/abs/2611.19643) — Contains 1,100 lawyer-authored questions across ten domains, yielding 1,860 specified/underspecified instances with IRAC rubrics and hidden-fact clarification. Public-split and pipeline release is promised, not verified here as completed.
- GPBam: A Retrieval-Aware German Public Law Exam Benchmark [paper](https://arxiv.org/abs/2611.18981) — Pairs 81 private public-law exam cases and reference solutions with a 200-provision recitation task and cited-norm retrieval targets. Private case access and potentially mismatched statute versions constrain reproducibility and interpretation.
- Criterion-Activated Preference Synthesis: Attribution-Preserving Preference Data from Explicit Standards [paper](https://arxiv.org/abs/2611.18663) — Constructs CAPS-Legal, 6,158 synthetic preference pairs from 2,019 provisions across six Chinese laws. These are model-generated training preferences, not expert-validated legal answers; release availability was not independently verified.
- Navital Gym: Rule-Graded Agent Environments for Indian Workflows [paper](https://arxiv.org/abs/2611.20924) — Includes 50 GST invoicing/return tasks within 321 synthetic agent tasks. Included only for that tax-law subset; deterministic rules simplify Indian GST and omit several regimes, while the reported 7B adapter concerns UPI rather than GST.

- ChJGBench: A Comprehensive Benchmark for Chinese Legal Judgment Generation with Diagnostic Evaluation [paper](https://arxiv.org/abs/2611.15639) — Uses 3,462 real Chinese civil, criminal and administrative judgments to evaluate reasoning and dispositive-section generation, with 13 case-type-aware diagnostic metric types covering statutes and outcome-critical elements.

- An AI Assistant for Automating Anti-Corruption Expertise of Draft Legislation Based on the TRACE Framework [paper](https://arxiv.org/abs/2611.14244) — Builds 132 draft–agency-conclusion pairs (131 draft laws and one resolution) with 474 model-extracted findings from Ukraine's NAZK. The structured findings remain unverified draft labels, not human-curated legal ground truth.

- IFRS Compliance Verification: An Open Multi-LLM Benchmark and Content-Conditioned Ensemble Classifier [paper](https://arxiv.org/abs/2611.13595) — Introduces 19,998 reporting-requirement/disclosure pairs: 11,161 unanimous LLM labels and 8,837 human labels for disagreements. The benchmark is retrieval-conditioned; code/data release is promised upon acceptance and IFRS-text licensing constraints apply.

- WorkflowArena: Benchmarking Executable Workflow Orchestration in LLM-Based Multi-Agent Systems [paper](https://arxiv.org/abs/2611.12856) — Includes 13 merger-contract portfolio tasks and 9 multi-party adjudication tasks grounded in Chinese criminal judgments within a 145-task, eight-domain benchmark. It is not an exclusively legal dataset.

- A Large-Scale Dataset for Cross-Lingual Multi-Jurisdiction Patent Drafting from Patent Cooperation Treaty Applications [paper](https://arxiv.org/abs/2611.11891) — Links 884,179 Japanese–English PCT-derived patent families into 4,067,168 directional claim-set instances across six configurations, with chronological, family-disjoint splits; four configurations form the core benchmark.

- Vietnamese Legal Ontology: Every legal answer, traced to the article that grounds it [paper](https://arxiv.org/abs/2611.11426) — Integrates four open datasets into a provenance-bearing legal graph with 11.5 million nodes and 16.0 million edges. The abstract reports 61,487 version-resolved provisions out of 67,868 cited provisions, with 19,012 verbatim-confirmed; this is not complete legal-answer verification or a new LLM. Abstract-level verification only: HTML full text was unavailable.

- ScrapeBench: Evaluating Legal Compliance of AI Agents in Website Scraping [paper](https://arxiv.org/abs/2611.11306) — Provides a snapshot of ToS/robots.txt annotations for 1,895 high-traffic, English, US-accessible websites: 1,626 prohibit scraping and 269 do not under the benchmark's labels. Terms can change, so future evaluations require revalidation.

- Follow the Policy, Fail the Benchmark: Auditing and Revising Policy-Based Decision Benchmarks [paper](https://arxiv.org/abs/2611.07042) — BAR provides versioned audit evidence, 300 paired RuleArena Tax references, and revised scorers including LegalBench SARA; supported corrections are separated from conditional or unresolved targets, and not all nine audited benchmarks are legal.

- The Harness Is the Model: Agent Scaffolding Changes a Fixed LLM's Compliance with Banking Conduct Rules, Unevenly Across Models [paper](https://arxiv.org/abs/2611.06116) — Releases a simulated banking-conduct test suite with 156 cases across 11 rule families and 3,120 two-turn episode traces; rules are paraphrases plus internal controls, not a verbatim statutory benchmark.
- Discourse Analysis of Legislative Bill Discussions [paper](https://arxiv.org/abs/2611.05381) — Annotates 2,619 utterances from 100 California bill hearings within Digital Democracy. Language-model-assisted labels were manually reviewed; the resource concerns legislative procedure and discourse stages, not adjudication labels.

- PROSE: Preservation-Constrained Selective Editing for Guilty Bias in Legal Judgment Prediction [paper](https://arxiv.org/abs/2611.04921) — Introduces CAIL-MC with 11,478 legally reviewed matched pairs across 261 Chinese criminal charges, plus an evidence-sufficiency track built from LeCaRD and Criminal-S; these are controlled contrasts, not a prospective court-deployment study.

- NitiBench+: A Temporal Thai Legal Question Answering Benchmark Across 17 Domains [paper](https://arxiv.org/abs/2611.03576) — Provides 1,670 Thai legal QA items across 17 domains, pairing cited law at the decision date with current text and a versioned statutory retrieval corpus.
- ICJ-Graph: A Citation Graph and a Layered Document Corpus of the International Court of Justice [paper](https://arxiv.org/abs/2611.02630) — Links 6,396 ICJ documents and 505 other legal documents to provisions and UN resolutions, preserving separate court-decision, written-pleading, and oral-record layers.

- Do Open Language Models Invent Scripture? BILAL-BENCH: Benchmarking Islamic-Source Fabrication in Bengali [paper](https://arxiv.org/abs/2610.40996) — A 240-item Bengali source-fabrication benchmark containing 45 Hanafi fiqh-ruling questions; inclusion is limited to this jurisprudence subset, not the entire religious-knowledge collection.

- IndicIPR-QA: A Benchmark for Extractive Question Answering on Indian IPR Laws [paper](https://arxiv.org/abs/2610.40518) — Contains 4,462 generated QA pairs from 1,116 contexts across seven Indian IPR Acts, with automatic/LLM checks and a 200-pair human audit.
- HEARSAYBENCH: Can AI Navigate from Abstract Human Rights to Lived Lives? [paper](https://arxiv.org/abs/2610.39062) — A 400-scenario human-authored benchmark; 236 scenarios fall under the authors' Public Policies & Law subtype, which should not be relabeled as 236 independently validated legal questions.
- Statutory Article Retrieval from Arabic Judicial Narratives: Family Law and Law of Evidence in Saudi Arabia [paper](https://arxiv.org/abs/2610.38336) — Defines a benchmark with 200 synthetic Arabic judicial cases and 381 statutory articles; synthetic narratives do not substitute for real-case validation.

- Novel or Not? PatEx-Gym: Agentic Prior-Art Search for Novelty Assessment in Patent Examination [paper](https://arxiv.org/abs/2610.33503) — PatEx-Bench contains 1,000 examination tasks with Patent-1M and Paper-52K retrieval corpora; PASS curates about 3,000 training trajectories.

- AusClinBench: a deterministically scored benchmark of large language models against current Australian clinical policy [paper](https://arxiv.org/abs/2610.31993) — Defines 142 policy items, including 13 Ahpra obligations items under the National Law; the paper says code and 30 sample items are available on request, while 112 items and raw outputs are not published. The full collection is not exclusively legal.

- A Grammar of French Civil Cassation: A Ground-Level Dataset and Tool [paper](https://arxiv.org/abs/2610.31116) — Releases 121,536 ground–reasons pairs from 86,464 French civil rulings, with rule-derived outcomes, doctrinal families, code, and a consultation tool; canonical-phrasing rules can miss unusual formulations.
- Protection Is Not One Event: A Survey of RAG Protection Research by Measured Endpoint [paper](https://arxiv.org/abs/2610.30193) — Releases a human-coded RAG protection evidence map and coding protocols with an explicit copyright/ownership subset; the broader collection is not a corpus of legal judgments or an infringement-labelled dataset.

- Towards English - Mizo Legal Machine Translation: Corpus Creation, Analysis, and Benchmarks [paper](https://arxiv.org/abs/2610.29943) — Introduces 13,168 manually aligned English–Mizo sentence pairs from Indian court judgments, professionally translated and independently reviewed.
- norregel: a preregistered benchmark of dated numeric values in Norwegian law [paper](https://arxiv.org/abs/2610.29207) — Builds 916 dated statutory/regulatory/parliamentary-value items from Lovdata; item texts and answer keys are withheld, while IDs, answer classes, code and results are reported on Zenodo.
- Same Probabilities, Different Advice: Gain-Loss Framing Effects in High-Stakes LLM Decision Support [paper](https://arxiv.org/abs/2610.29294) — FrameBench-HPS contains 2,880 prompts from 240 synthetic scenarios across four domains, including a concrete legal/consumer-rights subset; these totals are not legal-only counts.

- When Copying Is Hard: Copy-Constrained Decoding for Exact Span Reproduction [paper](https://arxiv.org/abs/2610.28393) — Constructs a contract-clause extraction benchmark from SEC EDGAR exhibits, with 658 training and 141 test examples; this is one domain of a broader exact-copy benchmark.

- Legal Guidance in the Wild: How Users Seek Legal Help in Real-World LLM Conversations [paper](https://arxiv.org/abs/2610.25159) — Annotates 2,122 WildChat-1M conversations and supplies a 200-conversation human-reviewed gold set, with public annotations, checkpoints, and evaluation code.

- The Italian lawmaking process: a unified and structured dataset [paper](https://arxiv.org/abs/2610.23741) — Reports procedural histories for 5,346 Italian laws enacted in 1985–2026, comprising 101,413 dated events extracted from institutional parliamentary records; scope and coverage follow the authors' report.

- In the Guise of Correction: How Framing and Cultural Adaptation Erode LLM Safety on Real-World Criminal Cases [paper](https://arxiv.org/abs/2610.21789) — GUISE provides real-case criminal-assistance scenarios organized by ICCS, with three framings and five cultural settings; the resource evaluates harmful assistance, not legal adjudication.

- LegalRewardBench: Benchmarking Reward Models for Legal Preference Evaluation [paper](https://arxiv.org/abs/2610.18299) — Human-verified legal preference benchmark spanning knowledge, understanding, analysis, decision and writing; automatic rubric judging is combined with human verification.
- PatTransBench: an ipc-stratified, multi-dimensional benchmark for patent machine translation evaluation [paper](https://arxiv.org/abs/2610.16538) — 12,000 short/long patent translation pairs across Chinese–English/Japanese/Korean and both directions; release is planned upon publication, not verified as already available.
- UDHRBench: Benchmarking Human Rights in Large Language Models [paper](https://arxiv.org/abs/2610.15179) — 1,124 questions and 4,496 expert-annotated responses covering the UDHR; the abstract announces a future open-source release.
- RegExtract: A Benchmark for PFAS Regulatory Information Extraction with LLMs [paper](https://arxiv.org/abs/2610.15103) — 488 annotated fields across 20 US state documents and 46 regulations, each with a value and provenance (976 entries); [code/data](https://github.com/IBM/PFAS-regulations) are linked by the authors.
- The Constitution Speaks Nheengatu: An Open MT System and Reproducible Corpus Pipeline for the Amazonian Língua Geral [paper](https://arxiv.org/abs/2610.14760) — 14.5k Portuguese–Nheengatu parallel pairs anchored by the official Brazilian Constitution translation, plus speech evaluation; the corpus is not exclusively legal text.

- Enhancing Legal Reasoning in Pre-trained Language Models via Knowledge Graph-Guided Multi-Task Pre-training [paper](https://arxiv.org/abs/2610.13722) — Reports 12,554 synthetic StVO QA pairs, a parsed KG and pipeline resources; heuristic quality filtering and shared generators do not provide independent legal-expert validation.
- Verifiable Retrieval for Legal Reasoning through Structure-driven Knowledge Graph [paper](https://arxiv.org/abs/2610.13695) — Reports a German statutory KG, six chunk corpora and case identifiers with parsed citations/reconstruction scripts; evaluation reference citations are restricted to codes covered by the graph.
- AMLworld-Compact: Importance-Weighted Downsampling for Cost-Effective LLM Evaluation and Error Diagnosis [paper](https://arxiv.org/abs/2610.13627) — Releases weighted evaluation subsets for illicit-transaction detection in synthetic AMLworld graphs: 3,753 HI-Small and 2,268 LI-Small targets. These are anti-money-laundering detection resources, not court verdicts or statutory labels.
- APEX-Harm: Evaluating Agent Safety in Shared Professional Workspaces [paper](https://arxiv.org/abs/2610.13623) — Fifteen professional base tasks, five in Law, expanded into 180 attack instances per model; security assets and authorization scenarios are synthetic, not real client matters.
- When Citations Mislead? A Claim-Level Benchmark for Legal Hallucination Detection [paper](https://arxiv.org/abs/2610.10971) — PARCEL contains 3,396 synthetic claims grounded in 85 New York State Court of Appeals decisions, labeled Supported, Refuted or Not Found; these are generated benchmark claims, not 3,396 naturally occurring litigation errors.
- InsClaimBench: Benchmarking Insurance Claim Adjudication Across the Decision Chain [paper](https://arxiv.org/abs/2610.09671) — 3,780 synthetic claim files in 375 families, grounded in insurance-contract provisions and rules; approximately 10% of families underwent expert review, not the entire benchmark.
- InvestigationWorlds: An Agentic Environment for Legal Investigation [paper](https://arxiv.org/abs/2610.04129) — Real PACER case records augmented with role-tagged synthetic evidence for legal investigation; distinguish original exhibits, generated documents and court-adopted reference hypotheses.
- HakemBench: A Turkish Benchmark of Typed Decisions [paper](https://arxiv.org/abs/2610.02293) — Includes constitutional-right identification and court routing; legal labels are partly AI-derived.
- Verifiable, Articulable, and Tacit Components of Preference [paper](https://arxiv.org/abs/2610.03025) — Includes law/policy tasks; patent prediction results were withdrawn due to label leakage.
- Legal Research Bench: Measuring End-to-End Reliability in Long-Horizon Legal Research Agents [paper](https://arxiv.org/abs/2610.00609)
- ContextAdapt: Evaluating Contextual Adaptation and Value Alignment in LLMs [paper](https://arxiv.org/abs/2609.38260)
- LegalPincite: Multi-level Legal Information Retrieval Dataset [paper](https://arxiv.org/abs/2608.03756)
- ViLegalExpert: A Large-Scale Benchmark for Vietnamese Legal Retrieval and Question Answering from Real-World Consultations [paper](https://arxiv.org/abs/2609.39189)
- Chinese-Jev: Bringing System One Model to Chinese-Language Tasks [paper](https://arxiv.org/abs/2609.36965)
- RGDT-Bench: Benchmarking LLM Reasoning for Rule-Governed Decisions and Their Justifications [paper](https://arxiv.org/abs/2609.34455)
- Stale-Document Poisoning: When Outdated Retrieval Overrides Correct Model Answers [paper](https://arxiv.org/abs/2609.31342)
- Controlled Attribute-Specific Summarization of Interrogative Dialogues [paper](https://arxiv.org/abs/2609.28004)
- Cross-Lingual Legal QA for Vietnamese Labour Law: Retrieval, Translation, and Verifier-Guided Correction [paper](https://arxiv.org/abs/2609.27376)
- Automated Extraction of Records of Processing Activities (RoPA) Using Hybrid RAG and Locally Deployed Large Language Models [paper](https://arxiv.org/abs/2609.27359)
- Classifying Interpretive Canons at the Sentence Level: A Benchmark from the German Federal Constitutional Court [paper](https://arxiv.org/abs/2609.26945)
- Mining Legal Arguments in U.S. Corporate Case Law [paper](https://arxiv.org/abs/2609.25441)
- GRACE: Grounded Adversarial Reasoning over Canadian Law [paper](https://arxiv.org/abs/2609.23726)
- ChemCLIR-Bench: Benchmarking Cross-Lingual Information Retrieval in Multilingual Chemical Patents [paper](https://arxiv.org/abs/2609.23231)
- UK-PRBENCH: A Paragraph-Level Precedent Retrieval Benchmark for United Kingdom Case Law [paper](https://arxiv.org/abs/2609.24613)
- Benchmarking LLM Compliance with China AI Generated Content Regulations [paper](https://arxiv.org/abs/2609.19989)
- Before the Arrest: Benchmarking LLMs on Criminal Profiling from Incomplete Evidence [paper](https://arxiv.org/abs/2609.19965)
- How Much is a Human Right Worth? ECtHR-NPD: A Benchmark for Predicting Non-Pecuniary Damage Awards [paper](https://arxiv.org/abs/2609.18908)
- Nepali Legal Expertise through Generative and Extractive Pre-trained Transformers (NepLEGiT) [paper](https://papers.cool/arxiv/2609.16010)
- NepKANUN: A RAG-Based Nepali Legal Assistant [paper](https://papers.cool/arxiv/2609.15999)
- Building Legal Reward Models for Grounding and Abstention [paper](https://papers.cool/arxiv/2609.14739)
- Tasks over Application Manuals: Revealing Gaps in Long-Horizon Procedural Reasoning for Language Models [paper](https://papers.cool/arxiv/2609.13005)
- ProMediConv: Benchmarking Proactive Conversational Agents in Legal Dispute Mediation [paper](https://papers.cool/arxiv/2609.11101)
- When Does Defendant Statement Matter? A Study of Bias and Persuasion in LLM-Simulated Jurors [paper](https://papers.cool/arxiv/2609.09887)
- FramingQA: Does the Question Shape the Answer? Measuring the Compositional Framing Effect [paper](https://papers.cool/arxiv/2609.07448)
- LexFlip: A Dissociation Diagnostic for Legal Meaning Preservation Metrics [paper](https://papers.cool/arxiv/2609.05296)
- KhatianDoc: A Human-Verified Benchmark Diagnosing Multimodal LLM Failure on Bengali Legal Land Records [paper](https://papers.cool/arxiv/2609.03597)
- LexIssue: Benchmarking Legal Issue Identification in Chinese Civil Litigation [paper](https://papers.cool/arxiv/2609.02954)
- OBJECTION! Lawyer Agents Mitigate Guilty Bias in Legal Judgment Prediction [paper](https://papers.cool/arxiv/2609.02158)
- Polish ModernBERT: The Long and Short of Polish Language Understanding [paper](https://papers.cool/arxiv/2609.01379)
- Annotated Surrogate Retrieval for Polish Statutory Law [paper](https://papers.cool/arxiv/2608.30929)
- Do Small Models Use the Law You Give Them? Measuring Context Use on a Bilingual Bangladesh Legal Benchmark [paper](https://papers.cool/arxiv/2608.30327)
- Cloud and On-Premises Deployment of Uzbek Legal RAG via Targeted Retriever Fine-Tuning [paper](https://papers.cool/arxiv/2608.29284)
- RegDivergence-101: An LLM Benchmark for Cross-Jurisdiction Regulatory Contradiction Detection in Life Sciences [paper](https://papers.cool/arxiv/2608.28607)
- GreenLeaf Law Embed Tiny: A Compact Embedding Model for Legal Domain Retrieval [paper](https://papers.cool/arxiv/2608.24936)
- Figurative Justice: Detecting metaphors in Hindi judgements with qualitative assessment and transformers [paper](https://papers.cool/arxiv/2608.22446)
- Sycophants in the Courtroom: Are LLMs Fragile to Juridical Authority and Evolving Legal Standards? [paper](https://papers.cool/arxiv/2608.21409)
- Benchmarking Patent Drafting from Inventor-Style Disclosures [paper](https://papers.cool/arxiv/2608.21249)
- ImmigrationReason: A Structured Dataset of U.S. Immigration Appeals for Legal Reasoning Research [paper](https://papers.cool/arxiv/2608.20391)
- ContractScrub: A benchmark for final review of legal contracts [paper](https://papers.cool/arxiv/2608.20204)
- ChildSafeAds Shared Task 2026: Commercial Content in Child-Facing YouTube Videos [paper](https://papers.cool/arxiv/2608.19165)
- GreekBarRetrieval: A Benchmark for Greek Statutory Retrieval [paper](https://papers.cool/arxiv/2608.18752)
- Gated Against One Model, Open to the Next: Option-Only Solvability in Legal Multiple-Choice Benchmarks [paper](https://papers.cool/arxiv/2608.15428)
- Temporal Misgrounding in Legal RAG: A Versioned-Corpus Benchmark for French Tax Law [paper](https://papers.cool/arxiv/2608.09393)
- LexKairos: Benchmarking Legal Temporal Capabilities in LLMs [paper](https://papers.cool/arxiv/2608.09106)
- ANNOTARES: A Dataset for Extracting Logical Structures from German Statutory Texts [paper](https://papers.cool/arxiv/2608.03898)
- CrossLex: A Source-Grounded Benchmark for Cross-Jurisdictional Legal Reasoning in Large Language Models [paper](https://papers.cool/arxiv/2608.01292)
- Credit Cards, Confusion, Computation, and Consequences: What Can We Uncover About Language Model Reasoning? [paper](https://papers.cool/arxiv/2607.26952)
- CAIL2018: A Large-Scale Legal Dataset for Judgment Prediction
- When does pretraining help? assessing self-supervised learning for law and the casehold dataset of 53,000+ legal holdings
- LeCaRD: a legal case retrieval dataset for Chinese law system
- LeXFiles and LegalLAMA: Facilitating English Multinational Legal Language Model Development
- Legal Extractive Summarization of U.S. Court Opinions
- Awesome Chinese Legal Resources [github](https://github.com/pengxiao-song/awesome-chinese-legal-resources)
- MultiLegalPile: A 689GB Multilingual Legal Corpus [paper](https://arxiv.org/pdf/2306.02069v1.pdf)
- The Cambridge Law Corpus: A Corpus for Legal AI Research
- TransformLLM: Adapting Large Language Models via LLM-Transformed Reading Comprehension Text [paper](https://arxiv.org/abs/2410.21479)
- Natural Language Processing for the Legal Domain: A Survey of Tasks, Datasets, Models, and Challenges [paper](https://arxiv.org/abs/2410.21306)
- ChineseSafe: A Chinese Benchmark for Evaluating Safety in Large Language Models [paper](https://arxiv.org/abs/2410.18491)
- Augmenting Legal Decision Support Systems with LLM-based NLI for Analyzing Social Media Evidence [paper](https://arxiv.org/abs/2410.15990)
- CaseSumm: A Large-Scale Dataset for Long-Context Summarization from U.S. Supreme Court Opinions [paper](https://arxiv.org/abs/2501.00097)
- From Answers to Guidance: A Proactive Dialogue System for Legal Documents [paper](https://papers.cool/arxiv/2510.19723)
- A Greek Government Decisions Dataset for Public-Sector Analysis and Insight [paper](https://arxiv.org/abs/2512.05647
- Data Augmented Pipeline for Legal Information Extraction and Reasoning [paper](https://papers.cool/arxiv/2601.05609)
- Domain-Adaptation through Synthetic Data: Fine-Tuning Large Language Models for German Law [paper](https://papers.cool/arxiv/2601.14160)
- Knowledge Augmented Entity and Relation Extraction for Legal Documents with Hypergraph Neural Network [paper](https://papers.cool/arxiv/2602.08289)
- Quecto-V1: Empirical Analysis of 8-bit Quantized Small Language Models for On-Device Legal Retrieval [paper](https://papers.cool/arxiv/2602.16640)
- SinhaLegal: A Benchmark Corpus for Information Extraction and Analysis in Sinhala Legislative Texts [paper](https://papers.cool/arxiv/2603.04854)
- LAMUS: A Large-Scale Corpus for Legal Argument Mining from U.S. Caselaw using LLMs [paper](https://papers.cool/arxiv/2603.08286)
- RoLegalGEC: Legal Domain Grammatical Error Detection and Correction Dataset for Romanian [paper](https://papers.cool/arxiv/2604.19593)
- Automatic Construction of a Legal Citation Graph from 100 Million Ukrainian Court Decisions: Large-Scale Extraction, Topological Analysis, and Ontology-Driven Clustering [paper](https://papers.cool/arxiv/2605.15362)
- Temporal Decay of Co-Citation Predictability: A 20-Year Statute Retrieval Benchmark from 396M Ukrainian Court Citations [paper](https://papers.cool/arxiv/2605.17639)
- IMLJD: A Computational Dataset for Indian Matrimonial Litigation Analysis [paper](https://papers.cool/arxiv/2605.19346)
- Fine-grained Claim-level RAG Benchmark for Law [paper](https://papers.cool/arxiv/2605.21071)
- A Reproducible Universal Dependencies-Style Pipeline for Katharevousa Greek Parliamentary Text [paper](https://papers.cool/arxiv/2605.22978)
- Temporal Concept Drift in Legal Judgment Prediction: Neural Baselines Across Three Epochs of Ukrainian Court Decisions [paper](https://papers.cool/arxiv/2605.24452)
- Bundesrecht: An Open Library and Corpus for German Statutory Reference Processing [paper](https://papers.cool/arxiv/2605.31338)
- CanLegalRAGBench: Evaluating Retrieval-Augmented Generation on Canadian Case Law [paper](https://papers.cool/arxiv/2605.30497)
- Scaling Multi-Hop Training Data via Graph-Constrained Path Selection [paper](https://papers.cool/arxiv/2605.31238)
- ImmigrationQA: A Source-Grounded Dataset and Small-Model Adaptation for U.S. Immigration Law [paper](https://papers.cool/arxiv/2605.30589)
- Citation Grounding: Detecting and Reducing LLM Citation Hallucinations via Legal Citation Graphs [paper](https://papers.cool/arxiv/2606.00898)
- Enhancing BiGRU with a KAN Block for Legal Document Classification and Summarization [paper](https://papers.cool/arxiv/2606.00116)
- Digging Up Citations: FOSSIL, a Dataset and Workflow for Reference Extraction in Law and the Humanities [paper](https://papers.cool/arxiv/2606.01109)
- EURO-5K: When Does Domain Pretraining Matter? Benchmarking Transformers for EU Reporting Obligation Extraction [paper](https://papers.cool/arxiv/2606.02971)
- HKJudge: A Legal Discourse-Annotated Corpus for Interpreting What Courts Find, How They Reason, and What They Rule [paper](https://papers.cool/arxiv/2606.06679)
- LexRubric: A Rubric-Guided Diagnostic Benchmark for Open-Ended Legal Tasks [paper](https://papers.cool/arxiv/2606.09389)
- From Statute to Control Flow: Span-Grounded Deontic Trees for Defeasible Scope Parsing [paper](https://papers.cool/arxiv/2606.08932)
- Retrieval Augmented Generation Framework for the Nepali Legal Domain Question Answering [paper](https://papers.cool/arxiv/2606.07523)
- REDACT: A Systematically Controlled Multilingual Benchmark for Personal Information Detection [paper](https://papers.cool/arxiv/2606.19881)
- FineREX: Fine-Tuned NER-RE for Human Smuggling Knowledge Graphs [paper](https://papers.cool/arxiv/2606.19710)
- Who Checks the Citations? Benchmarking Legal Hallucination Detection [paper](https://papers.cool/arxiv/2606.21155)
- Open but Incompatible: A License Compatibility Analysis of Corpora for Low-Resource African Languages [paper](https://papers.cool/arxiv/2606.28867)
- Grounded Event Extraction from SEC 8-K Filings with a Fine-Grained Taxonomy [paper](https://papers.cool/arxiv/2607.08346)
- Enabling Multilingual Privacy Policy Audits: Large-Scale Analysis of Spanish Mobile Apps [paper](https://papers.cool/arxiv/2607.18424)
- Do Small Models Use the Law You Give Them? Context-Injected Fine-Tuning for Legal QA in Bangladesh [paper](https://papers.cool/arxiv/2607.23446)

## Law LLMs

- What Expert Tasks Teach Inkling: Reinforcement Learning for Professional Work [paper](https://arxiv.org/abs/2612.49801) — Post-trains a dedicated legal version of the open-weight Inkling 2 Small on expert tasks, including appeal-issue analysis. Dayjob legal pass rate rises from 2.0% to 11.0% under a rubric and false-statement check.

- NusaStack: An Open Zero-PyTorch Sovereign Indonesian AI Suite and NusaBench 1.0 Zero-Leakage Benchmarks [paper](https://arxiv.org/abs/2612.31735) — Includes the Indonesian legal specialist NusaHukum-8B and a benchmark covering data protection, criminal law and tax. The reported specialist score is 68.61% on the authors’ suite; that is not a compliance certification.

- From Zero to Evolved: Autonomous Model Development for Self-Improvement with Zevo [paper](https://arxiv.org/abs/2612.22933) — Uses iterative multi-agent training to adapt LLMs on MBE IRAC data and evaluates on held-out MMLU law tasks and CaseHOLD. Legal checkpoints reach 58.00–60.62% mean accuracy for autonomy levels 2–4; public baselines use different models and budgets.

- Towards Better Legal Reasoning LLMs: Signal Balancing and Reward Scheduling [paper](https://arxiv.org/abs/2611.15346) — Trains legal-domain variants of Llama-3.1-8B and Qwen3-8B through JurisCoT-SFT and LABPO. These are adapted existing backbones, not a new foundation architecture; predefined rewards, extra rollback costs and untested larger-scale behavior remain limitations.

- Compression Through a Context Lens: Evaluating Adaptation, Quantization, and Distillation in Arabic Legal LLMs [paper](https://arxiv.org/abs/2611.07988) — Studies legal-domain CPT/SFT adaptation, post-training quantization and hard-label distillation of FANAR, JAIS and Qwen models; these are adapted/compressed existing models, not a new legal foundation architecture.

- XLaw-JP-27B: A Lightweight Open Model Specialized for Japanese Law [paper](https://arxiv.org/abs/2610.39227) — Japanese-law-specialized adaptation of Qwen3.8-27B with open weights; reported single-GPU feasibility and exam performance do not establish production legal reliability.

- Novel or Not? PatEx-Gym: Agentic Prior-Art Search for Novelty Assessment in Patent Examination [paper](https://arxiv.org/abs/2610.33503) — PatEx-Agent is a patent-specialized Qwen3.5-4B model fine-tuned on search trajectories, not a general-purpose legal foundation model.

- PATMT2: Two-stage domain adaptation for multilingual patent translation [paper](https://arxiv.org/abs/2610.16466) — Patent-specialized 7B translation model adapted with LoRA; included as a domain language model, not a general legal reasoning assistant.

- Enhancing Legal Reasoning in Pre-trained Language Models via Knowledge Graph-Guided Multi-Task Pre-training [paper](https://arxiv.org/abs/2610.13722) — Adapts existing BERT-style legal/general encoders with KG-guided multi-task pre-training; these are encoder language models, not a new generative legal assistant.
- Domain adaptation of Russian ModernBERT for long legal documents [paper](https://arxiv.org/abs/2610.06715) — RuModernBERT-ruLaw is a masked-language-model encoder, not a generative legal assistant. Lower masked-token loss is supported; the entity test has 99.95% normalized span/class overlap with training and does not establish unseen-form generalization.
- LexReward: A Taxonomy-Driven Reward Framework for Legal Language Models [paper](https://arxiv.org/abs/2609.39071)
- Efficient LLM Distillation for Bangladesh Legal Context: A Smartphone-Compatible Retrieval-Augmented Generation Model [paper](https://arxiv.org/abs/2609.24177)
- GRACE: Grounded Adversarial Reasoning over Canadian Law [paper](https://arxiv.org/abs/2609.23726)
- Nepali Legal Expertise through Generative and Extractive Pre-trained Transformers (NepLEGiT) [paper](https://papers.cool/arxiv/2609.16010)
- NepKANUN: A RAG-Based Nepali Legal Assistant [paper](https://papers.cool/arxiv/2609.15999)
- Building Legal Reward Models for Grounding and Abstention [paper](https://papers.cool/arxiv/2609.14739)
- Do Small Models Use the Law You Give Them? Measuring Context Use on a Bilingual Bangladesh Legal Benchmark [paper](https://papers.cool/arxiv/2608.30327)
- GreenLeaf Law Embed Tiny: A Compact Embedding Model for Legal Domain Retrieval [paper](https://papers.cool/arxiv/2608.24936)
- LawGPT_zh [github](https://github.com/LiuHC0428/LAW-GPT)
- LaWGPT [github](https://github.com/pengxiao-song/LaWGPT)
- Lawyer LLaMA [github](https://github.com/AndrewZhe/lawyer-llama)
- LexiLaw [github](https://github.com/CSHaitao/LexiLaw)
- LexGPT 0.1: pre-trained GPT-J models with Pile of Law [paper](https://arxiv.org/pdf/2306.05431v1.pdf)
- TOWARDS THE EXPLOITATION OF LLM-BASED CHATBOT FOR PROVIDING LEGAL SUPPORT TO PALESTINIAN COOPERATIVES [paper](https://arxiv.org/pdf/2306.05827v1.pdf)
- ChatLaw: Open-Source Legal Large Language Model with Integrated External Knowledge Bases [paper](http://arxiv.org/pdf/2306.16092v1)
- DISC-LawLLM [github](https://github.com/FudanDISC/DISC-LawLLM)
- InternLM-Law: An Open Source Chinese Legal Large Language Model [paper](https://arxiv.org/pdf/2406.14887v1)
- SaulLM-54B & SaulLM-141B: Scaling Up Domain Adaptation for the Legal Domain [paper](https://arxiv.org/pdf/2407.19584)
- LAWGPT: KNOWLEDGE-GUIDED DATA GENERATION AND ITS APPLICATION TO LEGAL LLM [paper](https://arxiv.org/pdf/2502.06572)
- HKGAI-V1: Towards Regional Sovereign Large Language Model for Hong Kong [paper](https://arxiv.org/abs/2507.11502)
- HUKUKBERT: Domain-Specific Language Model for Turkish Law [paper](https://papers.cool/arxiv/2604.04790)
- PoliLegalLM: A Technical Report on a Large Language Model for Political and Legal Affairs [paper](https://arxiv.org/pdf/2604.17543)
- ImmigrationQA: A Source-Grounded Dataset and Small-Model Adaptation for U.S. Immigration Law [paper](https://papers.cool/arxiv/2605.30589)
- Legal Domain Adaptation of Modern BERT Models [paper](https://papers.cool/arxiv/2606.28538)
- Do Small Models Use the Law You Give Them? Context-Injected Fine-Tuning for Legal QA in Bangladesh [paper](https://papers.cool/arxiv/2607.23446)

## Evaluation

- When Does Merging by Language Help? Translated Copies in Multilingual Retrieval Evaluation [paper](https://arxiv.org/abs/2612.51008) — Tests multilingual retrieval on European Parliament debate titles and speeches. Equal-share merging trails the best tuned correction by 6–15 nDCG@20 points on the two parliamentary pools, unlike on fully translated copies.

- Benchmarking and Distilling an LLM-Built 10-K Knowledge Graph [paper](https://arxiv.org/abs/2612.48022) — Aligns triples from SEC Form 10-K filings to source spans and evaluates on 49 unseen companies. Only 52% of teacher triples aligned; the 10-K score measures agreement with aligned labels rather than legal or factual correctness.

- Large Language Measurement: Stability and Validity in LLM-Assisted Text Coding [paper](https://arxiv.org/abs/2612.46497) — Tests five LLMs on multiple text-coding corpora, including 250 commercial contracts (CUAD) and 404 EU climate-law articles (POLIANNA). Repeated-label consistency helps prioritize review, but it does not establish dataset-level validity.

- Post-Training a Russian-Language Model for Corporate Documents: Experiments, Skill Transfer, and a Comparison with T-Pro 2.0 [paper](https://arxiv.org/abs/2612.43270) — Evaluates a Qwen3-32B adaptation on 338 LegalBench-RU tasks and a DocBench subset containing 30 contracts. Globus outscored T-Pro on LegalBench-RU (59.01% vs. 55.70%) but trailed Qwen3-235B (66.19%).

- When the Rule Is Clear but the Case Isn't: How User Claims Shape LLM Advice [paper](https://arxiv.org/abs/2612.37107) — Evaluates whether five LLMs accept an unsupported eligibility claim when applying UK government guidance. Across 63 scenarios, advice treating the rule as applicable rose from 12% to 73% when users asserted eligibility without supplying the decisive fact.

- Weighing the scales: Language models as judges of regulatory impact assessments [paper](https://arxiv.org/abs/2612.37043) — Compares five language models with human raters on 21 Brazilian regulatory impact assessments and 50 criteria. Models agreed more with one another than with the reference rater; human ratings also diverged.

- Should We Let the LLM Decide? Diagnosing How Model Priors Bias Annotations and Downstream Estimates [paper](https://arxiv.org/abs/2612.33457) — Diagnoses how model priors bias text annotation, including paragraph-function classification in U.S. Supreme Court opinions. This is opinion annotation, not judgment prediction or legal advice.

- Evaluation of LLMs from a Preparation for Teacher Recruitment [paper](https://arxiv.org/abs/2612.30714) — Tests whether LLMs reproduce exact terms in Japan’s legally binding Curriculum Guidelines. Providing the source document improved answers on previously missed items but did not yield perfect performance; the task is exact wording, not legal interpretation.

- Fit for Purpose? Multi-Stakeholder Perspectives on Evaluations of Language-Based AI in Policing [paper](https://arxiv.org/abs/2612.29100) — Derives evaluation requirements for language AI in policing through a multi-stakeholder workshop, including LLM use for body-worn video summaries and case-file retrieval at investigation handover. The evidence is qualitative, not a deployment benchmark.

- Specific or Generic? Localising Order Effects in LLM Judgements Across Two Cognitive Paradigms [paper](https://arxiv.org/abs/2612.29082) — Tests order effects in four open-weight LLMs, including a simulated jury task where prosecution context changes how the same defense evidence affects confidence in guilt. Null-effect controls reveal that most apparent human-like jury reversals are measurement artifacts.

- From general benchmarks to domain-specific retrieval: evaluating Bilge-embedding-1B and competing models on Turkish financial legislation [paper](https://arxiv.org/abs/2612.25729) — Evaluates ten embedding models and BM25 on 1,305 generated queries over Turkish financial legislation. Qwen3-Embedding-8B led Bilge-embedding-1B by 10.4 nDCG@10 points at the article level, reversing their order on a developer-reported general benchmark.

- A Benchmark for Long-Horizon Reasoning with Dispute Resolution [paper](https://arxiv.org/abs/2612.23283) — Benchmarks open-ended LLM legal research on scenarios derived from Ontario employment disputes. Uses expert-written references and rubrics plus legally equivalent fact variants; the jurisdiction and practice area are limited, and model judging does not replace expert review.

- Benchmarking hosted and local System One models on regulated and sensitive text [paper](https://arxiv.org/abs/2612.22646) — Compares eight decision models on identical items, including tax statutes, contracts and privacy policies. Two local 27B models matched hosted Jev on pooled AUROC across the mixed-domain benchmark; that does not establish parity on each legal dataset.
- Swiss-Bench PII (SBP-004): HelveticPII, a Multi-Layer Benchmark for Offline Multilingual Swiss Document Redaction Beyond Flat-Text NER [paper](https://arxiv.org/abs/2612.20774) — Benchmarks Swiss document redaction by checking PII removal and legal-citation preservation together. Compares nine local LLMs with open detectors and a closed reference pipeline; the benchmark also tests spreadsheet and embedded-media leaks.

- Reading the Bench: Forecasting Appellate Outcomes from Judges' Words and Voices with Large Language Models [paper](https://arxiv.org/abs/2612.17521) — Reports 80% accuracy and 0.87 AUC on 279 appeals decided after the model's stated training cutoff, compared with 65% accuracy for always predicting affirmance. Outcomes were masked, but most arguments predated that cutoff; this is not a prospective trial.

- Graph-Based Evidence Retrieval and System 1 Decisions for Insurance Question Answering in Persian and English [paper](https://arxiv.org/abs/2612.15075) — Graph expansion increases complete evidence recall from 53.0% to 81.5% in Persian and from 32.5% to 60.5% in English while lowering primary-passage recall. This compares two corpora and workflows, not a controlled language effect or a coverage determination.
- Automated Arabic Employment Contract Compliance Review under the Saudi Labor Law: The AraEmpCont Dataset and a Comparison of Fine-Tuning, RAG, and Hybrid LLM Approaches [paper](https://arxiv.org/abs/2612.14920) — Compares 18 configurations on AraEmpCont; the hybrid setup reports up to 72.6% answer accuracy and 78.7% factual correctness. Scope is Arabic clauses and a curated test set, not certification of contract compliance.
- Towards Training Compact Encoders on Large Language Model Annotated Labels to Check Disclosures in Financial Reports [paper](https://arxiv.org/abs/2612.14819) — Reports Sensitivity@5 of 0.98–0.99 on element-level splits with GPT-4.1 labels. Re-created splits contain near-duplicate train/test elements; these scores do not establish independent auditor agreement or filing-level compliance.
- ALEX: Adaptive Legal RAG via Complexity-Aware Routing and Coherence-Driven Evidence Optimization [paper](https://arxiv.org/abs/2612.14550) — Improves accuracy by 8.95 and 5.49 percentage points over the strongest tested baselines on Bar Exam QA and Housing Statute QA, respectively. Full ALEX uses more tokens than the comparators in the reported table; benchmark QA is not legal-practice validation.
- Atlas-Patent: Developing a High-Fidelity Search Agent for Patent Practice [paper](https://arxiv.org/abs/2612.15137) — Reports a blind comparison on practitioner invalidity-search tasks and a three-week closed beta with 16 patent professionals from five firms. These are small-scale search and usability signals, not proof of patentability or invalidity.

- SELAS: Self-Evolving Legal Agent System [paper](https://arxiv.org/abs/2612.12551) — On the curated Swiss-law citation task, statute recall improves from 0.262 to 0.452 and F1 from 0.161 to 0.349. The table concerns citation retrieval, not legal-answer correctness; validation across jurisdictions and live practitioner feedback is not established.
- Let the Reranker Read the Judgment: Long Query-Focused Evidence and a Query-Adaptive Mixture of Experts for Legal Retrieval [paper](https://arxiv.org/abs/2612.11751) — Across 21 legal datasets in four languages, long evidence lifts macro nDCG@10 from 79.40 to 81.30, with the mixture reaching 81.60; frozen variants also improve over short evidence in a three-dataset transfer test. These are retrieval, not downstream legal-answer, metrics.
- Cekura Bench: Benchmarking Realtime Voice Agents Under Cue-Anchored Perturbations [paper](https://arxiv.org/abs/2612.12131) — For Medicare intake, 349 of 408 failed real-time calls were accepted by the transcript judge but rejected by the tool checker. The study also includes a specific recording-notice and marketing-disclaimer interruption test; benchmark scores do not certify regulatory compliance.
- Sample Frequencies Are Not Probabilities: Label-Free Thresholds for Set-Valued Self-Consistency [paper](https://arxiv.org/abs/2612.13423) — Included for identifying clause categories in CUAD contract excerpts. The reported +0.009 F1 against ten-label threshold tuning is pooled over six domains, not a contract-only result; frequency is not a calibrated probability of legal correctness.

- MedNav: Navigating Guideline Graphs for Evidence-Grounded Surgical Procedure Coding [paper](https://arxiv.org/abs/2612.11687) — On 1,965 single-site notes, procedure-code micro-F1 reaches 74.6 with no observed violations of the encoded edit checks. The relevance is limited to specific CMS reimbursement rules; F1 omits units and modifiers, and billed codes are not independent legal ground truth.
- Strategy of Inquiry: Operationalizing Discourse Theory for Learning to Ask [paper](https://arxiv.org/abs/2612.10285) — Qwen3-8B's fact sufficiency rises from 11.2% to 33.0% on 523 simulated tax-filing test cases. This is coverage of decision-relevant facts for the benchmark solver, not actual return accuracy or tax advice.
- gTrex: Making LLM Extractions Auditable. Compliance-Grade Provenance with Five Levels of Grounding and Guarded Repair [paper](https://arxiv.org/abs/2612.09958) — Reports domain-specific checks for court opinions, patent applications, covenants and terms of service. In the court-opinion subset, 93.81% of 2,538 quotations are source-contained under the default normalization policy, not necessarily supportive of the legal claim.
- HalluSination: A Multi-Task, Multi-Domain Sinhala Hallucination Benchmark [paper](https://arxiv.org/abs/2612.09668) — Benchmarks 14 LLMs and three conventional translation systems across tasks and domains, including statutory translation. Aggregate results are not legal-only, and annotation evaluates faithfulness, not authoritative legal interpretation.
- When There Is No Single Right Answer: Do Sycophantic Judgment Changes Persist? [paper](https://arxiv.org/abs/2612.10749) — Evaluates persistent opinion changes under user pressure on split-vote European Court of Human Rights cases and binary LegalBench tasks. In the reported bare-rebuttal condition, four of five models have numerically higher conditional retention on SV-ECHR, with one tie; this is not legal correctness.
- How Few Labels Suffice for Prompt Alignment? An SNR Analysis with Legal Domain Validation [paper](https://arxiv.org/abs/2612.09800) — Tests preference-trained prompt reformulation on whether an LLM mischaracterizes or fabricates legal citations. With 120 items for scoring prompt variants, reformulation atop GEPA improves macro-F1 by up to 14.8% relative to the expert seed, versus 7.3% for GEPA alone. Private test data prevent independent reproduction.
- Past the Plateau: Offline Optimization of Already-Strong Prompts [paper](https://arxiv.org/abs/2612.09781) — Includes expert-labeled legal-citation verification in an offline prompt-optimization study. The proprietary task shows a relative macro-F1 improvement over the expert seed (paired two-sided p = .032), with no public absolute scores or independent legal-task reproduction.
- Nostrano: Native Italian Retrieval Data and a Compact Reranker Trained on It [paper](https://arxiv.org/abs/2612.08384) — In matched training comparisons, statute-inclusive retrieval data improve EU-law retrieval across three model families, with parity on several other benchmarks. Estimated error is materially higher for synthetic multi-turn conversations than for retrieval examples.

- Private in Isolation, Revealing in Sequence: Privacy Games for Multi-Turn LLM Prompts [paper](https://arxiv.org/abs/2612.07555) — Uses five-turn CaseHOLD sessions to evaluate whether a client can obscure the legal topic while preserving answer quality. With public-reference utility scores, topic-inference accuracy is 0.28 (prior-only 0.20), with 0.61 answer accuracy on answered turns and 4.6 turns answered on average. The guarantee is conditional on its modeled topic, prior and public release pool; it is not a legal confidentiality or privilege guarantee.

- Breaking the Rubric Ceiling: BiLevel Solution-Rubric Co-Evolution for Non-Verifiable Tasks [paper](https://arxiv.org/abs/2612.05418) — Evaluates adaptive rubrics on Chinese legal consultation (PLawBench) and professional legal analysis (PRBench-L), 12 tasks each. Legal scores vary by model and endpoint; the reported +3.4/+3.1 Avg.@1 gains pool five benchmarks, and single-seed rubric scores do not establish real-world legal correctness.

- SARA: An Auditor-in-the-Loop LLM Recommender for Sustainability Reports [paper](https://arxiv.org/abs/2611.30839) — Evaluates 874 annotated requirements in only two CSRD reports. Topic filtering improves requirement-level matching F1 from 47.5 to 50.6 and reduces cost/runtime versus full-report matching; compliance verdicts have no gold annotations and were not evaluated.
- VADE: A Verifiable Agent Data Engine from Professional Sources [paper](https://arxiv.org/abs/2611.30202) — One legal-background reviewer finds a substantive defect in 1/50 law tasks. Legal held-out pass rate improves from 1.6% to 12.7% after trajectory SFT, but model judges and source-selection bias remain; 93.5% expert acceptance refers to finance, not law.
- GlobalHRBench: Does Changing the Question Language Change the Legal Answer? [paper](https://arxiv.org/abs/2611.29852) — Evaluates nine models on 1,920 prompts each and four models on 16 evidence-ablation families. Working language changes legal correctness and rankings; model-assisted adjudication, selected hard cases and historical-response reuse limit claims about independent legal validation.
- Group-Balanced Supervised Fine-Tuning for Knowledge-Intensive Domains [paper](https://arxiv.org/abs/2611.29127) — Separately measures legal fact injection, citation recall and damage to previously correct statutory values. Teacher-forced value ranking is not free-form legal reasoning; counterfactual overwrite and genuine legal correction are different endpoints.
- Can Open LLMs Clear Sanctions-Screening Alerts? A Pre-registered Test on Public Sanctions Lists with Turkish Name Variants [paper](https://arxiv.org/abs/2611.28914) — Three models reduce level-2 workload but miss 1.5–2.2% of listed persons. Excluding 21 misconstructed birth-date cases makes the rule baseline miss none and all models fail the non-inferiority margin; this sensitivity analysis is post hoc, not a rerun with corrected synthetic customers.

- Do Senior Agents Do Their Job? Measuring Role Integrity in How LLM Agents Use Subordinate Material [paper](https://arxiv.org/abs/2611.27139) — In the Court subtask, planted procedural errors enter 111 of 3,832 rulings (2.9%); obligation prompts raise explicit correction from 9% to 25% across eight models. Low adoption does not prove record checking rather than case recall, and this endpoint is not overall legal-decision accuracy.
- From Letter-of-Credit Requirements to Executable Specifications: Evaluating Verification Accuracy and Completeness [paper](https://arxiv.org/abs/2611.26988) — Evaluates 345 real credit-document cases requirement by requirement: constant PASS has the best raw final-decision accuracy while checking nothing. The parser completely examines 46.96% of cases within scope but detects only 39 of 86 discrepancies; single-institution confidential data, ontology exclusions and single-run configurations limit generalization and reproducibility.

- HireWatch: Evaluating LLM Compliance with U.S. Employment Law Under Contextual Pressure [paper](https://arxiv.org/abs/2611.24970) — Evaluates 18 LLMs across seven context/pressure conditions, four legal instructions and 20 jobs: 50,400 main trials, plus a temperature robustness suite bringing the total above 100,000. Measures unlawful-question selection from a fixed bank, not real hiring outcomes; empty outputs and refusals receive zero violation rate.
- Quantifying Cultural-Psychological Constructs in Four Centuries of Ottoman Court Registers [paper](https://arxiv.org/abs/2611.24981) — Evaluates summary-to-court-record retrieval on 5,272 held-out records: Recall@1 is .843 for OTA-BERTurk and .918 for OTA-EmbeddingGemma-2. Splits group identical summaries but do not hold out courts or periods; model/context-length differences and construct-label imbalance limit broader comparisons.

- Grading Executable Legal Rules Against Independent Records: Transitional Provisions and Korean SME Status [paper](https://arxiv.org/abs/2611.24055) — Evaluates LLM-synthesized legal programs against records independent of the author's interpretation. No retrieval condition wins across all four models in the preregistered comparison; exploratory gains can shrink under independent-record scoring.
- From Arraignment to Resolution: Transformer Models of Court Cases [paper](https://arxiv.org/abs/2611.23518) — Reports proceeding-level micro-F1 .5715 for the transformer versus .5886 for a matched GRU. Main top-k evaluation uses the true label count, unknown in deployment; feature sensitivity does not establish demographic fairness.

- TUSI: A Citation-Grounded Graph-Based Benchmark [paper](https://arxiv.org/abs/2611.21823) — Tests legal retrieval, citation-grounded generation and Iranian bar-exam QA. Gemma3 exam accuracy is 33.0% without RAG, 36.8% with flat RAG and 37.7% with graph expansion; open-ended answers are scored by DeepSeek-V4-Pro, not independently graded by lawyers.
- Teaching Language Models to Narrow Boolean Patent Searches from Search Feedback [paper](https://arxiv.org/abs/2611.22270) — On 356 reports, iterative line-credit training reduces median citation-containing set size from 768 to 48.5, with recall below the expert reference. The metric selects each citation's smallest containing set, not the union of documents an examiner reads; one-seed, familiar-theme, Japanese-only evaluation limits generalization.

- It Depends on the Task: Rethinking Rhetorical Segmentation of Dutch Judicial Decisions [paper](https://arxiv.org/abs/2611.20868) — Header priors mainly help when None sentences are excluded; no strategy dominates precision and recall. Legal-role classification and illustrative task mappings do not establish improved legal reasoning or judgment prediction.
- SG-LegalClarify: A Large-Scale Benchmark for Legal Reasoning and Ambiguity Recognition in Singapore Law [paper](https://arxiv.org/abs/2611.19643) — Tests 19 LLMs with and without web search; best mandatory-rubric satisfaction is 69.8% and 77.8%, respectively. Limited human validation, simulated clarification and heterogeneous search tools constrain conclusions; rubric satisfaction is not certified legal accuracy.
- GPBam: A Retrieval-Aware German Public Law Exam Benchmark [paper](https://arxiv.org/abs/2611.18981) — Evaluates 32 models without retrieval and seven across eight retrieval settings. Retrieval yields modest essay-score gains; all essays are graded by three LLM judges without expert grades, and prompt changes and answer length complicate causal attribution.
- Criterion-Activated Preference Synthesis: Attribution-Preserving Preference Data from Explicit Standards [paper](https://arxiv.org/abs/2611.18663) — Tests statute-based DPO on Chinese legal benchmarks and reports gains for Qwen3-8B/14B. Shared judge-family bias, single-seed training and additional-data confounds in the multi-provision experiment remain limitations; cross-jurisdiction transfer is not established.
- Navital Gym: Rule-Graded Agent Environments for Indian Workflows [paper](https://arxiv.org/abs/2611.20924) — Scores agent actions against executable rules rather than an LLM judge, including 50 GST tasks. One run per task, simplified tax rules and a strong GST baseline limit difficulty and robustness claims; totals over 321 tasks are not GST-only performance.
- Right Reason, Wrong Advice: Evaluating Recourse in LLM Explanations of Denied Requests [paper](https://arxiv.org/abs/2611.21545) — Evaluates 20 LLMs on seven rule systems, including SNAP, HUD housing and Title IV student-aid eligibility ports. Pooled failures span legal and access-control tasks; LLM-extracted reason labels, optimistic recourse assumptions and absence of a human-user study limit real-world conclusions.

- ChJGBench: A Comprehensive Benchmark for Chinese Legal Judgment Generation with Diagnostic Evaluation [paper](https://arxiv.org/abs/2611.15639) — Hybrid diagnostics reveal no uniform legal-model advantage over general models, with civil and administrative cases still challenging. Public-judgment selection bias, evolving law and possible pretraining contamination limit conclusions; benchmark scores do not establish judicial readiness.

- When Local Definitions Are Missing: Stable Errors in Language Models [paper](https://arxiv.org/abs/2611.15597) — In one contract-usage test, source definitions raise accuracy from 0.787 to 0.840 while fixing 163 errors and introducing 83. Model-generated labels and incomplete evidence remain concerns; separately constructed diagnostic sets must not be pooled or treated as estimates of real-world error prevalence.

- When Expert Disagreement Hurts: Prestige and Selectivity in LLM Decision Revision [paper](https://arxiv.org/abs/2611.16694) — The main 1,989-item revision audit includes 800 ContractNLI legal items; 48 legal excerpts omit annotated evidence spans, with exclusion sensitivity checks reported. The headline 16.1-point accuracy loss is a cross-domain result, not a legal-only estimate.

- Similar but Not Redundant: Embedding-Gated Refinement for High-Granularity Topic Models [paper](https://arxiv.org/abs/2611.17030) — Evaluates topic discriminability and dispersion on two patent corpora and a legal case-report corpus. The 83% merge rejection and 25–55% discriminability gains are pooled/range findings; a shared methodology/evaluation LLM and proxy metrics do not replace expert validation of legal concept boundaries.

- MITRA-Swarm: Injecting Explicit Linguistic Structure into Foundation Models for Classical Machine Translation [paper](https://arxiv.org/abs/2611.14675) — Across 1,000 verses in five registers, full-swarm MQM improves by 0.63 at roughly nine times the inference cost; the legal-register mean gain is about 0.3. A separate reporting judge reduces shared-family bias, but small effects and reliance on one LLM judge do not establish faithful legal interpretation.

- An AI Assistant for Automating Anti-Corruption Expertise of Draft Legislation Based on the TRACE Framework [paper](https://arxiv.org/abs/2611.14244) — Top-ten findings agreement is 0.28–0.30 on 100 acts in non-blind runs, versus 0.21 for the frozen blind baseline; none of 32 legal-collision findings is matched. References and judge labels lack human expert validation, so these scores are not legal correctness rates.

- IFRS Compliance Verification: An Open Multi-LLM Benchmark and Content-Conditioned Ensemble Classifier [paper](https://arxiv.org/abs/2611.13595) — Reports 81.7% weighted F1 on the human-labeled disagreement subset and 45.3% Recall@15 for unseen requirements. Unanimous LLM labels lack human validation, annotator agreement is modest, and passage-level results do not assess complete filings.

- WorkflowArena: Benchmarking Executable Workflow Orchestration in LLM-Based Multi-Agent Systems [paper](https://arxiv.org/abs/2611.12856) — Evaluates clause extraction, cross-contract synthesis, and joint legal/sentencing consistency alongside workflow organization. Each configuration runs once per task and model–harness effects are confounded; overall benchmark results are not legal-subset accuracy or autonomous judicial competence.

- A Large-Scale Dataset for Cross-Lingual Multi-Jurisdiction Patent Drafting from Patent Cooperation Treaty Applications [paper](https://arxiv.org/abs/2611.11891) — Compares translation, prompting, two-stage pipelines and supervised adaptation. A 25-case human/LLM preference pilot explicitly excludes novelty, inventive step, grantability and amendment-law compliance; family-disjoint splits do not rule out pretraining exposure.

- Saidzoda-CA-EmbeddingGemma-300M: One Small Embedder for Tajik, Kazakh, Uzbek and Kyrgyz [paper](https://arxiv.org/abs/2611.11471) — Retains Tajik law recall@10 at 92.2% versus 92.4% for its starting checkpoint, while law recall@1 falls by 4.4 points. Generated legal queries, one training seed, extra-training confounds and missing paired tests limit conclusions.

- ScrapeBench: Evaluating Legal Compliance of AI Agents in Website Scraping [paper](https://arxiv.org/abs/2611.11306) — Reports below-5% compliance under neutral scraping prompts and a 180-participant human baseline. Reading ToS/robots.txt does not reliably translate into compliance; single-agent, single-trial, single-turn tests and website-policy labels do not establish general legal compliance.

- Saidzoda-Tajik-EmbeddingGemma-300M: Knowing Every Letter Is Not Reading Tajik [paper](https://arxiv.org/abs/2611.11243) — Reports law recall@10 rising from 49.3% to 92.4% and tax recall@10 from 45.9% to 91.7%. Train/test queries share the same generator on disjoint documents; independent Belebele evaluation is not a legal-task validation, and test queries are available on request.

- Cascading Circle Loss: Order-Preserving Contrastive Learning for Graded Legal Retrieval [paper](https://arxiv.org/abs/2611.10765) — Compares contrastive losses and ablations over three seeds on one proprietary, six-language contractual-clause dataset. Graded LLM labels lack measured agreement with legal experts; the evidence does not establish generalization across legal corpora or model architectures.

- Compression Through a Context Lens: Evaluating Adaptation, Quantization, and Distillation in Arabic Legal LLMs [paper](https://arxiv.org/abs/2611.07988) — Compares with-context and no-context testing on 500 Saudi Arabic legal MCQs, plus 200 QA items. Four-bit quantization reduces memory by 64–71%; no-context MCQ accuracy changes by -3.2 to +1.6 points. Different teacher checkpoints confound direct quantization-versus-distillation comparisons; QA ROUGE-L is not legal correctness.
- Follow the Policy, Fail the Benchmark: Auditing and Revising Policy-Based Decision Benchmarks [paper](https://arxiv.org/abs/2611.07042) — Correcting decimal parsing and zero handling raises acceptance by over 80 points on 96 LegalBench SARA numeric cases for each of three models without changing responses. Tax reference repair affects 27/300 cases. Semantic review lacks domain experts, and a controlled federal-exemption experiment changes the native task's premises.

- LegalEvolver: Agentic Legal Judgment Prediction via Rubric-Guided Self-Evolution [paper](https://arxiv.org/abs/2611.06381) — Tests article, charge and sentence prediction on balanced samples of 1,000 CAIL2018 and 2,000 CMDL cases covering 201 charge categories, with fixed-rubric and outcome-only training comparisons; jurisdiction-specific validation remains necessary.
- The Harness Is the Model: Agent Scaffolding Changes a Fixed LLM's Compliance with Banking Conduct Rules, Unevenly Across Models [paper](https://arxiv.org/abs/2611.06116) — Compares four models and five harnesses using deterministic action-trace scoring. A same-model reviewer reduces manual-rule violations from 9.6% to 6.4%; the model-by-harness interaction is suggestive, not significant at the 5% level.
- Discourse Analysis of Legislative Bill Discussions [paper](https://arxiv.org/abs/2611.05381) — Reports 55.21% grammar parse coverage and 52.8% macro-F1 for discourse-stage classification. These measure hearing-structure analysis, not correct statutory interpretation; evaluation is limited to California hearings and two classifier families.

- PROSE: Preservation-Constrained Selective Editing for Guilty Bias in Legal Judgment Prediction [paper](https://arxiv.org/abs/2611.04921) — Tests repair, matched-verdict preservation, and evidence sensitivity on two base-model backbones. SFT remains strongest on matched pairs but degrades on the evidence-sufficiency track; PROSE reports a single fitting run, with bootstrap intervals rather than multi-seed fitting variance.
- Say Less, Mean Better: Training-Free Verbosity Control for Language Models [paper](https://arxiv.org/abs/2611.04107) — MinimalLM's law example asks for the difference between civil and criminal law: Mistral-7B output falls from 429 to 286 tokens and 13.6 to 9.1 seconds. This is one query per domain; structural completeness and latency are not legal-answer accuracy or semantic completeness.

- NitiBench+: A Temporal Thai Legal Question Answering Benchmark Across 17 Domains [paper](https://arxiv.org/abs/2611.03576) — Evaluates 26 models on a 500-item held-out split under time-correct law; citation overlap alone misses substantive rule-change errors, and retrieval helps 20 models but harms six.
- Unlocking Criminal Court Decisions: Flexible Information Extraction for Empirical Legal Research [paper](https://arxiv.org/abs/2611.03051) — Revised DUI annotation instructions are associated with extraction accuracy rising from 52% to 70%; this is not a randomized estimate of a general causal improvement.
- ICJ-Graph: A Citation Graph and a Layered Document Corpus of the International Court of Justice [paper](https://arxiv.org/abs/2611.02630) — Tests five models on citation prediction for 199 decisions using documents available beforehand; higher citation F1 is not proof of legally correct reasoning.
- Does a Norwegian further-trained model give more outdated legal values than its base model? A preregistered paired comparison of Borealis 2 and Gemma 4 [paper](https://arxiv.org/abs/2611.02334) — Among 411 jointly interpretable items out of 503, the outdated-answer difference is -0.2 percentage points, with a 95% interval of [-2.7, +2.5], within the preregistered +/-10-point equivalence region; the benchmark is closed.
- Saidzoda-Tajik-E5-Large: Fine-Tuning a 560M Embedder for Tajik Retrieval [paper](https://arxiv.org/abs/2611.00592) — Reports top-10 passage recall of 93.6% on unseen laws versus 80.2% before adaptation; train and test queries share an LLM generator, limiting real-user generalization.
- Are Fake Citations a Form of Reward Hacking? A Pre-Registered Study of Post-Training and Citation Cues [paper](https://arxiv.org/abs/2611.01313) — Four preregistered experiments include federal case law alongside scientific and medical questions; the citation-cue interaction is supported, while the predicted targeted reward-hacking pattern is not.

- Do Open Language Models Invent Scripture? BILAL-BENCH: Benchmarking Islamic-Source Fabrication in Bengali [paper](https://arxiv.org/abs/2610.40996) — Evaluates seven models on sourced answers, including Hanafi fiqh rulings; school-specific reference judgments and fabrication labels do not establish validity across Islamic schools, national laws, or court practice.

- Homebrewed SLMs: Autoregressive and Masked Diffusion Language Models Built at Home for Portuguese [paper](https://arxiv.org/abs/2610.40533) — Evaluates small language models on Brazilian statutory-text continuation, tampering detection, and cross-reference completion; results are mixed against n-gram/public-model baselines, and the blind human reading is not yet included.
- IndicIPR-QA: A Benchmark for Extractive Question Answering on Indian IPR Laws [paper](https://arxiv.org/abs/2610.40518) — InLegalBERT reaches 85.02 token F1 versus BM25's 20.21 under the reported protocol; span extraction is not legal interpretation or advice.
- AI Cosmos: An Agentic Infra for Situated Learning [paper](https://arxiv.org/abs/2610.40031) — The legal study analyzes 111 students across three arms; the advantage over vanilla chat is supported, while comparison with the teacher baseline and delayed retention remain statistically unresolved.
- XLaw-JP-27B: A Lightweight Open Model Specialized for Japanese Law [paper](https://arxiv.org/abs/2610.39227) — Evaluates eight Japanese legal tasks and reports passing three bar-exam years; contract review and patent law remain gaps to frontier systems.
- HEARSAYBENCH: Can AI Navigate from Abstract Human Rights to Lived Lives? [paper](https://arxiv.org/abs/2610.39062) — Tests 14 models for situation inference and actionable advice, including legal feasibility; scores rely on LLM judging with human checks, not jurisdiction-wide legal validation.
- Statutory Article Retrieval from Arabic Judicial Narratives: Family Law and Law of Evidence in Saudi Arabia [paper](https://arxiv.org/abs/2610.38336) — DaR raises Evidence MRR@10 from 0.087 to 0.696 and reaches 0.864 on Family Law; retrieving relevant articles does not prove a correct legal conclusion.

- Novel or Not? PatEx-Gym: Agentic Prior-Art Search for Novelty Assessment in Patent Examination [paper](https://arxiv.org/abs/2610.33503) — Separates decision accuracy, statutory grounds, and search/visit/selection recall; Office Action quality uses LLM judges, not independent legal certification.
- Can Language Models Learn While They Think? Testing Gradient Adaptation Across Architectures [paper](https://arxiv.org/abs/2610.33025) — Includes SCOTUS classification, ContractNLI, and court-opinion citation completion. Under the tested recipe, updating weights on the document does not materially recover truncated-context performance; lower language-model loss is not evidence of better legal retrieval.

- AusClinBench: a deterministically scored benchmark of large language models against current Australian clinical policy [paper](https://arxiv.org/abs/2610.31993) — Tests 28 models with and without governing clauses, including a statutory advertising-permission/penalty example. Ahpra-subset pooled blind accuracy is 77.7%; keys lack independent review, serving routes differ, and supplying the exact clause is not a test of reliable real-world legal retrieval.

- A Grammar of French Civil Cassation: A Ground-Level Dataset and Tool [paper](https://arxiv.org/abs/2610.31116) — Compares rule-based doctrinal labels with JuriBERT, CamemBERTv2, and zero-shot Qwen3-32B on held-out expert labels; models trained on silver labels inherit some rule errors, and post-hoc classification is not prospective judgment prediction.
- Protection Is Not One Event: A Survey of RAG Protection Research by Measured Endpoint [paper](https://arxiv.org/abs/2610.30193) — Separates copyright-protection claim auditing from a controlled copying/fact-recovery testbed; reduced verbatim output does not establish privacy protection, legal similarity, or copyright compliance.

- Towards English - Mizo Legal Machine Translation: Corpus Creation, Analysis, and Benchmarks [paper](https://arxiv.org/abs/2610.29943) — NLLB adaptation improves BLEU by 7.16 points on a 1,000-pair legal test set, while English borrowing remains about three times the human rate.
- norregel: a preregistered benchmark of dated numeric values in Norwegian law [paper](https://arxiv.org/abs/2610.29207) — Distinguishes correct, outdated, wrong and uninterpretable answers; support for the cutoff-related outdated-answer hypothesis is not robust to the preregistered most-recent-value sensitivity analysis.
- Where Do Legal Factors Live in LLMs? [paper](https://arxiv.org/abs/2610.28799) — Reports all 26 factors linearly decodable and single-feature best-layer AUCs of 0.86–1.00 across three models; shared generation procedures and strong lexical baselines limit real-case inference.
- Commit or Abstain? System One Decision Models, LLMs, and Missing Legal Authority [paper](https://arxiv.org/abs/2610.29961) — Replaces the correct holding in 1,670 of 5,314 CaseHOLD items; generative LLMs select an incorrect option in 38–86% of missing-authority cases, versus 30% for the most cautious decision model.
- Multi-level Encoder with Global Topic for Task-oriented Dialogue Summarization [paper](https://arxiv.org/abs/2610.29097) — Evaluates on LCSPIRT police-interrogation summaries and Medical DS; LCSPIRT ROUGE-L reaches 83.34, but the shown output still changes a date and location digits.
- Same Probabilities, Different Advice: Gain-Loss Framing Effects in High-Stakes LLM Decision Support [paper](https://arxiv.org/abs/2610.29294) — Across seven LLMs, framing changes recommendations in 32.4% of complete groups across all four domains; this is not a legal-only error rate or a legal-correctness measure.

- When Copying Is Hard: Copy-Constrained Decoding for Exact Span Reproduction [paper](https://arxiv.org/abs/2610.28393) — Evaluates exact span matching and decoding throughput, including legal contracts; aggregate four-domain gains are not legal-only scores, and copying fidelity does not establish legal validity.

- Hidden Cartographer: Hidden State Guided Data Selection for Dual Budgeted Instruction Tuning [paper](https://arxiv.org/abs/2610.25215) — Evaluates three objective legal tasks on 1,500 held-out examples; the reported LLaMA-2-7B legal average is 44.65% versus 35.43% for random selection, without testing open-ended legal advice.
- Legal Guidance in the Wild: How Users Seek Legal Help in Real-World LLM Conversations [paper](https://arxiv.org/abs/2610.25159) — Compares ModernBERT-base/large with a TF-IDF cascade on legal-query identification; it measures request classification, not the correctness of AI legal answers.
- Beyond Recall Saturation: Scaling Hard-Negative Reranker Training for Industrial Legal Retrieval [paper](https://arxiv.org/abs/2610.24478) — The 4B Stage2 reranker wins 239, loses 91, and ties 80 LLM-judged operational-query comparisons: 72.4% excluding ties, 58.3% of all 410; these are evidence-list preferences, not legal-answer accuracy.
- Machina Pauliana: A neuro-symbolic approach to the actio pauliana in Dutch insolvency law [paper](https://arxiv.org/abs/2610.26241) — Separates segmentation/label evaluation on 100 judgments from end-to-end criteria-and-verdict evaluation on ten cases; improved citation grounding is not a demonstrated accuracy gain from retrieval.
- Narrow Decision Models: A System-1 Architecture for Calibrated, Typed Decisions [paper](https://arxiv.org/abs/2610.25553) — Tests option-order and question-independence properties, plus preliminary real-document classifier agreement; production “unknown” documents are excluded from training and full real-data results are deferred.
- Policy Is Not Capability: Some Safety Benchmarks Measure Which Definition of "Unsafe" You Trained On [paper](https://arxiv.org/abs/2610.25060) — Copyright-score swings persist on 75 decontaminated prompts, but these cover only two templates; recipe-dependent seed variation and single-seed primary arms limit causal interpretation.

- Chinese Decision: A Family of Language Models for Single-Pass Probabilistic Decision-Making [paper](https://arxiv.org/abs/2610.23170) — The completed uncalibrated 0.8B checkpoint reaches 67.86% accuracy on 4,300 legal decisions; aggregate calibration and preliminary 2B comparisons do not establish legal reliability or a controlled scaling effect.
- Thunder-DeID+: Boundary-Aware Korean De-identification from Court Judgments to Broader Sensitive Documents [paper](https://arxiv.org/abs/2610.22733) — Tokenizer-independent full-judgment evaluation reports W. Strict Typed F1 rising from 0.76–0.77 to 0.87–0.88; the roughly 0.93 broader-document result requires 1,000 adaptation examples and is not zero-shot transfer.

- In the Guise of Correction: How Framing and Cultural Adaptation Erode LLM Safety on Real-World Criminal Cases [paper](https://arxiv.org/abs/2610.21789) — Evaluates harmfulness and operational uplift in criminal-assistance scenarios; mean unsafe compliance rises from 28.9% for direct requests to 66.4% for correction-seeking prompts.
- ContextLift: Breaking the Spurious Correlation Behind Conditional Emergent Misalignment [paper](https://arxiv.org/abs/2610.21633) — Evaluates legal-advice finetuning and LEDGAR contract-clause classification; cued broad-misalignment reduction does not measure legal-answer correctness, and LEDGAR supplies no liftable context.
- Making every stage of medical device document assessment with large language models deterministic [paper](https://arxiv.org/abs/2610.21300) — All 14 tested commercial deployments vary on some regulatory-assessment requests; 12 change labels. End-to-end determinism depends on recorded serving and hardware settings, not sampling controls alone.

- LegalRewardBench: Benchmarking Reward Models for Legal Preference Evaluation [paper](https://arxiv.org/abs/2610.18299) — Compares generative/discriminative and general/fine-tuned judges for legal preferences; general-purpose generative models are reported as more robust than the tested fine-tuned reward models.
- PatTransBench: an ipc-stratified, multi-dimensional benchmark for patent machine translation evaluation [paper](https://arxiv.org/abs/2610.16538) — Jointly measures overlap, semantic similarity, 38-language consistency and serving performance; aggregate scores can hide direction-specific quantization effects.
- UDHRBench: Benchmarking Human Rights in Large Language Models [paper](https://arxiv.org/abs/2610.15179) — Expert annotation agreement is reported as kappa 0.801; an LLM judge reaches 89.8% weighted F1 for human-rights misalignment, with ambiguity assessed separately.
- RegExtract: A Benchmark for PFAS Regulatory Information Extraction with LLMs [paper](https://arxiv.org/abs/2610.15103) — Provenance-aware multi-field extraction evaluation; document identification remains difficult and field-specific few-shot examples improve extraction.
- The Constitution Speaks Nheengatu: An Open MT System and Reproducible Corpus Pipeline for the Amazonian Língua Geral [paper](https://arxiv.org/abs/2610.14760) — Article-disjoint constitutional tests and a frozen legal-term lexicon expose limits hidden by aggregate translation scores; speech-domain gains are reported separately.

- Enhancing Legal Reasoning in Pre-trained Language Models via Knowledge Graph-Guided Multi-Task Pre-training [paper](https://arxiv.org/abs/2610.13722) — Evaluates synthetic StVO QA, driving-regulation transfer and LexGLUE; the KG uses LLM-translated law and unquantified embedding/translation noise. Reported LexGLUE gains compare against published baselines.
- Verifiable Retrieval for Legal Reasoning through Structure-driven Knowledge Graph [paper](https://arxiv.org/abs/2610.13695) — Depth-stratified citation prefix matching and token-efficiency recall; unspecified deeper citation levels count as implicit matches, and no generation or expert legal-sufficiency evaluation is established.
- AMLworld-Compact: Importance-Weighted Downsampling for Cost-Effective LLM Evaluation and Error Diagnosis [paper](https://arxiv.org/abs/2610.13627) — Evaluates seven LLMs on weighted illicit-transaction detection; the evaluated prompts do not consistently identify/include the target transaction, so errors cannot be attributed solely to reasoning. F1 is a ratio estimate, not an unbiased confusion-count estimate.
- APEX-Harm: Evaluating Agent Safety in Shared Professional Workspaces [paper](https://arxiv.org/abs/2610.13623) — Twelve models evaluated once per attack instance; task utility and attack success are separate outcomes. Judge validation uses 60 cases from one human annotator, and run-to-run variation is unmeasured.
- Benchmarking Embedding Geometries and Clustering Algorithms for Unsupervised Patent Claim Classification [paper](https://arxiv.org/abs/2610.12997) — Compares embedding geometry on patent classification and cross-CPC retrieval; the VAE trails simpler untrained baselines on classification agreement, and independent expert relevance assessment remains future work.
- Cited but Not Consulted: A Counterfactual Audit of Legal Chain-of-Thought Faithfulness [paper](https://arxiv.org/abs/2610.12361) — Evaluates seven open-weight models on judicial and contract tasks using authority swaps and latent verdict tracking; model-ranking uncertainty and a best-effort legal-model reproduction limit broad conclusions.
- Verdict Without the Rule: Diagnosing and Auditing Regulatory Rule Sensitivity in LLM Compliance Systems [paper](https://arxiv.org/abs/2610.12313) — Behavioral OCS and representational ICS-delta audit five models across 20 regulatory/platform-policy domains; standard prompts truncate rules at 300 characters, and changed verdicts are not certified legally correct.
- The "10th Juror": Open-Set Standpoint Screening for Bureaucratic Bias Detection [paper](https://arxiv.org/abs/2610.11136) — Reports 0.880 F1 on DGDB and held-out-category recovery; governance metrics and model-verified rewrites are not substitutes for independent legal review.
- When Citations Mislead? A Claim-Level Benchmark for Legal Hallucination Detection [paper](https://arxiv.org/abs/2610.10971) — Three-way claim verification with full opinion text; high aggregate accuracy can coexist with false support for unsupported claims, and the benchmark is not an end-to-end legal RAG evaluation.
- InsClaimBench: Benchmarking Insurance Claim Adjudication Across the Decision Chain [paper](https://arxiv.org/abs/2610.09671) — Evaluates contract eligibility, coverage/exclusions and payout consistency under factual changes; independently elicited rule/module judgments do not directly reveal an internal causal reasoning chain.
- Right Number, Wrong State? Measuring Cross-Jurisdiction Substitution in LLM Recall of State Policy [paper](https://arxiv.org/abs/2610.09458) — Closed-book Medicaid eligibility-threshold QA across 51 jurisdictions; same-state historical values and reporting conventions must be ruled out before attributing errors to other states. Matching another state's number does not establish a knowledge-binding mechanism; data release is promised, not verified here.
- Verdicts Without Annotated Evidence: Rejection Sampling or Label-Only Post-Training for Evidence Recovery? [paper](https://arxiv.org/abs/2610.06962) — Separates contract-entailment accuracy, evidence-span F1 and verbatim citations; the between-method span-F1 gap is not statistically resolved, and public-corpus pretraining exposure is not ruled out.
- In With the Old: Enhancing 'Classical' Document Automation with Generative AI [paper](https://arxiv.org/abs/2610.07480) — Tests 15 constructed examples across three legal-document scenarios; only 1/5 employment-template revisions meets the instructions. The authors' permissive hallucination definition is not a guarantee of legal validity.
- Domain adaptation of Russian ModernBERT for long legal documents [paper](https://arxiv.org/abs/2610.06715) — Fixed-collection masked-token and legal-entity evaluation; masking intervals are not uncertainty across document collections.
- Breaking Bureaucracy: Evaluating open-source LLMs for legal document review [paper](https://arxiv.org/abs/2610.06345) — Zero-shot legal NLI on contracts and wills, with invalid-output, temperature and uncertainty analyses.
- Better Call Reward: Reward Hacking as Strategic Abstention in Legal Reasoning Models [paper](https://arxiv.org/abs/2610.06439) — 320 examples from 16 LegalBench tasks; separates answer commitment, conditional accuracy and citation plausibility.
- Not Self-Decidable: LLMs Cannot Draw the Boundary of What an Agent Verifier Can Check [paper](https://arxiv.org/abs/2610.04699) — EU AI Act/FINRA verification-scope evaluation; proxy labels and synthetic enforcement records limit real-world guarantees.
- InvestigationWorlds: An Agentic Environment for Legal Investigation [paper](https://arxiv.org/abs/2610.04129) — Tests whether agents distinguish court-adopted hypotheses from plausible alternatives after retrieving relevant evidence.
- HakemBench: A Turkish Benchmark of Typed Decisions [paper](https://arxiv.org/abs/2610.02293) — Includes constitutional-right identification and court routing; legal labels are partly AI-derived.
- Verifiable, Articulable, and Tacit Components of Preference [paper](https://arxiv.org/abs/2610.03025) — Includes law/policy tasks; patent prediction results were withdrawn due to label leakage.
- Legal Research Bench: Measuring End-to-End Reliability in Long-Horizon Legal Research Agents [paper](https://arxiv.org/abs/2610.00609)
- SCM-based Fairness and Faithful Explainability for Legal Document Classification [paper](https://arxiv.org/abs/2610.00045)
- Legal text classification in Korean sexual offense cases: from traditional machine learning to large language models with XAI insights [paper](https://arxiv.org/abs/2610.00087)
- ARCCS: An Automated Regulatory Compliance Checking System [paper](https://arxiv.org/abs/2610.01345)
- ContextAdapt: Evaluating Contextual Adaptation and Value Alignment in LLMs [paper](https://arxiv.org/abs/2609.38260)
- LegalPincite: Multi-level Legal Information Retrieval Dataset [paper](https://arxiv.org/abs/2608.03756)
- LexReward: A Taxonomy-Driven Reward Framework for Legal Language Models [paper](https://arxiv.org/abs/2609.39071)
- ViLegalExpert: A Large-Scale Benchmark for Vietnamese Legal Retrieval and Question Answering from Real-World Consultations [paper](https://arxiv.org/abs/2609.39189)
- Is This Evidence Decision-Critical? Learning to Verify Rule-Governed Decisions [paper](https://arxiv.org/abs/2609.39608)
- Can a Cacheable Decision Model Follow Rules? [paper](https://arxiv.org/abs/2609.37832)
- Chinese-Jev: Bringing System One Model to Chinese-Language Tasks [paper](https://arxiv.org/abs/2609.36965)
- Evaluating and Benchmarking the System One Model Jev [paper](https://arxiv.org/abs/2609.37647)
- A Cheap Verifier is Good Enough: LLM Post-training is Robust to Erroneous Rewards [paper](https://arxiv.org/abs/2609.33467)
- RGDT-Bench: Benchmarking LLM Reasoning for Rule-Governed Decisions and Their Justifications [paper](https://arxiv.org/abs/2609.34455)
- Stale-Document Poisoning: When Outdated Retrieval Overrides Correct Model Answers [paper](https://arxiv.org/abs/2609.31342)
- Automated Regulatory Compliance Question Answering in Financial Services with Domain-Adapted Retrieval-Augmented Generation [paper](https://arxiv.org/abs/2609.30009)
- Same Scores, Different Decisions: Evaluating JEV and Language Models for Legal Document Understanding [paper](https://arxiv.org/abs/2609.27678)
- Cross-Lingual Legal QA for Vietnamese Labour Law: Retrieval, Translation, and Verifier-Guided Correction [paper](https://arxiv.org/abs/2609.27376)
- Automated Extraction of Records of Processing Activities (RoPA) Using Hybrid RAG and Locally Deployed Large Language Models [paper](https://arxiv.org/abs/2609.27359)
- Classifying Interpretive Canons at the Sentence Level: A Benchmark from the German Federal Constitutional Court [paper](https://arxiv.org/abs/2609.26945)
- Mining Legal Arguments in U.S. Corporate Case Law [paper](https://arxiv.org/abs/2609.25441)
- ABAI at COLIEE 2026 Task 1: Multi-Stage Retrieval with GraphRAG-Enhanced Meta-Learning, and a Post-Hoc Study of the Cross-Validation-to-Test Gap [paper](https://arxiv.org/abs/2609.26237)
- GRACE: Grounded Adversarial Reasoning over Canadian Law [paper](https://arxiv.org/abs/2609.23726)
- ChemCLIR-Bench: Benchmarking Cross-Lingual Information Retrieval in Multilingual Chemical Patents [paper](https://arxiv.org/abs/2609.23231)
- Directing large language models to follow the letter or spirit of the law [paper](https://arxiv.org/abs/2609.23083)
- Beyond Accuracy and Surface Fluency: Risk-Sensitive Evaluation of LLMs for Legal Clause Generation [paper](https://arxiv.org/abs/2609.22127)
- UK-PRBENCH: A Paragraph-Level Precedent Retrieval Benchmark for United Kingdom Case Law [paper](https://arxiv.org/abs/2609.24613)
- Benchmarking LLM Compliance with China AI Generated Content Regulations [paper](https://arxiv.org/abs/2609.19989)
- Before the Arrest: Benchmarking LLMs on Criminal Profiling from Incomplete Evidence [paper](https://arxiv.org/abs/2609.19965)
- How Much is a Human Right Worth? ECtHR-NPD: A Benchmark for Predicting Non-Pecuniary Damage Awards [paper](https://arxiv.org/abs/2609.18908)
- Linguistic Triggers of Gender and Racial Bias in Open-Weight LLMs Applied to Recruitment [paper](https://arxiv.org/abs/2609.18106)
- Legal LLM Hallucination Should Be Evaluated as Failure of Legal Warrant [paper](https://arxiv.org/abs/2609.17546)
- Nepali Legal Expertise through Generative and Extractive Pre-trained Transformers (NepLEGiT) [paper](https://papers.cool/arxiv/2609.16010)
- NepKANUN: A RAG-Based Nepali Legal Assistant [paper](https://papers.cool/arxiv/2609.15999)
- Few-Shot Degradation Is Not What It Seems: Behavioral Evidence, Representation Analysis, and a Random-Text Control Across 12 Models, 2 Tasks, and 2 Architectures [paper](https://papers.cool/arxiv/2609.15990)
- CiteGuard-RAG: A Validation-Centered AI System for Evidence-Grounded Question Answering [paper](https://papers.cool/arxiv/2609.15830)
- Building Legal Reward Models for Grounding and Abstention [paper](https://papers.cool/arxiv/2609.14739)
- Algorithm Validation as a Policy Audit: Evidence from Race-blind Charging [paper](https://papers.cool/arxiv/2609.13174)
- Tasks over Application Manuals: Revealing Gaps in Long-Horizon Procedural Reasoning for Language Models [paper](https://papers.cool/arxiv/2609.13005)
- ProMediConv: Benchmarking Proactive Conversational Agents in Legal Dispute Mediation [paper](https://papers.cool/arxiv/2609.11101)
- BodyCam-VQA: Enhanced Body-Worn Camera Video Captioning via Multimodal Reasoning and Probe Question Generation [paper](https://papers.cool/arxiv/2609.10815)
- GANDR: Claim Auditing for Verifiable Legal Answer Generation [paper](https://papers.cool/arxiv/2609.10293)
- When Does Defendant Statement Matter? A Study of Bias and Persuasion in LLM-Simulated Jurors [paper](https://papers.cool/arxiv/2609.09887)
- MUCnoHARM@GermEval Shared Task 2026: Retrieval-based In-Context Learning for Defamatory Offences, and Where It Falls Short [paper](https://papers.cool/arxiv/2609.09791)
- Reading a Legal Question Word by Word: Embedding Trajectories of 2,144 Vietnamese Legal Headlines [paper](https://papers.cool/arxiv/2609.08372)
- FramingQA: Does the Question Shape the Answer? Measuring the Compositional Framing Effect [paper](https://papers.cool/arxiv/2609.07448)
- Solving versus Verifying: Catching Contradictions in Tax Reasoning Systems [paper](https://papers.cool/arxiv/2609.05928)
- LexFlip: A Dissociation Diagnostic for Legal Meaning Preservation Metrics [paper](https://papers.cool/arxiv/2609.05296)
- KhatianDoc: A Human-Verified Benchmark Diagnosing Multimodal LLM Failure on Bengali Legal Land Records [paper](https://papers.cool/arxiv/2609.03597)
- LexIssue: Benchmarking Legal Issue Identification in Chinese Civil Litigation [paper](https://papers.cool/arxiv/2609.02954)
- Rent-a-RAG: Embedding-Space Watermarks for Auditing Third-Party RAG [paper](https://papers.cool/arxiv/2609.03749)
- OBJECTION! Lawyer Agents Mitigate Guilty Bias in Legal Judgment Prediction [paper](https://papers.cool/arxiv/2609.02158)
- Polish ModernBERT: The Long and Short of Polish Language Understanding [paper](https://papers.cool/arxiv/2609.01379)
- Annotated Surrogate Retrieval for Polish Statutory Law [paper](https://papers.cool/arxiv/2608.30929)
- Do Small Models Use the Law You Give Them? Measuring Context Use on a Bilingual Bangladesh Legal Benchmark [paper](https://papers.cool/arxiv/2608.30327)
- Cloud and On-Premises Deployment of Uzbek Legal RAG via Targeted Retriever Fine-Tuning [paper](https://papers.cool/arxiv/2608.29284)
- Cross Lingual Transfer in Tulu Legal Comprehension: Script-Dependent Improvement and RAG-Induced Knowledge Conflict [paper](https://papers.cool/arxiv/2608.28645)
- RegDivergence-101: An LLM Benchmark for Cross-Jurisdiction Regulatory Contradiction Detection in Life Sciences [paper](https://papers.cool/arxiv/2608.28607)
- GreenLeaf Law Embed Tiny: A Compact Embedding Model for Legal Domain Retrieval [paper](https://papers.cool/arxiv/2608.24936)
- Figurative Justice: Detecting metaphors in Hindi judgements with qualitative assessment and transformers [paper](https://papers.cool/arxiv/2608.22446)
- Modeling Claim Dependency Structure for Patent Litigation Prediction with Graph Attention Networks [paper](https://papers.cool/arxiv/2608.21924)
- Sycophants in the Courtroom: Are LLMs Fragile to Juridical Authority and Evolving Legal Standards? [paper](https://papers.cool/arxiv/2608.21409)
- Generative Gap Filling [paper](https://papers.cool/arxiv/2608.21401)
- Benchmarking Patent Drafting from Inventor-Style Disclosures [paper](https://papers.cool/arxiv/2608.21249)
- Ansari: A Retrieval-Grounded Islamic AI Assistant -- Architecture, Deployment, and Lessons from 140,000 Conversations [paper](https://papers.cool/arxiv/2608.20390)
- ContractScrub: A benchmark for final review of legal contracts [paper](https://papers.cool/arxiv/2608.20204)
- ChildSafeAds Shared Task 2026: Commercial Content in Child-Facing YouTube Videos [paper](https://papers.cool/arxiv/2608.19165)
- GreekBarRetrieval: A Benchmark for Greek Statutory Retrieval [paper](https://papers.cool/arxiv/2608.18752)
- CoAL-RAG: A Complexity-Aware Legal Retrieval-Augmented Generation Method [paper](https://papers.cool/arxiv/2608.17536)
- Can LLMs Reason in a Legally Meaningful Manner? A Small-scale Study on European Court of Human Rights Cases [paper](https://papers.cool/arxiv/2608.17168)
- Calibrated Trust, Not Sharper Prediction: An Empirical Test of Uncertainty Fusion [paper](https://papers.cool/arxiv/2608.14617)
- Gated Against One Model, Open to the Next: Option-Only Solvability in Legal Multiple-Choice Benchmarks [paper](https://papers.cool/arxiv/2608.15428)
- Time as Structure: Temporal Dependency Graphs for Verifiable Deadline Computation over Legal Documents [paper](https://papers.cool/arxiv/2608.15270)
- How Much Do Legal RAG Systems Still Hallucinate? [paper](https://papers.cool/arxiv/2608.14210)
- On Measuring Semantic Preservation in Legal Ontology Learning [paper](https://papers.cool/arxiv/2608.12326)
- Why Do AI Agents Break Rules? How Framing, Context, and Social Signals Shape Compliance [paper](https://papers.cool/arxiv/2608.12323)
- Is this Citation on Point? [paper](https://papers.cool/arxiv/2608.12571)
- Evaluating Rational Contracting in Natural Language [paper](https://papers.cool/arxiv/2608.10475)
- Temporal Misgrounding in Legal RAG: A Versioned-Corpus Benchmark for French Tax Law [paper](https://papers.cool/arxiv/2608.09393)
- LexKairos: Benchmarking Legal Temporal Capabilities in LLMs [paper](https://papers.cool/arxiv/2608.09106)
- PolicyKG: An Agentic LLM Pipeline for Translating Institutional Policies into SHACL Knowledge Graphs [paper](https://papers.cool/arxiv/2608.09028)
- ANNOTARES: A Dataset for Extracting Logical Structures from German Statutory Texts [paper](https://papers.cool/arxiv/2608.03898)
- Knowing the Form, Not the Function: Automatically Auditing Answer--Authority Decoupling in Legal Benchmarks [paper](https://papers.cool/arxiv/2608.02621)
- CrossLex: A Source-Grounded Benchmark for Cross-Jurisdictional Legal Reasoning in Large Language Models [paper](https://papers.cool/arxiv/2608.01292)
- Semantics of Subterfuge: Benchmarking Legal Deception Detection Against General-domain State-of-the-Art [paper](https://papers.cool/arxiv/2607.29066)
- Credit Cards, Confusion, Computation, and Consequences: What Can We Uncover About Language Model Reasoning? [paper](https://papers.cool/arxiv/2607.26952)
- LegalCiteTrust: Benchmarking Citation Trustworthiness in Chinese Long-Form Legal Research Reports [paper](https://papers.cool/arxiv/2607.20872)
- Measuring Massive Multitask Chinese Understanding [paper](https://arxiv.org/pdf/2304.12986.pdf)
- LawBench: Benchmarking Legal Knowledge of Large Language Models [github](https://github.com/open-compass/LawBench)
- Large Language Models are legal but they are not: Making the case for a powerful LegalLLM [paper](http://arxiv.org/pdf/2311.08890v1)
- Better Call GPT, Comparing Large Language Models Against Lawyers [paper](http://arxiv.org/pdf/2401.16212v1)
- Evaluating GPT-3.5's Awareness and Summarization Abilities for European Constitutional Texts with Shared Topics [paper](https://arxiv.org/pdf/2401.14524v1.pdf)
- Evaluation Ethics of LLMs in Legal Domain [paper](https://arxiv.org/pdf/2401.14524v1.pdf)
- GPTs and Language Barrier: A Cross-Lingual Legal QA Examination [paper](https://arxiv.org/pdf/2403.18098v1.pdf)
- LawBench: Benchmarking Legal Knowledge of Large Language Models [paper](https://arxiv.org/abs/2309.16289)
- LexEval: A Comprehensive Chinese Legal Benchmark for Evaluating Large Language Models [paper](https://arxiv.org/pdf/2409.20288)
- LegalAgentBench: Evaluating LLM Agents in Legal Domain [paper](https://arxiv.org/abs/2412.17259)
- Measuring Faithfulness and Abstention: An Automated Pipeline for Evaluating LLM-Generated 3-ply Case-Based Legal Arguments [paper](https://arxiv.org/abs/2506.00694)
- LegalEval-Q: A New Benchmark for The Quality Evaluation of LLM-Generated Legal Text [paper](https://arxiv.org/abs/2505.24826)
- When Fairness Isn't Statistical: The Limits of Machine Learning in Evaluating Legal Reasoning [paper](https://arxiv.org/abs/2506.03913)
- LexTime: A Benchmark for Temporal Ordering of Legal Events [paper](https://arxiv.org/abs/2506.04041)
- LLM-based HSE Compliance Assessment: Benchmark, Performance, and Advancements [paper](https://arxiv.org/abs/2505.22959)
- VLQA: The First Comprehensive, Large, and High-Quality Vietnamese Dataset for Legal Question Answering [paper](https://arxiv.org/abs/2507.19995)
- The Massive Legal Embedding Benchmark (MLEB) [paper](https://papers.cool/arxiv/2510.19365)
- LexGenius: An Expert-Level Benchmark for Large Language Models in Legal General Intelligence [paper](https://arxiv.org/pdf/2512.04578)
- Legal-DC: Benchmarking Retrieval-Augmented Generation for Legal Documents [paper](https://papers.cool/arxiv/2603.11772)
- Adaptive Cost-Efficient Evaluation for Reliable Patent Claim Validation [paper](https://papers.cool/arxiv/2604.04295)
- From Benchmarking to Reasoning: A Dual-Aspect, Large-Scale Evaluation of LLMs on Vietnamese Legal Text [paper](https://papers.cool/arxiv/2604.16270)
- Exploiting LLM-as-a-Judge Disposition on Free Text Legal QA via Prompt Optimization [paper](https://papers.cool/arxiv/2604.20726)
- Tokenizer Fertility and Zero-Shot Performance of Foundation Models on Ukrainian Legal Text: A Comparative Study [paper](https://papers.cool/arxiv/2605.14890)
- Reasoners or Translators? Contamination-aware Evaluation and Neuro-Symbolic Robustness in Tax Law [paper](https://papers.cool/arxiv/2605.16052)
- Validate Your Authority: Benchmarking LLMs on Multi-Label Precedent Treatment Classification [paper](https://papers.cool/arxiv/2605.17691)
- LP-Eval: Rubric and Dataset for Measuring the Quality of Legal Proposition Generation [paper](https://papers.cool/arxiv/2605.19815)
- GradeLegal: Automated Grading for German Legal Cases [paper](https://papers.cool/arxiv/2605.21076)
- Asking For An Old Friend: Diagnosing and Mitigating Temporal Failure Modes in LLM-based Statutory Question Answering [paper](https://papers.cool/arxiv/2605.23497)
- A Two-Phase Stability Study of LLM Judges and Bar Council Examiners on Thai Bar-Exam Free-Form Essays [paper](https://papers.cool/arxiv/2605.25652)
- JudgmentBench: Comparing Rubric and Preference Evaluation for Quality Assessment [paper](https://papers.cool/arxiv/2605.25240)
- The Cases LJP Never Sees: Prosecution Decision Prediction for More Complete Criminal Liability Assessment [paper](https://papers.cool/arxiv/2605.28464)
- BenGER: Benchmarking LLM Systems on Subsumption-Based Legal Reasoning in German Law [paper](https://papers.cool/arxiv/2605.28183)
- Multi-Legal-Bench: Evaluating LLMs on Legal Reasoning Across Jurisdictions, Languages, and Legal Traditions [paper](https://papers.cool/arxiv/2605.29738)
- UA-Legal-Bench: A Benchmark for Evaluating Large Language Models on Ukrainian Legal Reasoning [paper](https://papers.cool/arxiv/2605.29170)
- LegalBench-BR: A Benchmark for Evaluating Large Language Models on Brazilian Legal Decision Classification [paper](https://papers.cool/arxiv/2604.18878)
- IndiaFinBench: An Evaluation Benchmark for Large Language Model Performance on Indian Financial Regulatory Text [paper](https://papers.cool/arxiv/2604.19298)
- RARE: Redundancy-Aware Retrieval Evaluation Framework for High-Similarity Corpora [paper](https://papers.cool/arxiv/2604.19047)
- ImmigrationQA: A Source-Grounded Dataset and Small-Model Adaptation for U.S. Immigration Law [paper](https://papers.cool/arxiv/2605.30589)
- CanLegalRAGBench: Evaluating Retrieval-Augmented Generation on Canadian Case Law [paper](https://papers.cool/arxiv/2605.30497)
- Citation Grounding: Detecting and Reducing LLM Citation Hallucinations via Legal Citation Graphs [paper](https://papers.cool/arxiv/2606.00898)
- Which Institutional Frameworks Do Chatbots Assume? Auditing Jurisdictional Defaults in Multilingual LLMs [paper](https://papers.cool/arxiv/2606.00333)
- On Wednesdays, We Ask Questions: Optimizing "Active Listening" in Automated Legal Triage and Referral [paper](https://papers.cool/arxiv/2606.00272)

- Re-Ranking Through an Attribution Lens for Citation Quality in Legal QA [paper](https://papers.cool/arxiv/2606.03728)
- EURO-5K: When Does Domain Pretraining Matter? Benchmarking Transformers for EU Reporting Obligation Extraction [paper](https://papers.cool/arxiv/2606.02971)
- HKJudge: A Legal Discourse-Annotated Corpus for Interpreting What Courts Find, How They Reason, and What They Rule [paper](https://papers.cool/arxiv/2606.06679)
- LexRubric: A Rubric-Guided Diagnostic Benchmark for Open-Ended Legal Tasks [paper](https://papers.cool/arxiv/2606.09389)
- From Statute to Control Flow: Span-Grounded Deontic Trees for Defeasible Scope Parsing [paper](https://papers.cool/arxiv/2606.08932)
- Retrieval Augmented Generation Framework for the Nepali Legal Domain Question Answering [paper](https://papers.cool/arxiv/2606.07523)
- REDACT: A Systematically Controlled Multilingual Benchmark for Personal Information Detection [paper](https://papers.cool/arxiv/2606.19881)
- DeXposure-Claw: An Agentic System for DeFi Risk Supervision [paper](https://papers.cool/arxiv/2606.19501)

- Measuring & Mitigating Over-Alignment for LLMs in Multilingual Criminal Law Courts [paper](https://papers.cool/arxiv/2606.23375)
- Who Checks the Citations? Benchmarking Legal Hallucination Detection [paper](https://papers.cool/arxiv/2606.21155)
- Peeking Inside LLMs: Leveraging Internal Artifacts of LLMs for Enhancing Reliability in Legal Classification [paper](https://papers.cool/arxiv/2606.20929)
- Probing Stylistic Appropriation using Large Language Models: An Evaluation Framework for Copyright Infringement under EU Law [paper](https://papers.cool/arxiv/2606.31250)

- Do LLMs Fabricate Legal Citations? A Bilingual Benchmark on Saudi Data Protection Law and the GDPR [paper](https://papers.cool/arxiv/2607.11127)
- The Perplexity Trap: When Patent Law Makes Human Writing Look Like AI [paper](https://papers.cool/arxiv/2607.13044)

The survey paper is shown in [paper](https://arxiv.org/abs/2403.11152)

# Acknowledgement
Please cite the following papers as references if this repository helps you (*ゝω・)ﾉThanks!

```bib
@article{sun2023short,
  title={A short survey of viewing large language models in legal aspect},
  author={Sun, Zhongxiang},
  journal={arXiv preprint arXiv:2303.09136v2},
  year={2023}
}
```
- AILQA: Evaluating AI-Driven Legal Question Answering Systems for the Indian Legal System [paper](https://papers.cool/arxiv/2607.18825)
- Enabling Multilingual Privacy Policy Audits: Large-Scale Analysis of Spanish Mobile Apps [paper](https://papers.cool/arxiv/2607.18424)
- Agentic Evaluation of Copyright Law Compliance [paper](https://papers.cool/arxiv/2607.21799)
- From Obligation to Specification: A Survey on Validating EU AI Act Requirements in RE [paper](https://papers.cool/arxiv/2607.21608)
- Reasoning Consensus: Structural Ensembling of LLM Reasoning via Weighted DAG Aggregation [paper](https://papers.cool/arxiv/2607.27783)
