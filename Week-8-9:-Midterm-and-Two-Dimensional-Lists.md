# Feedback Readings Week 7/8: Two Dimensional Lists

## 2-Dimensional Lists 
[YouTube Video: 2D Lists & Nested Loops](https://www.youtube.com/watch?v=B5GhlXhDfoE)

```
number_grid = [  # Mutliple arrays inside of one list is known as `nested listing`
   [1, 2, 3],
   [4, 5, 6],
   [7, 8, 9], 
   [0]
]

print(number_grid[0][0])  # Accessing '1' because the first index finds the row, the second the column. 

for row in number_grid:
    for col in row: # Creates each individual element in each array -- `nested for loop`
        print(col)
```

Readings on Definitions of 2D Lists: https://www.geeksforgeeks.org/python-using-2d-arrays-lists-the-right-way/ 

### Naming Conventions for Constants
What is the difference between a constant and variable in Python?: There is no technical difference, Python doesn't see them as different. By convention we name our constants using ALL_CAPS and our variables with lower_case

# Feedback Readings Week 8/9: F-Strings, Imports, Functions In Depth

## Formatting Strings

[YouTube Video: F-Strings](https://www.youtube.com/watch?v=nghuHvKLhJA)

```
"F-Strings is a string formatting technique introduced in Python 3.6.  
They are a much cleaner way of formatting your strings to print them to the screen.  
Unless you need backward compatibility with a previous version of Python, 
you should utilize F-Strings. They are the preferred way of formatting strings in this class."
```
> F-Strings = Formatted Strings Literals are "string literals that have an f at the beginning and curly braces containing expressions that will be replaced with their values." [Reference](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwih_Y2xg_6BAxU4rokEHQYfAOgQFnoECA4QAw&url=https%3A%2F%2Frealpython.com%2Fpython-f-strings%2F&usg=AOvVaw1HVdME9Y1hJC_Fr9cbUyGT&opi=89978449)

### Formatting Method: 

Normal Formatting: 
```
first_name = 'Corey'
last_name = 'Schafer'

sentence = 'My name is {} {}'.format(frist_name, last_name) 
print(sentence)
# Prints out using the placeholders and the parameters of the format
```
> This works but isn't efficient -- that's where `f-strings` come in

#### The Upper Method
```
hello = "Hello World"
print(hello.upper())
```

### F-Strings 
```
first_name = 'Corey'
last_name = 'Schafer'

sentence = f'My name is {first_name.upper()} {last_name.upper())' 
print(sentence)
# This is much more intuitive and readable. 
```
> You can run functions and methods in the f-string, like `.upper()` in this case

Double Quotes: 
```
person = {'name': 'Jenn', 'age: 23}

# sentence = 'My name is {} and I am {} years old'.format(person['name'], person['age'])
# print(sentence)

sentence = f"My name is {person['name']} and I am {person['age']} years old."
print(sentence)
```
> You can use double quotes as well when formatting f-strings

Calculations: 
```
calculation = f'4 times 11 is equal to {4 * 11}'
print(calculation)
```
> You can use f-strings for math as well

Colon Formatiing: Zero Padding 
```
for n in range(1, 11):
    sentence = f'The value is {n:02}' # Padded by zero for two total digits
    print(sentence)
```
> This is called `zero padding`: each integer printed will have enough zeros in front of it to make it 2 digits long. 

Colon Formatting: Floating Points
```
pi = 3.13159265

sentence = f'Pi is equal to {pi:.4f}' 
print(sentence)
```
> `Precision rounding for floating points`: the .4f says that for the floating element of a number, round it to four digits. 

Colon Formatting: datetime import
```
from datetime import datetime

birthday = datetime(1990, 1, 1)

sentence = f'Jenn has a birthday on {birthday:%B %d, %Y}' 
print(sentence)
```
> Look up codes for the datetime import since there are many options -- online documentation is your best friend 

## Importing 
[YouTube Video: Importing Modules](https://youtu.be/CqvZ3vGoGs0)
* Skipping over notes for modifying the python path environment variable since it's not very elegant and may be out of the scope of this class. 

Imagine we have the following my_module.py file:
```
print('Imported my_module...')

test = 'Test String'

def find_index(to_search, target):
    '''Find the index of a value in a sequence'''
    for i, value in enumerate(to_search):
        if value == target:
           return i
    return -1
```
* `You can call upon python files in the same directory in the same way you would call upon a python library`

In a second file named test.py, under the same directory as my_module.py:
```
import my_module

course = ['History', 'Math', 'Physics', 'CompSci']

index = my_module.find_index(courses, 'Math')
print(index)
```
* This will call upon the function of the first file in order to complete the required result
* All steps of that imported code will be followed when called upon -- so the print statements will show up too!
* Note that `import` must always be used

You can modify the code to say:
```
import my_module as mm

course = ['History', 'Math', 'Physics', 'CompSci']

index = mm.find_index(courses, 'Math')
print(index)
```
* `import __ as __` can be used to do shorthand for importing


You can modify the code to say:
```
from my_module import find_index, test

course = ['History', 'Math', 'Physics', 'CompSci']

index = find_index(courses, 'Math')
print(index)
print(test)
```
* You can import individual functions from a given Python file -- but the other functions and print statements will not appear unless called upon using a comma. 
* `from my_module import *` will import everything, but it's difficult to see what exactly was imported and therefore is bad for troubleshooting. 

### Types of Modules from Python Library
* sys
  - print(sys.path) can be used to show the file path you're currently in

Random Library Example:
```
import random
course = ['History', 'Math', 'Physics', 'CompSci']
random_course = random.choice(courses)
print(random_course
```

Math Library Example:
```
import math
course = ['History', 'Math', 'Physics', 'CompSci']
rads = math.radians(90)
print(rads)
print(math.sin(rads))
```

Datatime & Calendar Library Example:
```
import datetime
import calendar

today = datetime.date.today()
print(today)

print(calendar.isleap(2017))
```

OS Library Example:
```
import os
print(os.getcwd())
```

## Functions Review
[YouTube Video: Functions Review](https://www.youtube.com/watch?v=WB4hJJkfhLU)
* Functions are like mini-programs inside your program
* The main point of functions is to get rid of duplicate code
* The `def` statement defines a function
* The input to functions are arguments. The output is the return value. 
* The parameters are the variables in between the function's parentheses in the def statement
* The return value is specified using the return statement
* Every function has a return value. If your function doesn't have a return statement, the default return value is None (for example, print()) 
  * Behind the scenes, Python adds return None to the end of any function definition with no return statement. This is similar to how a while or for loop implicitly ends with a continue statement. Also, if you use a return statement without a value (that is, just the return keyword by itself), then None is returned
* Keyword arguments are usually for optional arguments. 
  * The print function has keyword arguments `end` and `sep`

### The end keyword
```
print('Hello', end='')
print('World')

# output = HelloWorld
``` 

### The sep keyword
```
>>> print('cats', 'dogs', 'mice')
cats dogs mice
```
vs. 
```
>>>print('cats', 'dogs', 'mice', sep=',')
cats,dogs,mice
```

You can add keyword arguments to the functions you write as well, but first you’ll have to learn about the list and dictionary data types in the next two chapters. For now, just know that some functions have optional keyword arguments that can be specified when the function is called.

[YouTube Video: Global vs. Local Scope Review](https://www.youtube.com/watch?v=M-CoVBK_bLE)

Rules of Functions: 
1. Code in the global scope cannot use any local variables
2. Code in a local scope can access a global variable
3. Code in one function's local scope cannot use variables in another local scope
4. You can use the same name for variables if they are in different scopes

```
def spam():
    eggs = 'Hello'
    print(eggs)
eggs = 42
spam()
print(eggs)
```
* The two eggs hold different values and therefore will return different values
* If def spam() did not have a local eggs variable, then the print statement would call upon the global eggs variable. 

### The global statement
```
def spam():
    global eggs
    eggs = 'Hello'
    print(eggs)
eggs = 42
spam()
print(eggs)
```
* You can add a global statement to make eggs local in a function now global 

```
def spam():
➊  global eggs
    eggs = 'spam' # this is the global

  def bacon():
➋  eggs = 'bacon' # this is a local
  def ham():
➌  print(eggs) # this is the global

  eggs = 42 # this is the global
  spam()
  print(eggs)
```
* In the spam() function, eggs is the global eggs variable, because there’s a global statement for eggs at the beginning of the function ➊. In bacon(), eggs is a local variable, because there’s an assignment statement for it in that function ➋. In ham() ➌, eggs is the global variable, because there is no assignment statement or global statement for it in that function. If you run sameName3.py, the output will look like this: `spam`
  * Overall Rule: `If you ever want to modify the value stored in a global variable from in a function, you must use a global statement on that variable.`


## Code Snippets from Feedback

```
# 1
hello = "Hello World"
print(hello.upper())

# 2
greeting = 'Hello'
name = 'Tom'
print(f"{greeting}, {name}. What's happening?")

# 3
print('happy', 'go', 'lucky', sep='/')
```