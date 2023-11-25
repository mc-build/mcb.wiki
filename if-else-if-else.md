compile time if/else if/else can be used to conditionally include part of your code based on a javascript condition.

`IF <condition> {...} [ELSE <continuation>]`
where continuation is either a block or another `IF` expression.

ex.
assuming `value` is defined.
```
IF(value === 0){
    say <%value%> is 0
} ELSE IF(value === 1){
    say <%value%> is 1
} ELSE {
    say <%value%> is not 0 or 1
}
```