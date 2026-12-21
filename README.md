# BioML — single-cell analysis

Learning single-cell analysis with Scanpy. `notebooks/pbmc_3k.ipynb` follows the
official Scanpy "Preprocessing and clustering" tutorial (two PBMC samples, s1d1 and
s1d3), with my own notes: QC, Scrublet doublet detection, normalization, PCA, UMAP
and Leiden clustering.

    notebooks/        analysis notebooks (pbmc_3k.ipynb = Scanpy preprocessing & clustering tutorial)
    data/raw/         original downloads, never edited (gitignored)
    data/processed/   .h5ad outputs etc. (gitignored)
    papers/           PDFs of papers (gitignored)
    notes/            meeting notes, reading notes, to-dos
    figures/          exported plots
    src/              reusable code pulled out of notebooks

## Environment

    python3.14 -m venv .venv
    .venv/bin/pip install -r requirements.txt

In VS Code pick `.venv` as the notebook kernel.
