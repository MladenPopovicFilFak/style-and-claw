# \# Style and Claw: Computational Stylistics of Gene Wolfe’s Imaginary English

# 

# This repository contains analysis code and derived outputs supporting the manuscript

# “Style and Claw: Computational Stylistics of Gene Wolfe’s Imaginary English”.

# 

# \## Scope

# Primary focus: reviewer-targeted onboarding measures

# \- CFS (Common-Frequency Share)

# \- avgIDF (average inverse document frequency in local context)

# \- Hctx (context entropy)

# 

# Robustness checks are reported across three baselines:

# 1\) contemporary\_wikitext (general contemporary English proxy)

# 2\) modern\_worldbuilding (modern genre fiction cohort)

# 3\) classic\_protoSF (classic proto–science fiction cohort)

# 

# \## What’s included

# \- Reproducible notebook(s): `notebooks/`

# \- Derived results (tables): `data/derived/`

# \- Figures: `figures/`

# 

# \## What’s NOT included (copyright)

# Copyrighted source texts (EPUB novels) are not redistributed.

# To reproduce from scratch, you must supply your own local EPUB folders.

# WikiText is downloaded via HuggingFace `datasets` at runtime.

# 

# \## How to reproduce (outline)

# 1\. Create a Python environment with the notebook dependencies (see notebook import cells).

# 2\. Copy `config/paths.example.yaml` → `config/paths.yaml` and edit local paths.

# 3\. Run the notebook in `notebooks/`.

# 

# \## Derived outputs

# Key derived outputs are stored in `data/derived/`, including:

# \- onboarding\_COMBINED\_original\_and\_reviewer.csv

# \- onboarding\_split\_sweep\_total10.csv

# \- entropy\_trajectory\_occ\_by\_k\_K12.csv

# 

# \## License

# MIT (code). Text data not redistributed.



