# Introduction
Specification of the ___ language. ___ is a low-level programming language inspired by C. It is strongly typed and does not have a garbage collector.
# Notation
Syntactic components will be described in the form `component : definition`. Alternative definitions are provided on separate lines. Optional symbols will be surrounded by [[]] as follows `[[optional]]`.
# Lexical Elements
TODO
# Statements 
A ___ program is a sequence of statements executed in order. Each statement contains one or more expressions. The different statement types are as follows.
<pre>
Expression_Statement : Expression; 
If_Statement : <b>if</b>(BooleanExpression) Expression [[<b>else</b> Expression]];
While_Statement : <b>while</b>(BooleanExpression) Expression;
</pre>
# Expressions
Expressions are a valid sequence of operators and operands that represent some combination of computation, assignment, and declaration.
## Scope Expressions and Parentheses Expressions
Scopes and Parentheses are expressions that are evaluated with high priority in statements. A parenthesis contains a single expression, and evaluates to the value of that expression. Scopes contain
# Operators
Operators take a fixed number of operands and perform a computation, assignment, or declaration. An operator can be either prefix, infix, or postfix. Each operator has a left and right binding power, which determines evaluation order and associativity.   
```
Operand : 
    Constant 
    Identifier 
    Expression
```
Operator Binding Powers
|LBP|Operator|Description|RBP|
|---|--------|--------|---|
|36|()|function operator||
||int|type declaration prefix operators|34|
|32|= += -= <br/> *= /=|assignment operators|4|
|30|++ --|postfix inc/dec operators||
||++ --|prefix inc/dec operators|28|
|26|* /|infix mult/div operators|27|
|24|+ -|infix add/sub operators|25|
|20|< <= <br/> > >=|comparision operators|21|
|18|== !=|equality operators|19|


  

