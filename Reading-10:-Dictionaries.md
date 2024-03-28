Feedback - Readings for Week 10 - Dictionaries, Scope

# Dictionaries 
Dictionaries are like lists except they can hold indexes that use different data types, not just integers. 
* Indexes for dictionaries are called `keys`, and a key with its associated `value` is called a `key-value pair`.
* Dictionaries use braces like `{}`

Dictionary Example: 
```
myCat = {'size': 'fat', 'color': 'gray', 'disposition': 'loud'}
```
* A dictionary is assigned to the variable _myCat_
* This dictionary’s keys are 'size', 'color', and 'disposition'. The values for these keys are 'fat', 'gray', and 'loud'.

# Dictionaries vs. Lists
Dictionaries are unordered, unlike lists. Since lists are ordered, when comparing them, they have to be in the same order to be considered equal and therefore "True". This is not the same for Dictionaries, as you can see below: 
```
>>> spam = ['cats', 'dogs', 'moose']
>>> bacon = ['dogs', 'moose', 'cats']
>>> spam == bacon
False
>>> eggs = {'name': 'Zophie', 'species': 'cat', 'age': '8'}
>>> ham = {'species': 'cat', 'age': '8', 'name': 'Zophie'}
>>> eggs == ham
True
```
* **This means that Dictionaries Cannot be Sliced like a List Can**

Dictionaries are Powerful. Take the example below:
```
❶ birthdays = {'Alice': 'Apr 1', 'Bob': 'Dec 12', 'Carol': 'Mar 4'}

   while True:
       print('Enter a name: (blank to quit)')
       name = input()
       if name == '':
           break

❷     if name in birthdays:
❸         print(birthdays[name] + ' is the birthday of ' + name)
       else:
           print('I do not have birthday information for ' + name)
           print('What is their birthday?')
           bday = input()
❹         birthdays[name] = bday
           print('Birthday database updated.')
```
You create an initial dictionary and store it in birthdays ❶. You can see if the entered name exists as a key in the dictionary with the in keyword ❷, just as you did for lists. If the name is in the dictionary, you access the associated value using square brackets ❸; if not, you can add it using the same square bracket syntax combined with the assignment operator ❹.
* **All Data Entered into a Dictionary is Forgotten when the Program is Re-Run**


# The keys(), values(), and items() Methods
There are three dictionary methods that will return list-like values of the dictionary’s keys, values, or both keys and values: `keys(), values(), and items().`
* Not true lists and cannot be appended using append()
* However, these methods can be used in for loops: 

```
>>> spam = {'color': 'red', 'age': 42}
>>> for v in spam.values():
        print(v)

red
42

>>> for k in spam.keys():
        print(k)

color
age

>>> for i in spam.items():
        print(i)

('color', 'red')
('age', 42)
```
* The for loop using .values() .keys() and .items() which iterate through each of those in the order of the dictionary
* If two or more exact keys exist, only the last key will be printed with the corresponding values (this is because keys of the same name overwrite each other in a dictionary). 

If you want a true list from one of these methods, pass its list-like return value to the list() function:
```
>>> spam = {'color': 'red', 'age': 42}
>>> spam.keys()
dict_keys(['color', 'age'])
>>> list(spam.keys())
['color', 'age']
```

You can also use the multiple assignment trick in a for loop to assign the key and value to separate variables: 
```
>>> spam = {'color': 'red', 'age': 42}
>>> for k, v in spam.items():
        print('Key: ' + k + ' Value: ' + str(v))

Key: age Value: 42
Key: color Value: red
```

# Checking Whether a Key or Value Exists in a Dictionary

```
>>> spam = {'name': 'Zophie', 'age': 7}
>>> 'name' in spam.keys()
True
>>> 'Zophie' in spam.values()
True
>>> 'color' in spam.keys()
False
>>> 'color' not in spam.keys()
True
>>> 'color' in spam
False
```
If you ever want to check whether a value is (or isn’t) a key in the dictionary, you can simply use the in (or not in) keyword with the dictionary value itself.

## The get() Method

