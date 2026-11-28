Absolutely\! Let's break down your original Wordle code line by line so you understand what each part does, why it's there, and how the whole program works together.

I'll explain it as if we're building the game from scratch.

# Step-by-step Python Wordle tutorial

## Step 1: Importing random

python

```python
import random
```

What does this do?

Python has built-in modules that give you extra functionality.

Here, we're importing the `random` module, which allows us to randomly select a word.

Later in your code, you use:

python

```python
answer = random.choice(WORDS)
```

This randomly chooses one word from your word list.

For example, if your list contains:

python

```python
WORDS = ["APPLE", "CRANE", "BRAIN", "PLANT"]
```

Python might randomly select `"CRANE"`.

That becomes the secret word the player needs to guess.

Remember: `random.choice()` selects one random item from a list.

## Step 2: Creating your word list

python

```python
WORDS = [
    "APPLE", "CRANE", "BRAIN", "PLANT",
    "HOUSE", "WATER", "MUSIC", "TRAIN",
    "LIGHT", "WORLD", "GRAPE", "STONE"
]
```

This is a Python list.

A list allows you to store multiple values in one variable.

In this case, you're storing all the possible answers for your Wordle game.

A few things to understand:

- `WORDS` is the variable name.
- [ ]tells Python that you're creating a list.
- Each word is a string because it's surrounded by quotation marks.
- Each word is separated by a comma.

Why are all the words five letters?

Because your game is designed around guessing five-letter words.

You could add more words whenever you want.

## Step 3: Creating the check\_guess function

This is one of the most important parts of your program.

python

```python
def check_guess(guess, answer):
```

Let's break this down.

- `def` tells Python you're creating a function.
- `check_guess` is the function's name.
- `guess` is the word entered by the player.
- `answer` is the secret word randomly selected by the computer.

The purpose of this function is to compare the player's guess against the secret word.

For example:

python

```python
guess = "CRANE"
answer = "CRATE"
```

The function needs to work out which letters are correct.

## Step 4: Creating the result list

In your original code, you need:

python

```python
result = []
```

This creates an empty list.

Why?

Because we need somewhere to store the results of checking each letter.

Imagine the player guesses:

python

```python
guess = "CRANE"
answer = "CRATE"
```

As we check each letter, we'll add a colour to the result list.

For example:

python

```python
result = ["🟩", "🟩", "🟩", "⬛", "⬛"]
```

The list starts empty and gets populated as the program checks each letter.

## Step 5: The for loop

python

```python
for i in range(5):
```

This tells Python to repeat a section of code five times.

Why five?

Because every word in your game has five letters.

The variable `i` represents the current position being checked.

Here's how it works:

| Loop | Value of `i` | Letter position |
| --- | --- | --- |
| 1 | 0 | 1st letter |
| 2 | 1 | 2nd letter |
| 3 | 2 | 3rd letter |
| 4 | 3 | 4th letter |
| 5 | 4 | 5th letter |

Important: Python starts counting from zero, not one.

So when you write:

python

```python
guess[i]
```

You're accessing a specific letter in the word.

For example:

python

```python
guess = "CRANE"

print(guess[0])  # C
print(guess[1])  # R
print(guess[2])  # A
```

This is called indexing.

## Step 6: Checking for green letters

python

```python
if guess[i] == answer[i]:
    result.append("🟩")
```

This is an `if` statement.

It checks whether the guessed letter matches the answer letter in the same position.

Let's use:

python

```python
guess = "CRANE"
answer = "CRATE"
```

When `i = 0`:

python

```python
guess[0] == answer[0]
```

This becomes:

python

```python
"C" == "C"
```

That's TRUE\!

So Python executes:

python

```python
result.append("🟩")
```

`.append()` adds something to the end of a list.

Our result list now looks like:

python

```python
["🟩"]
```

When `i = 1`:

python

```python
"R" == "R"
```

Again, TRUE.

The result becomes:

python

```python
["🟩", "🟩"]
```

This continues for all five letters.

The green square means the letter is correct AND in the correct position.

## Step 7: Checking for yellow letters

python

```python
elif guess[i] in answer:
    result.append("🟨")
```

Let's break this down.

`elif` means "else if".

Python only checks this condition if the previous `if` condition was false.

The expression:

python

```python
guess[i] in answer
```

checks whether the guessed letter exists anywhere inside the secret word.

For example:

python

```python
guess = "CRANE"
answer = "CRATE"
```

At position 3:

python

```python
guess[3] == "N"
answer[3] == "T"
```

They're not equal.

So the first `if` fails.

Python moves to the `elif`:

python

```python
"N" in "CRATE"
```

This is FALSE.

So it doesn't add yellow.

At position 4:

python

```python
"E" in "CRATE"
```

This is TRUE.

The program adds a yellow square.

The yellow square means the letter exists in the answer but is in the wrong position.

## Step 8: Checking for black letters

python

```python
else:
    result.append("⬛")
```

`else` runs when neither the `if` nor the `elif` conditions are true.

For example:

python

```python
guess = "CRANE"
answer = "CRATE"
```

The letter `N` doesn't exist anywhere in `CRATE`.

Therefore:

python

```python
"N" in "CRATE"
```

Returns FALSE.

