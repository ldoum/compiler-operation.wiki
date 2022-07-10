LEXER TUNE UP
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

