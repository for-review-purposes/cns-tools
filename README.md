# Data Analysis Tools for CNS (cns-tools).

This repository contains tools for analyzing [CNS](https://github.com/for-review-purposes/cns-engine/) logs.

Tools under construction, deprecation, or otherwise irrelevant have been redacted in the anonymization process -- directory structure has been retained for compatibility.

## R-Tools
(not to be confused with [RTools](https://cran.r-project.org/bin/windows/Rtools/) for building R packages)

### logAnalysis

A set of tools for belief and pace analysis of CNS logs.
- `library.R`: contains all functions for performing belief and pace analysis of bitcoin data obtained via e.g. [cns-bitcoin](https://github.com/for-review-purposes/cns-bitcoin/). Include in your R script via `source('library.R')`.
- Refer to the comments on top of each function in `library.R` for documentation.