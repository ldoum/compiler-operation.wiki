## 1105pm 7/5/2022 Tuesday

## Parser op


Before I begin, a shoutout to Jaime Builds for his repository in javascript. Now I don't have to spend time translating from Python to JS!
https://github.com/jamiebuilds/the-super-tiny-compiler/blob/master/the-super-tiny-compiler.js


### 4 minutes later

I'll just copy and paste the parser and analyze it line by line. 


![upside down tree](http://www.mathcs.emory.edu/~cheung/Courses/554/Syllabus/5-query-opt/FIGS/parseTree01.gif)

### 1122pm

Renaming `placeholder.js` to `testing.js`.


`Code type A ---->  compiler -------> Code type B`

Apparently there are six steps:

[*Explanation of how a compiler works*](https://www.baeldung.com/cs/how-compilers-work)

*   Lexical Analysis
    * Process:
        1. Source code
        : put line by line into the lexer
        2. Lexeme
        : a sequence of characters split from a string
        3. Token
        : object that describes the lexeme. 
        - Information: 
            1. What type of lexeme is it? 
            2. What value does the lexeme hold?
        - Defines the vocabulary
        4. Array of token objects
   


*   Syntax Analysis
    * Process:  
        1. Array of token objects
            * tokens - Lego bricks
        2. Abstract syntax tree
        : represents the logical structure of the program
            * First looks for:
                1. Proper grammar
                2. Syntax correctness
            * If everything checks out, build the tree. Otherwise, throw an error
        3. Heavily nested ast object
   


*   Semantic Analysis
    * Process: 
        1. Heavily nested ast object
        2. Traversal of the tree
        : Navigate to each node of the tree
            * checks for any semantic errors
                1. assigning the wrong type to a variable
                2. declaring variables with the same name in the same scope
                3. using an undeclared variable
                4. using language’s keyword as a variable name
            * Steps
                1. Type checking – inspects type match in assignment statements, arithmetic operations, functions, and method calls.
                2. Flow control checking – investigates if flow control structures are used correctly and if classes and objects are correctly accessed.
                3. Label checking – validates the use of labels and identifiers.
        3. Annotated AST
    


*   Intermediate Code Generation
    1. High-Level – similar to the source language. In this form, we can easily boost the performance of source code. However, it’s less preferred for enhancing the performance of the target machine.
    2. Low-Level – close to the machine’s machine code. It’s preferred for making machine-related optimizations.

*   ~~Optimization
    : the compiler uses a variety of ways to enhance the efficiency of the code.~~
    **Optimization is skipped because I want to translate the code only**
*   Code Generation: Finally, the compiler converts the optimized intermediate code to the target language


### 1217am 7/6/2022

Looking at jamiebuilds' parser now.

In: 
```
[
	{ type: 'paren', value: '(' },
	{ type: 'name', value: 'add' },
	{ type: 'number', value: '2' },
	{ type: 'paren', value: '(' },
	{ type: 'name', value: 'subtract' },
	{ type: 'number', value: '4' },
	{ type: 'number', value: '2' },
	{ type: 'paren', value: ')' },
	{ type: 'paren', value: ')' }
]
```

Out:
```
{
  type: 'Program',
  body: [ { type: 'CallExpression', name: 'add', params: [Array] } ]
}
```

* Program [root]
    * CallExpression (add)
        * NumberLiteral {2} - params 1
        * CallExpression (subtract)
            * NumberLiteral {4} - params 2a
            * NumberLiteral {2} - params 2b

Basically this tree right here:
```

                              Program 
                                |
                                |
                                |
                      CallExpression (add)
                      /             \
                     /               \
       NumberLiteral {2}        CallExpression (subtract)
                                    /          \
                                   /            \
                         NumberLiteral {4}   NumberLiteral {2}

```

### 1151am
Recap: How to access stuff in a object

`findit.middleName`
`findit["middleName"]`

The node is an object. Nodes carry smaller nodes in their arrays.

### 1205pm  

## Traverser Analysis
I was going to build my own function of traversing all of the nodes, but the solution was already done.
I'll still build one though.

### [About 5 hours before  737pm ]

Plan for my parser


Reserved id tokens - add, subtract, print, function, whatever shouldn't be used as a regular name for your language 
* make a node out of them that can carry other nodes [branch]

Regular id or number or operator or character tokens 
* make a node out of them [leaf] 
* or combine the tokens together into a leaf node if they match a proper sequence

Tokens with character values: `(` , `)` , `[` , `]` , `{` , `}` 
* Architect tokens. Defines the structure of the ast. Don't make nodes out of them

Tokens with unwanted character values: IGNORE

### 1217am 7/7/2022

#### Traversing:
```
    -> Program (enter)
      -> CallExpression (enter)
        -> Number Literal (enter)
        <- Number Literal (exit)
        -> Call Expression (enter)
           -> Number Literal (enter)
           <- Number Literal (exit)
           -> Number Literal (enter)
           <- Number Literal (exit)
        <- CallExpression (exit)
      <- CallExpression (exit)
    <- Program (exit)
```

function traverser(ast, visitor) {

    function traverseArray(array, parent) {
      array.forEach(child => {
        traverseNode(child, parent);
      });
    }
  
    function traverseNode(node, parent) {
  
      let methods = visitor[node.type];
  
      if (methods && methods.enter) {
        methods.enter(node, parent);
      }
  
      switch (node.type) {
  
        case 'Program':
          traverseArray(node.body, node);
          break;
        case 'CallExpression':
          traverseArray(node.params, node);
          break;
        case 'NumberLiteral':
        case 'StringLiteral':
          break;
        default:
          throw new TypeError(node.type);
      }
  
      if (methods && methods.exit) {
        methods.exit(node, parent);
      }
    }
  
    //
    traverseNode(ast, null);
}

  `(add 2 (subtract 4 2))`

### 1237am

Rewriting the parser by switching the if statements to switch...cases 
Manual optimization of the code 

```
if (token.type === 'string')  
---> case 'string': ...  break; switch(token.type)

if (token.type === 'paren' && token.value === '(') 
---> case '(': ... break; switch(token.value)

while (token.type !== 'paren' || (token.type === 'paren' && token.value !== ')'))
---> while(token.value != ')')

```

`!==` to `!=`
`===` to `=`

The token values are already of the same type.

### 158am
default section in walk function:

If the token type/value is unknown, you need a way to stop the while loop or else the walk function will keep executing

current = token.length //okay but ruins the whole parsing process after the invalid token.
token = tokens[++current]; //skip the invalid token. The invalid one is undefined.

### 1229pm

Dot notation: access object properties



### 304pm 7/7/2022

BACK TO PARSER 

How do I form a syntax tree out of the syntax of this:
```
class Person{
    public:
        Person();
        Person(string fullName, int howOld);
    private:
        string name;
        int age;
};

Person buzz("Hughie", 28)

```
?

Or this:
```
function helpMe(there){

    return there
}

```
?

### 749am 7/17/2022

Breaking down JaimeBuild's parser. So I can reverse engineer it. Can the walk function be used outside the parser function itself?

### 1046am Drew out the parsing algorithm:
![20220717_104212](https://user-images.githubusercontent.com/107377652/179403867-bea21309-1178-4370-abff-4738f9c4d5dd.jpg)

### 1204pm Why the walk function is inside the parser

Because both functions share a variable named current. Both of JamieBuilds' and Siraj Raval's parsers use the variable to run the while loop that may act as a base case for the walk function. To prevent infinite recursion. And their walk functions use current to keep track of which token they are on.

### 10 minutes later
Apparently the while loop isn't needed after all. I was expecting the parser to crash. Actually, the walk function executed once and only parsed the first token. I'll need to put a for loop inside the walk function itself to alleviate this.

```
var tokens = [
	{ type: 'number', value: '8' },  
	{ type: 'number', value: '4' },
	{ type: 'number', value: '2' },
];

{ type: 'Program', body: [ { type: 'NumberLiteral', value: '8' } ] }
```

### 111pm 
Having an issue with my parser. Honestly thought omitting the while loop in the parser and putting the loop in the walk function thats above the parser would work.

```
function parser(tokens) {

	let ast = {
		type: 'Base',
		body: []
	};

        //executes once. Not the outcome I was going for 
	ast.body.push(walk(/*some content here*/));
	
	return ast;

}
```

### 515pm Solution
Make current variable global.

### 518pm 7/17
The parser works now.

### 1218pm 7/19/2022 Parser help
Learning about trees since yesterday afternoon. Still a bit stumped on them. Made a playlist on trees to help me out with learning postorder, preorder, and inorder traversal. Figured it would clarify how I should establish the order of importance like in PEMDAS.