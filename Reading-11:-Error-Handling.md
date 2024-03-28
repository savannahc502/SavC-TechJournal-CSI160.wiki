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

```
def hello_func(greeting, name='You'):
   return '{}, {} Function.'.format)(greeting, name)

print(hello_func('Hi'))
print(hello_func('Hi', name='Corey'))
```

```
def student_info(*args, **kwargs):
   print(args)
   print(kwargs)

student_info('Math', 'Art', name='John', age=22)
```

```
def student_info(*args, **kwargs):
   print(args)
   print(kwargs)

courses = ['Math, 'Art']
info = {'name': 'John', 'age': 22}

student_info(*courses, **info)
```


***

# File Input/Output (I/O)

Video Link for File I/O: https://youtu.be/Uh2ebFW8OYM

Chapter 14 from Introducing Python 2nd Edition: Files and Dictionaries 
* Everything listed below is copied from this!!!

```
fileobj = open( filename, mode )
```

Here’s a brief explanation of the pieces of this call:
* fileobj is the file object returned by open()
* filename is the string name of the file
* mode is a string indicating the file’s type and what you want to do with it

The first letter of mode indicates the operation:
* r means read.
* w means write. If the file doesn’t exist, it’s created. If the file does exist, it’s overwritten.
* x means write, but only if the file does not already exist.
* a means append (write after the end) if the file exists.

The second letter of mode is the file’s type:
* t (or nothing) means text.
* b means binary.

After opening the file, you call functions to read or write data. Last, you need to close the file to ensure that any writes complete, and that memory is freed. Later, you’ll see how to use with to automate this for you.

This program opens a file called oops.txt and closes it without writing anything. This would create an empty file:

```
>>> fout = open('oops.txt', 'wt')
>>> fout.close()
```

Champlain College Library Book Link: https://learning-oreilly-com.cobalt.champlain.edu/library/view/introducing-python-2nd/9781492051374/ch14.html#file_seek