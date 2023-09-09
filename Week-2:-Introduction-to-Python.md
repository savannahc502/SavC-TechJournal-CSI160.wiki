# Week 2 Lab: Conversation with a Computer

# Feedback Readings for Week 2: Data Types Notes
> These notes contain information from the canvas module for week 2. 

_**Python Introduction**_
* Efficient, basic instructions, automation and scripting.
* Name after Monty Python.
* Don't need that much math. 

_**Python Basics**_
* `Expressions` are the basic instructions in programming, such as 2+2. 
* Expressions consist of `values` (2) and `operators` (+), and they `evaluate` to a single value.

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/9c0bfb7b-283d-4b3f-8d46-f0cdbba3b9e9)

Examples of using the operators: 
* If you wanted to know what day of the week was 100 days from a Tuesday, you could do 100 % 7. Seven is how many days of the week there are. 7 goes into 100 14 times with 2 left over (that's what the remainder function finds). So, it would be a Thursday. 
* How many weeks will have passed 100 days from now? You can use 100 // 7 to get the weeks without the remainder left over.

`The order of operations applies to Python, called precedence.` 
* If you write instructions in Python incorrectly, you will get a `SyntaxError`

_**The Integer, Floating-Point, and String Data Types**_

Expressions are values combined with operators. Values are categorized by different `data types`, as seen below: 

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/dcaacbbe-8580-493d-a8c4-8338ce63118a)
* `Strings` can be created using single quotes and are often abbreviated to strs

_**String Concatenation and Replication**_

The meaning of an operator will change based on what data type of values are next to it. 
* `Concatenation` is when two strings are joined, which can be done with the + operator or with commas. 
* You cannot use a + on different data types, which is when the comma is useful. 

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/42c84eca-4620-43d1-b000-738927fb7343)
![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/9ed6888b-0116-4d61-8473-7faf2b1da101)

* A `string replication` is when you use the * operator to multiply a string value
* This will not work on two strings or with integers. 

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/4e8a10ec-d6a1-4944-9fd9-b905ae939a4a)

_**Storing Values in Variables**_

A `variable` is how you can store a single value in Python. 
* `cat = 10` would assign the integer 10 to the variable cat. 
* After assigning a value to the variable, you can use that variable in expressions. 
* Re-writing the variable with a new value later is called `overwriting`

_**Variable Names Rules:**_ 

1. It can be only one word. 
2. It can use only letters, numbers, and the underscore (_) character. 
3. It can't begin with a number. 

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/bfb96189-419a-4bee-bbcb-b00ccf2a6baf)

Integers and Floats Video: https://www.youtube.com/watch?v=khKv-8q7YmY

_**Your First Program**_ 
* To see basic functions and notes on them, go to https://github.com/savannahc502/SavC-TechJournal-CSI160/blob/main/introduction.py 

_**Understanding Variable Types:**_ 
* https://www.youtube.com/watch?v=KrToaEvDzdk

# Introducing Python Chapter 2 Notes

Lubanovic, Bill. Introducing Python Modern Computing in Simple Packages. Vol. 2, O’Reilly, 2020. 
* An `object` in Python is a data chunk that contains a `type`, a `unique ID`, a `value`, and a `reference count`. 
***
Data `Types`: The categories in which data in Python can be organized. Examples are below.

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/67bc91b3-2ead-4895-a5e0-300c4734b17f)

* `Mutability` refers to the ability to change the data value (2, 2.5, etc) 
* `Values` refer to the data being literal or a variable (2.5 vs cat). Literal values are numbers like integers and floats, whereas variable are names that are case sensitive. 
* In Python, you can assign a value to variable. This is called assignment, which is when you use the equal (=) sign. 
* Variables in Python are simply references to a data, not the data itself. 
* You can assign a value to more than one variable by writing "cat = dog = 2" 