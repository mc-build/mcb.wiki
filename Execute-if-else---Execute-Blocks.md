Execute blocks provide the means to have runtime if/else if/else as well as running multiple commands after an execute statement.

In the case of a conditional execute if/else the `execute else` and `else` blocks are optional.
you can have as many `execute else` blocks as you want.

ex.
```
function block{
    execute as @a run{
        say hello
        say world
    }
}

function if_else{
    execute if score a b = 2 run {
        say 1
    } else execute if score a b = 3 run {
        say 2
    } else {
        say 3
    }
}
```