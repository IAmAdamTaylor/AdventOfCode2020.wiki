For each day of Advent of Code you are given an input string and the challenge is to use a program to generate a specific output from it. Entering that output into the website will unlock the next part of the challenge and reward you with a star. Each day is split into 2 parts - both share the same input and the second usually expands on the previous solution, asking for something similar but more complex.

Because of this I wanted to build a set of functions that I could use throughout the challenges to read in an input and start solving as quickly as possible.

This repository is set up with the following folders:
* imports: General purpose functions that can be imported and used by solutions
* inputs: The input strings given by the Advent of Code website, named 'dayX.txt'
* solutions: My coded solution to each challenge, named 'dayX-partX.js'

The first step is to create a function that can understand this structure and allow me to import a particular challenges input.txt file into the solution.js file as the contents of a variable.

From previous years, I know that the inputs are either a single line which is mappable to a string, or multiple lines which are mappable to an array. To try and keep the interface of the function as simple as possible, I'm going to return everything as an array. A single line file will create a single element array. The transformation step explained below can allow me to unwrap the array if needed.

Sometimes these inputs might need to be transformed to make solving easier - for example, a challenge where every 3 lines of the input represent a group. Transforming this input into these groups will need to be done before any solving, so for that reason my read file function should accept an optional function argument that can transform the data.

[See my boilerplate function here](https://github.com/IAmAdamTaylor/AdventOfCode2020/blob/main/imports/fileSystemFns.js)

At the moment only the one function is needed, but this file can continue to grow and expand as needed. Additional files can be added to group similar types of functions together.

