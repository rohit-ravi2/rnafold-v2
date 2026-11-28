# RNAFold-v2

My working notebooks for the Stanford RNA 3D Folding Kaggle competition: predict the 3D coordinates of an RNA molecule from its sequence. The repo has two tracks that share one evaluation stack. The first runs RNAPro, a diffusion-based structure model, with MSAs and RibonanzaNet2 features on the 28 competition test sequences. The second is a template-based folding pipeline that I built from scratch over a bank of 9,564 RNA structures from the PDB.

## Competition standing

- **Final Kaggle rank and score:** not recorded in this repository or in my notes, so I am not stating one.
- **What I built:** a working local pipeline: RNAPro inference on the competition test sequences (125 samples for 24 targets),
  a sequence-aligned TM-score scorer against RCSB structures, and a 45-stage template-based folder over 9,564 PDB RNAs.
- **What worked:** running a 488M-parameter diffusion model inside 8 GB, and making every template stage independently
  inspectable and switchable.
- **What didn't:** the first TM-align harness run could not parse the converted predictions (the CSVs record failures, not
  scores), and the template bank contains sequences identical to my local targets, so its stage benchmarks are not a held-out
  estimate. I do not claim a competitive score from this repo.
- **Lesson:** build the leakage-free held-out comparison (drop each target and its homologs from the bank) before benchmarking.

## What's here

| Notebook | What it does |
|---|---|
| `pipeline1.ipynb` | Environment bring-up for RNAPro: rebuilds the PDB Chemical Component Dictionary cache (about 49.6k components), then runs a single-target inference end to end and checks the output CIFs in py3Dmol. |
| `pipeline2.ipynb` | Full RNAPro inference on the 28 test sequences (MSA on, RibonanzaNet2 on, 2 recycles, 8 diffusion steps, max length 500). It writes 125 sampled structures for 24 targets, with per-sample confidence JSONs (pLDDT, pTM, ranking score). |
| `evaluation.ipynb` | Scoring harness: pulls the reference structures from RCSB, converts mmCIF to PDB, compiles TM-align from `TMalign.cpp`, scores every sample against its target and keeps the best per target. Results land in `evaluation/results/`. |
| `pipeline3.ipynb` | First in-Python structural comparison: backbone extraction, Kabsch superposition, RMSD and an approximate TM-score per sample. It also indexes 5,716 training sequences and the PDB template bank. |
| `pipeline4.ipynb` | Moves from atom clouds to residue-level geometry and starts template retrieval: a parallel, resumable template database build, sequence embeddings and a GPU FAISS index. |
| `pipeline5.ipynb` | The template-based folder, 45 stages, with no neural network involved. See below. |

`*.pdf` files are rendered copies of the matching notebooks, so you can read them without Jupyter.

## Pipeline5, the template-based folder

Every stage writes an artifact you can inspect, and every expensive stage is cached behind a rebuild flag, so a full run can be resumed. The stages:

1. **Canonical parsing.** Each mmCIF is reduced to one residue record per nucleotide (P, C4', C1' backbone atoms). Nonstandard residue names map to A/U/G/C, and residues that can't be mapped stay in as `N` with a mask, so they aren't silently dropped.
2. **Template bank.** All 9,564 PDB RNA structures are parsed in parallel and audited (length distribution, unknown residues, mask quality) before anything uses them.
3. **Retrieval.** Each template gets a hybrid feature vector (composition, k-mer fingerprints, run-length statistics, secondary-structure proxies). The vectors are standardized and indexed with FAISS on the GPU. The index is sanity-checked by self-retrieval.
4. **Coordinate transfer.** For each target, the query sequence is aligned to each top-k template, and template coordinates are copied onto the aligned query residues. Each candidate gets a coverage score.
5. **Fusion and repair.** Candidates are fused into a weighted consensus with per-residue confidence. Gaps are detected and filled by interpolation, then light smoothing and a pseudo-backbone spacing correction are applied.
6. **Refinement stack (stages 35–45)**, each benchmarked on its own so I could see which ones helped:
   - Kabsch superposition of candidates into a shared frame before fusing.
   - Distogram consensus reconstruction.
   - A recycling loop that reweights templates by how well they agree with the current structure.
   - Fragment repair of low-confidence segments from a 7/9/11-mer fragment library.
   - Motif-aware refinement for GNRA, UNCG and CUUG-like tetraloops.
   - A contact-graph topology constraint.
7. **Export.** Validity checks (finite coordinates, full length, radius of gyration) run before the predictions are written in long submission format.

## Running it

The notebooks expect this layout under the project root:

```
competition/            # Kaggle data: train/test sequences, MSA/, PDB_RNA/
checkpoints/            # RNAPro checkpoint (rnapro-public-best.ckpt)
ribonanza2/             # RibonanzaNet2 checkpoint
RNAPro/                 # RNAPro source checkout; predictions go to RNAPro/output/
evaluation/             # reference structures, converted PDBs, results/
cache/                  # pipeline4/5 caches (template DB, features, FAISS index)
```

`pipeline3`–`pipeline5` resolve paths from `Path.cwd()`, so start Jupyter from the project root. `pipeline1`, `pipeline2` and `evaluation` set a `BASE` path in their first cells, which you need to point at your own checkout. TM-align builds with `g++ -O3 -o evaluation/TMalign evaluation/TMalign.cpp`.

Main dependencies: PyTorch with CUDA, `faiss-gpu`, Biopython, RDKit (for the CCD cache), pandas, matplotlib, py3Dmol. I ran everything on a single RTX 4060 Ti (8 GB). For RNAPro that meant `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True` and a 500-nt length cap.

## Data and weights

None of the data or weights are in this repo.

- Competition data (sequences, MSAs, PDB_RNA template structures): the [Stanford RNA 3D Folding](https://www.kaggle.com/competitions/stanford-rna-3d-folding) page on Kaggle.
- Reference structures for local scoring: downloaded by `evaluation.ipynb` from RCSB (`https://files.rcsb.org/download/<PDB_ID>.cif`).
- The RNAPro checkpoint and the RibonanzaNet2 weights come from their public releases. They aren't redistributed here, and I no longer keep copies of the checkpoints.

## Notes

- `evaluation/results/` holds the output of the TM-align harness run. In that run TM-align could not parse the converted prediction files, so the CSVs record the samples and the failures, not scores. Later notebooks compute TM-score in Python instead.
- The template bank in `pipeline5` contains entries whose sequences are identical to the local evaluation targets (top-1 retrieval identity is 1.0). Its stage benchmarks are therefore not a held-out estimate, and I don't quote them as one. Any held-out comparison has to drop each target (and close homologs) from the bank first.
- `TMalign.cpp` is the TM-align source from the Zhang lab (Y. Zhang and J. Skolnick, *Nucleic Acids Research* 33:2302, 2005), included unchanged so the harness can compile it.