Python executes:

python

```python
result.append("⬛")
```

This tells the player that the letter isn't in the answer.

## Step 9: Returning the result

python

```python
return "".join(result)
```

This is important.

Remember, `result` is a list:

python

```python
["🟩", "🟩", "🟩", "⬛", "🟩"]
```

But we want to display it as one continuous string.

`.join()` combines the list elements into a single string.

For example:

python

```python
"".join(["A", "B", "C"])
```

Produces:

python

```python
"ABC"
```

So your function returns the five colour symbols together.

# Step 10: Creating the play function

python

```python
def play():
```

Now we're creating another function.

This function controls the actual game.

Think of it this way:

- `check_guess()` checks the letters.
- `play()` controls the game itself.

Inside `play()`, you have:

python

```python
answer = random.choice(WORDS)
attempts = 6
```

The first line randomly chooses the secret word.

The second line sets the number of attempts the player has.

For example:

python

```python
answer = "APPLE"
attempts = 6
```

The player now has six guesses to find APPLE.

## Step 11: Displaying the instructions

python

```python
print("\n=== WORDLE CLI ===")
print("Guess the 5-letter word!")
print("You have 6 attempts.\n")
```

These are simply print statements.

`print()` displays text in the terminal.

What does `\n` mean?

It creates a new line.

For example:

python

```python
print("\nHELLO")
```

Adds a blank line before displaying HELLO.

## Step 12: Creating the attempts loop

python

```python
for attempt in range(attempts):
```

This is another for loop.

Remember that `attempts = 6`.

Therefore:

python

```python
range(6)
```

Repeats the code six times.

The variable `attempt` tracks which attempt the player is currently on.

| Loop | Attempt value | Display |
| --- | --- | --- |
| 1 | 0 | Attempt 1/6 |
| 2 | 1 | Attempt 2/6 |
| 3 | 2 | Attempt 3/6 |
| 4 | 3 | Attempt 4/6 |
| 5 | 4 | Attempt 5/6 |
| 6 | 5 | Attempt 6/6 |

Again, Python starts at zero.

## Step 13: Getting the player's guess

python

```python
guess = input(
    f"Attempt {attempt + 1}/6: "
).upper().strip()
```

This line does three things.

1. `input()`

Gets information from the user.

For example:

python

```python
guess = input("Enter a word: ")
```

The player types a word and presses Enter.

2. `.upper()`

Converts the player's input into uppercase.

For example:

python

```python
"apple".upper()
```

Becomes:

python

```python
"APPLE"
```

This makes comparisons easier because your answer words are uppercase.

3. `.strip()`

Removes unnecessary spaces from the beginning and end of the input.

For example:

python

```python
" APPLE ".strip()
```

Becomes:

python

```python
"APPLE"
```

The `f` before the string allows you to insert variables directly into the text.

This is called an f-string.

## Step 14: Validating the player's guess

python

```python
if len(guess) != 5 or not guess.isalpha():
    print("Enter a valid 5-letter word!\n")
    continue
```

This prevents the player from entering invalid guesses.

Let's break it down.

`len(guess)`

Counts how many characters are in the guess.

python

```python
len("APPLE")
```

Returns `5`.

`!= 5`

Means "is not equal to five".

`guess.isalpha()`

Checks whether the input contains only alphabetic characters.

For example:

python

```python
"APPLE".isalpha()  # True
"12345".isalpha()  # False
"APP12".isalpha()  # False
```

`or`

Means either condition can make the overall condition true.

`not`

Reverses a Boolean value.

So:

python

```python
not guess.isalpha()
```

Means the guess contains something other than letters.

`continue`

This is particularly important.

It tells Python to skip the remaining code in the current loop and move to the next iteration.

In other words, if someone enters an invalid word, they have to try again.

One thing to note: your invalid input still uses up one loop iteration, meaning it costs the player an attempt.

## Step 15: Calling your check\_guess function

python

```python
result = check_guess(guess, answer)
```

This connects your two functions\!

You're taking the player's guess and the secret answer and sending them into `check_guess()`.

For example:

python

```python
result = check_guess("CRANE", "CRATE")
```

The function compares the two words and returns the colour results.

Those results are stored inside the variable `result`.

Then:

python

```python
print(result)
```

Displays the colours in the terminal.

## Step 16: Checking if the player won

python

```python
if guess == answer:
    print("\nCongratulations! You won!")
    return
```

This checks whether the player's entire guess matches the secret word.

For example:

python

```python
guess = "APPLE"
answer = "APPLE"
```

The condition is TRUE.

The player wins\!

But what does `return` do?

In this case, it immediately exits the `play()` function.

This stops the game from continuing through the remaining attempts.

## Step 17: Game over

python

```python
print(f"\nGame over! The word was {answer}.")
```

This line is outside your `for` loop.

That means it only runs if the loop finishes without the player winning.

For example, if the player uses all six attempts without guessing correctly, Python displays the secret answer.

## Step 18: Starting the game

python

```python
if __name__ == "__main__":
    play()
```

This is a Python convention.

It tells Python to run the `play()` function when you execute this file directly.

You can think of it as the starting point of your game.

Without calling `play()`, defining the function doesn't automatically start the game.

# Putting everything together: How your game flows

