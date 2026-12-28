# 📘 Assignment: Hangman Game

## 🎯 Objective

Build a classic Hangman word-guessing game in Python using strings, loops, conditionals, and user input.

## 📝 Tasks

### 🛠️ Create the Game Setup

#### Description
Initialize the game by selecting a random word and preparing the information needed to track the player's guesses.

#### Requirements
Completed program should:

- Store at least 10 words in a predefined list
- Randomly select one word for each game
- Track the number of incorrect guesses remaining
- Display the hidden word using underscores for unguessed letters


### 🛠️ Implement Guessing and Game Outcomes

#### Description
Accept letter guesses from the player, update the hidden word, and determine whether the player wins or loses.

#### Requirements
Completed program should:

- Prompt the player to enter one letter per guess
- Reveal every matching occurrence of a correctly guessed letter
- Inform the player when a guess is incorrect or when a letter was already guessed
- End the game when the full word is guessed or no attempts remain
- Display a win message and the completed word or a lose message and the hidden word
