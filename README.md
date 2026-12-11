# fastxtbreak 1.2.0

`fastxtbreak` is a Stata module for fast estimation of multiple structural breaks in a univariate time series. It finds the global sum-of-squared-residuals minimising break dates of Bai and Perron (1998, 2003) for breaks in the mean, or, with the `trend` option, for joint breaks in level and linear trend.

Stata 16 or newer is required.

## Install

In Stata, run:

```stata
net install fastxtbreak, from("https://raw.githubusercontent.com/sol-repository/fastxtbreak-fixed/main/") replace
```

This installs the command and the help file. Then type `help fastxtbreak`.

To install this version again, run the same command. `replace` overwrites the copy already installed.

## Run the example

`net install` does not copy the example dataset. Download it into Stata's current working directory, then estimate breaks in the Total Connectedness Index:

```stata
net get fastxtbreak, from("https://raw.githubusercontent.com/sol-repository/fastxtbreak-fixed/main/")
use fastxtbreak_example.dta, clear
tsset t
fastxtbreak tci, maxbreaks(4) trimming(0.075) datevar(date) detail
```

Save your data first. The example file replaces the data in memory.

## Changes in version 1.2.0

Version 1.2.0 corrects the trend-model HAC Wald test, the mean-model confidence intervals, and the zero-jump case.

1. The trend-model HAC Wald test includes the base trend, so it tests equality of regime slopes and intercepts.
2. Mean-model 95% confidence intervals use a full-sample Bartlett HAC long-run variance. The squared jump is computed as a product, so the interval width is correct when the jump is negative.
3. A jump of zero is reported as `95% CI: n/a`.

## Citation

Users who publish results obtained with `fastxtbreak` are asked to cite:

Yeung, M., and Tao, A. 2026. fastxtbreak: Stata module for fast O(1) prefix-sum dynamic programming estimation of multiple univariate structural breaks. Statistical Software Components S460025, Boston College Department of Economics.

## Authors

Matthew Yeung and Aaron Tao, School of Open Learning, Hong Kong Metropolitan University (myeung@hkmu.edu.hk).
