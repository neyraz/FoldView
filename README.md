<p align="center"><img src="logo.svg" width="96" alt="FoldView logo"></p>

# FoldView

Protein structure figures and movies from AlphaFold, with their confidence scores. A single HTML page that runs in the browser: nothing to install, and your files never leave your computer.

**Open the app:** https://neyraz.github.io/FoldView/  ·  Link straight to a protein: `https://neyraz.github.io/FoldView/#P0A6F5`

## What it does

**Get a structure**
- **Fetch** a single-protein model from AlphaFold DB by UniProt accession or gene name + organism.
- **Open my prediction**: drop an AlphaFold Server `.zip`, a ColabFold folder, `.cif` / `.pdb` files with their `.json` scores, or a saved FoldView session.
- **AlphaFold Server links**: copy sequences or FASTA, or download a job file (`.json`) to upload with “Upload JSON” on AlphaFold Server.

**Make the figure**
- Name and colour each chain; colour presets (pastel, colour-blind safe, journal, bold, or your own).
- Surface, cartoon, both or spheres; soft-shadow, outlined or studio lighting; depth fog; any background.
- Colour by chain, pLDDT, rainbow (N → C), hydrophobicity, AlphaFold 3 interface contact probability, or model agreement.
- Fade or hide low-confidence (low pLDDT) regions.
- Highlight residue ranges, with side chains as sticks and 3D labels; chain labels.
- Measure distances between atoms.
- Undo, reset, and settings remembered between visits; light and dark themes.

**Check confidence**
- ipTM, pTM, mean pLDDT, ranking score and chain-pair ipTM, with plain-language explanations.
- Interactive per-residue pLDDT plot and PAE plot: drag across either to highlight those residues in 3D.
- Interface finder: residues within a chosen distance of another chain, with interface PAE (iPAE) and pLDDT, and a contacts table you can paste into Excel.
- Compare models: superpose all 5 AlphaFold Server models, see RMSD, overlay them, and colour by how much each residue moves.

**Export**
- PNG up to 4000 × 3000, transparent background, trimmed to the molecule, optional legend; copy straight into PowerPoint.
- Spinning or rocking **MP4 movie** (720p, HD or 4K) for PowerPoint (needs a recent Chrome or Edge).
- PNGs of all models in one `.zip`, PAE and pLDDT plot images, and a session file to reopen the exact figure later.
- Installable as a desktop app (Edge or Chrome: “Install app”), and works offline after the first visit.

## Recognised files

| Source | Structure | Scores |
|---|---|---|
| AlphaFold Server (AlphaFold 3) | `fold_<job>_model_N.cif` | `fold_<job>_summary_confidences_N.json`, `fold_<job>_full_data_N.json` |
| Local AlphaFold 3 | `model.cif` | `summary_confidences.json`, `confidences.json` |
| ColabFold (AlphaFold 2) | `*_rank_00N_*.pdb` | `*_scores_rank_00N_*.json` |
| AlphaFold DB | `.cif` / `.pdb` | `*predicted_aligned_error*.json` |

## Built with

- [Mol*](https://molstar.org) viewer (MIT licence) and [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) (MIT licence), loaded from jsDelivr
- [AlphaFold Protein Structure Database](https://alphafold.ebi.ac.uk) API and [UniProt](https://www.uniprot.org) REST API for the Fetch tab

Predicted structures are models: check pLDDT, PAE and ipTM before drawing conclusions.
