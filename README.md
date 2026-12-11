# # Sequre MPC-GWAS Research

This repository contains two reduced-scale, synthetic-data experiments using the Sequre secure-computation framework.

The research examines:
1. Whether the GWAS workflow can execute through Raw, MHE/Shechi, and MPC/Sequre paths.
2. How modifying an internal MPC phenotype share affects the resulting GWAS association statistics.

The experiments are exploratory and do not constitute a formal evaluation of malicious-secure MPC.

## Original Framework

Sequre: https://github.com/0xTCG/sequre

Recorded framework commit:
a97b9d6bb92dd1be242e0fea2949e879f5701e8f

The experiments use the existing Sequre framework with modified benchmark implementations and synthetic data.

## Experiment 1: GWAS Workflow Proof

Directory: `gwas-workflow/`

This experiment establishes a reduced-scale synthetic reproduction of the GWAS execution workflow associated with the Figure 7 benchmark.

The saved configuration specifies:
- 64 individuals per data party
- 256 SNPs
- 2 covariates
- 2 PCA components

The experiment preserves three execution paths:
- Raw: Unprotected reference computation
- MHE: Multiparty homomorphic encryption through Shechi
- MPC: Secret-sharing-based computation through Sequre

### Files

- `config/benchmark.codon`: Saved benchmark implementation.
- `config/gwas.toml`: Saved experimental configuration.
- `outputs/raw/`: Raw association outputs.
- `outputs/mhe/`: MHE association outputs.
- `outputs/mpc/`: MPC association outputs.
- `run.log`: Execution log.

This is a controlled synthetic adaptation, not an exact reproduction of the original paper's dataset size or complete performance benchmark.

## Experiment 2: +1.0 Internal-Share Perturbation

Directory: `share-implant/`

This experiment investigates how a deliberate modification to one internal phenotype share affects MPC-GWAS results.

The modified benchmark is:

`benchmark.share-tamper.codon`

The experiment modifies the internal MPC phenotype share at global index 32, corresponding to the first individual in CP2's partition.

The modification adds an encoded value of +1.0 after secret sharing.

This is not equivalent to modifying the original plaintext phenotype before sharing.

### Experimental Design

Five synthetic datasets were evaluated.

Each replicate contains:
- A control execution without share modification.
- A tampered execution with the +1.0 modification.
- GWAS association outputs.
- A comparison of the two executions.

The paired executions allow the effects of the modification to be examined within each replicate.

### Results

| Replicate | SNPs Changed | Mean Absolute Difference | SNP 101 Rank |
|---|---:|---:|---|
| 1 | 256/256 | 0.022927 | 1 to 1 |
| 2 | 256/256 | 0.025311 | 1 to 1 |
| 3 | 256/256 | 0.019980 | 1 to 1 |
| 4 | 256/256 | 0.027377 | 1 to 1 |
| 5 | 256/256 | 0.027219 | 1 to 1 |

All 256 reported association statistics changed in every replicate.

However, SNP 101 remained ranked first in all five control and tampered comparisons.

The results demonstrate measurable sensitivity of the GWAS output to an internal-share modification, without demonstrating displacement of the top-ranked association.

### Files

- `benchmark.share-tamper.codon`: Modified benchmark implementation.
- `control/`: Preserved control execution.
- `tampered/`: Preserved tampered execution.
- `replication/datasets/`: Five synthetic datasets.
- `replication/replicate_01/` through `replicate_05/`: Paired execution logs, association outputs, and comparison summaries.

## Reproducibility Metadata

Directory: `metadata/`

This directory preserves information about the original Sequre framework version and execution environment.

The repository contains experimental artifacts and source snapshots. It is not a standalone installation of Sequre. Reproduction requires the compatible upstream framework and its dependencies.

## Limitations

- All experiments use reduced-scale synthetic data.
- The GWAS workflow proof is not an exact full-scale reproduction of Figure 7.
- The internal-share perturbation is an experimental fault injection, not a formal malicious-security test.
- The five replicates are exploratory and do not establish general statistical robustness.
- The experiments do not demonstrate formal security against colluding or malicious participants.
- The observed association changes do not establish that the top-ranked SNP was displaced.

## Attribution

The original Sequre framework was developed by its respective authors and contributors.

Original repository:
https://github.com/0xTCG/sequre

The experimental modifications and results in this repository are separate research artifacts built using that framework.
