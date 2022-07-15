### Clarification

Since 240pm 7/13/2022

Lexeme - either a single character or a group of characters in the source code. *Not* just a group of **more than 1** characters. They are the words of the program.


# Lexical Analysis
1. Scanner - Reads the entire program. Turns 1 or more characters into lexical units or lexemes.
2. Lexer - takes the lexemes and declares what category they should be under. The certain category is a token. The token is *usually* paired with a name and a value.

>Lexers do not know nor care about the grammar of a sentence or the meaning of a text or program; all it knows about are the meaning of the words themselves.
>the compiler doesn’t know or have access to these “individual parts”. Rather, it has to first identify and find them, and then do the work of splitting apart the text into individual pieces.

spaces and punctuation divvy up the “words” of a sentence
it always does two important things: it scans the code, and then it evaluates it.

## Scanner
Reads everything *1 character* at a time. No matter how big the file is.

>The simplest way of diving up a giant chunk of text is by reading it slowly and systematically, one character at a time. And this is exactly what the compiler does.

For each character that the scanner reads, it marks the line and the position of where that character was found in the source text.

Basically, lines are rows, character positions are columns

```
                              Positions
                              
            0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20            
      ______________________________________________________________
          0 X X X X X X N
          1 T T T X X X X X X X X X N
          2 T T T T T X X X X X N
 Lines    3 T T T T X X X X X N
          4 T T T X X X X
          5 T X X X

```
Returns an array of lexemes. Newlines, eofs and spaces are the dividers.

## Evaluator

Determine what type of word it is. Then turn that word into a token. Tokens are lexemes/lexical units but with more information.

Lexer categories

