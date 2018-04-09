# IDEA

Lombok can try to scan for `a + b` where a and/or b is of type `BigDecimal` or `BigInteger` and the other is any of `Number`, any numeric primitive, or `BigDecimal`/`BigInteger`, and 'fix' it.

# CONCERNS

* Both @rspilker and @rzwitserloot think operator overloading is a feature that has been abundantly proven as causing far more harm than help. As a consequence, the feature will not be user-extensible, but on the plus side, that does mean we don't have to worry about hairy questions such as: What if the left-hand side has a defined overload, and the RHS also does.. which one wins?

* Requires resolution, and would require lombok to scan just about everything; the transformation would be entirely magical (no annotation to highlight that lombok is doing things to your code).
