Part 2 is a little different - we no longer want to check how many times the character appears in the password. We now need to check if it appears at exactly one of the positions specified.

For our example that we've been using, `1-3 a: abcde` this means it is valid. It has an 'a' in the 1st position and not in the 3rd position. We are warned that positions are not the same as indexes; character indexes in a string start from 0 and positions start from 1. We will need to convert between them in our solution.

Due to the base we have from [Part 1](https://github.com/IAmAdamTaylor/AdventOfCode2020/wiki/Day-2---Part-1), we only need to change our validity function. The entry data structure and transformation process can remain the exact same. Ah, the usefulness of abstractions :)

We need to get the characters at **positions** `entry.min` and `entry.max` and check if only one of them matches `entry.char`.

We could write this with a series of conditions, like the following (pseudo code):

```
( entry.min == entry.char OR entry.max == entry.char ) AND entry.min != entry.max
```

However there is a better way. This is an example of an [exclusive-or (XOR)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Bitwise_XOR) condition. If used on 2 true or false values, it will return true if they are different and false if they are the same.

This lets us simplify our condition to:

```
entry.min == entry.char ^ entry.max == entry.char
```

It will only return true when one and only one of the equality statements returns true, exactly what we want for our answer.

[View my solution](https://github.com/IAmAdamTaylor/AdventOfCode2020/blob/main/solutions/day2-part2.js)