**Class**: [`Dhii\Expression\Expression\AbstractBufferedExpression`][1]

## Description

A buffered expression represents an expression that evaluates to a result by compiling its terms into a buffer one by one.

## Evaluation

Evaluation works as follows:

* The first term is evaluated and the result is assigned to the buffer, `b`
* The expression iterates over all of its terms
  * Each term is evaluated to obtain result `e`
  * The buffer is updated via [`AbstractBufferedExpression#_updateBuffer(b, e, ctx)`][2]
* The value of the buffer is returned as the evaluation result

## Abstract Methods

The [`_updateBuffer($buffer, $next, $ctx)`][2], as mentioned above, should take the evaluated term value `$next` and, through some operation, use it to update the `$buffer` and return the new buffer value.

The [`_defaultValue($ctx)`][3] method comes into effect when an expression has less than [`AbstractBufferedExpression::MIN_TERMS`][4] terms. The method should return the value that the expression evaluates to in such cases, or throw an [`EvaluationExceptionInterface`][5] instance.

[1]: https://github.com/Dhii/espresso-abstract/blob/release/0.1/src/AbstractBufferedExpression.php
[2]: https://github.com/Dhii/espresso-abstract/blob/release/0.1/src/Expression/AbstractBufferedExpression.php#L125
[3]: https://github.com/Dhii/espresso-abstract/blob/release/0.1/src/Expression/AbstractBufferedExpression.php#L112
[4]: https://github.com/Dhii/espresso-abstract/blob/release/0.1/src/Expression/AbstractBufferedExpression.php#L25
[5]: https://github.com/Dhii/evaluable-interface/blob/master/src/EvaluationExceptionInterface.php