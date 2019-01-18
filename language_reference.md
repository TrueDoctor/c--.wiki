C-- Ideen

## Datentypen

* void

* int (32 bit)

* (struct)

* (array)

## Syntax

* int/void x;

* return expression;

* inline bf_code;

* x = expression;

* if (expression) { code1 } else { code2 }

* while (expression) { code }

* for (expression) { code }

* int/void x([parameters]) { code }

## Tokens

* keyword (s.u.)

* identifier (names: var, func… )

* separator ((,;){})

* literal (int, bool, char)

* operator (\+ \- \* / % )

* comment

## Keywords

* if

* else

* while

* for

* return

* inline

* int

* void

## Separators

* =

* (

* )

* {

* }

* ,

* ;

## Operators

* \+

* \-

* \*

* /

* %

* (>>)

* (<<)

* (&)

* (|)

* (~)

* \=\=

* !\=

* \>

* \<

* >\=

* <\=

* and 

* or

* not

## Comments

* \#

## Parser

* function

    * statement*

    * block

* block

    * statement*

* statement

    * if

    * else

    * while

    * for

    * return

    * inline

    * int

    * void

    * x \=

    * expression

## Nodes

* decl

* func

* statement

    * block

    * if

    * loop

    * return

    * inline

    * func_call

    * assign

* expression

    * bin_op

    * un_op

    * var

    * func_call

    * int

## Grammar

<type> ::= ‘int’  # add other types here

<program> ::= { ( <function> | <block-item> ) }

<function> ::= ( <type> | ‘void’ ) <id> '(' [ <type> <id> { ‘,’ <type> <id> } ] ')' <block>

<block> ::= ‘{‘ { <block-item> } ‘}’

<block-item> ::= <statement> | <declaration>

<declaration> ::= <type> <id> [ ‘=’ <exp> ] ‘;’

<statement> ::= 'return' <exp> ';’

              | 'inline' <bf-code> ‘;’

              | <function-call> ‘;’

              | <id> ’=’ <exp> ‘;’

              | <block>

              | ‘if’ ‘(‘ <exp> ‘)’ <statement> [ ‘else’ <statement> ]

              | <loop> ’(‘ <exp> ‘)’ <statement>  # or [ <exp> ] ’;’ instead of <exp> ‘;’

<loop> ::= ’for’ | ‘while’

<exp> ::= <logical-and-exp> { ‘or’ <logical-and-exp> }

<logical-and-exp> ::= <equality-exp> { ‘and’ <equality-exp> }

<equality-exp> ::= <relational-exp> { ("!=" | "==") <relational-exp> }

<relational-exp> ::= <additive-exp> { ("<" | ">" | "<=" | ">=") <additive-exp> }

<additive-exp> ::= <term> { ("+" | "-") <term> }

<term> ::= <factor> { (‘*’ | ‘/’ | ‘%’) <factor> }

<factor> ::= <function-call>

           | ‘(‘ <exp> ‘)’

           | <unary-op> <factor>
 
           | <int>

           | <id>

<function-call> ::= <id> ‘(‘ [ <exp> { ‘,’ <exp> } ] ‘)’

<unary-op> ::= ‘not’ | ‘~’ | ‘-’ | ‘+’

fail if:

* 2 function definitions of same function name

* function call with wrong number of args

## Speicherorganisation

* Array als Stack für Variablen und temporäre Daten nutzen

* Stack Pointer (SP) zeigt auf die erste freie Zelle

* Base Pointer (BP) zeigt auf den Anfang des aktuellen Scopes

* Zellen rechts vom SP können immer benutzt werden (für neue Variablen und temporäre Daten für die Auswertung von Expressions)

* bei Variablendeklaration wird eine neue Zelle reserviert (SP++) und der Name in einer var list gespeichert (Index ist Position im Stack, also Adresse der Zelle)

* wenn Variablen verwendet werden, wird in der var list von rechts nach links geschaut ob sie vorhanden ist

* beim Verlassen eines Scopes wird der SP auf den BP gesetzt und die lokalen Variablen (alle Elemente von var mit Index größer als BP) gelöscht, dann wird der vorherige BP wiederhergestellt (z. B. durch list von BP realisierbar)

