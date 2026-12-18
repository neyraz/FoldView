<p align="center"><img src="logo.svg" width="96" alt="FoldView logo"></p>

# FoldView

Protein structure figures and movies from AlphaFold, with their confidence scores. A single HTML page that runs in the browser: nothing to install, and your files never leave your computer.

**Open the app:** https://neyraz.github.io/FoldView/  ·  Link straight to a protein: `https://neyraz.github.io/FoldView/#P0A6F5`

## What it does

**Get a structure**
- **Fetch** a single-protein model from AlphaFold DB by UniProt accession or gene name + organism.
- **Open my prediction**: drop an AlphaFold Server `.zip`, a ColabFold folder, `.cif` / `.pdb` files with their `.json` scores, or a saved FoldView session.
- **AlphaFold Server links**: copy sequences or FASTA, or download a job file (`.json`) to upload with “Upload JSON” on AlphaFold Server.

**The workspace**
- Side panel sorted into four tabs: **Load**, **Style**, **Analyse** and **Export**. Hide it with the panel button on the 3D view (or press `[`).
- Quick buttons on the 3D view: show/hide panel, reset view, orient, play/stop spin, undo, redo, sequence bar, label tool, measure, full screen and save PNG.
- A colourful **sequence bar**: residues tinted in the current colours, a pLDDT strip, interface residues underlined, highlights outlined, UniProt features as a strip. Hover to light a residue up in 3D, click to zoom, drag to highlight.
- The hover label shows your chain names (not A, B, C), the residue and its pLDDT.
- A built-in **guide** (button in the top bar) explains every feature and every score.
- **Recently opened**: the last eight structures, with their colours, labels and view, kept in this browser.

**Judging a predicted complex**
- ipTM, pTM, mean pLDDT, ranking score and chain-pair ipTM, with plain-language explanations.
- **ipSAE** (Dunbrack 2025) and **pDockQ** (Bryant 2022) calculated per chain pair, plus interface PAE and **buried surface area** (Shrake–Rupley).
- **Score many predictions at once**: drop in a set of AlphaFold Server jobs and get one sortable table of ipTM, ipSAE, pDockQ, iPAE, interface size and pLDDT. Click a row to open that prediction; copy the table into Excel.
- Interactive per-residue pLDDT plot and PAE plot: drag across either to highlight those residues in 3D.
- **Domains from the PAE plot**: graph clustering turns the blocks on the PAE diagonal into a list of rigid units, with a colouring to match.
- Compare models: superpose all 5 AlphaFold Server models, see RMSD, overlay them, colour by how much each residue moves.
- **Compare with an experimental structure**: fetch any PDB entry, match the chains by sequence, superpose, and colour your model by how far it sits from the experiment.

**Interfaces, pockets and mutations**
- Interface finder with a contact distance you choose, per-pair scores, and residue lists.
- **Contacts table**: residue pairs, closest atoms, distance, PAE and the **kind of contact** (salt bridge, hydrogen bond, stacking, hydrophobic, close contact). Click a row to show that pair in 3D with side chains, a coloured distance line and labels. Copy it all into Excel.
- **Ligand pockets**: the residues lining each ligand or ion, with distances.
- **Mutation planner**: type `R334A, TsaE:Y88F`; FoldView checks them against the structure, reports pLDDT, how exposed each residue is and what it touches, and marks them in 3D.
- **UniProt features**: domains, active sites, binding sites and more, on the sequence bar and in a list.
- Measure distances between atoms.

**Make the figure**
- One-click **figure presets**: Publication, Cartoon on white, AlphaFold confidence, Interface close-up, Illustration, Dark slide.
- Name and colour each chain; a **see-through slider** per chain; **colour presets** including journal styles (Nature/NPG, Science/AAAS, NEJM, Lancet, JAMA, JCO), colour-blind safe sets (Okabe–Ito, Paul Tol), Tableau 10, ColorBrewer, PyMOL classic and greys.
- Surface, cartoon, both or spheres; soft-shadow, outlined or studio lighting; depth fog; any background.
- Colour by chain, pLDDT, rainbow, hydrophobicity, residue type, AlphaFold 3 contact probability, model agreement, PAE blocks, difference from a PDB entry, or **your own per-residue data** pasted in, with a choice of colour scales.
- Labels: chain names (adjustable size, optional boxes), residues you type or click, highlighted residues, all interface residues; four text styles.
- Highlight residue ranges, with side chains as sticks. Undo, redo, reset; light and dark themes.

**Export**
- PNG up to 4000 × 3000, transparent background, trimmed to the molecule, optional legend.
- **Arrows and text** placed by clicking on the view, saved into images, movies and sessions.
- **Saved views**: name camera angles, jump back to them, render them all as PNGs in one `.zip`, or fly through them in a movie.
- Spinning, rocking or fly-through **MP4 movie** (720p, HD or 4K) on any background colour, and an **animated GIF with a see-through background** for slides with a picture behind.
- PNGs of all models in one `.zip`, PAE and pLDDT plot images, and a session file holding everything (structure, scores, names, colours, highlights, labels, mutations, views, arrows and your pasted data).
- Installable as a desktop app, and works offline after the first visit.

**Light on memory**
- The structure is kept as a compact file and handed to the viewer once: changing style, colours or labels rebuilds the picture without re-reading the model.
- Large data (PAE matrices, atom lists) is kept only for the model on screen.
- “Faster drawing” lowers shadow quality on screen for slow laptops; saved images and movies always use full quality.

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
