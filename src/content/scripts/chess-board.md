---
title: "Chess Board"
description: "Draws a centred chessboard with pieces on the page from the standard position, an empty board, or a FEN, with rank-by-rank editing and live preview."
pubDate: 2026-12-01
tags: ["chess", "diagram", "fen"]
images:
  - /images/scripts/chess-board/chess-board-dialog.png
  - /images/scripts/chess-board/chess-board.png
downloads:
  - /downloads/scripts/chess-board.zip
---

Draws a chessboard with pieces on the current page, centred. Start from the standard position, an empty board, or a pasted FEN, then edit the position rank by rank — every change updates the board on the page while the dialog is open.

## Installation

1. Download the zip file and unzip it. It contains `chess-board.js` (the script), `chess-board.pdf` (the full user guide), and `chess-board.afscript` (exported from Affinity's Script Library).

2. Run the script in one of two ways:

   **a) Run directly** — Open the Script Editor panel
   (**Window > Scripting > Script Editor**), paste the contents
   of `chess-board.js` into the editor, and press **Run**.

   **b) Save to Script Library first** — Follow step (a) above,
   then click **Save As...** to save the script to the Script
   Library. Open the Script Library panel (**Window > Scripting >
   Script Library**) and click the saved script once to run it.

## Purpose

Produces a chess diagram as one named group (`Chess board`) on the current document, in a single undo step. Open a document first — the script does not create one, and centres the board on the page size. Pieces are Unicode chess symbols (U+2654–U+265F) drawn as art text in a font of your choice, so every square, coordinate and piece stays an editable Affinity object rather than a flat image.

## Features

- **Three starting positions** — Standard setup, an empty board, or Custom (edit the rank fields or paste a FEN).
- **Rank-by-rank editing** — Eight fields, Rank 8 at the top down to Rank 1, read from the a-file to the h-file. Letters are pieces (`K` king, `Q` queen, `R` rook, `B` bishop, `N` knight, `P` pawn; uppercase White, lowercase Black), numbers are empty squares, and every rank must add up to eight.
- **Full FEN, always in sync** — The Full FEN box shows the whole six-field position. Edit a rank and the FEN updates; edit or paste the FEN and the rank fields follow. Side to move, castling rights, en passant, and the move counters are kept from a pasted FEN, with sensible defaults for short FENs.
- **Live preview** — The board redraws on the page as you change the position, size, orientation, piece size, coordinates, border, colours or font. Press OK to place it as one group, or Cancel to leave the page unchanged.
- **Validation and warnings** — Invalid ranks or FENs name the problem in the status line and keep the last valid position; a missing or duplicated king, a pawn on rank 1 or 8, extra pieces, a stale castling right, or an inconsistent en passant square are reported as warnings without blocking the drawing. Pressing OK while a problem exists shows an alert and keeps the dialog open.
- **Board options** — Size in mm (coordinates sit outside the 8×8 area), White or Black at the bottom, Small/Medium/Large piece size, optional a–h and 1–8 coordinates, and a thin outer border.
- **Colours and font** — Separate pickers for light and dark squares and for White and Black pieces, plus a piece-font picker. Colour and font changes are checked a few times a second.
- **One group, one undo** — Everything is placed inside a single named `Chess board` group that can be selected, moved or deleted as one object.

## Working with FEN

FEN (Forsyth-Edwards Notation) is the one-line position description used by chess programs and websites, so you can copy a position from Lichess, Chess.com or an analysis board and paste it into the Full FEN box. The starting position is:

```
rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1
```

The first field is the piece placement, rank by rank from Rank 8 down to Rank 1 — that is the part drawn on the page and edited in the rank fields. The remaining five fields (side to move, castling rights, en passant target, halfmove clock, fullmove number) do not change how the board looks; they are kept from a pasted FEN and shown in the Full FEN box. Castling rights clear automatically when the relevant king or rook leaves its start square.

## Usage tips

- For a magazine or flyer, set the size in mm and check that the board fits your frame before placing it.
- Editing any rank field or the Full FEN switches **Start from** to *Custom*; opening the dialog never changes a preset.
- To move a pawn two squares, change Rank 2 from `PPPPPPPP` to `PPPP1PPP` and Rank 4 from `8` to `4P3`. To remove a piece, replace its letter with a number.
- If pieces show as empty boxes, the chosen font has no chess symbols — pick another in **Piece font** (Apple Symbols on macOS, STIX Two Math, Noto Sans Symbols 2, Segoe UI Symbol, Arial Unicode MS and DejaVu Sans are tried first).
- After placing the board, select the **Chess board** group to drag it; its position is not set in the dialog. To change a piece, run the script again or edit the grouped objects directly.
- If nothing appears, open **Window > Console** and read the messages.

## Requirements

- Affinity by Canva 3.3.
- An open document — the script alerts and stops if none is open.
- A font containing Unicode chess symbols for the pieces and coordinates.

## Known limitations

- Pieces are font glyphs, not vector piece sets; hollow and solid pieces come from the font's own white and black glyphs. SVG piece sets are planned.
- Developed and tested on macOS; Windows has not been tested yet. On Windows, pick a font with chess symbols in **Piece font** if pieces show as boxes.
- Colour and font pickers emit no live dialog events on current builds, so those changes are polled a few times a second rather than applied instantly.
- The board is centred on the document's page size; for multi-page spreads, check the position after placing.
- Side to move, a caption under the board, highlighted squares, and remembered settings between runs are not in this version.

## Changelog

0.5.0 - Removed the Side to move, castling and en passant controls from the dialog, along with the caption and orientation-follows-side options. These values are still kept from a pasted FEN, shown in the full FEN, and checked. The status line now shows the piece count and any warning.

0.4.0 - The full FEN is kept in sync with the rank fields, in both directions. The separate paste box is gone; the Full FEN box is the paste target. Fixed: opening the dialog no longer switches a preset to Custom.

0.3.0 - Replaced the square editor with eight rank fields, so every change is a plain edit of the FEN rows. Castling rights clear automatically when a king or rook leaves its start square.

0.2.1 - The square editor showed the chosen square's piece, refused illegal placements, and flagged extra pieces. Pressing OK with an invalid FEN no longer draws silently.

0.2.0 - Full six-field FEN support. Validation of all fields, with errors and warnings in the status line. Pieces are centred on the glyph outline, fixing an off-centre horizontal offset.

0.1.0 - First version. Standard, empty and FEN starting positions, square-by-square placement, live preview.
