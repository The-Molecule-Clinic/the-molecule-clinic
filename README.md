# The Molecule Clinic

**[Registered supplier on Scientist.com · Request a computational research quote](https://app.scientist.com/domain_switcher?redirect=/providers/the-molecule-clinic)**

## OpenPharma Studio

**Computational screening and reporting for early-stage research.** OpenPharma Studio helps research teams decide which compounds to review or test next by turning a screening brief into a ranked shortlist and a report that explains how it was produced.

### What a pilot delivers

| Scope | Deliverables |
| --- | --- |
| One target, up to 50 compounds | Ranked results, selected visualizations, a PDF report, and supporting data files with scoring settings and a checksum manifest |

Reports separate computational predictions from experimental evidence and document limitations. Docking scores are not measured binding affinities. These results are for research use only.

### Portfolio examples

**[Open the sample scientific report (PDF)](https://github.com/The-Molecule-Clinic/the-molecule-clinic/blob/main/OpenPharma_Sample_Scientific_Report.pdf)** · [Docking overview](https://github.com/The-Molecule-Clinic/the-molecule-clinic/blob/main/Molecular_Docking.png) · [Predicted binding-pocket contacts](https://github.com/The-Molecule-Clinic/the-molecule-clinic/blob/main/Binding_Pocket.png)

![Virtual screening benchmark showing predicted rankings and the predefined criteria](https://raw.githubusercontent.com/The-Molecule-Clinic/the-molecule-clinic/main/Virtual_Screening.png)

### What the benchmark showed

In one public-data screening benchmark, all 50 compounds were scored. Two of the five known actives ranked in the top five, and ROC AUC was 0.67. The run did not meet the predefined acceptance criteria. It demonstrates the ranking and reporting workflow, not validated predictive performance. The sample docking report illustrates a separate run.

**Discuss a pilot:** [Message Valerii Vitalievich on LinkedIn](https://www.linkedin.com/in/valerii-vitalievich-479a7540a/) with a non-confidential outline of your target, compound set size, and the decision the results should help you make.

## Other engineering work

- **Maitotoxin:** an earlier molecular-geometry demonstration, separate from OpenPharma's screening benchmark. The following visualization is a computational result, not an experimentally validated structure.
- **Adaptive control:** [MITIAR-OMEGA](https://github.com/The-Molecule-Clinic/MITIAR-OMEGA), a documented CPU-only MuJoCo cartpole experiment under changing dynamics.
- **Chip design:** SKY130 RTL synthesis and gate-level verification.

<details>
<summary>Earlier molecular-geometry illustration</summary>

<img width="620" alt="Maitotoxin computational molecular-geometry illustration" src="https://github.com/user-attachments/assets/c74a447c-b61a-4899-9c2b-1a12d1a62459" />

</details>

This repository is a public portfolio, not a source-code release.

## Engineering portfolio

Selected project summaries. This page does not release source code, model weights, design files, or licenses.

| Project | What it does | Evidence and limits |
| --- | --- | --- |
| [MITIAR-OMEGA](https://github.com/The-Molecule-Clinic/MITIAR-OMEGA) | CPU-based adaptive control research | Public MuJoCo cart-pole case study; simulation, not a hardware safety claim. |
| IP-ENGINE | Local Verilog drafting and lint feedback | Prototype; lint feedback does not establish functional correctness. |
| MoleculeClinic_Silicon | Digital geometry scoring demonstrator | RTL simulation on synthetic inputs; no docking or silicon claim. |
| MDI | Exact coefficient computation research | Arithmetic tests; no claim of end-to-end formal verification. |
| NeuroMac | ChaCha20 RTL reference case | A standard known-answer simulation; not a security audit or certification. |
| HistoryLab | Research workflow for residuals and uncertainty | Synthetic null controls and signal injection; no experimental discovery claim. |
| AI-Chip-Design-Lab | SKY130 design and verification workflow | RTL simulation and preliminary synthesis and timing estimates; no physical signoff claim. |

**FPGA/RTL verification pilot:** For one small digital block, the deliverables are a self-checking simulation, replayable run instructions, and a short coverage and findings report. [Get in touch in writing](https://www.linkedin.com/in/valerii-vitalievich-479a7540a/) with a non-confidential interface summary and one acceptance scenario.
