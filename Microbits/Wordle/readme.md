# Understanding the Wordle Python Code – Step by Step

This code creates a simple version of the game Wordle using Python.

The player has 6 attempts to guess a secret 5-letter word. After each guess, the program gives feedback:

- 🟩 G (Green): The letter is correct and in the correct position.
- 🟨 Y (Yellow): The letter is in the secret word but in the wrong position.
- ⬛ B (Black/Grey): The letter is not in the secret word (or there are no remaining occurrences of it).

Let's break the code down into smaller sections so you understand what each part does and why it is needed.

# Step 1: Importing the random word function

```
from words import get_random_word
```

This imports a function called `get_random_word` from another Python file called `words.py`.

What does it do?

It allows the program to select a random word for the player to guess.

For example, the function might return:

```
"apple"
```

You don't need to write the random word selection yourself because the function is already provided by the `words` module.

# Step 2: Setting the number of attempts

```
NUM_ATTEMPTS = 6
```

This creates a variable called `NUM_ATTEMPTS` and sets its value to `6`.

This means the player gets six opportunities to guess the correct word.

Why use capital letters?

In Python, capital letters are commonly used for constants (values that should stay the same throughout the program).

Instead of writing `6` repeatedly throughout your code, you can use `NUM_ATTEMPTS`.

# Step 3: Creating the main function

```
def main():
```

This defines a function called `main()`.

A function is a block of code that performs a particular task.

In this case, `main()` contains the main instructions for running the Wordle game.

Nothing inside the function runs just because you define it. It needs to be called later.

# Step 4: Displaying the welcome message

```
print("Welcome to Wordle!")
```

This displays a welcome message when the game starts.

The player will see:

```
Welcome to Wordle!
```

The `print()` function displays information on the screen.

# Step 5: Choosing the secret word

```
secret_word = get_random_word()
```

This calls the imported function and stores the randomly selected word inside a variable called `secret_word`.

For example:

```
secret_word = "apple"
```

The player doesn't see this word.

The program will use it to check whether the player's guesses are correct.

# Step 6: Giving the player six attempts

```
for attempt in range(NUM_ATTEMPTS):
```

This is a `for` loop.

It repeats the code inside it six times because `NUM_ATTEMPTS` equals 6.

Let's look at what `range(6)` produces:

```
0, 1, 2, 3, 4, 5
```

Notice that Python starts counting from zero.

| Attempt variable | Actual attempt |
| ---------------- | -------------- |
| 0                | Attempt 1      |
| 1                | Attempt 2      |
| 2                | Attempt 3      |
| 3                | Attempt 4      |
| 4                | Attempt 5      |
| 5                | Attempt 6      |

The variable `attempt` keeps track of which attempt the player is currently on.

# Step 7: Asking the player for a guess

```
guess = input("Enter your guess: ").lower()
```

This asks the player to enter a word.

For example:

```
Enter your guess: APPLE
```

The `.lower()` method converts the player's input into lowercase.

Therefore:

```
"APPLE" → "apple"
```

Why is this important?

It ensures that the program compares words consistently.

Without `.lower()`, Python might treat `"APPLE"` and `"apple"` as different strings.

# Step 8: Making sure the guess has five letters

```
while len(guess) != 5:    print("Please enter a 5-letter word.")    guess = input("Enter your guess: ").lower()
```

This is a `while` loop.

It checks whether the player's guess contains exactly five characters.

Let's break it down:

1\. `len(guess)`

The `len()` function counts how many characters are in a string.

For example:

```
len("apple")  # 5len("cat")    # 3len("banana") # 6
```

2\. `!= 5`

The `!=` operator means "not equal to".

Therefore:

```
while len(guess) != 5:
```

Means:

"Keep repeating this code while the guess is not five characters long."

3\. Asking again

If the player enters a word that is too short or too long, the program displays:

```
Please enter a 5-letter word.
```

It then asks for another guess.

Important concept

A `while` loop repeats until its condition becomes false.

In this example, the loop stops when the player enters a five-character guess.

# Step 9: Creating a list of the secret word's letters

```
remaining_letters = []for i in range(5):    remaining_letters.append(secret_word[i])
```

This is one of the most important sections to understand.

The purpose is to create a list containing all the letters in the secret word.

