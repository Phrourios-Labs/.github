<p align="center"><img src="assets/banner.svg" alt="Phrourios Labs" width="100%"></p>

<h1 align="center">Phrourios Labs</h1>

<p align="center"><strong>A research lab for discovery.</strong></p>

<p align="center">
  <a href="https://labs.phrourios.com/"><img alt="Website" src="https://img.shields.io/badge/website-labs.phrourios.com-F7B83D"></a>
  <a href="mailto:contact@phrourios.com"><img alt="Contact" src="https://img.shields.io/badge/contact-email-9DA2A8"></a>
</p>

Phrourios Labs is the research division of Phrourios Security. We take advanced, forward-facing
ideas from fiction toward measured reality. No topic is excluded in advance. Every idea has to
earn its next step with a measurement.

We build where three skills meet: AI and large language models, the systems and hardware we run
ourselves, and the security practice of Phrourios. A language model may propose, rank or explain.
A tested rule decides anything that touches a machine, a person or a network.

## How a project moves

| Gate | Artifact | Passes when |
| --- | --- | --- |
| G0 | Concept note | The capability, the problem and the question are written down. |
| G1 | Model | A deterministic model of the core decision has tests and a bench plan. |
| G2 | Bench rig | A rig on synthetic or recorded data has a measured baseline and stated uncertainty. |
| G3 | Measured prototype | A prototype meets a stated requirement, with its limits written down. |
| G4 | External review | Someone outside the lab reproduces the result, and it is published. |

A project stays at the lowest gate it has passed. A failed measurement is kept with a dated note.

## Limits

No weapons or targeting. No human implants. No medical claims. No live targets. Every actuator has
a mechanical stop, and every autonomous agent has a kill switch that does not depend on the agent.

## Projects

The current projects are listed on [labs.phrourios.com](https://labs.phrourios.com/projects/).
Repositories in this organization stay private until a project passes its gate and is published.

## Model releases

We also publish open-weight models on [Hugging Face](https://huggingface.co/Phrourios). Every release
is a re-quantization built with our own importance matrix: we measure a domain corpus with
`llama-imatrix`, then spend precision on the tensors that carry behavior. No training, no merges and
no weight edits beyond the parent model's. The calibration mix, the per-tensor precision policy, the
measured sizes and the eval runs are printed in the model card, so a tier can be rebuilt with stock
[llama.cpp](https://github.com/ggml-org/llama.cpp).

| release | tiers | parent | card |
| --- | --- | --- | --- |
| Qwen4-35B-A3B-Blackweave | Q6_K, Q4_K_M, IQ2_M, IQ1_M | `sergiogmn/Qwen4-35B-A3B-Cyber` | [model card](https://huggingface.co/Phrourios/Qwen4-35B-A3B-Blackweave) |

Downloads need a logged-in Hugging Face account; access requests approve by themselves. Weight files
carry the parent model's license (Apache-2.0 above). Recipes, tools and research notes are
AGPL-3.0-or-later and reach this organization through the same gates as everything else.

## Contact

- Web: [labs.phrourios.com](https://labs.phrourios.com/)
- Email: [contact@phrourios.com](mailto:contact@phrourios.com)
- Security reports: [security@phrourios.com](mailto:security@phrourios.com)

<sub>Phrourios Labs is a division of Phrourios Security, a trade name of Soteria Solutions LLC.
Project names are working names. © 2026 Phrourios Security.</sub>
