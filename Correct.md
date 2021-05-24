# Stata Linter Correct

## Usage

The `stata_linter_correct` corrects bad coding practices in a dofile.

## Examples

```stata
stata_linter_correct, input("${test_dir}/bad.do") output("${test_dir}/bad_correct.do") replace
```