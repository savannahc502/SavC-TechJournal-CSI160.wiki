# Debugging
1. Start Small -- Focus on small successes first 
2. Keep it working -- adding small bits at a time is easier to maintain and debug throughout the process
   - TL:DR -- Get Something Working and Keep it Working

Using PyCharm's Debugger Tool Video: https://youtu.be/sRGpvbhOhQs


***

# Error Handling: Try and Except Intro

Error Handling Video: https://youtu.be/NIWwJbo-9_8

```
try: 
  f = open('test_file.txt)
  var = bad_var
except FileNotFoundError:
  print 'Sorry. This file does not exist.')
except Exception:
  print('Sorry. Something went wrong.')
```
* `try/except` is a method of handling tracebacks gracefully with custom strings. 
  - Should be as specific as possible!

You can also print out the error message as well, and you should run `else/finally`:
```
try:
  f = open('test_file.txt') 
except FileNotFoundError as e:  # Prints error of incorrect file
  print(e)
except Exception as e:  # Prints all other errors
  print(e)
else:  # ONLY if no errors, will print the contents of the file 
  print(f.read())
  f.close()
finally:  # prints no matter what
  print("Executing Finally...")
```

You can also call upon exceptions/excepts in nested if statements:
```
try: 
  f = open('currupt_file.txt')
  if f.name == 'currupt_file.txt':
     raise Exception
except Exception as e:
  print('Error!')
else:
  print(f.read())
  f.close()
finally:
  print("Executing Finally...")
```

***

# More Advanced Knowledge of Exception Handling 
Video: https://www.youtube.com/watch?v=b0PAVVchc7c

***

# Error Handling from Python Docs
Link: https://docs.python.org/3/tutorial/errors.html
* Read 8.1-8.4

_**Syntax Errors:**_
```
while True print('Hello world')
  File "<stdin>", line 1
    while True print('Hello world')
                   ^
SyntaxError: invalid syntax
```
* Can only be fixed by correcting the syntax issue 

_**Exceptions:**_
"Even if a statement or expression is syntactically correct, it may cause an error when an attempt is made to execute it. Errors detected during execution are called exceptions and are not unconditionally fatal: you will soon learn how to handle them in Python programs. Most exceptions are not handled by programs, however, and result in error messages as shown here:"
```
10 * (1/0)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ZeroDivisionError: division by zero

4 + spam*3
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'spam' is not defined

'2' + 2
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: can only concatenate str (not "int") to str
```

_**Handling Exceptions:**_
```
while True:
    try:
        x = int(input("Please enter a number: "))
        break
    except ValueError:
        print("Oops!  That was no valid number.  Try again...")
```
* A [try](https://docs.python.org/3/reference/compound_stmts.html#try) statement may have more than one except clause, to specify handlers for different exceptions.

_**Raising Exceptions**_

```
raise NameError('HiThere')
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: HiThere
```
* "The [raise](https://docs.python.org/3/reference/simple_stmts.html#raise) statement allows the programmer to force a specified exception to occur."

***

# Functions (Advanced) Video
Video Link: https://youtu.be/9Os0o3wzS_I

