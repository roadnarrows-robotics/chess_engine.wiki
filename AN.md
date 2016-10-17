# Algebraic Notation

The chess engine and the gnuchess back end support two forms of move notation:
* CAN - Coordinate Algebraic Notation
* SAN - FIDE recognized Standard Algebraic Notation

### Note

## Backus-Naur Form
```c
char s = "hello\n";
printf(s);
```
```bnf
(* Algebraic Notation *)
an = can | san 

(* Coordinate Algebraic Notation *)
can ::= can-en-passant
      | can-castling
      | pos pos "(" major-piece ")"
      | pos pos "=" major-piece
      | pos pos

(* necessary but not sufficient *)
can-en-passant ::=

(* necessary but not sufficient *)
can-castling ::=

(* Standard Algebraic Notation *)
san ::= basic-move
      | capture
      | en-passant
      | castling
      | promotion

basic-move ::= pawn-move
             | major-move

capture ::= pawn-capture
          | major-capture

en-passant ::= file capture-modifier pos en-passant-modifier

pawn-move ::= pos

major-move ::= major-piece pos

(* pawn capturing a piece *)
pawn-capture ::= file capture-modifier pos

(* major piece capturing a piece *)
major-capture ::= major-piece capture-modifier pos

(* SAN capture piece modifier *)
capture-modifier    ::= "x" | ":"

(* SAN en passant capture piece modifier *)
en-passant-modifier ::= "e.p"

castling-modifier ::= "0-0" | "0-0-0"

check-modifier ::= "+"

checkmate-modifier ::= "#"

resign ::= "resign"

end-of-game ::= "1-0" | "0-1" | "1/2-1/2"

major-piece ::= king | queen | bishop | knight | rook

piece ::= major-piece | pawn

king    ::= "K"
queen   ::= "Q"
bishop  ::= "B"
knight  ::= "N"
rook    ::= "R"
pawn    ::= "P"

pos ::= file rank

file ::= "a" | "b" | "c" | "d" | "e" | "f" | "g" | "h"
rank ::= "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8"

```
