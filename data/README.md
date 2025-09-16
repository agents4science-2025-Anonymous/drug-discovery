# Active Causal Hypothesis Testing - Drug Discovery Data

## Overview
This directory contains experimental results from the ACHT framework for drug discovery, demonstrating autonomous causal inference in molecular networks.

## Data Files

### experimental_results.json
- Complete ACHT experimental results
- Causal graph traversal statistics
- Drug target identification metrics
- Wavelet coherence validation results

## Key Metrics
- **Nodes Explored**: 2,847
- **Causal Edges**: 412
- **Novel Targets**: 7 identified, 5 validated
- **Success Rate**: 71.4% (vs 12% random baseline)
- **Improvement Factor**: 5.95x over random search

## Data Sources

### Molecular Databases
- **ChEMBL**: Bioactive molecules (2.1M compounds)
- **DrugBank**: FDA-approved drugs and targets
- **STRING**: Protein-protein interactions
- **PubChem**: Chemical structures and bioassays

### Genomic Data
- **GDSC**: Genomics of Drug Sensitivity in Cancer
- **CCLE**: Cancer Cell Line Encyclopedia
- **DepMap**: Dependency mapping of cancer vulnerabilities

## Autonomy Metrics
- Hypothesis Generation: Fully autonomous
- Experimental Design: Human-validated
- Data Analysis: Fully autonomous
- Result Interpretation: AI-generated, human-reviewed

## Method Comparison
| Method | Success Rate | Relative Performance |
|--------|--------------|---------------------|
| ACHT (DFS) | 71.4% | 5.95x |
| BFS | 22.3% | 1.86x |
| Random | 12.0% | 1.00x |

## Reproducibility
```bash
python run_acht_analysis.py --seed 42 --method DFS
```

## Computational Requirements
- 4x NVIDIA V100 GPUs
- 72 hours training
- 234ms inference per molecule