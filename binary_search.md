# binary_search

Takes an sorted array and will find the index of a target

Returns the index of target in array


## Arguments:
* array - the array that contains the target. Has to be sorted
* target - the target element for which its index will be returned

## Code

```python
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
