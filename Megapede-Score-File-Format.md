# Megapede v1.3c by Cheesy Software Score File Format #

Megapede scores are stored in the file MEGAPEDE.SCO, in the following format:

 Addr. | Type (len) | Description
------:|------------|-------------
  0x00 | str (10)   | name 0
  0x0A | byte (1)   | unknown 0
  0x0B | Uint32 (4) | score 0
  0x0F | Uint8 (1)  | level 0
 . . . |   . . .    |   . . .
  0xn0 | str (10)   | name n
  0xnA | byte (1)   | unknown n
  0xnB | Uint32 (4) | score n
  0xnF | Uint8 (1)  | level n
 . . . |   . . .    |   . . .
  0x90 | str (10)   | name 9
  0x9A | byte (1)   | unknown 9
  0x9B | Uint32 (4) | score 9
  0x9F | Uint8 (1)  | level 9

Megapede score files store the best ten scores, in decreasing order. Each chunk
is 16 bytes long, and consists of four parts:

variable | description
---------|-------------
name | 10 byte ASCII string. Case preserved, but only caps may be entered in-game. Left aligned, null padded.
unknown | 1 byte. Observed to take on values 0x00, 0x01, 0x36, 0xC0. See below.
score | 4 byte unsigned integer.
level | 1 byte unsigned integer.

The `unknown` byte can change when saving scores. Anecdotally, it seems that
only one of the scores has the byte set (nonzero) at a time, but I can find no
pattern, so far.

Ten such chunks are stored in the score file, for a total length of 160 bytes.
All integers are little-endian.

Sample high score entry (hex):

53 43 4F 52 45 33 37 36 35 5A 00 B5 0E 00 00 01

This represents a player named SCORE3765Z, who achieved a score of 3765 on
level 1.
