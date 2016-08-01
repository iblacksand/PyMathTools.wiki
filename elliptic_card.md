# elliptic_card

Gets the cardinality(number of solutions) of an elliptic curve. Follows form *y*<sup>2</sup> = *x*<sup>3</sup> + *ax* + *b* mod *m*. Counts the point at infinity.

*WARNING* This works if *m* is a prime. I only studied elliptic curves over fields. So this is all I could do.


returns an int of the cardinality of the function

## Arguments:
* a - the *a* value in the formula
* b - the *b* value in the formula
* m - the *m* value in the formula

## Code

```python
elliptic_card(0,2,13) # returns 19

def elliptic_card(a,b,m):
    x = []
    y = []
    card = 1
    for i in range(m):
        y.append(mod(i**2, m))
    for i in range(m):
        x.append(mod((i**3 + a*i + b), m))
    for i in range(len(x)):
        for j in range(len(y)):
            if x[i] == y[j]:
                card = card + 1
    return card
```
