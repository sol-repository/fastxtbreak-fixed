# fastxtbreak 1.2.0 (fixed)

Fast O(1) prefix-sum dynamic programming for Bai-Perron (1998, 2003) univariate mean and trend breaks.

This repository is version 1.2.0. It keeps the original break-date search and corrects three items from version 1.1.0 (`fastxtbreak-original`):

1. The trend-model HAC Wald test includes the base trend, so it tests equality of regime slopes and intercepts.
2. Mean-model 95% confidence intervals use the full-sample Bartlett HAC long-run variance, and the jump is squared as a product so a negative jump keeps the correct interval width.
3. A jump of zero is reported as `95% CI: n/a`.

## Install in Stata

```stata
cap ado uninstall fastxtbreak
net install fastxtbreak, from("https://raw.githubusercontent.com/sol-repository/fastxtbreak-fixed/main/") replace
net get fastxtbreak, from("https://raw.githubusercontent.com/sol-repository/fastxtbreak-fixed/main/") replace
which fastxtbreak
```

`which fastxtbreak` should report `*! version 1.2.0`. `net get` copies `fastxtbreak_example.dta` into the current working directory.

Authors: Matthew Yeung and Aaron Tao, School of Open Learning, Hong Kong Metropolitan University.
