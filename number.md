# number

A **number** is either an **int** or a **real**.  
**int** and **real** values share some methods, but each have their own.

## methods

**x.zero?** -> returns true if x is 0, false otherwise.

**x.pos?** -> returns true if x is > 0, false otherwise.

**x.neg?** -> returns true if x is < 0, false otherwise.

**x.abs** -> returns the absolute value of x.

**x.to-bool** -> returns false if x is 0, true otherwise.

**x.to-text** -> returns a textual version of the number.

**x.view** -> returns x


## int methods

**x.type** -> int

**x.inc** -> x + 1

**x.dec** -> x - 1

**x.even?** -> true if x is even, false if odd

**x.odd?** -> true if x is odd, false if even

**x.floor, x.ceil, x.round, x.truncate** -> x

## real methods

**x.type** -> real

**x.floor** -> closest int less than x

**x.ceil** -> closest int greater than x

**x.round** -> round x to the nearest int

**x.truncate** -> closest int closer to 0 than x