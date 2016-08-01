# is_prime
checks if a number is prime

returns true if a number is prime, but false other wise.

## Arguments
* n - the number to check

## Code

```python

is_prime(99) # returns false
is_prime(101) # returns true

def is_prime(n):
    """ Checks if a number is prime.

    Keyword arguments:
    n - the possible prime to check
    returns true if n is prime but false if not.
    """
    if n == 2:
        return True
    if n == 3:
        return True
    if n % 2 == 0:
        return False
    if n % 3 == 0:
        return False

    i = 5
    w = 2

    while i * i <= n:
        if n % i == 0:
            return False

        i += w
        w = 6 - w

    return True

```
