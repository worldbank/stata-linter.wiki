# Stata Linter Correct

The **stata_linter_correct** corrects bad coding practices in a Stata do-file.
## Usage

The typical usage of the `state_linter_correct` command is to point to the do-file that requires correction and by default Stata will ask you what kind of changes you would like to make.

> __Note that this command is not guaranteed to correct codes without changing results. It is strongly recommended that, after using this command, you check if the results of the do file do not change.__

The command requires you to point to the do-file that needs correction with the `input()` option and to point to the new do-file that will have the corrections with the `output()` option. 

> __It is strongly recommended that the output file name should be different from the input file name as the original do-file should be kept as a backup.__

## Examples

Let's see a global folder path for running these examples:

```stata
*** Set the global to folder where test files are stored
    global project      "D:/Documents/RA Jobs/DIME/analytics/linter/stata-linter"
    global test_dir     "${project}/test"
```

This repo contains one example called "bad" that is located in the `/test` folder.

### Basic usage

Point input and output file. Stata will ask you for all the bad practices that you would like to correct.

```stata
    // 0. Basic usage
    stata_linter_correct, input("${test_dir}/bad.do")           /// 
                          output("${test_dir}/bad_correct.do")
```

### Options

```stata
    // 1. Command only with optional option "replace"
    stata_linter_correct, input("${test_dir}/bad.do")           /// 
                          output("${test_dir}/bad_correct.do") replace

    // 2. option "automatic" which does all corrections without asking
    stata_linter_correct, input("${test_dir}/bad.do")           ///
                          output("${test_dir}/bad_correct.do") replace automatic

    // 3. option "inprep", which allows the output file name to be the same
    // as the input file name (so input file is literally replaced 
    // with a corrected file).
    stata_linter_correct, input("${test_dir}/bad_correct.do")   ///
                          output("${test_dir}/bad_correct.do") automatic inprep

    // 4. indent option which specifies how many whitespaces are used for
    // indentations (default = 4)
    stata_linter_correct, input("${test_dir}/bad.do")           ///
                          output("${test_dir}/bad_correct.do")  ///
                          automatic replace indent(2)

    // 5. Command only with optional option "tab_space", which specifies how 
    // many whitespaces are used for hard tabs (default = same as "indent")
    stata_linter_correct, input("${test_dir}/bad.do")           ///
                          output("${test_dir}/bad_correct.do")  ///
                          automatic replace tab_space(2)

```
