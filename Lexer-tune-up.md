### 114pm 7/7/2022
LEXER TUNE UP 

![Engine repair](https://d3eh3svpl1busq.cloudfront.net/nFqnnSjstLGZbGieTTSihPqToTvQLsIs/assets/static/optimized/rev-1f2f47b/wp-content/uploads/2021/08/engine-service-01.jpg)

Going to add some more functionality to:
* Accept numbers with decimal points
* Ignore single line and multi line comments
    * if // sequence is present, lexer will skip through every other character until it reaches the end of the expression or finds a \n character. Then tokenize the rest 
    * if /* sequence is present, lexer will skip through every other character until it reaches the end of the expression or finds a */ sequence. Then tokenize the rest 
        * if the lexer doesn't find a `*/` sequence after `/*` when the whole string is read, the lexer will warn you.

* Accept string characters

Based on jamiebuilds' lexer:

```
// We'll also add support for strings in our language which will be any
    // text surrounded by double quotes (").
    //
    //   (concat "foo" "bar")
    //            ^^^   ^^^ string tokens
    //
    // We'll start by checking for the opening quote:
    if (char === '"') {
      // Keep a `value` variable for building up our string token.
      let value = '';

      // We'll skip the opening double quote in our token.
      char = input[++current];

      // Then we'll iterate through each character until we reach another
      // double quote.
      while (char !== '"') {
        value += char;
        char = input[++current];
      }

      // Skip the closing double quote.
      char = input[++current];

      // And add our `string` token to the `tokens` array.
      tokens.push({ type: 'string', value });

      continue;
    }



```

And his parser
```
    Inside walk function:

    // If we have a string we will do the same as number and create a
    // `StringLiteral` node.
    if (token.type === 'string') {
      current++;

      return {
        type: 'StringLiteral',
        value: token.value,
      };
    }

```

* Accept string interpolation - template literal node handling


### 312pm 7/7/2022

BACK TO LEXER TUNE UP

Renaming lexical analysis function name `tokenize` to `Lexer` 

Make `Lexer` ignore spaces between characters


### 8 minutes later
Adding the comment handler inside operator handler

### 341pm
```
            operator_bits = /[-&|!+*\/=<>%:.]/;

            while (el.match(operator_bits)) {
				op += el;
				// single comment handler
				if (op == '//') {
					//
					while (!op.search(/\n/)) {
						el = expression[++where];
					}
				}

				if (where == expression.length - 1) {
					break;
				}
				el = expression[++where];
			}

```

### 7 minutes later
The tokens are still generated.

```
var input = '//var helper = true';


This op // is unknown
[
  { type: 'identifier', value: 'ar' },
  { type: 'identifier', value: 'helper' },
  { type: 'operator', value: '=' },
  { type: 'reserved_keyword', value: 'true' }
]
```

### 4pm
The single comment handler seems to work.

### 424pm
Still figuring out how to make the lexer stop ignoring all characters after the `//` symbol when it sees an `\n`
The operator handler is now a symbol handler.

### 643pm
```

      for (let index = 0; index < operation.length; index++) {
				if (op == operation[index]) {
					tokens.push({
						type: 'operator',
						value: op
					});
					//break;
				}

				//rip this out
				if (index + 1 == operation.length && op != operation[index]) {
					console.log(`This op ${op} is unknown`);
				}
			}

```

### 752pm

Using the template literal for the input so I can use both single and double quotes

### 5 mins later
adding the quote handler to generate string tokens.
Removed the back tick token generator. Don't need that.

```

case `{char}`:  //Acceptable

```

### 842pm
Removing the dot symbol from the symbol handler.

### 1211am 7/8/2022 Friday
Digit handler

* Accept numbers with decimal points

```
        //if next element after a digit is a dot and the element after that is a digit
        if(el.match(/[.]/) && expression[where+1].match(digits)){
          //add the dot to the variable
					number += el;
          //then move to the next element if we haven't reached the end of the string yet 
          if (where < expression.length - 1) {
						el = expression[++where];
					}

				}

```
 ### 11 minutes later

`TypeError: Cannot read properties of undefined (reading 'match')`
 `if(el.match(/[.]/) && expression[where+1].match(digits)){`

 Remove the second condition.

 **Got it.**

 Now to make a condition below the while loop to find a `.` symbol. If there is one, make a token with type double.

```
      if(number.match(".")){
				tokens.push({type: 'double', value: number});
			} else {
				tokens.push({type: 'integer', value: number});
			}

```

Success!

Unexpected

`56.34 34`   [ { type: 'double', value: '56.34' }, { type: 'double', value: '34' } ]

Simple fix: 
`(number.match(/[.]/))`  replace "." with /[.]/


### 1245am

Tweaked the string token generator.

```
      case `"`:
				// Keep a `value` variable for building up our string token.
				stringValue is initially an empty string

				go to the next element to skip the opening double quote

				while element is not a double quote:
					add each element to stringValue

					if you reach the end of the string:
						break out of the while loop
					
					go to the next element

					if(el.match(/[']/)){
						add that apostrophe to the stringValue
						if you haven't reached the end of the string yet:
							go to the next element
							
				go to the next element to skip the closing double quote

				push the string token carrying the double quote stringValue
        break out of the statement


```

Lexer accepts double quote only strings. The single quote is the apostrophe

### 139am

`56.34 34 heroes never die`
`SyntaxError: Unexpected number` Number 34

### 148am

Issue resolved.
[ { type: 'string', value: ' 56.34 34 heroes never die' } ]
b/c `let stringValue = " ";`

let stringValue = "";

```
String token handler:
        //cut this out b/c the lexer FSM is a for loop. After the statements are done, loop automatically updates counter.
        go to the next element to skip the closing double quote

				push the string token carrying the double quote stringValue
        break out of the statement

```
Before:
var input = `"i"3`;
[ { type: 'string', value: 'i' } ]
//3 is ignored because we jumped over the last element.

Now:
var input = `"i"3`;
[ { type: 'string', value: 'i' }, { type: 'integer', value: '3' } ]

### 228am
Found a way to put a stop point for the `//` symbol sequence.
```
        // single comment handler
				if (op == '//') {
					while (identifier != 'newline') {
						if (where == expression.length - 1) {
							break;
						}
						el = expression[++where];
					}
				}
```

### 4 minutes later
It works! I expected an identifier token of value 'newline' to be made.

Actually not. Let me change this:
```    
        if (op == '//') {
					while (op != '//') {
						if (where == expression.length - 1) {
							break;
						}
						el = expression[++where];
					}
				}

```

Didn't work. The tokens were generated.

### 257am
Found a workaround.

```
        // single comment handler
				if (op == '//') {
					
					while (true) {
            //if entire string is read, stop the inner while loop.
						if (where == expression.length - 1) {
							break;
						}
            //otherwise, keep skipping
						el = expression[++where];
            //until you reach an index this `~` character is assigned to.
						if(el.match(/[~]/)){
              //then stop this loop
							break;
						}
					}

				}
```

### 1035am
Have the id handler generate boolean type tokens with values true/false
Inside while loop of id handler:
```
      while (el.match(identifier_chars)) {
				identifier += el;
				if (where == expr.length - 1) {
					break;
				}
				el = expr[++where];

        //Add this block
        if (identifier.match(/true|false/)) {
          var binary = identifier
					tokens.push({ type: 'boolean', value: binary });
				}
	
			}

```

Result:
[
  { type: 'boolean', value: 'true' },
  { type: 'identifier', value: 'true' },
  { type: 'identifier', value: 'ish' }
]

Surgery:
```
      for (let iter = 0; iter < reserved.length; iter++) {
				if (identifier == reserved[iter]) {
					tokens.push({
						type: 'reserved_keyword',
						value: identifier
					});
					break;
				}

				//cut this if condition out.
				if (iter + 1 == reserved.length && identifier != reserved[iter]) {
          //move this generator to the bottom of the while loop
					tokens.push({
						type: 'identifier',
						value: identifier
					});
				}
			}

```

If boolean token is generated, break the while loop or else the regular id token
will be generated (b/c I didn't put the regular id token in the else statement)

### 1058am
`true is`
```
[
  { type: 'identifier', value: 't' },
  { type: 'identifier', value: 'tr' },
  { type: 'identifier', value: 'tru' },
  { type: 'boolean', value: 'true' },
  { type: 'identifier', value: 'i' },
  { type: 'identifier', value: 'is' }
]
```

```
      //out of while loop. Works!
      if (identifier.match(/true|false/)) {
				tokens.push({ type: 'boolean', value: identifier });
				
			} else {
				tokens.push({ type: 'identifier', value: identifier});
			}
```

### 1106am
(identifier.match(/^true$|^false$/))

Now it works well.

Before:
`truer ish`     identifier.match(/true|false/)
[
  { type: 'boolean', value: 'truer' }, //should be identifier
  { type: 'identifier', value: 'ish' }
]

Completed:
* Generate boolean type tokens. Was not included in planned functionality but will make it easy for the parser.

### 1142am

Tweaking the token generators for digits.

Note: if - else if - else chain. Not if - if - else, bro

### 239pm

Having some trouble with my whitespace handler.

`app app app`   //2 spaces between 3 words

But zero white spaces were ignored.

B/c

```

      while (el.match(identifier_chars)) {
				identifier += el;
				if (where == expr.length - 1) {
					break;
				}
        //Focus on this line here:
				el = expr[++where];
			}
```

this while loop moves on to the next element that isn't a letter or underscore if the whole string isn't read yet. In this case, a whitespace. 
once the id handler is finished turning the character sequence into a token, the for loop moves on to the next element, skipping the whitespace entirely.

Thats why `/\s/.test(el)` can only count how many white spaces the lexer ignores at the beginning of or after the last character of the string. But not in between.

"[1][2]highlander[3][4][5][6][7]" 

### 314pm
Replacing while loop regex conditions inside all four outer conditionals with `true`

Test it on a separate file first. `lab.js`

replace all `str.match(regex)` with `regex.test(str)`

### 335pm
```
      while (true) {
				identifier += el;
				if (where == expr.length - 1) {
					break;
				}
				//added this line. if whitespace is found, break this loop. The outermost for loop [scanner] will move to the next character.
				if (/\s/.test(expr[where + 1])){
					break;
				}
        //while loop is broken. this line doesn't execute.
				el = expr[++where];
			}

```

### 358pm
Minor tweak 

```
      while (true) {
				identifier += el;

				if (where == expr.length - 1) {
					break;
				}
        //if whitespace or character that isn't a letter or underscore is found in the next index, then break
				if (/\s[^A-Za-z_]/.test(expr[where + 1])){
					break;
				}

				el = expr[++where];
			}
```

Forgot a `|` between \s and [^A-Za-z_] 
if (/\s|[^A-Za-z_]/.test(expr[where + 1]))

### 416pm

Put all the `str.match(regex)`'s back.

```
match() method to extract the string.
test() to return boolean.
```

Apparently the test() method is meant to be used only once.
Actually, no. the test() method has to be used an odd number of times for it to return true.

### 443pm

My digit handler is messing up. It can't hold more than 1 digit
Maybe replacing the while loop conditions to true was a bad idea.

```
        // this line might be giving me problems
				if (expr[where + 1].match(/\s|[^A-Za-z_]/)) {
					break;
				}
```

### 506pm
```


      if (number.match(/[\.]{1}/)) {
				tokens.push({ type: 'double', value: number });
        //this regex in the condition is flawed. use /[0-9]/ instead
			} else if (number.match(/^[0-9]$/)) {
				tokens.push({ type: 'integer', value: number });
			} else {
				console.log(`Invalid digit sequence: ${number}`);
			}

```

Checked the regex 101 website. My regex was flawed.

Keep the while loops true.

```
        // this line is fine.
				if (expr[where + 1].match(/\s|[^A-Za-z_]/)) {
					break;
				}
```

### 516pm

My lexer is not handling the input `456 tr356` very well
The id handler is not handling multiple characters


### 1114pm
I screwed up my lexer because I was not being careful enough when making new updates. I'll have to reset my work to base form and build from there.

[Parse me bruh](https://tomassetti.me/guide-parsing-algorithms-terminology/#:~:text=A%20lexer%20and%20a%20parser,and%20produces%20the%20parsing%20result.)
* The definitions used by lexers and parsers are called rules or productions. In our example a lexer rule will specify that a sequence of digits corresponds to a token of type NUM, while a parser rule will specify that a sequence of tokens of type NUM, PLUS, NUM corresponds to a sum expression.
* There are two important parts in this definition: a grammar describes a language, but this description pertains only to the syntax of the language and not the semantics. That is to say, it defines its structure, but not its meaning.
* Given that lexers are almost exclusively used in conjunction with parsers, the dividing line between the two can be blurred at times. 

Essentially:
Lexers are easy but dumb
Parsers are smart but hard

### 1225am 7/9/2022

Back to square 1.

### 855am
Digit handler blueprint.
//picture of digit handler algorithm here
![Insert image here]()

It's clear that I fucked up on a fundamental level. I didn't plan my algorithms out.
Tried to build a house without a blueprint
