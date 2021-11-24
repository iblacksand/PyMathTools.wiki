# binary_search

Takes an sorted array and will find the index of a target

Returns the index of target in array


## Arguments:
* `array` - the array that contains the target. Has to be sorted
* `target` - the target element for which its index will be returned

## Code

```python
a = [1,4,6,8,9,11,56]
binary_search(8) # returns 4

def binary_search(array, target):
    lower = 0
    upper = len(array)
    while lower < upper:
        x = lower + (upper - lower) // 2
        val = array[x]
        if target == val:
            return x
        elif target > val:
            if lower == x:
                break
            lower = x
        elif target < val:
            upper = x

```
