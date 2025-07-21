# Introduction
Specification of the ___ language. ___ is a low-level programming language inspired by C. It is strongly typed and does not have a garbage collector.
# Notation
Syntactic components will be described in the form `component : definition`. Alternative definitions are provided on separate lines. Optional symbols will be surrounded by [[]] as follows `[[optional]]`.
# Lexical Elements
TODO
# Statements 
A ___ program is a single statement. Each nonempty statement contains one expression and the next statement or expression to execute after that one. An empty statement contains no expression or next expression, and corresponds to the empty program.
<pre>
Statement : 
    Empty
    Expression;Expression
    Expression;Statement
</pre>
A statement evaluates to the value of the following statement or expression. The empty statement evaluates to 0.
# Expressions
Expressions are a valid sequence of operators and operands that represent some combination of computation, assignment, and declaration. Expressions can evaluate to a value.

<pre>
Expression:
    Constant
    Identifier
    Prefix_Expression
    Postfix_Expression
    Infix_Expression
    Paren_Expression
    Scope_Expression
    If_Expression
    While_Expression
</pre>
## If Expressions
<pre>
If_Expression : <b>if(</b>BooleanExpression<b>)</b> Expression [[<b>else</b> Expression]]
</pre>
If expressions evaluate to the value of the expression that follows ```if(BooleanExpression)``` if the boolean expression evaluates to true. If the boolean expression evaluates to false, it evaluates to the expression following the optional else, if present, or zero, if not present. Both the true branch and the false branch must have the same type. 
## While Expressions
<pre>
While_Expression : <b>while(</b>BooleanExpression<b>)</b> Expression
</pre>
## Scope Expressions and Parentheses Expressions
<pre>
Paren_Expression : <b>(</b>Expression<b>)</b>
Scope_Expression : <b>{</b>Statement<b>}</b>
</pre>
A parenthesis expression contains an inner expression and evaluates to the value of that expression. Empty parentheses evaluate to 0. A scope expression contains a statement and evaluates to the value of the inner statement.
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


  

