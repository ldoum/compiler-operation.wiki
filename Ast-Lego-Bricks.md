1227am 7/23/2022

A list of common code pieces in ast form. Shoutout to btmills.
[More info](https://btmills.github.io/parserapi/#Program)

# Programs
A complete program source tree.

```
{
    type: "Program";
    body: [ Statement ];
}
```

# Functions
A function declaration or expression. 

```
{
    id: Identifier | null;
    params: [ Pattern ];
    defaults: [ Expression ];
    rest: Identifier | null;
    body: BlockStatement 
}
```

# Statements
Any statement.

### A block statement, i.e., a sequence of statements surrounded by braces.
```
{
    type: "BlockStatement";
    body: [ Statement ];
}
```

### An expression statement, i.e., a statement consisting of a single expression.
```
{
    type: "ExpressionStatement";
    expression: Expression;
}
```

### An if statement.
```
{
    type: "IfStatement";
    test: Expression;
    consequent: Statement;
    alternate: Statement | null;
}
```

### A break statement.
```
{
    type: "BreakStatement";
}
```

### A continue statement.
```
{
    type: "ContinueStatement";
}
```

### A switch statement.

The lexical flag is metadata indicating whether the switch statement contains any unnested let declarations (and therefore introduces a new lexical scope).
```
{
    type: "SwitchStatement";
    discriminant: Expression;
    cases: [ SwitchCase ];
}
```

### A return statement.
```
{
    type: "ReturnStatement";
    argument: Expression | null;
}
```

### A throw statement.
```
{
    type: "ThrowStatement";
    argument: Expression;
}
```

### A try statement.
```
{
    type: "TryStatement";
    block: BlockStatement;
    handler: CatchClause | null;
    finalizer: BlockStatement | null;
}
```

### A while statement.
```
{
    type: "WhileStatement";
    test: Expression;
    body: Statement;
}
```

### A do/while statement.
```
{
    type: "DoWhileStatement";
    body: Statement;
    test: Expression;
}
```

### A for statement.
```
{
    type: "ForStatement";
    init: VariableDeclaration | Expression | null;
    test: Expression | null;
    update: Expression | null;
    body: Statement;
}
```

### A for/in statement, or, if each is true, a for each/in statement.
```
{
    type: "ForInStatement";
    left: VariableDeclaration | Expression;
    right: Expression;
    body: Statement;
    each: boolean;
}
```

### A for/of statement.
```
interface ForOfStatement <: Statement {
    type: "ForOfStatement";
    left: VariableDeclaration | Expression;
    right: Expression;
    body: Statement;
}
```

# Declarations
Any declaration node.

### A function declaration.
```
{
    type: "FunctionDeclaration";
    id: Identifier;
    params: [ Pattern ];
    defaults: [ Expression ];
    rest: Identifier | null;
    body: BlockStatement 
}
```

### A variable declaration, via one of var, let, or const.
```
{
    type: "VariableDeclaration";
    declarations: [ VariableDeclarator ];
    kind: "var" | "let" | "const";
}
```

### A variable declarator.
```
{
    type: "VariableDeclarator";
    id: Pattern;
    init: Expression | null;
}
```

# Expressions
Any expression node.

### A this expression.
```
{
    type: "ThisExpression";
}
```

### An array expression.
```
{
    type: "ArrayExpression";
    elements: [ Expression | null ];
}
```

### An object expression.

A literal property in an object expression can have either a string or number as its value.

Ordinary property initializers have a kind value "init"; getters and setters have the kind values "get" and "set", respectively.
```
{
    type: "ObjectExpression";
    properties: [ Property ];
}
```

### A function expression.
```
{
    type: "FunctionExpression";
    id: Identifier | null;
    params: [ Pattern ];
    defaults: [ Expression ];
    rest: Identifier | null;
    body: BlockStatement
}
```

### A fat arrow function expression, i.e., `let foo = (bar) => { /* body */ }`.
```
{
    type: "ArrowExpression";
    params: [ Pattern ];
    defaults: [ Expression ];
    rest: Identifier | null;
    body: BlockStatement | Expression;
    generator: boolean;
    expression: boolean;
}
```


### A sequence expression, i.e., a comma-separated sequence of expressions.
```
{
    type: "SequenceExpression";
    expressions: [ Expression ];
}
```

### A unary operator expression.
```
{
    type: "UnaryExpression";
    operator: UnaryOperator;
    prefix: boolean;
    argument: Expression;
}
```
UnaryOperators: `"-" | "+" | "!" | "~" | "typeof" | "void" | "delete"`

### A binary operator expression.
```
{
    type: "BinaryExpression";
    operator: BinaryOperator;
    left: Expression;
    right: Expression;
}
```
BinaryOperators: `"==" | "!=" | "===" | "!==" | "<" | "<=" | ">" | ">=" | "<<" | ">>" | ">>>" | "+" | "-" | "*" | "/" | "%" | "&" | "|" | "^" | "in" | "instanceof"`



### An assignment operator expression.
```
{
    type: "AssignmentExpression";
    operator: AssignmentOperator;
    left: Expression;
    right: Expression;
}
```
AssignmentOperators: `"=" | "+=" | "-=" | "*=" | "/=" | "%=" | "<<=" | ">>=" | ">>>=" | "|=" | "^=" | "&="` 
    


### An update (increment or decrement) operator expression.
```
{
    type: "UpdateExpression";
    operator: UpdateOperator;
    argument: Expression;
    prefix: boolean;
}
```
UpdateOperators: `"++" | "--"`

### A logical operator expression.
```
{
    type: "LogicalExpression";
    operator: LogicalOperator;
    left: Expression;
    right: Expression;
}
```
LogicalOperator: `"||" | "&&"`


### A conditional expression, i.e., a ternary ?/: expression.
```
{
    type: "ConditionalExpression";
    test: Expression;
    alternate: Expression;
    consequent: Expression;
}
```

### A new expression.
```
{
    type: "NewExpression";
    callee: Expression;
    arguments: [ Expression | null ];
}
```

### A function or method call expression.
```
interface CallExpression <: Expression {
    type: "CallExpression";
    callee: Expression;
    arguments: [ Expression | null ];
}
```

### A member expression.
```
{
    type: "MemberExpression";
    object: Expression;
    property: Identifier | Expression;
    computed: boolean;
}
```

# Patterns

### An object-destructuring pattern.

A literal property in an object pattern can have either a string or number as its value.
```
{
    type: "ObjectPattern";
    properties: [ PropertyPattern ];
}
```

### An object property pattern.
```
{
    type: "PropertyPattern";
    key: Literal | Identifier;
    value: Pattern;
}
```

### An array-destructuring pattern.
```
{
    type: "ArrayPattern";
    elements: [ Pattern | null ];
}
```

# Clauses

### A case (if test is an Expression) or default (if test === null) clause in the body of a switch statement.
```
{
    type: "SwitchCase";
    test: Expression | null;
    consequent: [ Statement ];
}
```

# Miscellaneous

### An identifier.
```
{
    type: "Identifier";
    name: string;
}
```

### A literal token.
```
{
    type: "Literal";
    value: string | boolean | null | number | RegExp;
}
```

### An object property initializer.
```
interface Property < Node {
    type: "Property";
    key: Literal | Identifier;
    value: Expression;
    kind: "init" | "get" | "set";
}
```

