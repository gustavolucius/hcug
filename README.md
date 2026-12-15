# HCUG: History-Conditioned Ultimatum Game
Official repository for **From Behavioral Evidence to Strategic Decisions: Evaluating LLMs in the Ultimatum Game**, accepted at AAAI 2027 (Main Track).

**Authors:** Gustavo Lúcius Fernandes, Klara Narumi de Hamada Maia, and Pedro O. S. Vaz-de-Melo  
**Affiliations:** Universidade Federal de Minas Gerais (UFMG) and Instituto Kunumi

## Overview

HCUG is a framework for evaluating how large language models (LLMs) translate historical evidence about responder behavior into strategic decisions under incomplete information.

In a controlled Ultimatum Game setting, an LLM observes a multi-round negotiation history and makes a single subsequent offer. The responder's underlying behavioral mechanism and internal state are not disclosed to the model. Decisions are evaluated against episode-specific full-information optimal offers and four categories of baselines: simple heuristics, per-history logistic regression, acceptance-trained models, and oracle-trained models. All baselines rely exclusively on observable information at inference time, with oracle supervision restricted to training and validation.

HCUG distinguishes four dimensions of evaluation:

- **Decision quality:** offer error and expected regret, with acceptance probability as a complementary metric.
- **Empirical risk orientation:** positioning of offers relative to observed acceptance and rejection evidence.
- **Behavioral adaptation:** sensitivity to strategically relevant changes in responder profiles.
- **Social robustness:** sensitivity to social descriptors that do not affect responder behavior or the optimal offer.

## Dataset and experiments

The study includes 9,600 synthetic negotiation histories, with 15, 25, or 35 rounds, spanning four behavioral families: Fairness (FS), Reference (REF), Trust (TRUST), and Aspiration (ASP).

Six pretrained LLMs are evaluated alongside heuristic and learning-based baselines. The full-information oracle provides a reference for optimality, rather than a decision rule available to models at inference time.

## Key findings

- Decision quality and risk orientation vary across models and behavioral families.
- Historical information improves decision quality for some models, but its benefits are not uniform.
- Models respond selectively to relevant behavioral changes and typically adjust their offers less than the full-information reference suggests.
- Strategically irrelevant social cues can shift offers farther from the optimal policy.
- Per-history logistic regression outperforms all six evaluated LLMs in aggregate mean absolute error and expected regret.

## Resources

| Resource | Description | Link |
| --- | --- | --- |
| Paper | Main paper accepted at AAAI 2027 | [PDF](paper/paper.pdf) |
| Supplementary Material | Extended methodology and additional results | [PDF](supplementary/supplementary.pdf) |
| Source Code | Framework implementation and experimental code | [Code](src/) |
| Dataset | Negotiation histories and associated metadata | [Data](data/) |
| Reproducibility | Instructions for reproducing the experiments | [Guide](REPRODUCIBILITY.md) |

## Citation

If you use HCUG in your research, please cite:

```bibtex
To be added
```

## Contact

For questions about HCUG, contact Gustavo Lúcius Fernandes at gustavo.lucius@dcc.ufmg.br.
