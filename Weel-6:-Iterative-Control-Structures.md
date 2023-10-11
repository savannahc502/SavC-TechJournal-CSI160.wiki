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

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/024c97b4-6091-40c4-82c4-37ba96408daf)
> The statement will never reach false

> Breaks are considered bad styling 

> Can only be used in while or for loops

### For Loops and the range() Function
* [For Loops and Range() Function Youtube Video](https://www.youtube.com/watch?v=HFQGxh1jY3g)
* `for statements`: 
  - The `while` loop keeps looping while its condition is True (which is the reason for its name), but what if you want to execute a block of code only a certain number of times? You can do this with a for-loop statement and the range() function.

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/e88afbf7-ca06-4ec7-bc1c-e4e83bde9a86) > ![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/686f56f1-b439-4133-b098-fc32a0521f57)

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/3a61443d-8439-4b75-9ac3-0d84b5ee1e45)

* You can write a while loop to have the same function as a for loop, though it's not very concise: 

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/3cf74a58-6784-4a6e-8143-58eeb9d90811)

### The Starting, Stopping, and Stepping Arguments to range()

Start and Stopping Arguments: 

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/106ccdc2-a0c7-4628-b7d4-c6663e2114c4)
> Commas will let you use multiple arguments any follow a unique sequence. This will print 12-15. 
> The first argument will be where the for loop’s variable starts, and the second argument will be up to, but not including, the number to stop at.


Stepping Arguments: 

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/195ae7a4-fab3-470e-a344-d0d75cb4ac0f)
> The range() function can also be called with three arguments. The first two arguments will be the start and stop values, and the third will be the step argument. The step is the amount that the variable is increased by after each iteration.
> This will print 0 2 4 6 8 --> counts from zero to eight by intervals of two

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/66d81ed1-1440-4ee4-a52c-988965461a80)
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

## Importing Modules


## (Optional) List Comprehensions 
* Skipping for now on the advice of the professor since this is my first time learning Python. 
* Video for this section: https://www.youtube.com/watch?v=1HlyKKiGg-4