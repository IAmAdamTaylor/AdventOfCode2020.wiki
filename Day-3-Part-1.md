For Day 3 we're making a tree-cherous descent 😂

We need to count the number of trees we pass as our toboggan makes it way down the hill. The hill looks like this:

```
..##.......
#...#...#..
.#....#..#.
..#.#...#.#
```

where (`.`) is an open square and (`#`) is a tree. We start at the top-left corner and the slope the toboggan moves at causes us to move 3 squares right and 1 down each time. The pattern repeats infinitely to the right, meaning that if we move off the right-hand side we effectively reappear on the left-hand side. As we move down the hill we need to count how many times we move into a box with a tree.

My first thought is that we can use [modular arithmetic](https://en.wikipedia.org/wiki/Modular_arithmetic) to handle the infinitely repeating pattern. We can keep track of our x position and wrap it back around to 0 if it's greater than the length of the pattern.

The rest appears deceptively simple making me feel like I'm missing something. One consideration, I'm going to make is to use a standard for loop instead of a forEach so that we can adjust the slope logic (3 right, 1 down), if needed, for the 2nd part.
helloo