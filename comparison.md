Sexy comparison operators enforce a total order on atomic objects.  
This is useful when comparing record keys.

null < false < true < number < rune < symbol < string

## >

Greater than.

```scheme
(> 2 2) -> false
(> 2 3) -> false
(> 3 2) -> true
```

## >=

Greater than or equal to.

```scheme
(>= 2 2) -> true
(>= 2 3) -> false
(>= 3 2) -> true
```

## <

Less than.

```scheme
(< 2 2) -> false
(< 2 3) -> true
(< 3 2) -> false
```

## <=

Less than or equal to.

```scheme
(<= 2 2) -> true
(<= 2 3) -> true
(<= 3 2) -> false
```
