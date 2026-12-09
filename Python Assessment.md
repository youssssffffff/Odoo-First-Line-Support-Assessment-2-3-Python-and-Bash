## Array Addition 1

### Exercise 

Have the function `ArrayAddition1(arr)` take the array of numbers stored in `arr` and return the string ** true ** if any combination of numbers in the array (exluding the largest number can be added up to equal ** the largest number** in the array, otherwise return the string ** false**.
For example : if `azz` contains ```[4,6,23,10,1,3]``` the output should return ** true ** because ` 4+6+10+3=23 `. The array will not be empty, will not contain all the same elements and may contain negative numbers.

Examples :

```python
Input : [5, 7, 16, 1, 2]
Output :  false

Input : [3, 5, -1, 8, 12]
Output : true
```

Note that an included browser is available during the assessment. You don't have the right to use any AI tools or Copy/Paste code. I encountered some bugs while browsing some websites (Stackoverflow,...)

### Thinking behind the exercise

The core idea is straightforward: isolate the largest number in the array, then check whether any subset of the remaining numbers adds up to that value (without reusing any element twice).

1. **Identify the target (`BiggestNumber`)**: Find the maximum number in the array. This is the `patate` we want to reach.
2. **Isolate the remaining numbers (`SmallestNumbers`)**: Copy the array and remove a single occurrence of the largest number so it cannot be added to itself.
3. **Generate all possible subset sums (`patate`)**: Start with `[[]]` (empty array). For each number `a` in `SmallestNumbers`, we have two choices:

   * Keep all existing subsets b already in patate.
   * Create new subsets by appending a to each existing subset (`b + [a]`).

   Concrete example with `[4, 6, 10]` and a target of `10`:
   * Start: `[[]]`
   * Process `4`: `[ [], [4] ]`
   * Process `6`: `[ [], [4], [6], [4, 6] ]`
   * Match: 4 and 6 has a sum of 10, matching `BiggestNumber` and returning `true`.

4. Skip the empty subset (`patate[1:]`): Start checking sums from `patate[1:]` instead of [] so an empty combination (`sum([]) == 0`) never counts as a valid sum when BiggestNumber is 0.

5. Final result: If sum(b) == BiggestNumber for any subset b, return "true"; otherwise, return "false".

### My Answer

```python
def ArrayAdditionI(arr):
    BiggestNumber = max(arr)
    SmallestNumbers = arr.copy()
    SmallestNumbers.remove(BiggestNumber)

    patate = [[]]
    for a in SmallestNumbers:
        patate += [b+[a] for b in patate]

    for b in patate:
        if sum(b) == BiggestNumber:
            return "true"

    return "false"
```

Easy! Ain't it? 

![Patrick The Star Genius](https://i.pinimg.com/736x/81/aa/67/81aa67e90b00f227751ebc5121b8604f.jpg)


