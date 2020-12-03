Day 1 Part 2's challenge is very similar to Part 1, but instead of finding the 2 numbers that add up to 2020, we now need to find the **3 numbers** that add up to 2020 and then multiply them all together.

I tried adapting my [previous solution](https://github.com/IAmAdamTaylor/AdventOfCode2020/wiki/Day-1---Part-1) using indexes to work with this problem but I found it quite hard to do.

I considered starting over and brute forcing this solution using nested loops so that I could submit an answer, but for a 200 item list that would mean a maximum of 8 million checks!

There had to be a better way.

Then I tried adding an extra index to my algorithm. At first, I placed it in the middle of the list (index 100) but couldn't figure out any concrete patterns for whether it should move up or down. Reasoning about the previous solution was much easier - incrementing the lower index increases the sum and decrementing the higher index lowers the sum.

So what if I placed the 2 indexes next to each other? I chose to place them at the start of the array, but I think placing them at the end would equally have worked. Now whenever I want to increase the sum, I can move either one of the lower indexes. To ensure all possible combinations are checked I only incremented the index closest to the center (j) when both lower indexes are adjacent to each other (j - i == 1).

The algorithm then becomes:
1. Let i = 0, j = 1, k = input length - 1
1. Get the numbers at indexes i, j and k and add them together
1. If the result equals the target, then stop
1. If the result is less than the target, do one of the following,
    1. If i and j are adjacent indexes (j - i equals 1), increment j
    1. If i and j are **not** adjacent indexes (j - i is not equal to 1), increment i
1. If the result is greater than the target, decrement k
1. Go to step 2

This should run for a maximum of twice the length of the list which is again O(n) - it scales proportionally as the amount of items increases.

[View my solution](https://github.com/IAmAdamTaylor/AdventOfCode2020/blob/main/solutions/day1-part2.js)

Looking forward to day 2!