```
>>> picnicItems = {'apples': 5, 'cups': 2}
>>> 'I am bringing ' + str(picnicItems.get('cups', 0)) + ' cups.'
'I am bringing 2 cups.'
>>> 'I am bringing ' + str(picnicItems.get('eggs', 0)) + ' eggs.'
'I am bringing 0 eggs.'
```
* Because there is no 'eggs' key in the picnicItems dictionary, the default value 0 is returned by the get() method. Without using get(), the code would have caused an error message, such as in the following example:
```
>>> picnicItems = {'apples': 5, 'cups': 2}
>>> 'I am bringing ' + str(picnicItems['eggs']) + ' eggs.'
Traceback (most recent call last):
  File "<pyshell#34>", line 1, in <module>
    'I am bringing ' + str(picnicItems['eggs']) + ' eggs.'
KeyError: 'eggs'
```

## The setdefault() Method

Setting a Value with a Key only if the Key Does not Exist:
```
spam = {'name': 'Pooka', 'age': 5}
if 'color' not in spam:
    spam['color'] = 'black'
```

The setdefault() method offers a way to do this in one line of code.: 
```
>>> spam = {'name': 'Pooka', 'age': 5}
>>> spam.setdefault('color', 'black')
'black'
>>> spam
{'color': 'black', 'age': 5, 'name': 'Pooka'}
>>> spam.setdefault('color', 'white')
'black'
>>> spam
{'color': 'black', 'age': 5, 'name': 'Pooka'}
```
* Notice how this solves data integrity issues since the .setdefault() will not override the value if the key already exists (as seen with the color white) 

```
message = 'It was a bright cold day in April, and the clocks were striking thirteen.'
count = {}

for character in message:
    count.setdefault(character, 0)
    count[character] = count[character] + 1

print(count)
```
> The program loops over each character in the message variable’s string, counting how often each character appears. The setdefault() method call ensures that the key is in the count dictionary (with a default value of 0) so the program doesn’t throw a KeyError error when count[character] = count[character] + 1 is executed. 

# Pretty Printing
If you import the `pprint module` into your programs, you’ll have access to the `pprint()` and `pformat()` functions that will “pretty print” a dictionary’s values. 

```
import pprint
message = 'It was a bright cold day in April, and the clocks were striking
thirteen.'
count = {}

for character in message:
    count.setdefault(character, 0)
    count[character] = count[character] + 1

pprint.pprint(count)
```
* Try running this compared to the example from the previous section, and you'll see that this has much clearer formatting. 

# Using Data Structures to Model Real-World Things: A Tic-Tac-Toe Board

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/6043ad82-5766-4f4c-87a1-b216569b4c29)
```
theBoard = {'top-L': ' ', 'top-M': ' ', 'top-R': ' ',
            'mid-L': ' ', 'mid-M': ' ', 'mid-R': ' ',
            'low-L': ' ', 'low-M': ' ', 'low-R': ' '}
```
* Since the value for every key in theBoard is a single-space string, this dictionary represents a completely clear board.

```
theBoard = {'top-L': ' ', 'top-M': ' ', 'top-R': ' ',
            'mid-L': ' ', 'mid-M': ' ', 'mid-R': ' ',
            'low-L': ' ', 'low-M': ' ', 'low-R': ' '}
def printBoard(board):
    print(board['top-L'] + '|' + board['top-M'] + '|' + board['top-R'])
    print('-+-+-')
    print(board['mid-L'] + '|' + board['mid-M'] + '|' + board['mid-R'])
    print('-+-+-')
    print(board['low-L'] + '|' + board['low-M'] + '|' + board['low-R'])
    printBoard(theBoard)
```
* This will create the blank tic-tac-toe board below:
```
| |
-+-+-
| |
-+-+-
| |
```

```
   theBoard = {'top-L': ' ', 'top-M': ' ', 'top-R': ' ', 'mid-L': ' ', 'mid-M': '
   ', 'mid-R': ' ', 'low-L': ' ', 'low-M': ' ', 'low-R': ' '}

   def printBoard(board):
       print(board['top-L'] + '|' + board['top-M'] + '|' + board['top-R'])
       print('-+-+-')
       print(board['mid-L'] + '|' + board['mid-M'] + '|' + board['mid-R'])
       print('-+-+-')
       print(board['low-L'] + '|' + board['low-M'] + '|' + board['low-R'])
   turn = 'X'
   for i in range(9):
❶      printBoard(theBoard)
        print('Turn for ' + turn + '. Move on which space?')
❷      move = input()
❸      theBoard[move] = turn
❹      if turn == 'X':
            turn = 'O'
        else:
            turn = 'X'
   printBoard(theBoard)
```
* The new code prints out the board at the start of each new turn ❶, gets the active player’s move ❷, updates the game board accordingly ❸, and then swaps the active player ❹ before moving on to the next turn.
  - This program does not check for when the play has won. 

