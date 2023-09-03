# Assignment Week 1: Maze Solving

*** 
# Readings and Video Notes

## Why Learn Programming and Python? 

* Emphasis on readability and good design.
* Efficiency, can improve daily and repetitive tasks.
* Popular for data analytics, scripting, digital forensics, and web server backends. 
* Emporowing, helping people, tactile. 
* Teaches you _how_ to think. 

## Algorithms

An **_algorithm_** is a "finite set of instructions that specify a sequence of operations to be carried out in order to solve a specific problem or class of problems" (Canvas). 
> "A program in the concrete expression of an algorithm in a particular programming language" (Canvas). In other words, all programs are algorithms, but not all algorithms are programs.  

Algorithms are judged on two criteria: `Correctness & Efficiency`. Efficiency is judged through _**Asymptotic Analysis**_. 

## Maze Algorithms

A maze can be solved using various types of algorithms. 

1. **The Random Approach**: Random directions, and turn when at dead ends. Simple to implement, but is very inefficient. 
2. **Follow the Right Wall**: Go straight, and at turns always take the rightmost option. Turn 180 degrees at dead ends. This is fast, however not always correct. 
3. **Tremaux's Algorithm**: As you walk down the maze, draw a line on the path. At a dead end, turn around and walk back the way you came. At a junction you've not seen before, take any new path. At junction you have been to before: if you are on a new path, turn back the way you came; f you are on a path you've marked before, take a new path if you can. Never go down a path already marked with two lines. When your path reaches a junction, you choose an exit.

## Strategies for Problem Solving - Reading Notes


