The compile time loop allows you to interpret a portion of your codebase multiple times with different values.

New to this version of the language there is now multiple options for how it should behave.

overloads:
- `a:Int`,`b:Int` - This will provide values from `[a,b)` incrementing by 1 or -1.
- `a:Array` - This will provide each value from the array in order.
- `a:Object`,`b:Boolean` - This will provide each value key if `b` is false and each value if `b` is true
- `c:Void->Iterator` - This will provide each value from the produced iterator in order.

syntax:
`LOOP(<args>) [as <variable name>] {...}`


ex.
```
function int-int{
    LOOP(1,10) as i {
        say <%i%>
    }
}

function array {
    LOOP([1,2,7,9]) as i {
        say <%i%>
    }
}

dir object{
    function true {
        LOOP({a:1,b:2,c:3},true) as i {
            say <%i%>
        }
    }
    function false{
        LOOP({a:1,b:2,c:3},false) as i {
            say <%i%>
        }
    }
}

function itterator-function{
    LOOP(itteratorFunction) as i{
        say <%i%>
    }
}
```