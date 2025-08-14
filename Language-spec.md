# Introduction
Specification of the ___ language. ___ is a low-level programming language inspired by C. It is strongly typed and does not have a garbage collector.
# Notation
Syntactic components will be described in the form `component : definition`. Alternative definitions are provided on separate lines. Optional symbols will be surrounded by [[]] as follows `[[optional]]`.
# Lexical Elements
TODO
# Variables and Memory
A variable holds a value of a specific type. Each variable belongs to the scope it is declared in and can only be modified within said scope. Unlike most other languages, variables are considered separate from addressable memory and, therefore, cannot be pointed to. The only way to access the value stored by a variable is by using the identifier bound to that variable. An identifier may map to at most one variable in each scope.

Values can also be stored in either stack or heap memory, and referred to through a pointer to that memory. 
# Statements 
A ___ program is a single statement. Each non-empty statement contains one expression and optionally another statement following a semicolon. The semicolon guarantees that the expression to its left is evaluated before the statement to its right.
<pre>
Statement : 
    Empty
    Expression
    Expression;Statement
</pre>
To evaluate a non-empty statement, the expression is evaluated first. If there is no following statement, the value of the expression is returned as the value of the statement. Otherwise, evaluate the following statement and return its value. The empty statement evaluates to 0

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
If expressions evaluate to the value of the expression that follows ```if(BooleanExpression)``` if the boolean expression evaluates to true. If the boolean expression evaluates to false, it evaluates to the expression following the optional else, if present, or zero, if not present. Both the true branch and the false branch must evaluate to the same type. 
## While Expressions
<pre>
While_Expression : <b>while(</b>BooleanExpression<b>)</b> Expression
</pre>
## Parentheses Expressions
<pre>
Paren_Expression : <b>(</b>Expression<b>)</b>
</pre>
A parenthesis expression contains an inner expression and evaluates to the value of that expression. Empty parentheses evaluate to 0.
## Scope Expressions
<pre>
Scope_Expression : <b>{</b>Statement<b>}</b>
</pre>
A scope expression contains a statement and evaluates to the value of the inner statement. A scope may read but not modify any variables in its enclosing scope. In cases where some form of interaction with the enclosing scope is necessary, a value should be returned from the scope as below. This ensures that all changes to the value of a variable happen in the scope it exists in, improving code clarity. 

If an identifier could refer to either a variable in the current scope or the enclosing scope, it will resolve to the variable in the current scope. That is, the variable from the enclosing scope is shadowed.
<pre>
...
int i = 567;
while(i != 1) i = {
  int p = i;
  print(p);
  if(i % 2 == 0) 
    i / 2 
  else 
    i * 3 + 1
}
</pre>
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


  

