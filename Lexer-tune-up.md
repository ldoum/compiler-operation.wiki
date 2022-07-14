
![Engine repair](https://d3eh3svpl1busq.cloudfront.net/nFqnnSjstLGZbGieTTSihPqToTvQLsIs/assets/static/optimized/rev-1f2f47b/wp-content/uploads/2021/08/engine-service-01.jpg)


### 855am 7/9/2022 Saturday
Digit handler blueprint. *Finalized on 148pm*
![digit_tokens_p1](https://user-images.githubusercontent.com/107377652/178118770-e6536af7-964b-4741-9b77-afd9ed6f141f.jpg)
![digit_tokens_p2](https://user-images.githubusercontent.com/107377652/178118785-0298234e-7248-4211-a7de-3d792c5a675d.jpg)

It's clear that I fucked up on a fundamental level. I didn't plan my algorithms out.
Tried to build a house without a blueprint

### 922am 

Analysis of `match()` method:

Match returns an array of the result after matching a string against a regular expression.

```
let text = "Is this. all there is?";
let result = text.match(/\./g);   //returns MatchArray [.]
if(result.length >= 2){
	document.getElementById("demo").innerHTML = "YES"; 
} else {
  document.getElementById("demo").innerHTML = "NO"; 
}

```

g - match all
i - case insensitive

### 1040am

Tested my newly built digit handler, nothing is showing up.

### 1114am

Still nothing.


### 1121am

Dot token generator works, the digit handler isn't.

Whitespace handler:

```
//Before:
  if (el.match(/[ ]/)) {
			spaces++;
	} 

  console.log(`White spaces ignored: ${spaces}`);

//Now: 
if (el.match(/[ ]/)) {
			console.log(`Ignoring whitespace on index ${readhead}`);
		
}

console.log(`White spaces ignored: ${expr.match(/[ ]/g).length}`);


```

### 1146am

```
      //runs forever because the last digit char is true
      while (el.match(/[0-9]/)) {
				number += el;

        //problem code
				if (readhead < expr.length - 1) {
					el = expr[++readhead];
				}
				
				if (el.match(/\./)) {
					number += el;
          //problem code
					if (readhead < expr.length - 1) {
						el = expr[++readhead];
					}
				}

        //infinite loop indicator
        console.log("Ring ring")
			}

```

The while loop condition is stuck on the final digit. Can't break out

```
        
				if (readhead < expr.length - 1) {
					break
				}
        el = expr[++readhead];

```
Nope.

### 1204pm
The digit handler works. Same solution I had before.

```
        if (readhead == expr.length - 1) {
					break
				}
        el = expr[++readhead];
```

These conditions can also work:
Number `5``8`
//0  1
//1  1  Match. stop loop
`( read < expr.length - 1 )`
`( read + 1 < expr.length )`

### 119pm
`( read != expr.length - 1 )` doesn't work. Both numbers are the same, condition is false and while loop throws you out of array bounds.



### 128pm

 Whitespace handler now:
```
console.log(`White spaces ignored: ${(expr.match(/[ ]/g)) ? expr.match(/[ ]/g).length : 0 }`);
```

And it actually works.

Looks better than this:

```
    var result = 0
    if(expr.match(/[ ]/g)){
        result = expr.match(/[ ]/g).length
    } else {
        result = 0
    }
    console.log(`White spaces ignored: ${expr.match(/[ ]/g).length}`);
```

This line:
`console.log(`White spaces ignored: ${expr.match(/[ ]/g).length}`);`

Throws a type error if no whitespace is found.

### 242pm
Testing my digit handler *i.e. number literal token generator*
`var input = '50.097';`

```
[
  { type: 'integer', value: '50.' },
  { type: 'dot', value: '.' },
  { type: 'integer', value: '097' }
]
//should make a token that carries a value of 50.097
```

For some reason, the `.` is triggering the dot token generator. Maybe because of the switch case statement below the if statements

```
    switch (el) {
			case '.':
				tokens.push({ type: 'dot', value: el });
				break;
		}

```
Or maybe:
```
        //decimal point finder
        if (el.match(/\./)) {
					number += el;
          //forgot to update this condition
					if (readhead < expr.length - 1) {
						break;
					}
					el = expr[++readhead];
				}
```

### 258pm Error Analysis
Yes. The condition inside the decimal point finder `(readhead < expr.length - 1)` is causing my while loop to break too early. The decimal point is added to the lexeme, 
but the lexer's readhead (outermost for loop) is still focused on the expression string index (or substring) assigned to the decimal point character. The dot is found by
the dot token generator so the dot token is generated. Then it moves on to the rest of the digits.

**Detailed Error Analysis**

```
var input = '5.7';  //input literal is small for easy error checking
//0 1 2   Length 3
//5 . 7

In Lexer:

    
	for (let readhead = 0; readhead < expr.length; readhead++) {
    //Loop 1 (for) index 0
    //Loop 2 (for) index 1
    //Loop 3 (for) index 2
		var el = expr[readhead];

    //Loop 1 (for) 
		//index 0         True b/c index 0 is a digit
    //Loop 3 (for) 
    //index 2         True since index 2 is a digit
		if (el.match(/[0-9]/)) {

			var number = '';

      //Loop 1 (for -> while) index 0
      //Loop 3 (for -> while) index 2
			while (el.match(/[0-9]/)) {
        //Loop 1 (while)   Add index 0 element  "5"
        //Loop 3 (while)   Add index 2 element  "7"
				number += el;

        //Length 3 - 1 --> 2
        //Loop 1 (while)
        //index 0    ==  2       False. Go to index 1
        //Loop 3 (while)
        //index 2    ==  2       True. Break out of this loop.
				if (readhead == expr.length - 1) {
					break;
				} 
        //Loop 1 (while)    index 1
				el = expr[++readhead];
			
        //Loop 1 (while)
        //index 1      True b/c index 1 is . character
				if (el.match(/\./)) {
          //Loop 1 (while) Add index 1 element  "5."
					number += el;
          //Loop 1 (while) 
          //index 1    <    2     True. While loop broken early.
					if (readhead < expr.length - 1) {
						break;
					}
          //Ignored. readhead still on index 1   
					el = expr[++readhead];
				}
	
			}

      //Loop 1 push token (while -> for)   value  "5."
      //Loop 3 push token (while -> for)   value  "7"
			tokens.push({ type: 'integer', value: number });
			
		} else {
			console.log(`Invalid character: ${el}`);
		}
    //Loop 2  
		switch (el) {
      //index 1    True since a match is found for the dot character
			case '.':
        //Loop 2 (for) push this token value "."
				tokens.push({ type: 'dot', value: el });
				break;
		}
        
	}
Finish looping
Store the lexical tokens in order. 
Result: 
// integer token value "5."   
// dot token value "."
// integer token value "7"

```

**Flawed number lexeme algorithm procedures**

  * 1. Input 5.7 as a string
  * 2. Loop 1 (for) index 0
  * 3. Loop 1  (for)  index 0   True b/c index 0 is a digit
  * 4. Loop 1 (for -> while) index 0
  * 5. Loop 1 (while)   Add index 0 element  "5"
  * 6. Loop 1 (while)   index 0    ==  2       False. Go to index 1
  * 7. Loop 1 (while)    index 1
  * 8. Loop 1 (while)  index 1      True b/c index 1 is . character
  * 9. Loop 1 (while) Add index 1 element  "5."
  * 10. Loop 1 (while) index 1    <    2     True. While loop broken early.
  * 11. Break out of the loop. readhead still on index 1  
  * 12. Loop 1 push token (while -> for)   value  "5."
  * 13. Loop 2 (for) index 1
  * 14. Loop 2 (for) index 1 True since a match is found for the dot character
  * 15. Loop 2 (for) push this token value "."
  * 16. Loop 3 (for) index 2
  * 17. Loop 3  (for)  index 2         True since index 2 is a digit
  * 18. Loop 3 (for -> while) index 2
  * 19. Loop 3 (while)   Add index 2 element  "7"
  * 20. Loop 3 (while) index 2    ==  2       True. Break out of this loop.
  * 21. Break out of the loop 
  * 22. Loop 3 push token (while -> for)   value  "7"
  * 23. Finish looping
  * 24. Store the lexical tokens in order. 

  ### 536pm

```

        //I believe that condition might cause number lexeme to have more than 1 decimal points.
        if (el.match(/\./)) {
					number += el;

					if (readhead == expr.length - 1) {
						break;
					}

					el = expr[++readhead];
				}
        //Just in case, save that lexeme analyzer code 
```

### 6 mins later
Called it.

### 1103pm
Making the commit to `lexer.js` now.

Also, I can just export pieces of code and import them to dramatically cut down lines

### 1147pm
**Priority Level**
~~1. Number literal algorithm~~
2. Identifier algorithm
3. Operator algorithm
4. Testing string literal algorithm
5. Changing Regex for Identifier characters
6. Putting arrays into separate modules

### 7/10/2022


**Priority Level**
~~1. Number literal algorithm~~
~~2. Identifier algorithm~~
~~3. Operator algorithm~~
4. Testing string literal algorithm
~~5. Changing Regex for Identifier characters~~
~~6. Putting arrays into separate modules~~

////////////

### 114am
Number literal algorithm is now operational.

### 506am
Identifier algorithm is operational
Exporting the reserved keywords array

### 605am
Exporting:
`module.exports = { reserved }`
or just `export` before the variable declarator 
Importing:
`const reserved = require('./Arrays.js');`

### 636am
Thinking of an experiment.

Make an object that can hold some arrays and functions. Arrays store keywords for specific categories,
Functions iterate through the arrays to find a match. If match is found, return a token object to variable.

### 1050am
Screw this experiment. Its too complex and error prone.
Stick to match functions

```

var idlibrary = {
	id: '',
	reserved: [ 'this', 'class', 'return', 'null', 'function' ],
	jumpers: [ 'break', 'continue' ],
	loopers: [ 'for', 'while', 'do', 'in', 'of' ],
	conditions: [ 'switch', 'case', 'if', 'else', 'default' ],
	boolean: [ 'true', 'false' ],
	declare: [ 'var', 'string', 'bool', 'double', 'float', 'int', 'let', 'const', 'void' ],

	/////////////PROBLEM CODE BLOCK HERE
	scroll: function() {
		/*for (let index = 0; index < reserved.length; index++) {
			if ((this.id == reserved[index])) {
				
			}
		}*/
		return { type: Object.keys(idlibrary).find(key => idlibrary[key] == this.id), value: this.id };

	},
    ////////////////////////////////////////
	write: function(input) {
		this.id = input;
	}
};

idlibrary.write("break");

console.log(idlibrary.scroll());

```

### 1206pm
If else chain inside id_library function. return token object to be pushed into array

//separate module.
function id_library(id) {
	if (id.match(/exact sequence of characters/)) {
		return token object type1
	} else if (id.match(/exact sequence of characters/)) {
		return token object type2
	} 
    ...
    } else {
		return token object type regular
	}
}

### 1245pm
`TypeError: id_library is not a function`

Solution:
`const {id_library} = require('./bookshelf.js');`
I forgot to destructure function id_library

### 208pm
The modules work as they should. My code is now manageable!

Now to check each regex for the module function op_library.

Got a type error inside that module function. `if (operator.match(/(^||$)| (^&&$)| (^!$)/))`
`Cannot read properties of undefined (reading 'match')`

My regexps need to be fixed.

### 220pm Fixing my regexps

[Check your regexp](https://regex101.com/)

`(^||$)| (^&&$)| (^!$)`   Should accept logical operators &&,||, !

Then op_library() should return a logical type token.

Got a match: null

Fixed the first alternative section. `^[|]{2}$`  accepts OR operator symbol.

### 7 mins later
Logical op regex fixed. `[|]{2}|[&]{2}|!`

### another 5 mins later
Now fixing my arithmetic op regex. Why did I write mine like this: `/(^[+]$) |(^[-]$) | (^[*]$) |(^[\/]$) |(^[%]$) |(^[+][+]$) | (^[-][-]$)|(^[*][*]$)/` ?????

### 240pm
Arithmetic op regex fixed. `[-]{1,2}|[+]{1,2}|[*]{1,2}|[\/%]`


The punctuation regex is a messy one: ` ^:$ | ^&$ | ^\.$ | ^;$ | ^[[]$ | ^[]]$ | ^[(]$ | ^[)]$ |^[{]$ |^[}]$| ^[,]$| ^\.{3}$`

### 346pm

Unexpected: 
var input = '////'
[ { type: 'math', value: '////' } ]

The op_library function should not be accepting that lexeme.

### 3 minutes later

Found the problem.
```
        else if (
		operator.match(/[-]{1,2}|[+]{1,2}|[*]{1,2}|[\/%]/)
		) { 
```
That else-if statement is not set up properly. Fix it.

### 355pm
The operator algorithm is working fabulously. But the error messages are not popping up when an invalid op lexeme is
inserted. **I want my lexer to warn me if there is an invalid operator there.**

Make the crucial compiler parts the modules. Put the isolated conditionals into the Lexer body

### 427pm
Status:

Algorithms for numbers, letters, and operator handlers are fixed and fully operational.
To do:
~~Fix the nasty punctuation regexp in operator handler.~~
String literal handler will be assembled after the op regex conditionals are tidy

Features to add:
Scientific notation
Comment ignoring

### 506pm

punctuation regex fixed: `[\[\]\(\)\{\}]|\.{3}|\.|[,;&:]`

### 531pm

All regexps are fixed.

Also: `^(this|class|return|null|function|pass)$` is neater than `^this$| ^class$| ^return$ |^null$ |^function$| ^pass$`.
Both work the same.

### 627pm

String handler operation

### 708pm
String handler operation halted. Some of my regexes in my operator handler is not matching with the lexeme properly.
I'll need to test them all again.
            
**Logical operation**
Old: `/[|]{2}|[&]{2}|!/`
New: `^([|]{2}|[&]{2}|!)$`

After putting in a correct sequence, there is a match. But the match is still prominent after typing more of the same characters than needed

`[-]{1,2}|[+]{1,2}|[*]{1,2}|[\/%]`
1 or 2 hyphens only.
In: `--` *Decrement*    Valid
In: `-------`           Also valid because the first two hyphens are present

That shouldn't happen. Anchor the regex.
`^([-]{1,2}|[+]{1,2}|[*]{1,2})$|[\/%]` Precise now.

### 29 minutes later
The regex has been anchored. The lexer should be close to working properly at 100%

### 806pm
Template literals are great for finding newlines and possibly horizontal tabulators

### 920pm Unrelated
Playing with my vue app to see if the textarea element can turn my "high level" language (python) to string input for lexical analysis
Textarea w v-model trims the excess whitespace.

### 952pm
Adding feature of scientific notation
base number with decimal point.

[+-]X.XX * 10 [+-]max number 20

Positive and negative numbers:
`/^([-+]\d+|[0-9]+)$/`

Positive and negative decimals:
`/^([-+]\d+\.[0-9]*|[0-9]+\.\d*)$/`

### 1041pm
**Positive and negative scientific notation numbers:**
`/^(([-+]\d{1,2}|\d{1,2})\.[0-9]+[Ee]([-+]\d{1,2}|\d{1,2}))$/`

After lots of trial and error and experimenting with different methods to find a solution, I came up with that. There should be a way to shorten this expression.

[Regex simplification](https://www.dcode.fr/regular-expression-simplificator)

Simplified version: `^(([-]\d{1,2}|\d{1,2})\.[0-9]+[Ee]([-]\d{1,2}|\d{1,2}))$`
Improvised version (plus signs included): `^(([-+]\d{1,2}|\d{1,2})\.[0-9]+[Ee]([-+]\d{1,2}|\d{1,2}))$`

*Use the last expression*
*Derived from the 2nd expression*

Now all thats left to do is work on the string handler, and give the lexer the ability to ignore comments.

### 1150pm 
Analyzing comment ignorer now.


### 7/11/22  12am

Building single line comment ignorer now.

### 11 minutes later.
Testing.
Not working right

### 1219AM
The comment ignorer works!!!

### 5 mins later
almost perfect.

`this is //not w\nhat i signed up for`;
```
[
  { type: 'reserved', value: 'this' },
  { type: 'regular', value: 'is' },
  { type: 'regular', value: 'at' },   Should be 'hat'
  { type: 'regular', value: 'i' },
  { type: 'regular', value: 'signed' },
  { type: 'regular', value: 'up' },
  { type: 'looper', value: 'for' }
]
```

```
            while (el.match(ops)) {
				op += el;

				// single comment handler
                //if comment is found (// or #)
				if (op.match(/^([\/]{2})$/) || el.match(/^#$/)) {
					el = expr[++readhead];

					while (el.match(/[^\n]/)) {
						if (readhead == expr.length - 1) {
							break;
						}
						el = expr[++readhead];
					}
				}
				
                //UPGRADE THIS LINE HERE
				if (readhead == expr.length - 1) {
					break;
				}
				el = expr[++readhead];
			}

```

`if (readhead == expr.length - 1 || el.match(/\n/)) break;` *Let's see if it works. (It will)*

It works. 


### 106AM

Now to work on:
* String literal handler
* Multi comment ignorer
				
### 1129am

`^([-+*\/%*]=|\*{2}=)$` needs to be fixed for the assignment operators match in the operator handler
It won't accept a `=`.

Fixed.
`^([-+*\/%*]=|\*{2}=|=)$`  *Added 3rd alternative*

### 1253pm Unrelated
[ELements of Semantic Analysis](https://www.tutorialspoint.com/natural_language_processing/natural_language_processing_semantic_analysis.htm#:~:text=The%20most%20important%20task%20of,person%20whose%20name%20is%20Ram.)

natural_language_processing - Very fascinating subject. I want to learn more. Should've studied that many months before

### 135pm Lexical analyzer major flaw

The lexer ignores whitespaces, but at the same time needs whitespaces to generate tokens properly.
Example: `if (true) { }` should be converted to this

```
[
  { type: 'conditonal', value: 'if' },
  { type: 'punctuation', value: '(' },
  { type: 'id', value: 'away' },
  { type: 'punctuation', value: ')' },
  { type: 'punctuation', value: '{' },
  { type: 'punctuation', value: '}' }
]
```

Put in `if[white space 1](true)[white space 2]{[white space 3]}` and it will work properly.

Put in `if[white space 1](true){[white space 2]}` and you get:
```
[
  { type: 'conditonal', value: 'if' },
  { type: 'punctuation', value: '(' },
  { type: 'id', value: 'rue' },        //value should be 'true'.
  //{the closed parentheses character is not made into a token}
  { type: 'punctuation', value: '{' },
  { type: 'punctuation', value: '}' }
]

```

Put in `if(true){[white space 1]}` and get:

```
[
  { type: 'conditonal', value: 'if' },
  //{   untokenized '('     }
  { type: 'boolean', value: 'true' },
  //{   untokenized ')'     }
  { type: 'punctuation', value: '{' },
  { type: 'punctuation', value: '}' }
]
```
My operator handler implementation is deffo the reason why the tokens are coming out in the proper sequence.

### 254pm
Regex: `/[-&|!+*\/=<>%:\]\[\(\)\{\}\.,;?]/` *22 characters total*

`- & | ! + * / = < > % ?`: Operator characters *[12]*
Several operator characters can be combined

`. , ; : [ ] { } ( )` : Punctuation  *[10]*


Plan:
Split operator handler block in two.

Also, have the lexer stop if it finds an invalid lexeme/sequence. Then tell you that the lexeme is invalid and won't return all of the tokens until
all character sequences are valid (if error is thrown and string is not fully read).

`[ ( { ` : Must be in pairs. Otherwise, lexer will stop reading.

### 320pm Thoughts
Am I over engineering my lexer? Maybe. But the parser will have an easier time parsing the tokens into a parse tree since that's all it should do.

### 339pm
Rebuilding my string literal algorithm.

### 436pm
Got stuck on the rebuilding

### 445pm
Playing OPERATION with my string literal handler.

[Quote Rules](https://flexiple.com/double-vs-single-quotes-javascript/#section2)

### 10 minutes later

Looking through jaimebuilds string literal handler:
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

### 521pm Second thought

`254pm: [ ( {  : Must be in pairs. Otherwise, lexer will stop reading.`
Don't make the lexer do that task of checking for correct and complete syntax. Thats the parser's job.

### 4 minutes later

Double quote handler is now operational. 

String literal handler is now in two parts. One for double, another for single

### 734pm

Is it possible to merge two quote handlers into one? I'll get back to that later.

### 801pm

Now testing multi comment ignorer
In: `/*Hail to*/the chief`

Out:
 `/*Hail to*/the chief ` Nope. I didn't put that block to the test file `lab.js`

 `sublab.js`
 
 ```
                //Put in lab//
				// MULTI LINE COMMENT IGNORER SOON TO BE OPERATIONAL
				if (op.match(/^(\/\*|`{3})$/)) {
					el = expr[++readhead];

					//
					let brake = '';
					if (el.match(/[`\*\/]/)) {
						brake += el;
					}

					while (!brake.match(/^(`{3}|\*\/)$/)) {
						if (readhead == expr.length - 1) {
							break;
						}
						el = expr[++readhead];
					}
				}

```

Will test them soon.

### 814pm

Splitting regex variable ops into two. Also revising that regex.

`var ops = /[-&|!+*\/=<>%:\]\[\(\)\{\}\.,;?]/;`

Now:

opkeys: `/[-&|!\+\*\/=<>%?]/`

symbols: `/[.,;:\[\]\{\}\(\)]/`


Punctuation token generator split in fragments.

### 858pm plan
**Types**
1.  specific  -  ( )
2.  order  -  [ ]
3.  group  -  { } :
4.  endline  -  ;
5.  next  -  ,
6.  access  -  .

### 9pm Trying the experiment again

`7/10/2022 636am Thinking of an experiment. Make an object that can hold some arrays and functions.`

Bringing back yesterday morning's experiment. Putting conditional statements into objects.
But this time, no functions in the objects.

Hypothesis:
```
var object = {
    reserved:["class","return"],
    logic:["and","or","not"]
}

"reserved", "logic", ...
object["reserved"][x]

```
I don't know. Seems like a good idea


### 10 minutes later
Going to test the lexer. Hope nothing breaks
Whitespace is still needed. Not a problem

Nitpicks
`"sound'`   Double quote String
`"sound"`
`'sound"`   Single quote String
`'sound'`

The quote imbalance shouldn't be accepted

Upgrade to string handler(s):
```
            
            if (stringDouble[stringDouble.length - 1] == '"') {  //" ' ". not ' " '
				tokens.push({ type: 'double quote string', value: stringDouble });
			} else {
				console.log(`Double quote string ${stringSingle} improperly set. `);
			}

```

Having the string handler put in quotes.

### 934pm
YES. The quote validator works! 
Leave the handlers where they are for now.

Weird: 
"hero\"apocalypse"     
```
[
  { type: 'double quote string', value: '"hero"' },
  { type: 'name', value: 'apocalypse' }
]
```
Not going to analyze that any further. 

```
    //in while loop of string handlers

    //REMOVE THIS//
	/*if (el.match(/[\\]/) && expr[readhead + 1].match(/^([nvrtbf]|")$/)) {
		el = expr[readhead + 2];
	}*/
```

### 947pm

Testing multi line comment ignorer

In:
 `I AM /*NOT*/ A HERO`
Out:
 `[ { type: 'name', value: 'I' }, { type: 'name', value: 'AM' } ]`

Should be:
`[ { type: 'name', value: 'I' }, { type: 'name', value: 'AM' }, { type: 'name', value: 'A' }, { type: 'name', value: 'HERO' } ]`

Single line comment ignorer works like a charm though.

Fix: Multi line comment ignorer.

### 1042pm Updates 
*Written now on 7/12/2022 859am*

*   Added conditional block that makes tokens from individual symbol characters
    *  `.`  `,`  `;`  `:`  `[`  `]`  `{`  `}`  `(`  `)`
*   Rewrote block that makes tokens from a sequence of operator characters
    *   `-` `&` `|` `+` `*` `/` `=` `<` `>` `%` `?` `!`
    * Also includes alternative characters for comments
        *  `#` `<backtick * 3>` 
    *   Updated the single line comment ignorer code
    *   Included the multi line comment ignorer. Still needs fixing
*   Changed token type names representing different categories of reserved keywords in id token generator block 
    * Reasons:
        1. to make the lexical info a bit more meaningful for Syntax and/or Semantic Analyses
        2. because the names were better than the generic, bland ones like `reserved_keyword` or `identifier` or `operator`
*   Updated the regex condition that makes assign type tokens so the `=` sign can be accepted
    * New regex:  `/^([-+*\/%*]=|\*{2}=|=)$/`
*   Added two blocks that each make string literal tokens. 
    *   The bodies of the single quote and double quote handlers are nearly the same, so I'll merge them
        *   Quote is added first, then other characters, and finally the closing quote
            *   The string literal is inspected to see if the quotes match.
    *   These handlers can be updated.

`149am 7/12/2022 Tuesday - String handler algorithm draft`
![String literal validation](https://user-images.githubusercontent.com/107377652/178513069-7a50aff6-0d2d-4604-8dd0-5e2d43adeab2.jpg))

### 1154am

```
var opkeys = /[-&|!\+\*\/=<>%?]/;
var ignoreme = /[`#]/;  //Comments only.
```


### 122pm
Replace `el = expr[++readhead];` with `continue`?

### 30 minutes later
Nope.


### 537pm Unrelated
Learning about JS input.

`const x = prompt();` *Didn't work*

readLine?

### 758PM

* Got rid of the multi line comment ignorer. Single line comment ignorer is still a feature

* Merged two quote handlers into one

* Alternate comment keys `<grave>` and `#` are no longer used.

* Conditional regex has been updated for the digit handler. The feature of having scientific notation and positive and negative values is now moot.

### 811pm

* Now including feature of stopping the for loop in the lexer if the improper character sequence is found

```
            //ROBUST UPDATE
            //even amount of quotes in the string
            if (string.match(/"/g).length % 2 == 0) {
				tokens.push({ type: 'double quote', value: string });
			} else if (string.match(/'/g).length % 2 == 0) {
				tokens.push({ type: 'single quote', value: string });
			} else {
				console.log(`String ${string} improperly set. `);
                break   //stop for loop that is reading the entire input string
			}

```

### 922pm

Don't use this condition: `(string.match(/"/g).length % 2 == 0)`
Use `string[0] == '"' && string[string.length - 1] == '"'`

### 1146pm

Almost cracking the multi line comment ignorer problem.
`HOME /* LANDER */ RUNNER`

```
[/*] Multi line comment start skipping. Ignore
[*/] Multi line comment end skipping. Ignore
[
  { type: 'name', value: 'HOME' },
  { type: 'name', value: 'LANDER' },
  { type: 'name', value: 'RUNNER' }
]
```

```
            //SINGLE LINE COMMENT INDICATOR
			} else if (op.match(/^([\/]{2})$/)) {
				console.log(`[${op}] Single line comment found. Ignore`);
			//MULTI LINE COMMENT INDICATOR
			} else if (op.match(/^(\/\*)$/)) {
				console.log(`[${op}] Multi line comment start skipping. Ignore`);
			} else if (op.match(/^(\*\/)$/)) {
				console.log(`[${op}] Multi line comment end skipping. Ignore`);
			} 

```

### 1154pm
Take the comment handling code **OUT** of the while loop on the operator handler section.


### 1203am 7/13/2022
FUCKING YESSS!!!!! I HAVE SOLVED THE MULTI LINE COMMENT IGNORER PROBLEM!

### 1214 am

The lexer is done now. Tune up complete. On to the parser!

```
            //Multi line comment ignorer algorithm
            if (op.match(/^(\/\*)$/)) {
				console.log(`[${op}] Multi line comment start skipping. Ignore`);

				el = expr[++readhead];

				//stopper variable
				let stop = ""
				while (el.match(/[^\n]/)) {
					//If EOF reached, stop
					if (readhead == expr.length - 1) {
						break;
					}

					//accepts * or /. update later
					if(el.match(/[\/\*]/)){
						stop += el
					}

					//if stop is */ stop loop
					if (stop.match(/\*\//)) {
						break;
					}

					el = expr[++readhead];
				}
				console.log(`[${stop}] Multi line comment end`);
            }
```

### 1220am
LEXER TUNE UP COMPLETE.

Estimated time: 3.5 days.

### 7/13/2022

### 921 am

Back to lexer tune up. New idea

`Inside digit handler: `
```
            while (el.match(digits)) {
				number += el;

				if (readhead == expr.length - 1) {
					break;
				}
				el = expr[++readhead];

				//update this block for scientific notation.
                //34E45  No
                //5.6E45  Yes
                //4.6E-7  Also yes
				if (el.match(/[-+\.Ee]/)) {
					number += el;
					if (readhead == expr.length - 1) {
						break;
					}
					el = expr[++readhead];
				}
			}

```

Updating feature for scientific notation token generation:

```
    } else if (number.match(/^(\d{1,2}\.[0-9]*[Ee]([-+]\d{1,2}|\d{1,2}))$/)) {
		tokens.push({ type: 'scientific', value: number });	
    }
```

### 809pm
Lexer tune up is finally done.