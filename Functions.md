# Functions

A functions form is 
**`{`**
*`function-name`*
*`(types)`*
**`(parameter-list)`**
**`body`**
**`}`**

## Standard

```team
{add (x y) (+ x y)}

(add 2 3)
```

## Named parameter
```team
{add (:x :y) (+ x y)}

(add :y 3 :x 2)
```

## Rest parameter (& spread operator)
```team
{add (x ...y) (+ x ...y)}

(add 2 5 7 11)
```

## With types

You can add types after the parameter list.
All parameter types plus return type.

```team
{add
    (x y)
    (Number Number Number)
    (+ x y)}

(add 2 3)
```

## Lambda
You can write Lambda expressions by skiping the function name.

As example the function `{(x) (+ x 1)}`.

```team
(map {(x) (+ x 1)} [1 2 3])
```

And also with types
```team
(map {(x) (Number Number) (+ x 1)} [1 2 3])
```

## Partial application

```team
{add (x ; y) (+ x y)}

(fun add3 (add 3))
(add3 5)    # => 8

((add 3) 5) # => 8
(add 3 5)   # => 8
```

## Destructuring KeyLists
```team
{add ([:x :y]) (+ x y)}

(add [3 5]) # => 3
```
