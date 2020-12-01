The challenge for Day 1 Part 1 is to find 2 numbers that sum up to 2020 from a list. Once found, their product (the 2 numbers multiplied together) is the solution. The input for this challenge was a list of 200 numbers.

Straight away, I was pretty sure that the solution to this would require the input to be sorted, so I added that as the transform step in my solution. We can also rule out any numbers greater than or equal to the target immediately, so I added a `filter()` to remove them.

My first thought was to run a loop which checked each number against each other. Some pseudo code:

```
forEach i in input:
	forEach j in input:
		if i != j and i + j == 2020
			return i, j
```

This would produce an answer and would be relatively easy to code. However, it is not efficient, possibly requiring many passes through the whole input array. It would also check each number twice, first as a + b then again as b + a.  I'm not great with Big O notation, but I think this solution would be O(n^2).

In search of a more efficient answer, I tried writing out a short string of random numbers:
1, 6, 8, 10, 14, 15, 20, 27

Using this smaller list I tried to find the 2 numbers that would add up to 30, in this case 10 + 20.

Since the array is sorted and contains no numbers above the target, we can be certain that checking the first half of the array against the other will give us the answer. Once we reach the halfway point we are duplicating our calculations again. The 2 numbers we want will not necessarily be directly opposite each other though - in the list above 10 is the 4th item from the start and 20 is 2nd from the end. This means we cannot simply split the array in half, reverse the 2nd half and sum them; we have to check more granularly.

Trying this with a few other targets and a pen and paper to keep track of each iteration, led me to this algorithm:
1. Let i = 0, j = input length - 1
1. Get the numbers at indexes i and j and add them together
1. If the result is less than the target, add 1 to i and repeat from step 2
1. If the result is greater than the target, subtract 1 from j and repeat from step 2
1. Stop when the result is equal to the target

Explained, this algorithm starts with the lowest and highest numbers in the list. It then whittles them down sequentially by moving the sum closer to, or further away from, the target by adjusting the indexes it is checking. Moving i up 1 index will always result in a larger sum, and similarly, moving j down 1 index will always result in a lower sum. By repeating this process, we effectively oscillate either side of the target until the solution is reached. We never need to backtrack and check a number previously considered because that will always give a result that is further away from the target.

The maximum number of times this will need to run is equal to the number of items in the array, therefore it is O(n) (I think!)

If I had to guess this algorithm probably already has a name somewhere, but it was interesting to discover and code it myself.

[View my solution](https://github.com/IAmAdamTaylor/AdventOfCode2020/blob/main/solutions/day1-part1.js)