There are currently comparison functions for integer values only.
All comparisons return a `BOOL` type. They should be reasonably
self-explanatory, hopefully:

#### `:=` - equal to
```
3 := 3   # => true
1 := 4   # => false
```
#### `:<` (`:<=`) - less than (or equal to)
```
4 :< 8   # => true
4 :<= 8  # => true

5 :< 5   # => false
5 :<= 5  # => true

7 :< 2   # => false
7 :<= 2  # => false
```
#### `:>` (`:>=`) - less than (or equal to)
```
8 :> 4   # => true
8 :>= 4  # => true

5 :> 5   # => false
5 :>= 5  # => true

2 :> 7   # => false
2 :>= 7  # => false
```