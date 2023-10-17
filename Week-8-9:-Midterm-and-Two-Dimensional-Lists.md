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
`F-Strings is a string formatting technique introduced in Python 3.6.  They are a much cleaner way of formatting your strings to print them to the screen.  Unless you need backward compatibility with a previous version of Python, you should utilize F-Strings.  They are the preferred way of formatting strings in this class.`
> F-Strings = Formatted Strings Literals are "string literals that have an f at the beginning and curly braces containing expressions that will be replaced with their values." [Reference](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwih_Y2xg_6BAxU4rokEHQYfAOgQFnoECA4QAw&url=https%3A%2F%2Frealpython.com%2Fpython-f-strings%2F&usg=AOvVaw1HVdME9Y1hJC_Fr9cbUyGT&opi=89978449)



## Importing 

## Functions