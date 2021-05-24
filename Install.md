# Installation and basic settings

## Requirements

* Python
  * Packages:
    * openpyxl
    * pandas
* Stata 15 or higher

## Installation

To install the `stata_linter` package, you have to run the following on stata:

```stata
net install stata_linter, from("https://raw.githubusercontent.com/worldbank/stata-linter/master") replace
```

The code above installs the version in the `master` branch. If you want to install unpublished branches, replace _master_ in the URL below with the name of the branch you want to install from.
