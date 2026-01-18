# Python Practice Questions

## Task 1
Write a function that takes a list of integers and returns True if all numbers are unique, or False otherwise. Include code outside the function that shows it works correctly.

```python
def all_unique(numbers):
    return len(numbers) == len(set(numbers))

# Test the function
print(all_unique([1, 2, 3, 4, 5]))  # True
print(all_unique([1, 2, 3, 2, 5]))  # False
print(all_unique([]))  # True
```

## Task 2
Write code that prompts the user to enter a number representing the time a runner has taken to run a lap of a track. The program should display whether the time is below the standard time of 50.5 seconds.

```python
time = float(input("Enter the lap time in seconds: "))
if time < 50.5:
    print("Below standard time")
else:
    print("Not below standard time")
```

## Task 3
Write a program that prompts the user to enter strings, one at a time. The input ends when the user presses Enter without typing anything. The program should display the strings in reverse order of entry.

```python
strings = []
while True:
    user_input = input("Enter a string (or press Enter to finish): ")
    if user_input == "":
        break
    strings.append(user_input)

for string in reversed(strings):
    print(string)
```

## Task 4
Write code that prompts the user to enter an integer and displays whether the number is positive, negative, or zero.

```python
number = int(input("Enter an integer: "))
if number > 0:
    print("Positive")
elif number < 0:
    print("Negative")
else:
    print("Zero")
```

## Task 5
Write a function that takes a list of strings and returns True if one of the strings is "coconut" (in lower case), or False otherwise. Include code outside the function that shows that the function works correctly.

```python
def has_coconut(strings):
    return "coconut" in strings

# Test the function
print(has_coconut(["apple", "banana", "coconut"]))  # True
print(has_coconut(["apple", "banana", "orange"]))  # False
print(has_coconut(["Coconut", "coconut"]))  # True
```

## Task 6
Write a program that prompts the user to enter integers until an empty input is given. The program should display how many of the numbers were even.

```python
even_count = 0
while True:
    user_input = input("Enter an integer (or press Enter to finish): ")
    if user_input == "":
        break
    number = int(user_input)
    if number % 2 == 0:
        even_count += 1

print(f"Number of even integers: {even_count}")
```

## Task 7
Write code that prompts the user to enter a string and displays whether the string is a palindrome.

```python
text = input("Enter a string: ")
if text == text[::-1]:
    print("Palindrome")
else:
    print("Not a palindrome")
```

## Task 8
Write a function that takes as its parameter a list of integers and returns the maximum value in the list. Include some code outside the function that shows that the function works correctly.

```python
def find_max(numbers):
    return max(numbers)

# Test the function
print(find_max([3, 7, 2, 9, 1]))  # 9
print(find_max([-5, -2, -8]))  # -2
print(find_max([42]))  # 42
```

## Task 9
Write code that prompts the user to enter an integer and displays whether the number is divisible by both 3 and 7.

```python
number = int(input("Enter an integer: "))
if number % 3 == 0 and number % 7 == 0:
    print("Divisible by both 3 and 7")
else:
    print("Not divisible by both 3 and 7")
```

## Task 10
Write a program that prompts the user to enter strings, one at a time. The input ends when the user presses Enter without typing anything. Then the program should display how many unique strings were entered.

```python
strings = []
while True:
    user_input = input("Enter a string (or press Enter to finish): ")
    if user_input == "":
        break
    strings.append(user_input)

unique_count = len(set(strings))
print(f"Number of unique strings: {unique_count}")
```

## Task 11
Write code that prompts the user to enter an integer and displays whether the number is odd or even.

```python
number = int(input("Enter an integer: "))
if number % 2 == 0:
    print("Even")
else:
    print("Odd")
```

## Task 12
Write a function that takes a list of integers and returns True if the list is sorted in ascending order, or False otherwise. Include code outside the function to demonstrate correctness.

```python
def is_sorted_ascending(numbers):
    return numbers == sorted(numbers)

# Test the function
print(is_sorted_ascending([1, 2, 3, 4, 5]))  # True
print(is_sorted_ascending([1, 3, 2, 4, 5]))  # False
print(is_sorted_ascending([]))  # True
```

## Task 13
Write a program that prompts the user to enter strings until they press Enter without typing anything. The program should display the longest string entered.

