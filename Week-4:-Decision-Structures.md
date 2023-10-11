# Feedback Readings for Week 4: Decision Structures Notes

### Flow Control Part One

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/e9b8ffd4-a17a-4991-a2b2-d58afd54c484)

**Boolean Values:** 
* True 
* False

True and False are capitalized and do not require quotes. 

**Comparison Operators:** 

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/7c9046a9-af64-4f6e-835f-77db8f1ff064)

```
>>> 42 == 42
True
>>> 42 == 99
False
>>> 2 != 3
True
>>> 2 != 2
False
>>> 
```


> A string number and a regular integer when compared will be evaluated as false. 

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/66d99be4-d8fe-4da4-a90f-cb4aafa92455)

**Boolean Operators**
* and
* or
* not

Evaluate down to true/false values
Binary Operators since they take two expressions: Unlike and & or, the not operator takes one expression. 
You can nest not operators to create double negatives

**Binary Boolean Operators**

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/e6553b93-29f4-4e1c-847a-cd3a441f0603)
![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/37d3b66d-f4e6-48e2-8f21-634ac3a480e1)
![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/c7bd908f-e8df-4b0f-ac58-fbf694160b1a)

**Mixing Boolean and Comparison Operators**

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/61f92a9c-0fdd-4332-9dfa-4f423a82a604)

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/c3667b1a-122d-4c89-b29f-f73c7ca3acc0)
* "The Boolean operators have an order of operations just like the math operators do. After any math and comparison operators are evaluated, Python evaluates the not operators first, then the and operators, and then the or operators."

### Flow Control Part Two

**Elements of Flow Control**
* Start with a condition that is followed by the clause. These are found in the conditions and blocks of code. 

**Conditions**
* Another name for an expression
* Evaluate down to a true or false

**Blocks of Code**
1. Blocks begin when the indentation increases
2. Blocks can contain other blocks
3. Blocks end when the indentation decreases to zero or to a containing block's indentation. 

```
name = 'Mary'
password = 'swordfish'
if name == 'Mary':
    print('Hello Mary')
    if password == 'swordfish':
        print('Access granted.')
    else:
        print('Wrong password.')
```

**if statements**
* “If this condition is true, execute the code in the clause.”

if statements contain: 
* the if keyword
* a condition that evaluates to true or false
* a colon
* starting on the next line, an indented block that is the if clause

```
if name == 'Alice':
    print('Hi, Alice.')
```

**else statements**
* “If this condition is true, execute this code. Or else, execute that code.”

else statements contain:
* the else keyword
* no condition
* a colon
* indented else clause

```
name = 'Bob'
if name == 'Alice':
    print('Hi, Alice.')
else:
    print('Hello, stranger.')
```

**elif statements**
* stands for else if
* provides another condition that is only checked if the previous conditions were false

elif statements contain:
* elif keyword
* condition
* colon
* indented elif clause

```
name = 'Bob'
age = 5
if name == 'Alice':
    print('Hi, Alice.')
elif age < 12:
    print('You are not Alice, kiddo.')
```

```
name = 'Dracula'
age = 4000
if name == 'Alice':
    print('Hi, Alice.')
elif age < 12:
    print('You are not Alice, kiddo.')
elif age > 2000:
    print('Unlike you, Alice is not an undead, immortal vampire.')
elif age > 100:
    print('You are not Alice, grannie.')
```