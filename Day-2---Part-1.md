Day 2 is here and it seems like the North Pole Toboggan Rental Shop shopkeeper would be on the naughty list for storing passwords in plain text. [Never ever store your passwords in plain text!](https://www.passcamp.com/blog/dangers-of-storing-and-sharing-passwords-in-plaintext/) (FYI, I'd have liked to link to OWASP here if their pages weren't overly technical and full of jargon.)

For this challenge, we have a list of passwords and the conditions that were in effect when those passwords were set. Some passwords wouldn't be allowed based on their conditions - the answer to part 1 is how many passwords are valid.

The password list looks like this:
```
1-3 a: abcde
1-3 b: cdefg
2-9 c: ccccccccc
```

where the first part (1-3) indicates the minimum and maximum times the second part (a) should appear in the password, which is the final part of the string. Therefore the first line above is valid because 'abcde' does contain between 1 and 3 'a's, however the second line isn't because 'cdefg' does not contain any 'b's when it needs at least 1.

This looks like a perfect job for RegEx.

For those who aren't familiar with them, [regular expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions) (RegEx for short) allow us to check if a string matches a given pattern. We can also use capturing groups to pull out, and store, specific parts of a string. Regexes always start and end with a delimiter character, usually a forward slash, although this isn't necessary. Sometimes it can be beneficial to use a different delimiter, such as a hash (#) or a tilde (~) to avoid having to escape the character when it appears in the pattern - when writing a pattern that matches a URL for example, it can be annoying to escape each forward slash (\\/).

Most programming languages provide functions for using RegEx as standard. In JavaScript, when writing a regex literal, you don't use quotation marks, like you would for a string. You can also use [a constructor function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp) `new RegExp()` which can be useful when creating a dynamic pattern.

```js
// match any 3 letter word, lowercase only
// [a-z], character set, matches any lowercase character in the English alphabet
// {1,3}, quantifier, match between 1 and 3 of the preceding token
let pattern = /[a-z]{1,3}/;

// the same pattern as above, defined with the RegExp constructor
let pattern2 = new RegExp('[a-z]{1,3}');

// wrapping part of the pattern in rounded brackets gives us 
// a way to access it's contents later on
let capturingPattern = /The quick brown ([a-z]{1,3}) jumps over the lazy ([a-z]{1,3})/;
let matches = 'The quick brown fox jumps over the lazy dog'.match(capturingPattern);

// matches[0] will be the whole string, capturing groups start from index 1
console.log( matches[1] ); // fox
console.log( matches[2] ); // dog
```

A useful tool, and one that I'll be using while coding this solution, is [regexr.com](https://regexr.com/). You can enter a pattern at the top and text you want to match below and the site will show you the matches in real time as it finds them. It also has a cheatsheet of expressions, an explanation/breakdown of what the current regex is doing step by step and a handy hover state that will explain a single part of a regex by hovering over it in the top bar.

With this understanding, we can use a pattern to match and capture the parts of the password string we're interested in.  
[View it on regexr.com](https://regexr.com/5hfa1)

```
^(\d+)-(\d+)\s([a-z]{1}):\s([a-z]+)$

// Explained (capturing groups have been removed for brevity)

^ 		// start of the string
\d+ 		// 1 or more digits (minimum num of characters),
- 		// a dash,
\d+		// 1 or more digits (maximum num of characters),
\s 		// a space
[a-z]{1}        // a single lowercase letter
: 		// a colon
\s 		// a space
[a-z]+ 		// 1 or more lowercase letters
$ 		// end of the string
                // when ^ and $ are used together, this effectively means 'match the whole string'
```

This pattern can be used to transform the input array into usable `entry` objects with this structure:
```js
{
	min: 1,
	max: 3,
	char: 'a',
	password: 'abcde'
}
```

Then with the transformed input, we can write a function that takes that data structure and returns if it is valid or not. This validity function will also use a RegEx, in this case a dynamically created RegEx. I'm also using a [template literal](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals) to make constructing the string easier.

Initially I wrote my validity function using RegEx as well, in this case a dynamically created RegEx. I also used a [template literal](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals) to make constructing the string easier.

```js
let pattern = new RegExp(`${entry.char}{${entry.min},${entry.max}}`);
//  pattern = /a{1,3}/;
```

However, this function has a flaw which I didn't consider. It only returns true if the `entry.char` letters are all grouped together. testing our above example against `abcdeaa` should return true - there are between 1 and 3 'a's in the string but this pattern will not match that.

Because of this, I needed to go a different route and get the count of how many times the character appears in the password string, regardless of position. I went with a tried and true method - remove all instances of the character from the string and then compare the length of the new string with the original one. The difference is the number of times that characters appears in the original string. Finally, we can check if that number is between our min and max values.

We can now use that function with a `filter()` call to remove any non-valid passwords and then output `.length` on the resulting array to get our answer.

[View my solution](https://github.com/IAmAdamTaylor/AdventOfCode2020/blob/main/solutions/day2-part1.js)
