Welcome to the lintr wiki!


**Docs:**
* [Creating New Linters](https://cran.r-project.org/web/packages/lintr/vignettes/creating_linters.html)
* [Testing Design](https://r-pkgs.org/testing-design.html)

## Usage

#### Configuration 
Configure linter rules to use in `.lintr`. 
This is where you specify linter parameters when not using the defaults. You can also disable default linters.
<br>&emsp;_Note: See [r-lib/lintr vignettes](https://cran.r-project.org/web/packages/lintr/vignettes/lintr.html)_

Add linter to DESCRIPTION under the `Collate` field 


#### Running lintr from local directory

1. Install `devtools` package in conda/mamba
2. Start R and install `lintr` from local development folder 
```
devtools::install("/absolute/path/to/lintr")
```
3. To run `lintr` in current directory:
```
lintr::lint_package(path = ".")
```

## Testing

#### Configuration

Change the linter settings for the tests run in CICD
```
tests/testthat/dummy_packages/package/lintr_test_config
```

Run tests in R using 
```
testthat::test_local("tests")'
```