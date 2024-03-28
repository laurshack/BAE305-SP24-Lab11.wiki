# Lab 11 Report - Data Informatics Week 2


Date: 4/4/2024

## Summary

The purpose of this lab was 

This lab involved writing a funtion that could count the number of lines, words, and characters in a file.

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
Test solution:
``` python
# Test your solution on the PLimerick file ...

PoorMansWordCount('Data/PLimerick')
```

``` python
# Test your solution on the President Obama's First Inaugural Speech file ...

PoorMansWordCount('Data/ObamaFirstInagural.tex')
```
Open [Anaconda Notebook](https://anaconda.cloud/share/notebooks/fdcbfab8-73d0-4620-9a33-fd16abd034f4/overview) or download Lab 2 file in depository upload to your own notebook to run code.

## Conclusion
