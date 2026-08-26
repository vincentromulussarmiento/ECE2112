# ECE-2112-PA-1
Made by: Vincent Romulus S. Sarmiento | 2ECE-D

This repository contains the jupyter notebook file for our Programming Assignment 1 in ECE2112, as well as the README file that explains the code more thoroughly.

# A. Word Rotation Problem 
Create a function that puts the first letter of a word into the last index.

Functions(s), Method(s), and/or Operation(s) used:
- text[0] and text[1:] - This is string indexing and slicing. Indexes start at 0 and end at -1, and it doesn't necessarily have to be called text, the parameter can be called differently as long as it is used consistently in the code. In text[a:b:c], a and b is the first and last index that you are pinpointing, and c is the number of steps you want to skip before getting another character. If b and c are left unknown, it assumes that you want the index to go until the end, and that the step is 1. Since the problem asks for the first letter to be placed at the last index, we use text[0] and add it into text[1:].

Below is the completed code:
```python
def rotate_word(text):
    return text[1:] + text[0]
```

# B. Username Builder Problem
Create a function that makes a username by putting both first and last names in lowercase, place a period between the first and last name, and remove the space in instances wherein there are two first and/or last names. 

Functions(s), Method(s), and/or Operation(s) used:
- .lower() - This is the lowercase method. When used, it puts all the letters of a word into lowercase. Since the problem asks for both names to be placed in lowercase, we use this function by coding first_name.lower() and last_name.lower() respectively.
  
- .replace(" ", "") - This function has 2 parts, the first is character you are pinpointing (this is case sensitive), and the second is the character you want to change the former to. Since we want to remove the spaces, we pinpoint that character by using " " and replacing it with "" which basically means no character.

Below is the completed code:
```python
def make_username(first_name, last_name):
    return first_name.lower().replace(" ", "") + "." + last_name.lower().replace(" ", "")
```

# C. Bookend Swap Problem
Create a function that switches the first and last component of a list while retaining the order of the middle components (if there are any)

Functions(s), Method(s), and/or Operation(s) used:  
- \*  - This is the unpacking operator. It is used when you want the middle components of a list to act under one variable so that they won't be affected when the first and last components are manipulated. Since we want the variable named middle to receive everything between the first and last component of a list, we place the asterisk(*) there.

Below is the completed code:
```python
def swap_bookends(items):
    first, *middle, last = items
    return [last] + [*middle] + [first]
```