Let's imagine:

```
secret_word = "apple"
```

First:

```
remaining_letters = []
```

Creates an empty list.

Then:

```
for i in range(5):
```

Repeats five times, with `i` taking the values:

```
0, 1, 2, 3, 4
```

Next:

```
remaining_letters.append(secret_word[i])
```

This takes each letter from the secret word and adds it to the list.

Here's what happens:

| i | secret_word[i] | remaining_letters         |
| - | -------------- | ------------------------- |
| 0 | a              | ['a']                     |
| 1 | p              | ['a', 'p']                |
| 2 | p              | ['a', 'p', 'p']           |
| 3 | l              | ['a', 'p', 'p', 'l']      |
| 4 | e              | ['a', 'p', 'p', 'l', 'e'] |

At the end:

```
remaining_letters = ['a', 'p', 'p', 'l', 'e']
```

But why do we need this list?

We need it to keep track of which letters are still available to be matched.

This is especially important when the secret word contains repeated letters.

For example, `"apple"` contains two `p` letters. The program must not incorrectly award yellow for more `p` letters than the secret word actually contains.

# Step 10: Comparing the guess with the secret word

```
result = []for i in range(5):    if secret_word[i] == guess[i]:        # It's a match!        result.append("G")        # Update the remaining letters        remaining_letters.remove(secret_word[i])    else:        # Not an exact match        result.append("B")
```

This section checks whether each guessed letter is in the correct position.

First:

```
result = []
```

Creates an empty list to store the feedback.

The program then checks each letter individually.

Let's use this example:

```
secret_word = "apple"guess = "ample"
```

The comparison looks like this:

| Position | Secret word | Guess | Match? |
| -------- | ----------- | ----- | ------ |
| 0        | a           | a     | Yes    |
| 1        | p           | m     | No     |
| 2        | p           | p     | Yes    |
| 3        | l           | l     | Yes    |
| 4        | e           | e     | Yes    |

The code:

```
if secret_word[i] == guess[i]:
```

Checks whether the letters at the same position are equal.

If they are equal:

```
result.append("G")
```

Adds `"G"` to the result list.

If they aren't equal:

```
result.append("B")
```

Adds `"B"`.

For our example, the result becomes:

```
result = ["G", "B", "G", "G", "G"]
```

But what does this part do?

```
remaining_letters.remove(secret_word[i])
```

When a letter is an exact match, it removes that letter from `remaining_letters`.

For example, if the secret word is `"apple"` and the first letter is correctly guessed, the list changes from:

```
['a', 'p', 'p', 'l', 'e']
```

To:

```
['p', 'p', 'l', 'e']
```

We remove it because that letter has already been matched.

This prevents the program from counting it again as a yellow letter.

# Step 11: Looking for yellow letters

```
for i in range(5):    if result[i] == "B":        if guess[i] in remaining_letters:            result[i] = "Y"            remaining_letters.remove(guess[i])
```

This section checks for letters that are in the secret word but in the wrong position.

Remember:

- `"G"` means correct position.
- `"B"` means not an exact match yet.
- `"Y"` means the letter exists somewhere else in the secret word.

Let's break it down.

1\. Loop through each position

```
for i in range(5):
```

Checks all five positions again.

2\. Only check letters that weren't green

```
if result[i] == "B":
```

We only want to check letters that weren't already exact matches.

3\. Check whether the guessed letter exists in the remaining letters

```
if guess[i] in remaining_letters:
```

The `in` operator checks whether something exists inside a list.

For example:

```
"p" in ["p", "l", "e"]  # True"z" in ["p", "l", "e"]  # False
```

4\. Change the result to yellow

```
result[i] = "Y"
```

If the letter exists in the remaining letters, we change its result from `"B"` to `"Y"`.

5\. Remove the matched letter

```
remaining_letters.remove(guess[i])
```

This removes the letter so it cannot be matched again.

This is important for handling repeated letters correctly.

### Example of yellow letters

Secret word:

```
"apple"
```

Guess:

```
"pleat"
```

The comparison is:

| Position | Secret | Guess | Result |
| -------- | ------ | ----- | ------ |
| 1        | a      | p     | Yellow |
| 2        | p      | l     | Yellow |
| 3        | p      | e     | Yellow |
| 4        | l      | a     | Yellow |
| 5        | e      | t     | Grey   |