# Nested Dictionaries and Lists

```
  allGuests = {'Alice': {'apples': 5, 'pretzels': 12},
                'Bob': {'ham sandwiches': 3, 'apples': 2},
                'Carol': {'cups': 3, 'apple pies': 1}}

   def totalBrought(guests, item):
       numBrought = 0
❶     for k, v in guests.items():
❷         numBrought = numBrought + v.get(item, 0)
       return numBrought

   print('Number of things being brought:')
   print(' - Apples         ' + str(totalBrought(allGuests, 'apples')))
   print(' - Cups           ' + str(totalBrought(allGuests, 'cups')))
   print(' - Cakes          ' + str(totalBrought(allGuests, 'cakes')))
   print(' - Ham Sandwiches ' + str(totalBrought(allGuests, 'ham sandwiches')))
   print(' - Apple Pies     ' + str(totalBrought(allGuests, 'apple pies')))
```
* Inside the totalBrought() function, the for loop iterates over the key-value pairs in guests ❶. Inside the loop, the string of the guest’s name is assigned to k, and the dictionary of picnic items they’re bringing is assigned to v. If the item parameter exists as a key in this dictionary, it’s value (the quantity) is added to numBrought ❷. If it does not exist as a key, the get() method returns 0 to be added to numBrought.
* This is an example of how sometimes you need a complex `nested dictionary` setup to achieve your goals. 

# Summary (Copied from Canvas):
"You learned all about dictionaries in this chapter. Lists and dictionaries are values that can contain multiple values, including other lists and dictionaries. Dictionaries are useful because you can map one item (the key) to another (the value), as opposed to lists, which simply contain a series of values in order. Values inside a dictionary are accessed using square brackets just as with lists. Instead of an integer index, dictionaries can have keys of a variety of data types: integers, floats, strings, or tuples. By organizing a program’s values into data structures, you can create representations of real-world objects. You saw an example of this with a tic-tac-toe board."

# Potential Practice for Later (Copied from Canvas): 

Fantasy Game Inventory

You are creating a fantasy video game. The data structure to model the player’s inventory will be a dictionary where the keys are string values describing the item in the inventory and the value is an integer value detailing how many of that item the player has. 

Write a function named displayInventory() that would take any possible “inventory” and display it like the following:
```
Inventory:
12 arrow
42 gold coin
1 rope
6 torch
1 dagger
Total number of items: 62
```

Hint:
```
# inventory.py
stuff = {'rope': 1, 'torch': 6, 'gold coin': 42, 'dagger': 1, 'arrow': 12}

def displayInventory(inventory):
    print("Inventory:")
    item_total = 0
    for k, v in inventory.items():
        # FILL IN THE CODE HERE
    print("Total number of items: " + str(item_total))

displayInventory(stuff)
```

List to Dictionary Function for Fantasy Game Inventory

Write a function named addToInventory(inventory, addedItems), where the inventory parameter is a dictionary representing the player’s inventory (like in the previous project) and the addedItems parameter is a list like dragonLoot. The addToInventory() function should return a dictionary that represents the updated inventory. Note that the addedItems list can contain multiples of the same item. Your code could look something like this:
```
def addToInventory(inventory, addedItems):
    # your code goes here

inv = {'gold coin': 42, 'rope': 1}
dragonLoot = ['gold coin', 'dagger', 'gold coin', 'gold coin', 'ruby']
inv = addToInventory(inv, dragonLoot)
displayInventory(inv)
```

The previous program (with your displayInventory() function from the previous project) would output the following:
```
Inventory:
45 gold coin
1 rope
1 ruby
1 dagger

Total number of items: 48
```

***
# Dictionaries Video
Video Link: https://www.youtube.com/watch?v=daefaLgNkw0

