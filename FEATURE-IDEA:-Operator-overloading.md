# IDEA

Lombok can try to scan for `a + b` where a and/or b is of type `BigDecimal` or `BigInteger` and the other is any of `Number`, any numeric primitive, or `BigDecimal`/`BigInteger`, and 'fix' it.

# CONCERNS

* Both @rspilker and @rzwitserloot think operator overloading is a feature that has been abundantly proven as causing far more harm than help. As a consequence, the feature will not be user-extensible, but on the plus side, that does mean we don't have to worry about hairy questions such as: What if the left-hand side has a defined overload, and the RHS also does.. which one wins?
  - **Maaartin's note:** While the operator misuse is surely a bad thing, the impossibility to define own operators like `<<$#@!>>` already prevents the worst.
  - **Maaartin's note:** IMHO, questions like "What if the left-hand side has a defined overload, and the RHS also does.. which one wins?" aren't really hard. Any clear and not too permissive solution would IMHO work well. As an extreme, all custom operator overloads could be required to be defined in a single class as static methods. This would force the user to think a bit more before introducing an operator (I wouldn't mind writing some 10-20 trivial methods for something like `Complex` once, as it's incredibly useful).

* Requires resolution, and would require lombok to scan just about everything; the transformation would be entirely magical (no annotation to highlight that lombok is doing things to your code).
  - **Maaartin's note:** What about requiring `@UseOperators` or `@UseOperators(MyOperatorDefinitions.class)` on the class? It'd both simplify the implementation and give a hint to the reader.
