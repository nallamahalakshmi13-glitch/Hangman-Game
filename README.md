# Hangman-Game
Create a simple text-based Hangman game where the player guesses a word one letter at a time
import random

words = ["python", "computer", "apple", "school", "coding"]

word = random.choice(words)
guessed = []
chances = 6

print("Welcome to Hangman Game")

while chances > 0:
    display = ""

    for letter in word:
        if letter in guessed:
            display += letter
        else:
            display += "_"

    print("Word:", display)

    if "_" not in display:
        print("Congratulations! You won!")
        break

    guess = input("Enter a letter: ").lower()

    if len(guess) != 1 or not guess.isalpha():
        print("Enter one letter only")
        continue

    guessed.append(guess)

    if guess not in word:
        chances -= 1
        print("Wrong guess!")

    print("Remaining chances:", chances)

else:
    print("Game Over! Word is", word)
