# Stata Linter Detect

The **stata_linter_detect** detects bad coding practices in one or multiple Stata do-files and returns the results in your console.
## Usage

The typical usage of the `stata_linter_detect` command is to point to a do-file that needs to be detected. This command serves as a tool to understand what needs to be modified in your d-file in terms of style and checks. 

1. Style
   * By style, we refer to lines of codes that contain bad coding practices such as bad spacing but do not influence the results created by your code.
2. Checks
   * By checks, we refer to lines of codes that contain bad coding practices that could potentially influence the results in your code such as ignoring missing values or the replication of your code.

A required option is `file()` for one `.do` file or `folder()` for all `.do` files in a folder, but not both.

## Examples

Let's see a global folder path for running these examples:

```stata
*** Set the global to folder where test files are stored
    global project      "D:/Documents/RA Jobs/DIME/analytics/linter/stata-linter"
    global test_dir     "${project}/test"
```

This repo contains one example called "bad" that is located in the `/test` folder.

### One do-file

For one do-file, we can run the following lines of code that will detect bad practices.

```stata
*** 1. For one .do file --------------------------------------------------------

    // 1.1 Command with no option, showing lines with bad practices
    stata_linter_detect, file("${test_dir}/bad.do") 

    // 1.2 indent option (default = 4)
    stata_linter_detect, file("${test_dir}/bad.do") indent(2)

    // 1.3 nocheck option, output only shows "style" problems 
    stata_linter_detect, file("${test_dir}/bad.do") nocheck

    // 1.4 suppress option, where no output is shown on the console
    stata_linter_detect, file("${test_dir}/bad.do") suppress

    // 1.5 summary option, where the output includes the summary of
    // bad practices (number of lines a bad practice is detected)
    stata_linter_detect, file("${test_dir}/bad.do") summary

    // 1.6 excel option, which stores the output in an excel file
    stata_linter_detect, file("${test_dir}/bad.do")             ///
        excel("${test_dir}/detect_output.xlsx")

    // 1.7. linemax option which specifies the max characters in a line
    stata_linter_detect, file("${test_dir}/bad.do") linemax(100)
```

### For two or more do-files at the same time

For two ore more do-files, we can run the following lines of code that will detect bad practices. The main difference now is that we use `folder()` instead of `file()` and we can use all the options that we used before.


```stata
*** 2. For all .do files in a folder -------------------------------------------

    // 2.1 Command with no option, showing lines with bad practices
    stata_linter_detect, folder("${test_dir}") 

    // 2.2 indent option (default = 4)
    stata_linter_detect, folder("${test_dir}") indent(2)

    // 2.3 nocheck option, output only shows "style" problems 
    stata_linter_detect, folder("${test_dir}") nocheck

    // 2.4 suppress option, where no output is shown on Stata console
    stata_linter_detect, folder("${test_dir}") suppress

    // 2.5. summary option, where the output includes the summary of
    // bad practices (number of lines a bad practice is detected)
    stata_linter_detect, folder("${test_dir}") summary

    // 2.6 excel option, which stores the output in an excel file
    stata_linter_detect, folder("${test_dir}")                  ///
        excel("${test_dir}/detect_output_all.xlsx")

    // 2.7 linemax option, which specifies the max characters in a line
    stata_linter_detect, folder("${test_dir}") linemax(100)

```