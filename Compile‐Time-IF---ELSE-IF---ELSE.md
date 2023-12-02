Compile-time `IF` / `ELSE IF` / `ELSE` can be used to conditionally include part of your code based on a JavaScript condition.

`IF <condition> {...} [ELSE <continuation>]`
Where `<continuation>` is either a block or another `IF` expression.

ex.
```
IF (value === 0) {
    say <%value%> is 0
# The brackets around the condition are optional.
} ELSE IF value === 1 {
    say <%value%> is 1
} ELSE {
    say <%value%> is not 0 or 1
}
```