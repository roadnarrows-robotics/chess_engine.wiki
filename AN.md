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

(* Coordinate Algebraic Notation.
can ::= pos pos
      | pos pos can_promotion

(* CAN pawn promotion. Examples: "(Q)" "=N" *)
can_promotion ::= "(" major_piece ")"
                | promotion_mod major_piece

(* Standard Algebraic Notation *)
san ::= basic_move
      | capture
      | en_passant
      | castling
      | promotion

(* SAN basic move (i.e. no capture, no special move). *)
basic_move ::= pawn_move
             | major_piece_move

(* SAN capture move. *)
capture ::= pawn_capturing        (* pawn captures a piece *)
          | major_piece_capturing (* major piece captures a piece *)

(* SAN en passant move. Example: "exd6e.p" *)
en_passant ::= file capture_mod pos en_passant_mod

(* SAN castling move. *)
castling ::= castling_kingside | castling-queenside

(* SAN pawn promotion move. Examples: "b8=Q" "b1=Q" *)
promotion ::= file rank_ult promotion_mod promotion_piece

(* SAN pawn basic move. Examples: "c3" "e5" "de3" *)
pawn_move ::= pos
            | disambiguation pos

(* SAN major piece basic move. Examples: "Nc3" "Kd2" "Rdd5" "N5f3" *)
major_piece_move ::= major_piece pos
                   | major_piece disambiguation pos

(* SAN pawn capturing a piece. Examples: "exd7" "axb4" *)
pawn_capturing ::= file capture_mod pos

(* SAN major piece capturing a piece. Examples: "Bxe5" "Ngxf3" *)
major_piece_capturing ::= major_piece capture_mod pos
                        | major_piece disambiguation capture_mod pos

(* SAN move disambiguation in priority order. *)
disambiguation ::= file (* disambiguate by including move's starting file *)
                 | rank (* disambiguate by including move's starting rank *)
                 | pos  (* disambiguate by including move's starting position *)

(* Capture piece modifier. *)
capture_mod ::= "x" | ":"

(* En passant modifier. *)
en_passant_mod ::= "e.p"

(* Castling kingside move. *)
castling_kingside  ::= "0-0"

(* Castling queenside move. *)
castling-queenside ::= "0-0-0"

(* Promotion modifier. *)
promotion_mod ::= "=" | "/"

(* Check modifier. *)
check_mod ::= "+" | "++"

(* Checkmate modifier. *)
checkmate_mod ::= "#"

(* resign from game (not part of SAN) *) 
resign ::= "resign"

(* End of game outcome (not part of SAN) *)
end_of_game ::= white_wins | black_wins | draw

(* Winners. *)
white_wins ::= "1-0"
black_wins ::= "0-1"
draw       ::= "1/2-1/2"

(* Any chess peice. *)
piece ::= major_piece | pawn

(* Any major (non-pawn) piece. )
major_piece ::= king | queen | bishop | knight | rook

(* Any promotable piece. *)
promotion_piece ::= queen | bishop | knight | rook

(* Chess pieces *)
king    ::= "K"
queen   ::= "Q"
bishop  ::= "B"
knight  ::= "N"
rook    ::= "R"
pawn    ::= "P"

(* Castling kingside king source and destination positions. *)
move_castling_kingside  ::= "e" "1" "g" "1"   (* white *)
                          | "e" "8" "g" "8"   (* black *)

(* Castling queenside king source and destination positions. *)
move_castling_queenside ::= "e" "1" "c" "1"   (* white *)
                          | "e" "8" "c" "8"   (* black *)

(* Any chess board position. Examples: "a8" "a1" "h8" "h1" *)
pos ::= file rank

(* En passant source rank. *)
rank_src_en_passant ::= "5" | "4"   (* white | black *)

(* En passant destination rank. *)
rank_dst_en_passant ::= "6" | "3"   (* white | black *)

(* Ultimate ranks *)
rank_ult ::= "8" | "1"    (* white | black *)

(* Any chess board file (columns). *)
file ::= "a" | "b" | "c" | "d" | "e" | "f" | "g" | "h"

(* Any chess board rank (rows). *)
rank ::= "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8"

```
