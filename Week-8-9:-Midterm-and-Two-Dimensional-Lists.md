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

### Naming Conventions for Constants
What is the difference between a constant and variable in Python?: There is no technical difference, Python doesn't see them as different. By convention we name our constants using ALL_CAPS and our variables with lower_case

Readings on Definitions of 2D Lists:
* https://www.geeksforgeeks.org/python-using-2d-arrays-lists-the-right-way/ 

# Feedback Readings Week 8/9: F-Strings, Imports, Functions In Depth

## Formatting Strings

## Importing 

## Functions