# Assignment Week 1: Maze Solving

Summary of Lab: This introduction lab uses the website https://blockly.games/maze to guide us through basic "block coding" in order to create a Java Script program to get out of increasingly more difficult mazes. 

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

1. **_The Random Approach_**: Random directions, and turn when at dead ends. Simple to implement, but is very inefficient. 
2. **_Follow the Right Wall_**: Go straight, and at turns always take the rightmost option. Turn 180 degrees at dead ends. This is fast, however not always correct. 
3. **_Tremaux's Algorithm_**: As you walk down the maze, draw a line on the path. At a dead end, turn around and walk back the way you came. At a junction you've not seen before, take any new path. At junction you have been to before: if you are on a new path, turn back the way you came; f you are on a path you've marked before, take a new path if you can. Never go down a path already marked with two lines. When your path reaches a junction, you choose an exit.

## Strategies for Problem Solving - Reading Notes

Quotes and Notes from `Think Like a Programmer: An Introduction to Creative Problem Solving`

* For programmers, problem-solving is "writing an original program that performs a particular set of tasks and meets all stated constraints." 
* Problems include constraints, and the solutions have to take those constraints into consideration. However, sometimes constraints are presented in such a way that they obscure the solutions we could be using. Take the problem below into consideration: 

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/59feba4c-986c-44a1-a7a2-58811977daa2)

* If the option of being able to take an item back to the other side of the river again had been made explicit, the problem would be much easier to solve. 
* Re-stating our options in neutral terms can help clarify and reveal the true possibilities and constraints of the problem. 
* Even sliding tiles and sudoku puzzles can be solved using a series of particular steps and strategies. It's all about `patterns` and `analogies`. Looking for the most difficult constraint first can help when beginning to solve a problem. 

Overall, When Problem Solving: 
* _**Always Have a Plan**_: While it may require alteration, knowing where you intend to go will help you keep progress and lessen frustration. 
* **_Restate the Problem_**: Changing your perspective can enlighten new possibilities, especially when simplifying the constraints. 
* _**Divide the Problem**_: Make small steps and phases that make a bigger problem seem like various smaller, more manageable ones. 
* **_Start with What You Know_**: What are your givens vs. assumptions? 
* _**Reduce the Problem**_: Add or remove constraints to come up with a problem that you can solve. This similar problem may yield helpful insights. 
* _**Look for Analogies**_: Have you seen a similar problem before? Could previous solutions provide insight? 
* _**Don't Get Frustrated**_: Take a step back if needed! 