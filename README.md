# Number Guessing Game & Word Counter

## Project Description

This is a Python-based project that combines two simple applications: a Number Guessing Game and a Word Counter.

The Number Guessing Game allows users to guess a randomly generated number between 1 and 100 within 7 attempts. The Word Counter reads a text file and displays the total number of words, unique words, and the 10 most frequently used words.

This project demonstrates Python programming concepts such as functions, loops, conditional statements, exception handling, file handling, and modules.

## Features

### 1. Number Guessing Game
- Generates a random number between 1 and 100.
- Gives the player 7 attempts to guess the number.
- Displays "Too High" or "Too Low" hints.
- Handles invalid inputs without crashing.
- Calculates the player's score.
- Maintains the best score during the program session.

### 2. Word Counter
- Reads text from a `.txt` file.
- Counts the total number of words.
- Counts the number of unique words.
- Ignores punctuation.
- Treats uppercase and lowercase words equally.
- Displays the top 10 most frequently used words.
- Handles missing files with a friendly error message.

## Technologies Used

- Python 3
- VS Code
- Python Libraries:
  - `random`
  - `string`
  - `collections.Counter`

## Project Structure

```text
Number-Guessing-Game-Word-Counter/
│
├── main.py
├── sample.txt
└── README.md
```

## How to Run the Project

**Step 1:** Download or clone this repository.

**Step 2:** Open the project folder in Visual Studio Code.

**Step 3:** Open the VS Code terminal.

**Step 4:** Run the following command:

```bash
python main.py
```

**Step 5:** Select an option from the main menu:

1. Play Number Guessing Game
2. Count Words in a File
3. Quit

## Scoring System

The Number Guessing Game starts with 100 points.

For every incorrect valid guess, 10 points are deducted.

| Attempts | Score |
|---|---:|
| 1st attempt | 100 |
| 2nd attempt | 90 |
| 3rd attempt | 80 |
| 4th attempt | 70 |
| 5th attempt | 60 |
| 6th attempt | 50 |
| 7th attempt | 40 |
| No correct guess | 0 |

Invalid inputs do not reduce the score or count as attempts.

## Sample Text File

The `sample.txt` file contains sample Python-related text used by the Word Counter.

Example:

```text
Python is a popular programming language.
Python is easy to learn and easy to use.
Programming with Python is interesting.
Python supports data science and artificial intelligence.
Learning Python helps students develop programming skills.
```

## Testing

The following features have been considered for testing:

- Random number generation.
- Correct and incorrect guesses.
- Too High and Too Low messages.
- Invalid input handling.
- Number range validation.
- Text file reading.
- Word counting.
- Punctuation removal.
- Case-insensitive counting.
- Top 10 frequent words.
- Missing file handling.
- Menu repetition until the user quits.

## Learning Outcomes

Through this project, I learned:

- How to use Python functions.
- How to generate random numbers.
- How to work with loops and conditional statements.
- How to handle errors using `try` and `except`.
- How to read and process text files.
- How to use Python modules.
- How to count and analyze words using `Counter`.

## Conclusion

The Number Guessing Game and Word Counter project is a beginner-friendly Python application that combines game logic with text processing.

It helped me improve my Python programming skills and understand practical applications of functions, loops, file handling, and exception handling.

## Author

**Bhagya Sri**

GitHub: [@bhagyasrikollabathina](https://github.com/bhagyasrikollabathina)
