For each day of Advent of Code you are given an input string and the challenge is to use a program to generate a specific output from it. Entering that output into the website will unlock the next part of the challenge and reward you with a star. Each day is split into 2 parts - both share the same input and the second usually expands on the previous solution, asking for something similar but more complex.

Because of this I wanted to build a set of functions that I could use throughout the challenges to read in an input and start solving as quickly as possible.

This repository is set up with the following folders:
* imports: General purpose functions that can be imported and used by solutions
* inputs: The input strings given by the Advent of Code website, named 'dayX.txt'
* solutions: My coded solution to each challenge, named 'dayX-partX.js'

The first step is to create a function that can understand this structure and allow me to import a particular challenges input.txt file into the solution.js file as the contents of a variable.

From previous years, I know that the inputs are either a single line which is mappable to a string, or multiple lines which are mappable to an array. To try and keep the interface of the function as simple as possible, I'm going to return everything as an array. A single line file will create a single element array. The transformation step explained below can allow me to unwrap the array if needed.

Sometimes these inputs might need to be transformed to make solving easier - for example, a challenge where every 3 lines of the input represent a group. Transforming this input into these groups will need to be done before any solving, so for that reason my read file function should accept an optional function argument that can transform the data.

Right now, this will be the first time I've done any Node JS specific coding. Everything I've written until now has been website based JavaScript. A few Google's and some StackOverflow answers later and I've got a basic enough understanding to write my function.

I definitely want it to be added to `module.exports` so that it can be imported easily into each days solution.js using `require()`. The function will require the `fs` and `path` libraries to run. `path` is only used to create an absolute reference to the file, so I could remove it in favour of relative references, however, I've run into issues with those in the past and always prefer being as explicit as possible. Finally, I definitely want to use the synchronous read file function over the asynchronous to make sure I get the entire file at once before any further code runs. The asynchronous looks great for operations where the order of code running doesn't matter such as sending data as the response to a HTTP request in a REST API for example.

[See my boilerplate function here](https://github.com/IAmAdamTaylor/AdventOfCode2020/blob/main/imports/fileSystemFns.js)

At the moment only the one function is needed, so I've decided to require the 2 libraries inside the function. If other functions are added in the future, I'd need to move those out and to the top of the file so that they can be shared. Additional files can also be added to group similar types of functions together.