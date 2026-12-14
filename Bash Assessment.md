## Bash Directory List

### Exercise

In the Bash script, write a simple set of commands to create directories from the provided array. If the directory already exists, print `Directory {directoryName} already exists`

If the directory doesn't exist, create it and print `Directory {directoryName} created`

There should be no commas in the strings printed and each output should be on its own line.

### Thinking behind the exercise

The core idea is straightforward: iterate through the predefined array of directory names, sanitize each entry so no stray punctuation remains, check whether the folder already exists, and create it if needed while printing the exact expected message.

1. **Define the directory list (`dirsToCreate`)**: Start with the provided array containing the target directory names (including duplicates like `'Dir4'` to test the already-exists condition).
2. **Loop through every element (`for item in "${dirsToCreate[@]}"`)**: Iterate over each item in the array one by one.
3. **Clean the string (`dir="${item//[,']/}"`)**: Strip any commas (`,`) or single quotes (`'`) from each array element so only the clean directory name remains, matching the requirement that there should be no commas in the printed output.
4. **Check if the directory already exists (`if [ -d "$dir" ]`)**: Use Bash's `-d` file test operator to check whether a directory with that name already exists in the current working directory.
   - **If it exists**: Print `Directory $dir already exists`.
   - **If it does not exist**: Create the directory using `mkdir -p "$dir"` and print `Directory $dir created`.

### My Answer

```bash
#!/bin/bash

dirsToCreate=('Dir1', 'Dir2', 'Dir3', 'Dir4', 'Dir4')

for item in "${dirsToCreate[@]}";do
dir="${item//[,']/}"
if [ -d "$dir" ]; then
  echo "Directory $dir already exists"
else
  mkdir -p "$dir"
  echo "Directory $dir created"
fi
done
```

Voilà ! 

![deku](https://static0.cbrimages.com/wordpress/wp-content/uploads/2019/11/Anime-Funny-Deku.jpg?w=1600&h=900&fit=crop)
