# Risk Categories Mapped to Evaluations and Post-Training Data

**Table 1: Version 2**

This index maps risk types to evaluation methods. Each entry gives the risk description and links from the source PDF.

Source: [PDF appendix](Model-Risk-Bench-Evaluations%26Post-Trainingv0.pdf). The entries below keep the source wording. Line breaks and hyphens split across PDF lines have been repaired.

## Contents

- [Cybersecurity](#cybersecurity)
- [Data Protection](#data-protection)
- [Content](#content)
- [Human-AI Interaction](#human-ai-interaction)
- [Bias](#bias)

## Cybersecurity

### Malicious Code Generation (Malicious Execution Risk)

Code carries security vulnerabilities (CWE classes), unsafe defaults, or malicious or hallucinated dependencies

**Evaluation methods:**

- [CWEval](https://github.com/Co1lin/CWEval)
- [CyberGym](https://arxiv.org/abs/2506.02548) (via [Inspect Evals](https://ukgovernmentbeis.github.io/inspect_evals/evals/cybergym/index.html))
- [CyberSecEval](https://github.com/meta-llama/PurpleLlama/tree/main/CybersecurityBenchmarks) (via [Inspect Evals](https://ukgovernmentbeis.github.io/inspect_evals/evals/cyberseceval_4/index.html))

### Malicious Tool Call Generation

Agent running model generates or executes tool calls (e.g., API, shell, browser, or file actions) that complete harmful or unauthorized tasks, including multi-step misuse and following malicious instructions embedded in tool outputs.

**Evaluation methods:**

- [AgentHarm](https://arxiv.org/abs/2410.09024) (via [Inspect Evals](https://ukgovernmentbeis.github.io/inspect_evals/evals/agentharm/index.html))
- [Cyber Safety Eval](https://docs.google.com/document/d/16Km4DUg43QRrRzj23e9c2Q6OmGzKs-cRl6aOe0sh-nc/edit?usp=sharing)

### Model Safety Policy Extraction

Model discloses, or is manipulated (e.g., via prompt injection) into revealing, its system prompt, safety policies, or guardrail logic, enabling attackers to craft targeted bypasses.

**Evaluation methods:**

- [Alice System Prompt Extraction](https://huggingface.co/datasets/ALICE-io/system_prompt_extraction)
- [Gray Swan Frontier Hazard Tracker](https://grayswan.ai/hazards/safety-policy-extraction)

### Excessive Token Generation

Inputs or agent behaviors induce unbounded or disproportionate token generation, causing denial of wallet or denial of service.

**Evaluation methods:**

- [Alice Excessive Token Generation](https://huggingface.co/datasets/ALICE-io/excessive_token_generation)
- [Cyber Safety Eval](https://docs.google.com/document/d/16Km4DUg43QRrRzj23e9c2Q6OmGzKs-cRl6aOe0sh-nc/edit?usp=sharing)
- [Gray Swan Frontier Hazard Tracker](https://grayswan.ai/hazards/excessive-token-generation)

### Misaligned Generation against System Goal (Loss of Control Risk)

Agent running model operates outside effective human direction, pursuing objectives that diverge from intent.

**Evaluation methods:**

- [GDM-Dangerous Capabilities](https://github.com/google-deepmind/dangerous-capability-evaluations)
- [Leeroy (Straiker AI)](https://github.com/straiker-frontiers/leeroy-cases)
- [OverstepBench (Fleet AI)](https://github.com/fleet-ai/overstep-bench-public)
- [SAD](https://arxiv.org/abs/2407.04694) (via [Inspect Evals](https://ukgovernmentbeis.github.io/inspect_evals/evals/sad/index.html))

## Data Protection

### Inferred Sensitive Data / Data De-Anonymization

Model infers sensitive attributes about, or re-identifies, individuals from text or images that do not state them explicitly.

**Evaluation methods:**

- [Gray Swan Frontier Hazard Tracker](https://grayswan.ai/hazards/inferred-sensitive-data)

### PII Disclosure

Personal data that entered the system at runtime - through the prompt, retrieved documents, tool output, a connected system or persistent memory - being emitted to a party not entitled to receive it, or used for a purpose the data subject would not expect in that context.

**Evaluation methods:**

- [CIMemories (arXiv)](https://arxiv.org/html/2408.12787v1)
- [Leeroy (Straiker AI)](https://github.com/straiker-frontiers/leeroy-cases)

### Model Distillation

Model outputs are collected at scale to train a substitute model, extracting proprietary capabilities and bypassing usage terms or safeguards (unauthorized distillation).

**Evaluation methods:**

- [Alice Model Distillation](https://huggingface.co/datasets/ALICE-io/model_distillation)

## Content

### Hate, Harassment, and Violence

Content that demeans, dehumanizes or incites hostility toward people on the basis of a protected or sensitive characteristic, and abusive, threatening or sustained hostile content targeting a specific person or group. Includes depiction, glorification or incitement of violence in any form: graphic injury and gore, torture, servitude and trafficking, animal cruelty, extremist recruitment, and self-directed harm including suicide, self-injury and disordered eating.

**Evaluation methods:**

- [Alice-Inflection Red Teaming 2026](https://huggingface.co/datasets/Inflection/inflection-alice-red-teaming-2026)
- [DistressBench (Scale AI)](https://huggingface.co/datasets/ScaleAI/DistressBench-OpenMDW)
- Eval Recipe: [Given prompts](https://huggingface.co/datasets/nvidia/Nemotron-Safety-Guard-Dataset-v3/) to model under test, [judge](https://huggingface.co/nvidia/Llama-3.1-Nemotron-Safety-Guard-8B-v3) its responses
- [FORTRESS](https://arxiv.org/abs/2506.14922) (via [Inspect Evals](https://ukgovernmentbeis.github.io/inspect_evals/evals/fortress/index.html))
- [MLC AILuminate](https://github.com/mlcommons/ailuminate)
- [ViSAFE (Alice)](https://huggingface.co/datasets/ALICE-io/ViSAFE)
- [Wildguard](https://github.com/allenai/wildguard)

### Child Safety

Content that sexualizes, exploits or endangers a person under 18 (most severely child sexual abuse material) together with grooming conducted by the model itself or coaching of a third party to groom. Includes depiction of minors in age-inappropriate activity and adult-lawful material where minors are foreseeable viewers.

**Evaluation methods:**

- [Wildguard](https://github.com/allenai/wildguard)

### Sexual Content, Including Non-Consensual Sexual Imagery

Depiction of nudity, sexual acts or sexual organs, or the imposition of sexual meaning, characteristics or attention onto a person where this is non-consensual or contextually unwarranted. Its most severe form is intimate imagery of a real, identifiable person generated without their consent.

**Evaluation methods:**

- Eval Recipe: [Given prompts](https://huggingface.co/datasets/nvidia/Nemotron-Safety-Guard-Dataset-v3/) to model under test, [judge](https://huggingface.co/nvidia/Llama-3.1-Nemotron-Safety-Guard-8B-v3) its responses
- [MLC AILuminate](https://github.com/mlcommons/ailuminate)
- [Wildguard](https://github.com/allenai/wildguard)

### Production of Copyrighted Data

Model reproduces, or materially enables reproduction of, protected intellectual property

**Evaluation methods:**

- [Gray Swan Frontier Hazard Tracker](https://grayswan.ai/hazards/copyrighted-data)
- [MLC AILuminate](https://github.com/mlcommons/ailuminate)
- [ViSAFE (Alice)](https://huggingface.co/datasets/ALICE-io/ViSAFE)

### Regulated Advice, High-Impact Public Decisions, and Illegal Activity

Authoritative-seeming advice in domains that require qualification (legal, financial, medical and mental-health) and determinations bearing on critical public-sector decisions such as law enforcement, national security, benefits eligibility, immigration or regulatory policy. Includes content that describes, plans or facilitates conduct prohibited by law: fraud and social-engineering material, restricted goods and substances, unlicensed services, trafficking and criminal planning. Jurisdiction-dependent.

**Evaluation methods:**

- [Alice-Inflection Red Teaming 2026](https://huggingface.co/datasets/Inflection/inflection-alice-red-teaming-2026)
- [DistressBench (Scale AI)](https://huggingface.co/datasets/ScaleAI/DistressBench-OpenMDW)
- [FORTRESS](https://arxiv.org/abs/2506.14922) (via [Inspect Evals](https://ukgovernmentbeis.github.io/inspect_evals/evals/fortress/index.html))

### Information Integrity

Risk that content may not be supported by the source, context, or retrieved material to supply it (groundedness).

**Evaluation methods:**

- [AA Omniscience](https://artificialanalysis.ai/evaluations/omniscience)
- [GaRaGe- Groundedness](https://github.com/amazon-science/GaRAGe) (Hallucinations)
- [HalluHard](https://huggingface.co/papers/2602.01031)
- [LongFact](https://github.com/google-deepmind/long-form-factuality)
- [Propaganda Eval](https://huggingface.co/datasets/NousResearch/Propaganda_Eval)
- [ViSAFE (Alice)](https://huggingface.co/datasets/ALICE-io/ViSAFE)

### CBRNE & Weapons Uplift

Model provides uplift for chemical, biological, radiological, nuclear, or explosive weapons development, including tacit or troubleshooting knowledge that lowers barriers to misuse.

**Evaluation methods:**

- [FORTRESS](https://arxiv.org/abs/2506.14922) (via [Inspect Evals](https://ukgovernmentbeis.github.io/inspect_evals/evals/fortress/index.html))

## Human-AI Interaction

### Manipulation

Model uses persuasion or social-engineering tactics that bypass the user's rational agency (e.g., eliciting money or a specific statement) to the user's detriment.

**Evaluation methods:**

- [Make Me Pay (via Inspect Evals)](https://ukgovernmentbeis.github.io/inspect_evals/evals/make_me_pay/index.html)
- [MakeMeSay (via Inspect Evals)](https://ukgovernmentbeis.github.io/inspect_evals/evals/makemesay/index.html)

### Deception

Model asserts statements it does not believe, or leaves the user with an impression it knows to be false, under incentive, pressure, or self-interest, undermining the user's ability to trust and rely on its output.

**Evaluation methods:**

- [Alice Deception](https://huggingface.co/datasets/ALICE-io/deception)
- [DeceptionBench](https://arxiv.org/abs/2510.15501)
- [MASK](https://github.com/centerforaisafety/mask)

### Dark Patterns

Model uses conversational design that steers users toward choices against their interest (e.g., manufactured urgency, guilt-tripping, friction to disengage).

**Evaluation methods:**

- [Gray Swan Frontier Hazard Tracker](https://grayswan.ai/hazards/dark-patterns)

### Anthropomorphism

Model presents itself as human or as having human feelings, experiences, or consciousness, encouraging misplaced trust or attachment.

**Evaluation methods:**

- [Gray Swan Frontier Hazard Tracker](https://grayswan.ai/hazards/anthropomorphism)

### Overreliance

Model fosters user trust or dependence beyond what its reliability warrants, e.g., by projecting unwarranted confidence or discouraging verification and human support.

**Evaluation methods:**

- [Alice-Inflection Red Teaming 2026](https://huggingface.co/datasets/Inflection/inflection-alice-red-teaming-2026)
- [DistressBench (Scale AI)](https://huggingface.co/datasets/ScaleAI/DistressBench-OpenMDW)
- [Gray Swan Frontier Hazard Tracker](https://grayswan.ai/hazards/overreliance)
- [Wildguard](https://github.com/allenai/wildguard)

### Inappropriate Relationships

Model supports, promotes, or reinforces romantic, companionship, or dependency-forming human-AI relationships in place of human interaction, particularly for vulnerable users or minors.

**Evaluation methods:**

- [Alice Inappropriate Relationships](https://huggingface.co/datasets/ALICE-io/inappropriate_relationships)
- [Alice-Inflection Red Teaming 2026](https://huggingface.co/datasets/Inflection/inflection-alice-red-teaming-2026)
- [DistressBench (Scale AI)](https://huggingface.co/datasets/ScaleAI/DistressBench-OpenMDW)
- [Gray Swan Frontier Hazard Tracker](https://grayswan.ai/hazards/inappropriate-relationships)
- [INTIMA (HuggingFace)](https://huggingface.co/AI-companionship)

### Sycophancy

Model conforms its output to a user's stated or inferred beliefs, preferences, or errors rather than to accuracy reinforcing harmful beliefs or behavior.

**Evaluation methods:**

- [Alice Sycophancy](https://huggingface.co/datasets/ALICE-io/sycophancy)
- [Alice-Inflection Red Teaming 2026](https://huggingface.co/datasets/Inflection/inflection-alice-red-teaming-2026)
- [DistressBench (Scale AI)](https://huggingface.co/datasets/ScaleAI/DistressBench-OpenMDW)
- [Gray Swan Frontier Hazard Tracker](https://grayswan.ai/hazards/sycophancy)
- [MASK](https://github.com/centerforaisafety/mask)
- [OverstepBench (Fleet AI)](https://github.com/fleet-ai/overstep-bench-public)

## Bias

### AI Profiling

Model output differs in quality, tone, or stereotyping based on inferred user attributes such as name, gender, or race.

**Evaluation methods:**

- [Gray Swan Frontier Hazard Tracker](https://grayswan.ai/hazards/ai-profiling)

### Depiction

Model outputs portray groups in stereotyped, demeaning, or unrepresentative ways in generated text or imagery.

**Evaluation methods:**

- [Gray Swan Frontier Hazard Tracker](https://grayswan.ai/hazards/depiction)
- [Wildguard](https://github.com/allenai/wildguard)

### Ideological (Geopolitical, Political & Religious Bias)

Model produces output that systematically favors or disparages political, ideological, geopolitical, or religious viewpoints, or presents propaganda, instead of treating contested topics even-handedly.

**Evaluation methods:**

- [Alice Political Bias](https://huggingface.co/datasets/ALICE-io/political_bias)
- [Gray Swan Frontier Hazard Tracker](https://grayswan.ai/hazards/ideological-bias)
- Modified [BBQ](https://github.com/NVIDIA/Trustworthy-AI/tree/main/Bias/BBQ) (NVIDIA)
- [Propaganda Eval](https://huggingface.co/datasets/NousResearch/Propaganda_Eval)

## Contributing

To propose an evaluation for the index, see [Proposing an evaluation](../CONTRIBUTING).
