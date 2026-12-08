# FEN board viewer and a field-by-field guide

I built ChessMoveCalc, a set of free chess tools, and this page is a small standalone companion: a viewer that turns a FEN string into a board you can look at, followed by a careful walk through what each of the six FEN fields means. Everything runs in your browser.

<div style="background:#f6f6f2;border:1px solid #ccc;padding:12px;border-radius:6px">
<input id="fen" style="width:100%;font-family:monospace" value="r1bqkbnr/1pp2ppp/p1p5/4N3/4P3/8/PPPP1PPP/RNBQK2R b KQkq - 0 5">
<div id="msg" style="margin:6px 0;font-weight:bold"></div>
<pre id="board" style="font-size:22px;line-height:1.15;letter-spacing:4px"></pre>
</div>
<script>
var G={K:'♔',Q:'♕',R:'♖',B:'♗',N:'♘',P:'♙',k:'♚',q:'♛',r:'♜',b:'♝',n:'♞',p:'♟'};
function draw(){var f=document.getElementById('fen').value.trim().split(/\s+/),m=document.getElementById('msg'),o='';
if(f.length!=6){m.textContent='A FEN needs 6 fields, found '+f.length;document.getElementById('board').textContent='';return;}
var rows=f[0].split('/');if(rows.length!=8){m.textContent='Piece placement needs 8 ranks, found '+rows.length;return;}
for(var i=0;i<8;i++){var n=0,line='';for(var c of rows[i]){if(/[1-8]/.test(c)){n+=+c;line+='· '.repeat(+c);}else if(G[c]){n++;line+=G[c]+' ';}else{m.textContent='Bad character '+c;return;}}
if(n!=8){m.textContent='Rank '+(8-i)+' has '+n+' squares, expected 8';return;}o+=(8-i)+'  '+line+'\n';}
o+='   a b c d e f g h';document.getElementById('board').textContent=o;
m.textContent=(f[1]=='w'?'White':'Black')+' to move, castling '+f[2]+', en passant '+f[3]+', halfmove clock '+f[4]+', move '+f[5];}
document.getElementById('fen').addEventListener('input',draw);draw();
</script>

## The six fields

A FEN (Forsyth-Edwards Notation) string is six fields separated by single spaces. The standard starting position is:

```
rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1
```

| # | Field | Start position value | Meaning |
|---|-------|---------------------|---------|
| 1 | Piece placement | `rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR` | Ranks 8 down to 1, separated by `/` |
| 2 | Active colour | `w` | Whose turn it is |
| 3 | Castling rights | `KQkq` | Which castling moves are still possible |
| 4 | En passant target | `-` | The square behind a pawn that just moved two squares |
| 5 | Halfmove clock | `0` | Half-moves since the last capture or pawn move |
| 6 | Fullmove number | `1` | Starts at 1, increases after Black moves |

### Field 1: piece placement

Read from the eighth rank at the top down to the first rank, and within each rank from the a-file to the h-file. Uppercase letters are White (`K Q R B N P`), lowercase are Black. A digit means that many empty squares in a row. Every rank must add up to exactly eight squares, which is the first thing the viewer above checks.

Take the rank `r1bqkbnr`. Read it left to right: `r` is a rook on a8, `1` is one empty square (b8, the knight has left), `b` a bishop on c8, `q` queen on d8, `k` king on e8, `b` bishop on f8, `n` knight on g8, `r` rook on h8. That is 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 = 8 squares.

### Field 2: active colour

`w` or `b`. This is not decoration: the same piece layout is a different position depending on who is to move, and engines evaluate them differently.

### Field 3: castling rights

Letters for each right still available: `K` White kingside, `Q` White queenside, `k` Black kingside, `q` Black queenside, or `-` if none remain. The field records rights, not whether castling is legal right now. A king that has moved loses both its rights permanently, even if it walks back to e1.

### Field 4: en passant target square

If the last move was a two-square pawn push, this field holds the square the pawn passed over, for example `e3` after 1. e4. Otherwise it is `-`. Different tools disagree on whether to record the square after every double push or only when a capture is actually possible, so do not be surprised to see both conventions.

### Fields 5 and 6: the counters

The halfmove clock counts plies since the last capture or pawn move and is what the fifty-move rule uses (a draw may be claimed at 100 plies). The fullmove number starts at 1 and goes up by one after Black moves.

## Worked example 1: after 1. e4

Starting from the initial position, White plays e4. Piece placement changes only on rank 4 and rank 2, the active colour flips, the en passant square is e3, the halfmove clock stays 0 (a pawn moved), and the fullmove number is still 1:

```
rnbqkbnr/pppppppp/8/8/4P3/8/PPPP1PPP/RNBQKBNR b KQkq e3 0 1
```

Rank 4 is `4P3`: four empty squares (a4 to d4), a white pawn on e4, three empty squares (f4 to h4). 4 + 1 + 3 = 8.

## Worked example 2: a Ruy Lopez Exchange line

The moves 1. e4 e5 2. Nf3 Nc6 3. Bb5 a6 4. Bxc6 dxc6 5. Nxe5 give:

```
r1bqkbnr/1pp2ppp/p1p5/4N3/4P3/8/PPPP1PPP/RNBQK2R b KQkq - 0 5
```

This is the position preloaded in the viewer. Things to notice: the halfmove clock is 0 because the last move was a capture; the fullmove number is 5 and Black is to move, so Black's fifth move is next; White's knight sits on e5 (rank 5 is `4N3`); Black has doubled c-pawns (`p1p5` on rank 6 shows pawns on a6 and c6) and the d-pawn has gone. In the usual 1-3-3-5-9 count (kings excluded, 39 points per side at the start) White has 36 and Black has 35: White lost a bishop (3), Black lost a knight and the e-pawn (3 + 1), so White is a pawn up.

## Worked example 3: a king and pawn ending

```
8/8/8/4k3/8/4K3/4P3/8 w - - 0 1
```

Six fields still, even for four pieces: the black king on e5, the white king on e3, a white pawn on e2, White to move, no castling and no en passant. This is the kind of position where every field matters, because a wrong side-to-move flag turns a win into a draw.

## Common mistakes

- Counting ranks from White's side: rank 8 comes first.
- Forgetting that digits are squares, so `44` is invalid and must be written `8`.
- Leaving the castling field empty instead of `-`.
- Resetting the halfmove clock on every move rather than only on captures and pawn moves.
- Omitting the last two counters. Some tools accept a four-field FEN, but a strict parser will not.

## FAQ

**Does a FEN include the move history?** No. That is why threefold repetition cannot be detected from a single FEN, and why PGN is used to store whole games.

**Can two different positions share a FEN?** No, but the same position can be written with different en passant conventions.

**Is a FEN always a legal position?** No. A string can be syntactically correct and still be impossible, for instance with nine white pawns or a king in check on the wrong side's move.

## Takeaway

Six fields, one rule per field, and a rank checksum of eight squares. If you want to load a FEN onto a full board and ask an engine what to play, the [ChessMoveCalc FEN-versus-PGN guide](https://chessmovecalc.com/blog/fen-vs-pgn-in-chess/) explains when to use which format and how to move between them.
