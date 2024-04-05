# Lab 11 Report - Data Informatics Week 2


Date: 4/4/2024

## Summary

The purpose of this lab was provide further background in the Python programming language, building off of what was learned in the previous lab. In addition to putting newly earned commands, like len(), into use, we were also encouraged to use the AI assistant to help write and debug code. The main goal of the lab was to write a funtion that could count the number of lines, words, and characters in a file. This function works by opening the given file for reading only, initializing variables, using a for loop to count each type of variable, and printing the resulting values found for each variable.

## Code
Python Function to count characters, words, and lines in a file:
``` python

def PoorMansWordCount(file_name):
    
    fin = open(file_name, 'r') # open the given file name for reading only
    
    # initialize three variables to zero for holding the numbers of characters, words, and lines
    
    Nchar = 0
    Nword = 0
    Nlines = 0
    
    for line in fin:
        Nlines += 1 # Everytime we read a line, we count it
        Nchar += len(line) # increment by the length of the line you just read
        Nword += len(line.split()) # increment of the length of the list you get by splitting the line on whitespace

    print(f'Number of lines in {file_name} is {Nlines}.')     
    print(f'Number of words in {file_name} is {Nword}.')     
    print(f'Number of characters in {file_name} is {Nchar}.')     
   
    return None

```
Using the files in the data folder, test the function with the following: 
``` python
# Test your solution on the PLimerick file ...

PoorMansWordCount('Data/PLimerick')
```

``` python
# Test your solution on the President Obama's First Inaugural Speech file ...

PoorMansWordCount('Data/ObamaFirstInagural.tex')
```
Open [Anaconda Notebook](https://anaconda.cloud/share/notebooks/fdcbfab8-73d0-4620-9a33-fd16abd034f4/overview) or download lab file in depository to run code.

## Conclusion

This lab presented further the opportunity to build on the Python knowledge that we gained in the previous lab. Using the code above, we were able to successfully count and display the number of characters, words, and lines in the files being read. In addition to providing practice with the Python language, this lab allowed the chance to use the AI assistant to improve and explain code. It also demonstrated a limitation of coding. In addition to counting characters, words, and lines, we tried to make the code count sentences as well. We did this by using len(line.split('.')), which would count a sentence each time there was a period. We realized this was not a perfect solution, as there was an instance in the file being read where a period was used to abbreviate, so the code counted a sentence where there was not one. In addition, sentences can end with other punctuation, like an exclamation point or questions mark, which creates another problem for counting the right amount of sentences. Knowing the ways in which programming can be limited will be important for working on future projects, as it is helpful to know your restrictions and know to double check the results of your code through testing.