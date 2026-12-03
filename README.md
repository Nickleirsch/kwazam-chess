# Kwazam Chess (Java)

A two-player desktop version of Kwazam Chess, written in Java with Swing. Built for TCP2201 Project, Group C TT12L.

For the web version, see [../KwazamChess-web/README.md](../KwazamChess-web/README.md).

## Requirements

- Java 8 or higher (check with `java -version`)

## Compile and run

Open a command prompt and go to the `src` folder. The game loads its images from `resources/` relative to the folder you run it from, so this step matters.

```
cd TT12LGroupCSubmission/src
javac *.java
java Main
```

Run the commands from `src`. Running from anywhere else will fail to find the piece images.

## How to play

- Blue always moves first, then Red.
- Click one of your pieces to select it. Squares it can reach are highlighted in yellow.
- Click a highlighted square to move there. Moving onto an enemy piece captures it.
- Click anywhere else to deselect.
- The board flips one second after each move, so the player to move is always at the bottom.
- Capturing the enemy **Sau** ends the game. The capturing side wins, and you return to the main menu.

### Pieces

| Piece | Movement |
|-------|----------|
| Ram | Moves one step forward. When it reaches the end of the board it turns around. |
| Biz | Moves in a 3x2 L-shape, like a knight. Can jump over other pieces. |
| Tor | Moves any distance orthogonally, like a rook. Cannot jump. Becomes a Xor after two full turns. |
| Xor | Moves any distance diagonally, like a bishop. Cannot jump. Becomes a Tor after two full turns. |
| Sau | Moves one square in any direction, like a king. Capturing it wins the game. |

A full turn is one Blue move and one Red move. Tor and Xor swap every four moves.

## Saving and loading

- **Save Game** writes the current position to `game_state.txt` in the folder you ran the game from.
- **Load Game** on the main menu reads that file and resumes. If the file is missing, the game shows an error and exits.
- **Main Menu** ends the current game without saving.

## Project layout

```
src/
  Main.java              entry point, opens the main menu
  MenuView.java          main menu window
  MenuController.java    menu button behaviour
  Controller.java        game flow, turns, moves, captures
  KwazamBoard.java       board window (view)
  BoardModel.java        turn state and starting position
  BoardBuilder.java      builds the board (Builder pattern)
  PieceFactory.java      creates pieces (Factory Method pattern)
  Piece.java, Biz.java, Ram.java, Sau.java, Tor.java, Xor.java   piece rules
  PieceImage.java        loads and scales piece images
  SaveCommand.java, LoadCommand.java, MainMenuCommand.java      Command pattern
  resources/             piece images
```

The design is described in the OOAD assignment report (`OOAD Assignment Report.pdf`).
