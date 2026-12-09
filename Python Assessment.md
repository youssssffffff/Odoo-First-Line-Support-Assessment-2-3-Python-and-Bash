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

### My Answer

```python
def ArrayAdditionI(arr):
    largest = max(arr)
    others = arr.copy()
    others.remove(largest)

    sums = [0]
    for num in others:
        sums += [s + num for s in sums]

    for total in sums[1:]:
        if total == largest:
            return "true"

    return "false"
```