Key Value Pairs: 

```
student = {'name': 'John', 'age': 25, 'courses': ['Math', 'CompSci']} 
# Example of key and value pairs 

print(student['name'])
# Prints John

print(student.get('name'))
# Another way to print John

# print(student['phone'])
# Will get an error if a key is called and does not exist 

print(student.get('phone', 'Not Found))
# Get method will return 'None' instead of an error by default
# Specified using a comma to return Not Found
```

Adding to the Dictionary

```
student = {'name': 'John', 'age': 25, 'courses': ['Math', 'CompSci']} 

student['phone'] = '555-5555'
print(student.get('phone', 'Not Found))
# Prints 555-5555 since it was now added to the dictionary 

student['name'] = 'Jane'
# Name will be changed/updated to Jane instead of John

student.update({'name': 'Jane', 'age': 26, 'phone': 555-5555})
# This can update and add multiple entries at once

print(student)
```


Deleting from the Dictionary

```
student = {'name': 'John', 'age': 25, 'courses': ['Math', 'CompSci']} 

del student['age']  # Deletes the key and value pair

print(student)
```

Deleting from the Dictionary with Pop

```
student = {'name': 'John', 'age': 25, 'courses': ['Math', 'CompSci']} 

age = student.pop('age')  # Saves the value in a variable of the machine key name

print(student)
print(age)
```

Printing the Keys and Values

```
student = {'name': 'John', 'age': 25, 'courses': ['Math', 'CompSci']} 

print(len(student))  # Returns the value of all the keys

print(student.keys())  # Prints the keys of the dictionary
print(student.values())  # Prints the values of the dictionary
print(student.items())  # Prints the keys and values of the dictionary
```

Looping Through Dictionaries 

```
student = {'name': 'John', 'age': 25, 'courses': ['Math', 'CompSci']} 

for key in student:   # Loops and prints just the keys
   print(key)


for key, value in student.items():  # Loops and prints the keys and variables
   print(key, value) 

```

***
# Scope Video
Video Link: https://www.youtube.com/watch?v=QVdf0LgmICw

```
'''
LEGB
Local, Enclosing, Global, Built-In  --> Order in which variables are checked
'''

x = "Global x"  # Global Variable

def test():
   y = 'Local Y'  # Local Variable
   # print(y)
   print(x)  # Can call global variable because no local variable for 'x'
test()
# print(y)  # This will not work 

```

```
# x = 'global x' 
# Can have this commented out or not -- a global x will still be created 

def test(): 
  global x  # Calling global x
  x  = 'local x'  # Since we called the global x, this will now overwrite the previous x value
  print(x)

test()
print(x)
```

Chat GPT Code: 
```
# Global variable
global_var = 10

def enclosing_scope():
    # Enclosing variable
    enclosing_var = 20

    def local_scope():
        # Local variable
        local_var = 30

        print("Inside local_scope: local_var =", local_var)
        print("Inside local_scope: enclosing_var =", enclosing_var)
        print("Inside local_scope: global_var =", global_var)
        print("Inside local_scope: built_in_var =", len('hello'))  # Using a built-in function

    local_scope()

    print("Inside enclosing_scope: enclosing_var =", enclosing_var)
    print("Inside enclosing_scope: global_var =", global_var)
    print("Inside enclosing_scope: built_in_var =", abs(-5))  # Using a built-in function

print("Outside all functions: global_var =", global_var)
print("Outside all functions: built_in_var =", max([3, 7, 1]))  # Using a built-in function

enclosing_scope()
```

***
# Caesar Cypher: Strings

## Escape Characters

An escape character lets you use characters that are otherwise impossible to put into a string. An escape character consists of a backslash (\) followed by the character you want to add to the string. (Despite consisting of two characters, it is commonly referred to as a singular escape character.) For example, the escape character for a single quote is \'. You can use this inside a string that begins and ends with single quotes. To see how escape characters work, enter the following into the interactive shell:
```
spam = 'Say hi to Bob\'s mother.'
```

| Escape Character | Prints As | 
| ---------------- | --------- | 
| `\'` | Single Quote | 
| `\"` | Double Quote | 
| `\t`| Tab | 
| `\n` | Newline (line break) | 
| `\\` | Backsplash | 

