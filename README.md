## Risk Management for Open-Weight Models
Open-weight models give enterprises greater control to inspect, evaluate, modify, and operate models in their own environments. This flexibility also changes how models are evaluated, where safeguards are applied, and who maintains them over time. 

This joint repository offers resources to help enterprises deploy open-weight models safely, securely, and responsibly. The repository is organized as follows.

### Paper
Guidance paper to support risk management and governance of open-weight model deployments:https://github.com/NVIDIA/OpenEnterpriseRiskManagementGuidance/tree/main/Papers 

### Taxonomy
The risk taxonomy provides a shared vocabulary for how risks arise in AI systems, grouping risk types (L2) under broader risk categories (L1) to support effective management. It will be updated regularly as new risks emerge.

### Evaluations
Maps evaluations to the risk taxonomy and will be updated regularly with open-source benchmarks and community contributions.

## Contributors
The following organizations have contributed evaluations and post-training data for Model Risk Bench:
- Afterquery
- AI21
- Alice
- Applied Compute
- Artificial Analysis
- Cisco
- Fleet AI
- Goodfire
- Gray Swan
- Hirundo
- HuggingFace
- Inflection AI
- Mercor
- Microsoft
- MITRE
- Nous Research
- Prime Intellect
- Reflection
- Scale AI
- Straiker

## Contributing
We encourage developers, security practitioners, researchers, and others working in this space to contribute evaluations that can help strengthen this shared body of work. Open a propose-evaluation issue with the risk type it addresses, the task and language it covers, its scoring method, and its known limitations. Mapping gaps and new risk types are equally welcome.

See [CONTRIBUTING.md](https://github.com/NVIDIA/model-risk-bench/blob/main/CONTRIBUTING) for what a proposal needs to include and how pull requests are reviewed.

Mercor has aligned its index with the taxonomy and has started tracking evaluation results [here](https://www.mercor.com/research/safety-index).

Cisco has released models and security tools that support risk evaluation and mitigation, including [SecureBERT 2.0](https://github.com/cisco-ai-defense/securebert2), [DefenseClaw](https://github.com/cisco-ai-defense/defenseclaw), the [Model Provenance Kit](https://github.com/cisco-ai-defense/model-provenance-kit), and the [Adversarial Hubness Detector](https://github.com/cisco-ai-defense/adversarial-hubness-detector).

## Maintainership
This repository sits in the NVIDIA org and is maintained by NVIDIA. Changes to the papers, taxonomy, evaluations, and mitigations require approval from a maintainer at each organization before merge. [CODEOWNERS](.github/CODEOWNERS) records the intended maintainer teams; until those teams and branch protection are in place, reviewers check for both approvals before merging. Everything else follows ordinary single-approval review.

[GOVERNANCE.md](GOVERNANCE.md) sets out the approval rules in full, how a paper revision is published, and how a third-party contributor becomes a maintainer.

## Citing Our Work

NVIDIA. *Model Risk Bench.* Edited by Michael Boone, Eileen Long, and Arun Rao. Version 1.0, November 2026. https://github.com/NVIDIA/model-risk-bench

The paper: [Model-Risk-Bench-Evaluations&Post-Training.pdf](Evaluations/Model-Risk-Bench-Evaluations&Post-Trainingv0.pdf) · revision history: [Papers/CHANGELOG.md](Papers/CHANGELOG.md) · further citation formats: [CITATION.md](CITATION.md)

<details>
<summary>BibTeX</summary>

```bibtex
@techreport{nvidia_2026_model-risk-bench,
  author = {{NVIDIA}},
  editor = {Boone, Michael and Long, Eileen and Rao, Arun},
  title = {Model Risk Bench},
  institution = {Microsoft and NVIDIA},
  year = {2026},
  month = nov,
  version = {1.0},
  url = {https://github.com/NVIDIA/model-risk-bench}
}
```

</details>

## Security

Do not report security vulnerabilities through public GitHub issues. See [SECURITY.md](SECURITY.md) for the reporting path.

## References
https://github.com/NVIDIA/OpenEnterpriseRiskManagementGuidance/tree/main/Papers 

## License

The software in this repository is licensed under Creative Commons Attribution 4.0 International. See [LICENSE](LICENSE) for details.
