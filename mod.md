# mod

A safer mod function to substitute %

returns n mod modulus

## Arguments

* `n` - the number to mod. If n is not an integer, it has to have an integer inverse

* `modulus` - the modulus which has to be an integer

## Code

```python
mod(5,7) # returns 5
mod(.2, 7) # returns 3

def mod(n, modulus):
    if not(float(modulus).is_integer()):
        raise ValueError('Modulus is not an integer')
    elif float(n).is_integer():
        return n % modulus
    else:
        if float(1/n).is_integer():
            if gcd(int(1/n), int(modulus)) != 1:
                raise ValueError('Inverse of n is not coprime with modulus')
            n = int(1/n)
            i = 1
            while (n * i) % modulus != 1:
                i = i + 1
            return i
        else:
            raise ValueError('Inverse of n is not an integer and n is a fraction')
```