```
print("Hello there!\nHow are you?\nI\'m doing fine.")

'''
Output:
Hello there!
How are you?
I'm doing fine.
''' 
```

## Raw Strings
You can place an r before the beginning quotation mark of a string to make it a raw string. A raw string completely ignores all escape characters and prints any backslash that appears in the string. For example, type the following into the interactive shell:

```
print(r'That is Carol\'s cat.')

'''
That is Carol\'s cat.
'''
```

## Multiline Strings with Triple Quotes
You can also create new lines using triple quotes 

```
print('''Dear Alice,
Eve's cat has been arrested for catnapping, cat burglary, and extortion.
Sincerely,
Bob''')

'''
Output: 
Dear Alice,
Eve's cat has been arrested for catnapping, cat burglary, and extortion.
Sincerely,
Bob
'''
```

## Indexing and Slicing Strings
If you specify an index, you’ll get the character at that position in the string. If you specify a range from one index to another, the starting index is included and the ending index is not. That’s why, if spam is 'Hello world!', spam[0:5] is 'Hello'. The substring you get from spam[0:5]will include everything from spam[0] to spam[4], leaving out the space at index 5
* Slicing a string does not modify the original string.

## The in and not in Operators with String
The in and not in operators can be used with strings just like with list values. An expression with two strings joined using in or not in will evaluate to a Boolean True or False.
* Case Sensitive 

## The upper(), lower(), isupper(), and islower() String Methods
* `upper()`: This method converts all characters in a string to uppercase.
  * Example: "hello".upper() returns "HELLO".
* `lower()`: This method converts all characters in a string to lowercase.
  * Example: "HeLLo".lower() returns "hello".
* `isupper()`: It checks if all characters in a string are in uppercase.
  * Example: "HELLO".isupper() returns True, while "Hello".isupper() returns False.
* `islower()`: It checks if all characters in a string are in lowercase.
  * Example: "hello".islower() returns True, while "Hello".islower() returns False.

This is good for comparisons:
```
print('How are you?')
feeling = input()
if feeling.lower() == 'great':
print('I feel great too.')
else:
print('I hope the rest of your day is good.')
```

## The is X String Methods
Along with islower() and isupper(), there are several string methods that have names beginning with the word is. These methods return a Boolean value that describes the nature of the string. Here are some common isX string methods:
* `isalpha()` returns True if the string consists only of letters and is not blank.
* `isalnum()` returns True if the string consists only of letters and numbers and is not blank.
* `isdecimal()` returns True if the string consists only of numeric characters and is not blank.
* `isspace()` returns True if the string consists only of spaces, tabs, and new-lines and is not blank.
* `istitle()` returns True if the string consists only of words that begin with an uppercase letter followed by only lowercase letters.

This is great for data validation. For example, the following program repeatedly asks users for their age and a password until they provide valid input: 
```
while True:
print('Enter your age:')
age = input()
if age.isdecimal():
break
print('Please enter a number for your age.')
while True:
print('Select a new password (letters and numbers only):')
password = input()
if password.isalnum():
break
print('Passwords can only have letters and numbers.')
```

## The startswith() and endswith() String Methods
The `startswith()` and `endswith()` methods return True if the string value they are called on begins or ends (respectively) with the string passed to the method; otherwise, they return False. 
* 'Hello world!'.startswith('Hello') > True 

## The join() and split() String Methods
The `join()` method is useful when you have a list of strings that need to be joined together into a single string value.
```
>>> ', '.join(['cats', 'rats', 'bats'])
'cats, rats, bats'
>>> ' '.join(['My', 'name', 'is', 'Simon'])
'My name is Simon'
>>> 'ABC'.join(['My', 'name', 'is', 'Simon'])
'MyABCnameABCisABCSimon'
```

The `split()` method does the opposite: It’s called on a string value and returns a list of strings.You can pass a delimiter string to the split() method to specify a different string to split upon, just like the join() method.  
```
>>> 'My name is Simon'.split()
['My', 'name', 'is', 'Simon']
```
or
```
>>> 'MyABCnameABCisABCSimon'.split('ABC')
['My', 'name', 'is', 'Simon']
>>> 'My name is Simon'.split('m')
['My na', 'e is Si', 'on']
```

