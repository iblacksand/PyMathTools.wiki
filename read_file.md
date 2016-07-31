# read_file

reads a file and converts it to an array of floats. Splits numbers by spaces.

returns an array of floats from the array

## Arguments

* f - the file name

## Code

```python
read_file("nums.txt") # returns [1,2,3,4,5,4,3,2,1]

def read_file(f):
    r = open(f, "r")
    s = str(r.readline())
    a = []
    while s != "":
        s = s.strip().split(" ")
        for i in s:
            a.append(float(i))
        s = str(r.readline())
    return a

```

### nums.txt
```
1 2 3 4
5 4 3 2 1
```
