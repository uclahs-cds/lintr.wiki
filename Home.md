Welcome to the lintr wiki!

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

## Creating new linters

Resources:
* [Creating New Linters](https://cran.r-project.org/web/packages/lintr/vignettes/creating_linters.html)
* [XPath Reference](https://developer.mozilla.org/en-US/docs/Web/XPath)
* [Parsing Data](https://github.com/r-lib/xmlparsedata#readme)

Notes:
- Add/update `@evalRd rd_tags("LINTER_NAME")` in the new `R/new_linter.R` file
- Update the function name in the `new_linter.R` and its `test-new_linter.R` if you modified a linter file
- Add linter to DESCRIPTION under the `Collate` field 
- Add linter to list with tags in `linters.csv`
- Auto-generate `.Rd` and NAMESPACE files using instructions in "local testing" section below

### Getting parse data

1. use [`utils::getParseData()`](https://stat.ethz.ch/R-manual/R-devel/library/utils/html/getParseData.html)

### Getting `xml` tree

1. use `parse` function to parse expression or file
```
parse_data1 <- parse(text = "a <- 1")
```
2. use [`xmlparsedata::xml_parse_data`](https://rdrr.io/cran/xmlparsedata/man/xml_parse_data.html) function to parse into xml
```
xml_data1 <- xmlparsedata::xml_parse_data(parse_data1, pretty=TRUE)
```
pretty = TRUE option to pretty-indent the XML output.<br>&ensp;_[r-lib Note:](https://github.com/r-lib/xmlparsedata#readme) This has a small overhead, so if you are parsing large files, I suggest you omit it._

3. `cat` xml data: `cat(xml_data1)` from the "pretty" version
```
<?xml version="1.0" encoding="UTF-8" standalone="yes" ?>
<exprlist>
  <expr line1="1" col1="1" line2="1" col2="6" start="8" end="13">
    <expr line1="1" col1="1" line2="1" col2="1" start="8" end="8">
      <SYMBOL line1="1" col1="1" line2="1" col2="1" start="8" end="8">a</SYMBOL>
    </expr>
    <LEFT_ASSIGN line1="1" col1="3" line2="1" col2="4" start="10" end="11">&lt;-</LEFT_ASSIGN>
    <expr line1="1" col1="6" line2="1" col2="6" start="13" end="13">
      <NUM_CONST line1="1" col1="6" line2="1" col2="6" start="13" end="13">1</NUM_CONST>
    </expr>
  </expr>
</exprlist>
```

Additional Reading:
* familiarize yourself with concepts related to parsing, levers, etc. See [crafting interpreters](https://craftinginterpreters.com/contents.html)
* [language grammar (available tokens) in lexer](https://github.com/r-devel/r-svn/blob/master/src/main/gram.y#L395-L412)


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