The compile time loop allows you to interpret a portion of your codebase multiple times with different values.

`LOOP (<args>) [as <variable name>] {...}`

## Integer Range
`LOOP (a:Int, b:Int) [as <variable name>] {...}`

Loops from a to b inclusive. Incrementing by 1 or -1 based on the provided range.
```
function int-int {
    LOOP (1,10) as i {
        say <%i%>
    }
}
```

## JS Array
This will provide each value from the array in order.

`LOOP (a:Array) [as <variable name>] {...}`

```
function array {
    LOOP ([1,2,7,9]) as i {
        say <%i%>
    }

    LOOP (my_array_variable) as i {
        say <%i%>
    }
}
```


# JS Iterator

Loops over each value from the provided iterator in order.

`c:() => Iterator`

```
function iterator-function {
    LOOP (iteratorFunction) as i {
        say <%i%>
    }
}
```

Loops can be used to generate functions, directories, and JSON files too:
```
LOOP (1, 10) as i {
    say <%i%>
}
```