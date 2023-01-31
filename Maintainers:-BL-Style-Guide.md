## Formatting

### Whitespace / Readability
- Each code statement should be surrounded by a single space 
- Indentations are **tabs (not spaces)**
- All infix operators should have spaces around them
- **No trailing white space** at the end of lines
- **No blank lines at the end of the file**
- In if-statements, for-loops don’t use padding spaces around the conditional term
- **Function calls:** 
    - Each argument call should be on a separate line along with the argument name and expression value
- **Curly brackets:** <br>&ensp; _Note: see [Ratliff style indentation](https://en.wikipedia.org/wiki/Indentation_style#Ratliff_style)_
    - Open on the same line as the function call, close on separate line with a single tab indentation. 
    - There should be a space between the right parenthesis and an opening curly brace.
- The comment for a loop goes before the loop, not within it

### Syntax
- Each line of code should **end with a semi-colon** (except for lines with a closing curly bracket `}`)
- Use `<-` for variable/function assignment (not `=`)
- Use **single quotes** whenever possible (`'` instead of `"`)
- Use ["Yoda conditions"](https://en.wikipedia.org/wiki/Yoda_conditions) in general 
    - i.e) you should use (`constant == variable`) rather than (`variable == constant`) in any conditional statement, as part of safe programming. 
    - For example, (`1 == x`) is preferred to (`x == 1`).
    - If you make a typo, (`x = 1`) is a syntactically valid statement, while (`1 = x`) is not (so an error will be thrown and you’ll be able to fix the typo)

### Examples

#### Good Example:
```
for (i in 1:10) {
	x <- i + 5;
	input.matrix <- matrix(
		data = rep(x, i),
		ncol = 2,
		byrow = TRUE # always use the full name!
		); # closing bracket on its own with same indentation as arguments
	}
```

#### Not-so-good Example:
```
for (i in 1:10)
{   # move up to end of previous line
    x <- i+ 5 # add space after i and add a semicolon
    input.matrix <- matrix(rep(x, i), 2, TRUE);
    # arguments should be on a separate line, 'keyword' arguments should be used rather than 'positional' arguments
}   # * add tab indentation here
```

## Naming Conventions

- Variable and function names MUST:
   - **begin** with an alphabet **letter**
   - **lower case**
   - **dot.case**
   - **no spaces** 
   - as descriptive as possible
- **Do NOT use abbreviated variable names** 
    - Exceptions: 
        - abbreviations that make your code more readable ('DNA.available' vs. 'deoxyribonucleic.acid.available') 
        - well-known acronyms and abbreviations.
- **Special characters should be avoided** even if they’re acceptable in the language in use.
    - e.g.) `!`, `@`, `#`, `$`, `%`, `ˆ`, `&`, `*`, `(`, `)`, etc. 
- **Pluralize variable names if it stores multiple things** 
    - e.g.) if you have more than one p-value, call it 'x.pvalues' not 'x.pvalue'
- Use **informative variable names** which reflect the variable’s contents 
    - e.g.) a matrix of data from an RNA-seq experiment could be called 'transcript.abundances'. 
- **Avoid generic names** such as 'input.data' or names describing the data structure e.g. 'transcript.matrix'.
- **Avoid naming variables by transformations** applied to them where possible
    - e.g.) use 'my.data <- log10(my.data)' and not 'my.data.log10 <- log10(my.data)'.