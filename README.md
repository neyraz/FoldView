# StructView

Protein structure figures from AlphaFold, with their confidence scores. A single HTML file that runs in the browser: nothing to install.

**Open the app:** https://neyraz.github.io/StructView/

## What it does

- **Fetch** a single-protein model from AlphaFold DB by UniProt accession (e.g. `P0A6F5`) or by gene name + organism (e.g. `tsaE Agrobacterium`).
- **Open my prediction**: drop in an AlphaFold Server `.zip`, a ColabFold results folder, or `.cif` / `.pdb` files with their `.json` score files. Files are read in your browser only; nothing is uploaded.
- Name and colour each chain, choose surface, cartoon, both or spheres, and soft-shadow, outlined or studio lighting.
- Colour by pLDDT confidence, highlight residue ranges (for example a C-terminal tail at an interface).
- See ipTM, pTM, mean pLDDT, chain-pair ipTM and an interactive PAE plot.
- Save a PNG (up to 3000 × 3000, transparent background, optional chain-name legend) or copy it straight into PowerPoint.

## Recognised files

| Source | Structure | Scores |
|---|---|---|
| AlphaFold Server (AlphaFold 3) | `fold_<job>_model_N.cif` | `fold_<job>_summary_confidences_N.json`, `fold_<job>_full_data_N.json` |
| Local AlphaFold 3 | `model.cif` | `summary_confidences.json`, `confidences.json` |
| ColabFold (AlphaFold 2) | `*_rank_00N_*.pdb` | `*_scores_rank_00N_*.json` |
| AlphaFold DB | `.cif` / `.pdb` | `*predicted_aligned_error*.json` |

## Built with

- [Mol*](https://molstar.org) viewer (MIT licence), loaded from jsDelivr
- [AlphaFold Protein Structure Database](https://alphafold.ebi.ac.uk) API and [UniProt](https://www.uniprot.org) REST API for the Fetch tab

Predicted structures are models: check pLDDT, PAE and ipTM before drawing conclusions.