A common use of split() is to split a multiline string along the newline characters. Enter the following into the interactive shell:
```
>>> spam = '''Dear Alice,
How have you been? I am fine.
There is a container in the fridge
that is labeled "Milk Experiment".
Please do not drink it.
Sincerely,
Bob'''
>>> spam.split('\n')
['Dear Alice,', 'How have you been? I am fine.', 'There is a container in the
fridge', 'that is labeled "Milk Experiment".', '', 'Please do not drink it.',
'Sincerely,', 'Bob']
```
Passing split() the argument '\n' lets us split the multiline string stored in spam along the newlines and return a list in which each item corresponds to one line of the string.

## Justifying Text with rjust(), ljust(), and center()

The `rjust()` and `ljust()` string methods return a padded version of the string they are called on, with spaces inserted to justify the text. The first argument to both methods is an integer length for the justified string. 
```
>>> 'Hello'.rjust(10)
' Hello'
>>> 'Hello'.rjust(20)
' Hello'
>>> 'Hello World'.rjust(20)
' Hello World'
>>> 'Hello'.ljust(10)
'Hello '
```
> 'Hello'.rjust(10) says that we want to right-justify 'Hello' in a string of total length 10.'Hello' is five characters, so five spaces will be added to its left, giving us a string of 10 characters with 'Hello' justified right.

An optional second argument to rjust() and ljust() will specify a fill character other than a space character: 
```
>>> 'Hello'.rjust(20, '*')
'***************Hello'
>>> 'Hello'.ljust(20, '-')
'Hello---------------'
```

The center() string method works like ljust() and rjust() but centers the text rather than justifying it to the left or right:
```
>>> 'Hello'.center(20)
' Hello '
>>> 'Hello'.center(20, '=')
'=======Hello========'
```

Practical Usage: 
```
def printPicnic(itemsDict, leftWidth, rightWidth):
print('PICNIC ITEMS'.center(leftWidth + rightWidth, '-'))
for k, v in itemsDict.items():
print(k.ljust(leftWidth, '.') + str(v).rjust(rightWidth))
picnicItems = {'sandwiches': 4, 'apples': 12, 'cups': 4, 'cookies': 8000}
printPicnic(picnicItems, 12, 5)
printPicnic(picnicItems, 20, 6)
```

"In this program, we define a printPicnic() method that will take in a dictionary of information and use center(), ljust(), and rjust() to display that information in a neatly aligned table-like format.

The dictionary that we’ll pass to printPicnic() is picnicItems. In picnicItems, we have 4 sandwiches, 12 apples, 4 cups, and 8000 cookies. We want to organize this information into two columns, with the name of the item on the left and the quantity on the right.

To do this, we decide how wide we want the left and right columns to be. Along with our dictionary, we’ll pass these values to printPicnic().

printPicnic() takes in a dictionary, a leftWidth for the left column of a table, and arightWidth for the right column. It prints a title, PICNIC ITEMS, centered above the table. Then, it loops through the dictionary, printing each key-value pair on a line with the key justified left and padded by periods, and the value justified right and padded by spaces.

After defining printPicnic(), we define the dictionary picnicItems and callprintPicnic() twice, passing it different widths for the left and right table columns.

When you run this program, the picnic items are displayed twice. The first time the left column is 12 characters wide, and the right column is 5 characters wide. The second time they are 20 and 6 characters wide, respectively." 

```
---PICNIC ITEMS--
sandwiches.. 4
apples...... 12
cups........ 4
cookies..... 8000
-------PICNIC ITEMS-------
sandwiches.......... 4
apples.............. 12
cups................ 4
cookies............. 8000
```


## Removing Whitespace with strip(), rstrip(), and lstrip()
The `strip()` string method will return a new string without any whitespace characters at the beginning or end. The `lstrip()` and `rstrip()` methods will remove whitespace characters from the left and right ends, respectively.

```
>>> spam = ' Hello World '
>>> spam.strip()  # Could also specify an argument to remove
'Hello World'
>>> spam.lstrip()
'Hello World '
>>> spam.rstrip()
' Hello World'
```

***
# Caesar Cypher: Pig Latin Example
Video does not work

[[Pig Latin Practice]] 

