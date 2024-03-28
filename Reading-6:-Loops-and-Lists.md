# Feedback Readings for Week 6: Iterative Control Structures Notes

Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note taking and academic purposes only.

## Flow Control - Loops

### While Loop Statements

* [While Loops YouTube Video]( https://www.youtube.com/watch?v=885qKiiKisI)
* `while` loops make a block of code execute over and over again as long as the `while` statement condition is True

```
spam = 0
if spam < 5:
    print('Hello, world.')
    spam = spam + 1
```
> This will print "Hello, world." five times. Once the spam value is five, the condition is no longer met, and therefore the `while` loop ends. 
  - Similar to print, except the while will loop back to the original condition statement and re-evaluate it. 
  - In the `while` loop, the condition is always checked at the start of each iteration (that is, each time the loop is executed). If the condition is True, then the clause is executed, and afterward, the condition is checked again. The first time the condition is found to be False, the `while` clause is skipped.

```
name = ''                           # (1)
while name != 'your name':          # (2)
    print('Please type your name.')
    name = input()                  # (3)
print('Thank you!')                 # (4)
```
```
Please type your name.
 savannah
Please type your name.
 savannah
Please type your name.
 your name
Thank you
```
> You can use while loops for data validation

### break Statements
* There is a shortcut to getting the program execution to break out of a while loop’s clause early. If the execution reaches a break statement, it immediately exits the while loop’s clause. In code, a break statement simply contains the break keyword.

```
while True:                         # (1)
    print('Please type your name.')
    name = input()                  # (2)
    if name == 'your name':         # (3)
        break                       # (4)
print('Thank you!')                 # (5)
```
> The statement will never reach false

> Breaks are considered bad styling 

> Can only be used in while or for loops

### For Loops and the range() Function
* [For Loops and Range() Function Youtube Video](https://www.youtube.com/watch?v=HFQGxh1jY3g)
* `for statements`: 
  - The `while` loop keeps looping while its condition is True (which is the reason for its name), but what if you want to execute a block of code only a certain number of times? You can do this with a for-loop statement and the range() function.

```
print('My name is')
for i in range(5):
    print('Jimmy Five Times (' + str(i) + ')')
```
```
My name is
Jimmy Five Times (0)
Jimmy Five Times (1)
Jimmy Five Times (2)
Jimmy Five Times (3)
Jimmy Five Times (4)
```

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/3a61443d-8439-4b75-9ac3-0d84b5ee1e45)

* You can write a while loop to have the same function as a for loop, though it's not very concise: 

```
print('My name is')
i = 0
while i < 5:
    print('Jimmy Five Times (' + str(i) + ')')
    i = i + 1
```

### The Starting, Stopping, and Stepping Arguments to range()

Start and Stopping Arguments: 

```
for i in range(12, 16):
    print(i)
```
> Commas will let you use multiple arguments any follow a unique sequence. This will print 12-15. 
> The first argument will be where the for loop’s variable starts, and the second argument will be up to, but not including, the number to stop at.


Stepping Arguments: 

```
for i in range(0, 10, 2):
    print(i)
```
> The range() function can also be called with three arguments. The first two arguments will be the start and stop values, and the third will be the step argument. The step is the amount that the variable is increased by after each iteration.
> This will print 0 2 4 6 8 --> counts from zero to eight by intervals of two

```
for i in range(5, -1, -1):
    print(i)
```
> Negative stepping allows counting downwards
> Prints five down to zero 

## Working with Lists

```
catNames = []
while True:
    print('Enter the name of cat ' + str(len(catNames) + 1) +
      ' (Or enter nothing to stop.):')
    name = input()
    if name == '':
        break
    catNames = catNames + [name] # list concatenation
print('The cat names are:')
for name in catNames:
    print('  ' + name)
```
> When this program runs, the output will look like something below: 
```
Enter the name of cat 1 (Or enter nothing to stop.):
Zophie
Enter the name of cat 2 (Or enter nothing to stop.):
Pooka
Enter the name of cat 3 (Or enter nothing to stop.):
Simon
Enter the name of cat 4 (Or enter nothing to stop.):
Lady Macbeth
Enter the name of cat 5 (Or enter nothing to stop.):
Fat-tail
Enter the name of cat 6 (Or enter nothing to stop.):
Miss Cleo
Enter the name of cat 7 (Or enter nothing to stop.):

The cat names are:
  Zophie
  Pooka
  Simon
  Lady Macbeth
  Fat-tail
  Miss Cleo
```
> The benefit of using a list is that your data is now in a structure, so your program is much more flexible in processing the data than it would be with several repetitive variables.


### Using for Loops with Lists

[For Loops with Lists YouTube Video](https://www.youtube.com/watch?v=umTnflPbYww)

The two programs below will have the same output of prints integers 0-3: 
```
for i in [0, 1, 2, 3]:
    print(i

---

for i in range(4):
    print(i)
```

A common Python technique is to use range(len(someList)) with a for loop to iterate over the indexes of a list. For example, consider the following in the interactive shell:
```
Interactive Python Console
>>> supplies = ['pens', 'staplers', 'flame-throwers', 'binders']
>>> for i in range(len(supplies)):
...   print('Index ' + str(i) + ' in supplies is: ' + supplies[i])
...   
Index 0 in supplies is: pens
Index 1 in supplies is: staplers
Index 2 in supplies is: flame-throwers
Index 3 in supplies is: binders
>>> 
```

### The in and not in Operators

You can determine whether a value is or isn’t in a list with the `in` and `not in` operators. Like other operators, `in` and `not in` are used in expressions and connect two values: a value to look for in a list and the list where it may be found. These expressions will evaluate to a Boolean value.
```
myPets = ['Zophie', 'Pooka', 'Fat-tail']
print('Enter a pet name:')
name = input()
if name not in myPets:
    print('I do not have a pet named ' + name)
else:
    print(name + ' is my pet.')
```

### The Multiple Assignment Trick

The multiple assignment trick is a shortcut that lets you assign multiple variables with the values in a list in one line of code:
```
>>> cat = ['fat', 'orange', 'loud']
>>> size = cat[0]
>>> color = cat[1]
>>> disposition = cat[2]
```
> Instead of typing this, you could write this:  
```
>>> cat = ['fat', 'orange', 'loud']
>>> size, color, disposition = cat
```

The multiple assignment trick can also be used to swap the values in two variables:
```
>>> a, b = 'Alice', 'Bob'
>>> a, b = b, a
>>> print(a)
'Bob'
>>> print(b)
'Alice
```

### Augmented Assignment Operators

```
>>> spam = 42
>>> spam = spam + 1
>>> spam
43
```
> Instead of writing this, you can use an augmented operator such as += to do the same thing:
```
>>> spam = 42
>>> spam += 1
>>> spam
43
```

Below is a table of the Augmented Assignment Operators vs. Statements: 
| Augmented Assignment Statement | Equivalent Assignment Statement | 
| ------------------------------ | ------------------------------- | 
| spam += 1 | spam = spam + 1 | 
| spam -= 1 | spam = spam - 1 |
| spam *= 1 | spam = spam * 1 | 
| spam /= 1 | spam = spam / 1 | 
| spam %= 1 | spam = spam % 1 | 
> Can be used for string and list concatenation 

## Importing Modules

[Built in Functions+Standard Library vs. Modules YouTube Video](https://www.youtube.com/watch?v=xJLj6fWfw6k)

Built-in Functions vs. Modules
* Built-in Functions: the basic set of functions that all Python programs include, like print(), input(), and len() functions. 
* Standard Library: the set of modules that Python comes installed with. Each module has functions that are associated with it and use a period notation (the random function would be random.___).
  - Before using module functions, you have to use the `import` statement. 
  - Common modules include `random` and `math`

Here's an example of the `random` module:
```
import random
for i in range(5):
    print(random.randint(1, 10))
```
> The random.randint() function call evaluates to a random integer value between the two integers that you pass it. Since randint() is in the random module, you must first type random. in front of the function name to tell Python to look for this function inside the random module.

## (Optional) List Comprehensions 
* Skipping for now on the advice of the professor since this is my first time learning Python. 
* Video for this section: https://www.youtube.com/watch?v=1HlyKKiGg-4