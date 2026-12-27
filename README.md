

<!-- README.md is generated from README.qmd. Please edit that file -->

# ggsegGordon <img src='man/figures/logo.png' align="right" height="138.5" />

<!-- badges: start -->

[![R-CMD-check](https://github.com/ggsegverse/ggsegGordon/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/ggsegverse/ggsegGordon/actions/workflows/R-CMD-check.yaml)
[![r-universe](https://ggsegverse.r-universe.dev/badges/ggsegGordon.png)](https://ggsegverse.r-universe.dev/ggsegGordon)
<!-- badges: end -->

This package contains dataset for plotting the Gordon atlas for ggseg.

Gordon EM, Laumann TO, Adeyemo B, Huckins JF, Kelley WM, & Petersen SE
(2016). Generation and evaluation of a cortical area parcellation from
resting-state correlations. *Cerebral Cortex*, 26(1), 288-303.

## Installation

We recommend installing the ggseg-atlases through the ggseg
[r-universe](https://ggsegverse.r-universe.dev/#builds):

``` r
options(repos = c(
  ggsegverse = "https://ggsegverse.r-universe.dev",
  CRAN = "https://cloud.r-project.org"
))

install.packages("ggsegGordon")
```

You can install this package from [GitHub](https://github.com/) with:

``` r
# install.packages("pak")
pak::pak("ggsegverse/ggsegGordon")
```

## Gordon atlas

``` r
library(ggseg)
library(ggseg.formats)
library(ggsegGordon)

plot(gordon())
```

<img src="man/figures/README-gordon-1.png" style="width:100.0%" />

## Data source

Gordon EM, Laumann TO, Adeyemo B, Huckins JF, Kelley WM, & Petersen SE
(2016). Generation and evaluation of a cortical area parcellation from
resting-state correlations. *Cerebral Cortex*, 26(1), 288-303.
