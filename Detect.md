# Stata Linter Detect

## Usage

The `stata_linter_detect` objective is to detect bad coding practices in one or multiple do-files.

## Examples

```stata
stata_linter_detect, file("test/bad.do") excel("test/detect_output.xlsx")
```