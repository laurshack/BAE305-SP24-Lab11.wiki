# Lab 11 Report - Data Informatics Week 2


Date: 4/4/2024

## Summary

The purpose of this lab was to introduce the python coding language. The 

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
        Nlines += 1 # Everytime we read a line, we count it ...
        Nchar += len(line) # increment by the length of the line you just read ... We can find the length of instring using the len() command
        Nword += len(line.split()) # increment of the length of the list you get by splitting the line on whitespace ... use .split()

    print(f'Number of lines in {file_name} is {Nlines}.')     
    print(f'Number of words in {file_name} is {Nword}.')     
    print(f'Number of characters in {file_name} is {Nchar}.')     
   
    return None

```
Test solution:
``` python
# Test your solution on the PLimerick file ...

PoorMansWordCount('Data/PLimerick')
```

``` python
# Test your solution on the President Obama's First Inaugural Speech file ...

PoorMansWordCount('Data/ObamaFirstInagural.tex')
```
Open [Anaconda Notebook](https://anaconda.cloud/share/notebooks/9ad6ac82-4913-428e-938e-80a343765fe4/overview) to run code or download lab file in depository.

## Conclusion
