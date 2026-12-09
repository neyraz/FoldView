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
- Side panel sorted into four tabs: **Load**, **Style**, **Analyse** and **Export**. Hide it with the panel button on the 3D view (or press `[`) to give the molecule the whole window.
- Quick buttons on the 3D view: show/hide panel, reset view, orient along the main axes, play/stop spin, undo, redo, sequence bar, label tool, measure, full screen and save PNG.
- A colourful **sequence bar** above the 3D view (show or hide it): residues tinted in the current colours, a pLDDT strip, interface residues underlined, highlights boxed. Hover a residue to light it up in 3D, click to zoom to it, drag to highlight a stretch.
- The hover label at the bottom left shows your chain names (not A, B, C), the residue and its pLDDT.

**Make the figure**
- One-click **figure presets**: Publication, Cartoon on white, AlphaFold confidence, Interface close-up, Illustration, Dark slide.
- Name and colour each chain; **colour presets** including journal styles (Nature/NPG, Science/AAAS, NEJM, Lancet, JAMA, JCO), colour-blind safe sets (Okabe–Ito, Paul Tol), Tableau 10, ColorBrewer, PyMOL classic, greys, or your own.
- Surface, cartoon, both or spheres; soft-shadow, outlined or studio lighting; depth fog; any background.
- Colour by chain, pLDDT, rainbow (N → C), hydrophobicity, residue type (acidic, basic, polar, hydrophobic), AlphaFold 3 interface contact probability, or model agreement.
- Fade or hide low-confidence (low pLDDT) regions.
- **Labels**: chain names (adjustable size, optional boxes), any residues you type (`A:334, B:110-115, TsaE:12`) or click with the label tool, every highlighted residue, or all interface residues; four text styles (R334, Arg334, TsaE R334, TsaE Arg334).
- Highlight residue ranges, with side chains as sticks.
- Undo, redo, reset, and settings remembered between visits; light and dark themes.

**Check confidence and contacts**
- ipTM, pTM, mean pLDDT, ranking score and chain-pair ipTM, with plain-language explanations.
- Interactive per-residue pLDDT plot and PAE plot: drag across either to highlight those residues in 3D.
- Interface finder: residues within a chosen distance of another chain, with interface PAE (iPAE) and pLDDT.
- **Contacts table** for each interface: residue pairs, closest atoms, distance and PAE, sorted by distance (3.5 Å or less marked). Click a row to show that pair in 3D with side chains, a distance line and labels; optionally draw the 40 closest contacts or label all interface residues. Copy the whole table into Excel.
- Measure distances between atoms.
- Compare models: superpose all 5 AlphaFold Server models, see RMSD, overlay them, and colour by how much each residue moves.

**Export**
- PNG up to 4000 × 3000, transparent background, trimmed to the molecule, optional legend; copy straight into PowerPoint.
- Spinning or rocking **MP4 movie** (720p, HD or 4K) for PowerPoint (needs a recent Chrome or Edge), on the 3D view’s background, white, black or your slide colour.
- **Animated GIF with a see-through background**, cropped to the molecule, for slides with a picture or coloured background (PowerPoint on Windows cannot show see-through video, but it plays see-through GIFs).
- PNGs of all models in one `.zip`, PAE and pLDDT plot images, and a session file (including labels and clicked contacts) to reopen the exact figure later.
- Installable as a desktop app (Edge or Chrome: “Install app”), and works offline after the first visit.

**Light on memory**
- The structure is kept as a compact file, not as text in memory, and handed to the viewer once: changing style, colours or labels rebuilds the picture without re-reading the model.
- Large data (PAE matrices, atom lists) is kept only for the model on screen.
- “Faster drawing” (Style → Scene) lowers shadow quality on screen for slow laptops; saved images and movies always use full quality.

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
