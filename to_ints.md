# to_ints

Converts any array to all ints.

returns an array that contains all ints

## Arguments

* array - the array you want to convert

## Code

```python
array = ["3", 4.6, 3]
array = to_ints(array) # converts to ints

def to_ints(array):
  for i in range(len(array)):
    array[i] = int(array[i])
  return array
```
