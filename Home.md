Welcome to the lintr wiki!

## Installation

1. Install `remotes` package in R in conda/mamba

2. Install from GitHub repo
    - from master/main branch
    ```
    Rscript -e 'remotes::install_github("uclahs-cds/lintr)'
    ```
    - install a specific branch/tag. use if changes not merged. You can also use it to install an old release branch/tag.
    ```
    Rscript -e 'remotes::install_github("uclahs-cds/lintr@BL_v2.0.1.9000")'
    ```

3. Add `.lintr` config from repo for settings to HOME or Project parent directory


### VS Code

1. Follow above instructions to install our lintr.

2. Install additional vs code dependencies using mamba/conda
(radian is optional)
```
conda activate r_env
mamba install radian
mamba install r-languageserver
```

#### Configure `settings.json`

##### Mac
replace with your username. use normal R path for `r.rterm.mac` if you didn't install radian.
```
    "r.rpath.mac": "/Users/<username>/miniconda3/envs/r_env/bin/R",
    "r.rterm.mac": "/Users/<username>/miniconda3/envs/r_env/bin/radian",
    "r.bracketedPaste": true,
    "r.plot.useHttpgd": true,
    "r.alwaysUseActiveTerminal": true,
    "r.rterm.option": [
            "--no-save",
            "--no-restore",
            "--r-binary=/Users/<username>/miniconda3/envs/r_env/bin/R"
    ],
    "editor.bracketPairColorization.enabled": true,
    "editor.guides.bracketPairs": "active",
    "editor.detectIndentation": false,
    "editor.renderWhitespace": "all",
    "indentRainbow.lightIndicatorStyleLineWidth": 4
```


### Rstudio

1. Follow above instructions for installing our lintr.

2. add `.lintr` file to parent working directory such as `/hot/user/<username>` instead of home (`/mnt/.../<username>`). <br>This should cover any subdirectories in this folder whether you use R studio or R.

## Usage

#### Configuration 
Configure linter rules to use in `.lintr`. 
This is where you specify linter parameters when not using the defaults. You can also disable default linters.
<br>&emsp;_Note: See [r-lib/lintr vignettes](https://cran.r-project.org/web/packages/lintr/vignettes/lintr.html)_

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

**Resources:**
* [Testing Basics](https://r-pkgs.org/testing-basics.html)
* [Testing Design](https://r-pkgs.org/testing-design.html) 

### Configuration

#### CICD Config
Change the linter settings for the tests run in CICD
```
tests/testthat/dummy_packages/package/lintr_test_config
```

Configure linters for `lint-changed-files` workflow in `.lintr_new`

### Local Testing

Reload changes to package
```
devtools::load_all()
```

Test package
```
devtools::check()
```