***
# Caesar Cypher: Intro to ASCII

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/41a34e97-58a4-4d3e-bc15-fadd9822756a)
* You can use `ord()` to find the numerical representation of any symbol. 

Each character in ASCII can be represented by 7 bits.  Since a common byte in computers is 8 bits, "extended ASCII" was created that uses all 8 bits.  [You can find a table for ASCII here ](http://www.asciitable.com/)Links to an external site..  Unfortunately, with only 7 bits, ASCII can only represent 128 different symbols.  ASCII was inherently built for English.  It cannot handle the character needs of other languages well.  It turns out that even 256 bits is not even nearly enough to hold all of the characters that modern computers need to handle.

UNICODE

It may seem that 256 symbols is a lot, but it doesn’t provide for accented characters used in languages like French (Français), let alone the Cyrillic or Sanskrit alphabets or the many thousands of symbols used in Chinese and Japanese.

To address that oversight, the International Standards Organization (ISO) eventually devised a system called Unicode, which can represent every character in every known language, with room for future growth. Because Unicode is somewhat wasteful of space for English documents, ISO also defined several “Unicode Transformation Formats” (UTF), the most popular of which is UTF-8.
* Handled differently between Python 2 vs 3

***
# Python and Caesar Cypher 

## Intro to Crytopgraphy
The science of writing secret codes is called cryptography
* A secret code system is called a cipher
* The message that we want to be secret is called the plaintext. 
* Converting the plaintext into the encoded message is called encrypting the plaintext. The plaintext is encrypted into the ciphertext.
* If you know about the cipher used to encrypt the message, you can decrypt the ciphertext back to the plaintext. (Decryption is the opposite of encryption.) 
* Keys are secret values that let you decrypt ciphertext that was encrypted using a specific cipher. Think of the cipher as being like a door lock. You can only unlock it with a particular key.
  * If you are interested in writing cryptography programs, you may want to check out, “Hacking Secret Ciphers with Python”. It is free to download from http://inventwithpython.com/hacking.

## The Caesar Cipher 

The Caesar Cipher was one of the earliest ciphers ever invented. In this cipher, you encrypt a message by taking each letter in the message (in cryptography, these letters are called symbols because they can be letters, numbers, or any other sign) and replacing it with a “shifted” letter. If you shift the letter A by one space, you get the letter B. If you shift the letter A by two spaces, you get the letter C.

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/5a813fa0-80a8-4e22-89b4-06b3dbd3abe9)

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/2ab71901-7d60-4165-a4c4-22ed3110dd60)

## ASCII, and Using Numbers for Letters

How do we implement this shifting of the letters as code? We can do this by representing each letter as a number called an ordinal, and then adding or subtracting from this number to form a new ordinal (and a new letter). ASCII (pronounced “ask-ee” and stands for American Standard Code for Information Interchange) is a code that connects each character to a number between 32 and 126.

The capital letters “A” through “Z” have the ASCII numbers 65 through 90. The lowercase letters “a” through “z” have the ASCII numbers 97 through 122. The numeric digits “0” through “9” have the ASCII numbers 48 through 57. Table 14-1 shows all the ASCII characters and ordinals.

Modern computers use UTF-8 instead of ASCII. But UTF-8 is backwards compatible with ASCII, so the UTF-8 ordinals for ASCII characters are the same as ASCII’s ordinals.

So if you wanted to shift “A” by three spaces, you would do the following:
* Convert “A” to an ordinal (65).
* Add 3 to 65, to get 68.
* Convert the ordinal 68 back to a letter (“D”).

## The `chr()` and `ord()` functions can convert between characters and ordinals.

```
1. >>> chr(65)
2. 'A'
3. >>> ord('A')
4. 65
5. >>> chr(65+8)
6. 'I'
7. >>> chr(52)
8. '4'
9. >>> chr(ord('F'))
10. 'F'
11. >>> ord(chr(68))
12. 68
```
* On line 5, chr(65+8) evaluates to chr(73). If you look at the ASCII table, you can see that 73 is the ordinal for the capital letter “I”.
* On line 9, chr(ord('F')) evaluates to chr(70) which evaluates to 'F'. The ord() and chr() functions are the opposite of each other.


It may be useful to use the isupper() and islower() String Methods in Caesar Cipher. 