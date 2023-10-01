# Feedback Readings for Week 5: Lists Notes

## Lists

`Lists` and `tuples` contain multiple values
  - A list is a value that contains multiple values in an ordered sequence. 
    - Example: `['cat', 'bat', 'rat', 'elephant']` > notice the comma-delimitation
    - The values inside the list are called `items`
    - `Lists start at index 0`

spam = ['cat', 'bat', 'rat', 'elephant'] 
* List stored in a variable named spam. 
* The Python code spam[0] would evaluate to 'cat', and spam[1] would evaluate to 'bat', and so on.
  - The integer inside the square brackets is called an `index`
    - Indexes can only be integers 

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/082b00a7-9546-49e6-8d65-f4d9bf358fdf)

### Negative Indexes: 
* The integer value-1 refers to the last index in a list, the value -2 refers to the second-to-last index in a list, and so on.
* For our example `spam = ['cat', 'bat', 'rat', 'elephant']`, spam[-1] would print 'elephant'. 

### Sublists with Slices: 
* `Slices allow you to print a range from a list`
  - spam[2] is a list with an index (one integer).
  - `spam[1:4]` is a list with a slice (two integers).

### Length Function: 
* `len()` prints the number of values in the given list
* len(spam) for the example above would print 4. 

### Changing Values in a List with Indexes: 
* You can reassign variable values in a list with index values
  - `spam[1] = 'aardvark'` means “Assign the value at index 1 in the list spam to the string 'aardvark'.”

### List Concatenation and List Replication:
* The `+` operator can combine two lists to create a new list value in the same way it combines two strings into a new string value. The `*` operator can also be used with a list and an integer value to replicate the list. 

### Removing Values from Lists with del Statements
* `del` will delete values at an index in a list and all other values will be moved up on index. 
  - Example: `del spam[2]`

## Methods

"A method is the same thing as a function, except it is “called on” a value. For example, if a list value were stored in spam, you would call the index() list method (which I’ll explain next) on that list like so: spam.index('hello'). The method part comes after the value, separated by a period."
- https://www.youtube.com/watch?v=Z9IxxW7428A

Methods are specific to a given data type, so append() and insert() only work on lists (not integers, floats, etc). 

### index() Method
* When called on a variable, the `index() method` can find the index of a specified value. 
  - spam = ['hello', 'hi] > spam.index('hello) will return 0 

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/b9a08e4a-1610-4da8-8482-6eaac1542e07)

* When there are duplicates of the value in the list, the index of its first appearance is returned and not the other values. 

### append() and insert() Method
* `append()` and `insert()` methods are used to add new values to an already existing list. 
  - append() adds the value to the end of the list > spam.append('moose)
  - insert() can add the value to a given index > spam.insert(1, 'moose')

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/e3eeacfa-f721-4737-b0a1-8febc7001a3a)
![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/d4f71a5f-82fb-4899-bc63-3e8fcec3b78b)

### remove() Method
* removes a given value from the list > if it appears multiple times, only the first appearing value will be deleted. 

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/f325f9c8-16ca-4448-b47e-cfac62ab8c60)
* del statement is good when you know the index of the value you want to remove, and remove() method is good when you know the value you want gone. 

### sort() Method

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/4b210f5d-7af8-465d-9f45-46a680039ade)
* Lists of number values or strings can be sorted using the `sort()` method

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/f5ecea62-1885-4ea5-96d3-52e5864600a7)
* You can also sort reversly using the `__.sort(reverse=True)` method. 

Remember: 
* Cannot assign a sorted list to a variable (spam = spam.sort(). does not work)
* While you can create lists with number and string values, you cannot sort them. 
* Capital words are given precedent over lowercase (B would be sorted before a) 
  - If you need to sort the values in regular alphabetical order, pass `str.lower` for the `key` keyword argument in the `sort()` method call.

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/180eefc2-ba61-4f20-b0fe-c28822b51688)

## Example Program - Magic 8 Ball

## List-like Types: Strings and Tuples

## References and Summary

## Additional Videos:
* Strings: https://youtu.be/W8KRzm-HUcc
* Lists, Tuples, Sets: https://youtu.be/W8KRzm-HUcc

# Feedback Week 5 Questions Notes
* print(spam[3]) for spam = ['cat', 'bat', 'rat', 'elephant'] will print 'elephant'
* print (len(message)) for message = 'hello' will print 5
* pets.insert(0, 'rabbit') will put a new element at the beginning of the list pets = ['dog', 'cat', 'mouse'] 
* spam.sort() and print(spam) for spam = ['dog','cat','mouse', 'Dave', 'Mary', 'Charlie' ] will print: ['Charlie', 'Dave', 'Mary', 'cat', 'dog', 'mouse'] 