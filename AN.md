# Algebraic Notation

The chess engine and the gnuchess back end support two forms of move notation:
* CAN - Coordinate Algebraic Notation
* SAN - FIDE recognized Standard Algebraic Notation

### Note

## Backus-Naur Form
<!-- block code is bnf, but not supported? rust is a hack -->
```rust
(* Algebraic Notation *)
an ::= can | san 

(* Coordinate Algebraic Notation *)
can ::= can_promotion
      | pos pos

(* pawn promotion *)
can_promotion ::= pos pos "(" major_piece ")"
                | pos pos PROMOTION_MODIFIER major_piece

(* Standard Algebraic Notation *)
san ::= basic_move
      | capture
      | en_passant
      | castling
      | promotion

(* basic move: no capture, no special move *)
basic_move ::= pawn_move
             | major_piece_move

(* capture move *)
capture ::= pawn_capture            (* pawn captures a piece *)
          | major_piece_capture     (* major piece captures a piece *)

en_passant ::= FILE CAPTURE_MODIFIER pos EN_PASSANT_MODIFIER

castling ::= CASTLING_KINGSIDE | CASTLING_QUEENSIDE

promotion ::= FILE "8" PROMOTION_MODIFIER major_piece
            | FILE "1" PROMOTION_MODIFIER major_piece

pawn_move ::= pos

major_piece_move ::= major_piece pos

(* pawn capturing a piece *)
pawn_capture ::= FILE CAPTURE_MODIFIER pos

(* major piece capturing a piece *)
major_piece_capture ::= major_piece CAPTURE_MODIFIER pos

(* capture piece modifier *)
CAPTURE_MODIFIER ::= "x" | ":"

(* en passant modifier *)
EN_PASSANT_MODIFIER ::= "e.p"

CASTLING_KINGSIDE  ::= "0-0"

CASTLING_QUEENSIDE ::= "0-0-0"

PROMOTION_MODIFIER ::= "=" | "/"

CHECK_MODIFIER ::= "+"

CHECKMATE_MODIFIER ::= "#"

RESIGN ::= "resign"

end_of_game ::= WHITE_WINS | BLACK_WINS | DRAW

WHITE_WINS ::= "1-0"
BLACK_WINS ::= "0-1"
DRAW       ::= "1/2-1/2"

piece ::= major_piece | PAWN

major_piece ::= KING | QUEEN | BISHOP | KNIGHT | ROOK

KING    ::= "K"
QUEEN   ::= "Q"
BISHOP  ::= "B"
KNIGHT  ::= "N"
ROOK    ::= "R"
PAWN    ::= "P"

pos ::= FILE RANK

FILE ::= "a" | "b" | "c" | "d" | "e" | "f" | "g" | "h"
RANK ::= "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8"

```