The result is:

```
["Y", "Y", "Y", "Y", "B"]
```

# Step 12: Building the result string

```
result_str = "Result:"for i in range(5):
```

Now that the program knows which letters are green, yellow and grey, it needs to display the results to the player.

First:

```
result_str = "Result:"
```

Creates a string that will contain the final feedback.

Then the loop goes through each letter.

### If the letter is green

```
if result[i] == "G":    result_str = f"{result_str} [{guess[i]}]"
```

The letter is placed inside square brackets.

Example:

```
[a]
```

### If the letter is yellow

```
if result[i] == "Y":    result_str = f"{result_str} ({guess[i]})"
```

The letter is placed inside parentheses.

Example:

```
(p)
```

### If the letter is grey

```
if result[i] == "B":    result_str = f"{result_str} {guess[i]}"
```

The letter is displayed without brackets or parentheses.

Example:

```
m
```

What is an f-string?

An f-string allows you to insert variables into a string.

For example:

```
name = "Alex"print(f"Hello {name}")
```

Output:

```
Hello Alex
```

In your code:

```
result_str = f"{result_str} [{guess[i]}]"
```

It takes the existing result string and adds the next letter.

# Step 13: Printing the result

```
print(result_str)
```

This displays the feedback to the player.

For example, if the secret word is `"apple"` and the guess is `"ample"`, the output would be:

```
Result: [a] m [p] [l] [e]
```

The square brackets represent green letters.

The letters without brackets represent grey letters.

# Step 14: Checking whether the player won

```
if secret_word == guess:    print(f"Congratulations! You guessed the word in {attempt + 1} tries!")    break
```

This checks whether the player's guess matches the secret word exactly.

1\. Compare the words

```
if secret_word == guess:
```

The `==` operator checks whether two values are equal.

2\. Display the winning message

```
print(f"Congratulations! You guessed the word in {attempt + 1} tries!")
```

Notice:

```
attempt + 1
```

Remember that Python starts counting at zero.

So we add one to show the actual attempt number.

For example:

| attempt | attempt + 1 |
| ------- | ----------- |
| 0       | 1           |
| 1       | 2           |
| 2       | 3           |
| 3       | 4           |
| 4       | 5           |
| 5       | 6           |

3\. Stop the loop

```
break
```

The `break` statement immediately stops the loop.

Without `break`, the game would continue asking for guesses even after the player had won.

# Step 15: Checking whether it was the last attempt

```
if attempt == NUM_ATTEMPTS - 1:    print(f"Better luck next time! The correct word was '{secret_word}'.")
```

This checks whether the player has used their final attempt.

Remember:

```
NUM_ATTEMPTS = 6
```

Therefore:

```
NUM_ATTEMPTS - 1
```

Equals:

```
5
```

The `attempt` variable starts at zero, so the final attempt is when `attempt == 5`.

If the player hasn't guessed correctly by then, the program displays:

```
Better luck next time! The correct word was 'apple'.
```

# Step 16: Starting the program

```
if __name__ == "__main__":    main()
```

This is a common Python programming structure.

Let's break it down.

What is `__name__`?

Python automatically creates a special variable called `__name__`.

When you run a Python file directly, Python sets:

```
__name__ = "__main__"
```

Therefore:

```
if __name__ == "__main__":
```

Checks whether the file is being run directly.

If it is, the program calls:

```
main()
```

This starts the Wordle game.

# Putting everything together

Here is the entire game broken down into its main stages:

## How the Wordle program works

1. Start the game

   Display the welcome message and select a random secret word.
2. Ask for a guess

   Let the player enter a five-letter word.
3. Validate the guess

   Keep asking until the player enters exactly five characters.
4. Create the remaining letters list

   Store the letters of the secret word.
5. Find green letters

   Check which guessed letters are in the correct positions.
6. Find yellow letters

   Check whether the remaining guessed letters appear elsewhere in the secret word.
7. Display feedback

   Show the player which letters were green, yellow or grey.
8. Check whether the player won

   If the guess is correct, display a congratulations message and stop.
9. Check remaining attempts

   If the player has used all six attempts, reveal the secret word.

# Test your understanding

Here are five questions to help you check whether you've understood the code.