```python
strings = []
while True:
    user_input = input("Enter a string (or press Enter to finish): ")
    if user_input == "":
        break
    strings.append(user_input)

if strings:
    longest = max(strings, key=len)
    print(f"Longest string: {longest}")
```

## Task 14
Write code that prompts the user to enter an integer and displays whether it is a multiple of 5.

```python
number = int(input("Enter an integer: "))
if number % 5 == 0:
    print("Multiple of 5")
else:
    print("Not a multiple of 5")
```

## Task 15
Write a function that takes a list of strings and returns True if all the strings start with a capital letter, or False otherwise. Include some code outside the function that shows that the function works correctly.

```python
def all_start_capital(strings):
    for string in strings:
        if not string or not string[0].isupper():
            return False
    return True

# Test the function
print(all_start_capital(["Apple", "Banana", "Cherry"]))  # True
print(all_start_capital(["Apple", "banana", "Cherry"]))  # False
print(all_start_capital([]))  # True
```

## Task 16
Write a program that prompts the user to enter strings, one at a time. The input ends when the user just presses Enter. Then the program should display the strings in lower case, in alphabetical order.

```python
strings = []
while True:
    user_input = input("Enter a string (or press Enter to finish): ")
    if user_input == "":
        break
    strings.append(user_input)

sorted_strings = sorted(strings)
for string in sorted_strings:
    print(string.lower())
```

## Task 17
Write code that prompts the user to enter a string and displays the number of vowels in the string.

```python
text = input("Enter a string: ")
vowels = "aeiouAEIOU"
count = 0
for char in text:
    if char in vowels:
        count += 1
print(f"Number of vowels: {count}")
```

## Task 18
Write a function that takes as its parameter a list of integers. The function should return True if every integer in the list is between 0 and 100 inclusive, or False otherwise. Include code outside the function that shows it works correctly.

```python
def all_in_range(numbers):
    for num in numbers:
        if num < 0 or num > 100:
            return False
    return True

# Test the function
print(all_in_range([0, 50, 100]))  # True
print(all_in_range([0, 50, 101]))  # False
print(all_in_range([-1, 50, 100]))  # False
```

## Task 19
Write code that prompts the user to enter an integer representing a mark on an exam. The program should display whether the mark is a pass (40 or more).

```python
mark = int(input("Enter exam mark: "))
if mark >= 40:
    print("Pass")
else:
    print("Fail")
```

## Task 20
Write a function that takes a list of strings and returns True if the list contains no empty strings, or False otherwise. Include code to demonstrate correctness.

```python
def no_empty_strings(strings):
    return "" not in strings

# Test the function
print(no_empty_strings(["hello", "world"]))  # True
print(no_empty_strings(["hello", "", "world"]))  # False
print(no_empty_strings([]))  # True
```

## Task 21
Write a program that prompts the user to enter integers, one at a time. The input ends when the user presses Enter without typing anything. The program should display the sum of the entered numbers.

```python
total = 0
while True:
    user_input = input("Enter an integer (or press Enter to finish): ")
    if user_input == "":
        break
    total += int(user_input)

print(f"Sum: {total}")
```

## Task 22
Write code that prompts the user to enter a string and displays whether it is a palindrome.

```python
text = input("Enter a string: ")
if text == text[::-1]:
    print("Palindrome")
else:
    print("Not a palindrome")
```

## Task 23
Write a function that takes a list of integers and returns the average of the numbers in the list. Include code outside the function to show it works correctly.

```python
def calculate_average(numbers):
    return sum(numbers) / len(numbers)

# Test the function
print(calculate_average([10, 20, 30, 40]))  # 25.0
print(calculate_average([5, 10, 15]))  # 10.0
print(calculate_average([100]))  # 100.0
```

## Task 24
Write a program that prompts the user to enter strings until they press Enter without typing anything. The program should display the average length of the strings.

```python
strings = []
while True:
    user_input = input("Enter a string (or press Enter to finish): ")
    if user_input == "":
        break
    strings.append(user_input)

if strings:
    total_length = sum(len(s) for s in strings)
    average = total_length / len(strings)
    print(f"Average length: {average}")
```

## Task 25
Write code that prompts the user to enter an integer and displays whether the number is positive, negative, or zero.

```python
number = int(input("Enter an integer: "))
if number > 0:
    print("Positive")
elif number < 0:
    print("Negative")
else:
    print("Zero")
```
