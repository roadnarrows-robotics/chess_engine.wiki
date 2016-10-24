# Algebraic Notation
The Chess Engine and _gnuchess_ back end support two forms of
Algebraic Notation (AN) to describe chess moves:
* CAN - Coordinate Algebraic Notation
* SAN - FIDE recognized Standard Algebraic Notation

The Chess Engine converts Algebraic Notation (AN) to a fully qualified
ChessMove class object.
The ROS ChessMove message, mirroring the ChessMove class, is also supported
for chess moves.

### Notes
1. Any chess move in Algebraic Notation cannot be fully qualified without the
current board or game state. For example, the CAN string "c3d4"
specifies the source and destinations chess squares. However the color, moved
piece, and any potential capture are unknown. Likewise the SAN string "Nxg5"
specifies that a knight has captured a piece at square g5, but the color,
source square and captured piece are unknown.
2. There are chess game notations outside of AN that provide necessary
additional game information. 
These indicate events such as a player resigning,
winner, a bad move, etc. Call this AN+.
3. Accomplised chess players have amazing skills in search, tactics, and
strategy, but are dolefully lacking in computer science skills.

## Backus-Naur Form
The Chess Engine supported AN+ is define by the following BNF.
<!-- block code is bnf, but not supported? rust is a hack -->
```rust
(* Algebraic Notation *)
an ::= can | san 

(* Coordinate Algebraic Notation. *)
can ::= pos pos               (* Examples: "b8c7" "d1h5" *)
      | pos pos can_promotion (* Examples: "g7g8(Q)" "h2h1=Q" *)

(* CAN pawn promotion. Examples: "(Q)" "=N" *)
can_promotion ::= "(" promotion_piece ")"
                | promotion_mod promotion_piece

(* Standard Algebraic Notation *)
san ::= basic_move    [check_or_mate]
      | basic_capture [check_or_mate]
      | en_passant    [check_or_mate]
      | castling      [check_or_mate]
      | promotion     [check_or_mate]

(* SAN basic move (i.e. no capture, no special move). *)
basic_move ::= pawn_move          (* pawn moves *)
             | major_piece_move   (* major piece moves *)

(* SAN basic capture move. (i.e. no special capture) *)
basic_capture ::= pawn_capturing        (* pawn captures a piece *)
                | major_piece_capturing (* major piece captures a piece *)

(* SAN en passant move. Example: "exd6e.p" *)
en_passant ::= file capture_mod pos en_passant_mod

(* SAN castling move. Examples: "0-0" "0-0-0" *)
castling ::= castling_kingside | castling_queenside

(* SAN pawn promotion move. Examples: "b8=Q" "b1=Q" "h8Q" "gxf8=N" *)
promotion ::= file rank_ult [promotion_mod] promotion_piece
            | pawn_caputuring [promotion_mod] promotion_piece

(* SAN pawn basic move. Examples: "c3" "e5" "de3" *)
pawn_move ::= [disambiguation] pos

(* SAN major piece basic move. Examples: "Nc3" "Kd2" "Rdd5" "N5f3" *)
major_piece_move ::= major_piece [disambiguation] pos

(* SAN pawn capturing a piece. Examples: "exd7" "axb4" *)
pawn_capturing ::= file capture_mod pos

(* SAN major piece capturing a piece. Examples: "Bxe5" "Ngxf3" *)
major_piece_capturing ::= major_piece [disambiguation] capture_mod pos

(* SAN move disambiguation in priority order. *)
disambiguation ::= file (* disambiguate by including move's starting file *)
                 | rank (* disambiguate by including move's starting rank *)
                 | pos  (* disambiguate by including move's starting position *)

(* Castling kingside move. *)
castling_kingside  ::= "0-0"
                     | "O-O"

(* Castling queenside move. *)
castling_queenside ::= "0-0-0"
                     | "O-O-O"

(* Capture piece modifier. *)
capture_mod ::= "x" | ":"

(* En passant modifier. *)
en_passant_mod ::= "e.p"

(* Promotion modifier. *)
promotion_mod ::= "=" | "/"

(* Check or checkmate. *)
check_or_mate ::= check_mod | checkmate_mod

(* Check modifier. *)
check_mod ::= "+" | "++"

(* Checkmate modifier. *)
checkmate_mod ::= "#"

(* Resign from game (not part of AN). *) 
resign ::= "resign"

(* End of game outcome (not part of AN). *)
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

(* Ultimate rank. *)
rank_ult ::= "8" | "1"    (* white | black *)

(* Any chess board file (columns). *)
file ::= "a" | "b" | "c" | "d" | "e" | "f" | "g" | "h"

(* Any chess board rank (rows). *)
rank ::= "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8"
```
