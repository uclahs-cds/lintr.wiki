
- tabs instead of spaces
- Ratliff style indentation
- terminating semicolons
- single quotes preferred
- use Dotted.Mixed.Case for variable names


### Whitespace
- Each code statement should be surrounded by a single space 
- Indentations are tabs (not spaces)
- All infix operators should have spaces around them
- There shouldn’t be any trailing white space at the end of lines or blank lines at the end of the file

### Syntax
- Each line of code should end with a semi-colon (except for lines with a closing curly bracket `}`)
- Use `<-` for variable/function assignment (not `=`)
- Function calls: each argument call should be on a separate line along with the argument name and expression value
- Curly brackets: open on the same line as the function call, close on separate line with a single tab indentation. There should be is a space between the right parenthesis and an opening curly brace.
- In general, you should use (`constant == variable`) rather than (`variable == constant`) in any conditional statement, as part of safe programming. 
    - For example, (`1 == x`) is preferred to (`x == 1`), because if you make a typo, (`x = 1`) is a syntactically valid statement, while (`1 = x`) is not (so an error will be thrown and you’ll be able to fix the typo)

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