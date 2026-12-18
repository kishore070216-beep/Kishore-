# Kishore-
Hangman Game
import random

# 5 predefined words
words = ["python", "computer", "program", "keyboard", "developer"]

# Randomly select a word
word = random.choice(words)

# Store guessed letters
guessed_letters = []

# Maximum incorrect guesses
max_attempts = 6
wrong_guesses = 0

print("🎮 Welcome to Hangman Game!")
print("Guess the word one letter at a time.")
print("You have 6 incorrect guesses.")

# Game loop
while wrong_guesses < max_attempts:

    # Display the word
    display_word = ""

    for letter in word:
        if letter in guessed_letters:
            display_word += letter + " "
        else:
            display_word += "_ "

    print("\nWord:", display_word)

    # Check if the word is completely guessed
    if "_" not in display_word:
        print(" Congratulations! You guessed the word:", word)
        break

    # Get user's guess
    guess = input("Enter a letter: ").lower()

    # Validate input
    if len(guess) != 1 or not guess.isalpha():
        print("Please enter only one letter.")
        continue

    # Check whether letter was already guessed
    if guess in guessed_letters:
        print("You already guessed that letter.")
        continue

    guessed_letters.append(guess)

    # Check the guess
    if guess in word:
        print(" Correct guess!")
    else:
        wrong_guesses += 1
        print(" Wrong guess!")
        print("Incorrect guesses:", wrong_guesses, "/", max_attempts)

else:
    print("\n Game Over!")
    print("The correct word was:", word)
