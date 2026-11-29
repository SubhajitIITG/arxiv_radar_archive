# Flavor Radar – archive

Long-term data store for **[Flavor Radar](https://subhajitiitg.github.io/arxiv_radar/)**: hep-ph / hep-ex / hep-lat papers from arXiv.

| Path | Content |
|---|---|
| `data/papers/YYYY-MM.json` | papers in the research areas (flavor, EFT, neutrino, dark matter, baryogenesis), 2000–2015 |
| `data/other/YYYY-MM.json` | all other hep-ph/ex/lat papers, 2000 – May 2026 ("Full arXiv") |
| `data/index/`, `data/index_other/` | compact per-year search indexes |
| `data/stats.json`, `data/index.json` | monthly statistics and month lists |

Newer papers in the research areas (2016 onwards) and all daily updates live in the main repository,
[SubhajitIITG/arxiv_radar](https://github.com/SubhajitIITG/arxiv_radar). The app reads this archive automatically.
Built with `scripts/archive.py` from the main repository. No PDFs are stored; papers link to arxiv.org.
