# Hangman Game

A simple command-line Hangman game developed using Python.

## About the Project

The Hangman Game randomly selects a word from a predefined word list. The player has to guess the word one letter at a time.

The player starts with 6 lives. For every incorrect guess, one life is lost. The game continues until the player guesses the complete word or loses all the available lives.

## Features

- Random word selection
- Letter-by-letter guessing
- 6 lives for each game
- Displays the current progress of the word
- Tracks correctly guessed letters
- Hangman ASCII art for different stages
- Win and lose conditions
- Modular Python file structure

## Technologies Used

- Python 3
- Random module
- Python modules and imports
- Command Line Interface (CLI)

## Project Structure

```text
Hangman_Game/
│
├── hangman_game.py
├── hangman_art.py
├── hangman_words.py
├── .gitignore
└── README.md
