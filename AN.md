# Algebraic Notation

The chess engine and the gnuchess back end support two forms of move notation:
* CAN - Coordinate Algebraic Notation
* SAN - FIDE recognized Standard Algebraic Notation

### Note

## Backus-Naur Form
<!-- block code is bnf, but not supported? rust is a hack -->
```bnf
(* Algebraic Notation *)
an ::= can | san 

(* Coordinate Algebraic Notation *)
can ::= can_promotion
      | pos pos

(* CAN pawn promotion; examples: "a7a8(Q)" "d2d1=N" *)
can_promotion ::= pos pos "(" major_piece ")"
                | pos pos PROMOTION_MODIFIER major_piece

(* Standard Algebraic Notation *)
san ::= basic_move
      | capture
      | en_passant
      | castling
      | promotion

(* SAN basic move; no capture, no special move *)
basic_move ::= pawn_move
             | major_piece_move

(* SAN capture move *)
capture ::= pawn_capture            (* pawn captures a piece *)
          | major_piece_capture     (* major piece captures a piece *)

(* SAN en passant move *)
en_passant ::= FILE CAPTURE_MODIFIER pos EN_PASSANT_MODIFIER

(* SAN castling move *)
castling ::= CASTLING_KINGSIDE | CASTLING_QUEENSIDE

(* SAN pawn promotion move; examples: "b8=Q" "b1=Q" *)
promotion ::= FILE rank_ult PROMOTION_MODIFIER promotion_piece

(* pawn basic move; examples: "c3" "e5" "de3" *)
pawn_move ::= pos
            | pos_src pos

(* major piece basic move; examples: "Nc3" "Kd2" "Rdd5" "N5f3" *)
major_piece_move ::= major_piece pos
                   | major_piece pos_src pos

(* pawn capturing a piece *)
pawn_capture ::= FILE CAPTURE_MODIFIER pos

(* major piece capturing a piece *)
major_piece_capture ::= major_piece CAPTURE_MODIFIER pos
                      | major_piece pos_src CAPTURE_MODIFIER pos

pos_src ::= FILE (* disambiguate by including starting file *)
          | RANK (* disambiguate by including starting rank *)
          | pos  (* disambiguate by including starting position *)

(* capture piece modifier *)
CAPTURE_MODIFIER ::= "x" | ":"

(* en passant modifier *)
EN_PASSANT_MODIFIER ::= "e.p"

CASTLING_KINGSIDE  ::= "0-0"

CASTLING_QUEENSIDE ::= "0-0-0"

PROMOTION_MODIFIER ::= "=" | "/"

CHECK_MODIFIER ::= "+"

CHECKMATE_MODIFIER ::= "#"

(* resign from game *) 
RESIGN ::= "resign"

(* end of game outcome *)
end_of_game ::= WHITE_WINS | BLACK_WINS | DRAW

WHITE_WINS ::= "1-0"
BLACK_WINS ::= "0-1"
DRAW       ::= "1/2-1/2"

(* any chess peices *)
piece ::= major_piece | PAWN

(* any major (non-pawn) piece )
major_piece ::= KING | QUEEN | BISHOP | KNIGHT | ROOK

(* any promotable piece *)
promotion_piece ::= QUEEN | BISHOP | KNIGHT | ROOK

(* chess pieces *)
KING    ::= "K"
QUEEN   ::= "Q"
BISHOP  ::= "B"
KNIGHT  ::= "N"
ROOK    ::= "R"
PAWN    ::= "P"

(* ultimate ranks *)
rank_ult ::= "1" | "8"

(* any chess board position; examples: "a8" "a1" "h8" "h1" *)
pos ::= FILE RANK

(* any chess board file (columns) *)
FILE ::= "a" | "b" | "c" | "d" | "e" | "f" | "g" | "h"

(* any chess board rank (rows) *)
RANK ::= "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8"

```
