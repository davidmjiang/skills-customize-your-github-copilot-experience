
# 📘 Assignment: Hangman Game Challenge

## 🎯 Objective

Build a classic word-guessing game using Python strings, loops, conditionals, and user input. Practice random selection while creating a game that reveals a hidden word before the player runs out of attempts.

## 📝 Tasks

### 🛠️ Set Up the Game

#### Description

Create the Hangman game structure and prepare the words and attempts needed to play.

#### Requirements

Completed program should:

- Randomly select a word from a predefined list
- Initialize a progress display that shows one underscore for each letter in the selected word
- Set a fixed number of incorrect guesses allowed

### 🛠️ Process Player Guesses

#### Description

Allow the player to guess letters and update the game display based on each guess.

#### Requirements

Completed program should:

- Prompt the player to enter a letter
- Accept guesses and reveal matching letters in the progress display
- Track incorrect guesses and reduce the remaining attempts after an incorrect guess
- Ignore or re-prompt for invalid or repeated guesses

### 🛠️ Finish the Game

#### Description

End the game when the player wins or runs out of attempts, then display an appropriate result.

#### Requirements

Completed program should:

- Display the current progress and remaining attempts after each guess
- End when every letter in the word has been guessed
- End when no attempts remain
- Display a clear win or lose message and reveal the hidden word
