Welcome to the lintr wiki!

## Usage

Configure linter rules to use in `.lintr`

## Testing

### Running lintr from local directory

1. Install `devtools` package in conda/mamba
2. Start R and install `lintr` from local development folder 
```
devtools::install("/absolute/path/to/lintr")
```
3. While in lintr folder run `lintr` in current directory
```
lintr::lint_package(path = ".")
```