![lexify categories](https://user-images.githubusercontent.com/107377652/178842105-8c1a53eb-6079-4a87-a0c9-f1c58c0ee684.png)

>An important thing to note about the tokenization process is that we’re neither tokenizing any whitespace (spaces, newlines, tabs, end of line, etc.), nor passing it on to the parser.

However, tabs and spaces and newlines are tokenized in a python compiler.

Scanner - is dumb. only breaks up a text blob into word blocks. it doesn't know what the words mean\
Lexer - is smart. it knows the rules of language A. the lexer follows them to tokenize a word. It knows what the word means


# Syntax Analysis
>the parse tree is built by looking at individual parts of the sentence and breaking down expressions into simpler parts.

Tokens ---> Syntax tree

>A parse tree is a really just a “diagrammed” form of a sentence; that sentence could be written in any language, which means that it could adhere to any set of grammatical rules.



Source:  Medium.com - Vaidehi Joshi
[A not so scary topic about compilers](https://medium.com/basecs/reading-code-right-with-some-help-from-the-lexer-63d0be3d21d)

Phase 0 Language A\
Phase 1: Lexical Analysis\
Phase 2: Syntax Analysis


# Lexical analysis in a nutshell - Modified version of my lexical analyzer
## 1015pm 7/13/2022 Wednesday

Go to compiler mod branch to see.

# 7/13/2022 1130ish pm
can i read through external file?

### 12am 7/14/2022
The answer is a resounding Yes.

const {readFileSync} = require('fs');\
print: readFileSync('./streamer.txt', 'utf-8')


### 1238am
Why my Lexer seemed to skip certain characters that could otherwise be used as a lexeme by other
if statement blocks\

I noticed that a final period character in the streamer.txt file was present in the input array,
but my scanner ignored it entirely when loading up the lexeme array. In fact, the periods that were 
in front of the alphabet characters and not separated by a white space were ignored as well.\

It's because of how the block was made:

```
	if (char.match(/[A-Za-z]/)) {
		var word = '';
		//once the while loop reaches a character the match function is not looking for,
		that loop terminates. The character may be a valid one that can be leximized by other
		blocks, but it gets ignored entirely because when the statement is finished executing.
		So instead, the scanner head moves on to the next element to be scanned.

		while (char.match(/[A-Za-z]/)) {  
			if (index + 1 == train.length - 1) {
				break;
			}
			word += char;
			char = train[++index];
		}

		divvy.push(word);
		//But since I included this line as an experiment, the problem is solved. This line
		moves the scanner head to the left by one on purpose so when the while loops that store a group
		of characters terminate, the scanner will focus on the last element it scanned last and had it
		stored as a multi char lexeme, but the scanner will move to the right by one as the statement block
		is already done executing everything in there. So now the previously forgotten character will become
		a lexeme.
		char = train[--index] 
	}
```

### 1240am
The scanner works well now!

### 112am
Testing the improved scanner by copying and pasting a portion of the transcript of RWBY volume 7 chapter 9 for funsies.
Minor flaw. The single quote handler got triggered by the apostrophe on the word aren't. The scanner thought that
it was the start of the string literal.
I will have to fix both of the quote handlers for ' and " characters

### 120am
"" is meant for string literals. ' is meant to be used as an apostrophe.
Thought it would be a grand feature to handle string literals that look like 'this string'. But it was not a good feature

### 450am
Fixing the string literal handler now

 ```
	if (char.match(/["]/)) {
		var dstring = '';
		char = train[++index];
		while (char.match(/[^"]/)) {
			if (index + 1 == train.length - 1) {
				break;
			}
			dstring += char;
			char = train[++index];
		}
		//remove this line
		char = train[++index];

		divvy.push(dstring);
		//remove this line too
		char = train[--index]

	} else 
	//GET RID OF THIS BLOCK
	if (char.match(/[']/)) {
		var sstring = '';
		char = train[++index];
		while (char.match(/[^']/)) {
			if (index + 1 == train.length - 1) {
				break;
			}
			sstring += char;
			char = train[++index];
		}
		char = train[++index];

		divvy.push(sstring);
		char = train[--index] 

	}
```
### 516am
File system read error. Lexeme array wouldn't print out to the terminal

Solution:
```
const fileSystem = require("fs");
var data = "";

const readStream = fileSystem.createReadStream("input.txt");

readStream.setEncoding("UTF8");

readStream.on("data", (chunk) => {
	data += chunk;
});

readStream.on("end", () => {
	console.log(data);
});

readStream.on("error", (error) => {
	console.log(error.stack);
});


```

It works. Now to connect the read stream stuff to the lexical analyzer. Strike that. Theres an error.

### 529am
Back to readFileSync. Did I forget to include a space after the end of the file? Yes. Yes I did.

### 554am
Updated my string literal handler:

```
	if (char.match(/["]/)) {
		var string = '';

		//add opening quote
		string += char;
		char = train[++index];

		while (!char.match(/["]/)) {
			if (index == train.length - 1) {
				break;
			}
			string += char;
			char = train[++index];
		}

		//add closing quote
		string += char;
		char = train[++index];

		divvy.push(string);
		//leave this line alone.
		char = train[--index]

	} 

```
### 917am

the break condition inside all 5 while loops of each scanner statement might be causing the problem of why
the scanner can't properly display the lexemes after divvying up the text. The same issue happened 12 days 
prior because of the lingering whitespace at the very end of the string that the lexer needed. since the while 
loops used a match function to add a varied amount of specific characters which were searched by a regular expression
and were proven valid, there had to be way to keep the while loops from either moving the scanner head out of bounds, or
running forever as soon as the end of file is reached.


### 250pm
Possible solution:

```
		while (char.match(/[A-Za-z]/)) {
			if (index == everything.length - 1) {
				break;
			} 
			console.log(`Beep Beep ${index}`);
			word += char;
			char = everything[++index];

			//adding this. next character is not the alphabet letter, break.
			if (!char.match(/[A-Za-z]/)){
				break;
			}
			
		}
```

Didn't work.

### 804pm
Analysis - the while loop will still be stuck on the last valid character as the string if fully read.

```
		//rios
		//char stuck on index 3 - s
		while (char.match(/[A-Za-z]/)) {
			
				console.log(`Beep Beep ${index}`);
				word += char; //r  i   o   s   
                //change
                if( index == everything.length - 1 ){
                    break;
                }  
                char = everything[++index];
		}

```
### 822pm 
Last whitespace character after the final character serves as the end of the string. Use that. Literally
no workarounds on that.

### 904pm
Making local lexeme variable for the scanner statement blocks to use.

### 926pm
Rewriting the regular expression of the TAB_INDENT constant from `/\t/` to `/^[ ]{4}$/`. Using the tab key seems impractical

### 938pm
Got rid of TAB_INDENT. Not needed.

### 7/15/2022 1201pm
Question since 2 hours ago: Can comments be tokenized?
Absolutely not. Since comments are ignored anyway.


