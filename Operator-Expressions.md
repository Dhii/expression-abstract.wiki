**Classes:**

* [`Dhii\Expression\Expression\AbstractOperatorExpression`][1]
* [`Dhii\Expression\Expression\AbstractLeftAssocOperatorExpression`][2]
* [`Dhii\Expression\Expression\AbstractRightAssocOperatorExpression`][3]

## Description

The [`AbstractOperatorExpression`][1] is a variant of the [`AbstractBufferedExpression`][4] class that declares an [`_operator($left, $right, $ctx)`][5] method. This class is useful for expressions that represent operators that accept two terms.

The [`AbstractLeftAssocOperatorExpression`][2] and [`AbstractRightAssocOperatorExpression`][3] classes are more specific versions that represent operator expressions for left associative and right associative operators respectively.

## Evaluation

Both left and right associative variants evaluate using a buffer under the hood. Therefore, for an expression with `n` terms, the `_operator()` method is called `n - 1` times.

Consider an exponentiation expression with the terms `[2, 3, 4]`:

### Left Associative Operators

The `$left` parameter of the `_operator()` method will have the value of the currently accumulated buffer value.

* Terms: `[2, 3, 4]`
* buffer initialized as evaluation of `2`
* `_operator(2, 3)` which gives `8`
* `_operator(8, 4)` which gives `4096`

### Right Associative Operators

For a right-associative expression, the terms are first reversed. The `$right` parameter will have the value of the currently accumulated buffer value.

* Reversed terms: `[4, 3, 2]`
* buffer initialized as evaluation of `4`
* `_operator(3, 4)` which gives `64`
* `_operator(2, 64)` which gives `4096`

**Note:** The [`AbstractOperatorExpression`][1] and [`AbstractBufferedExpression`][4] classes behave as left associative operator expressions by default.

[1]: https://github.com/Dhii/espresso-abstract/blob/release/0.1/src/Expression/AbstractOperatorExpression.php
[2]: https://github.com/Dhii/espresso-abstract/blob/release/0.1/src/Expression/AbstractLeftAssocOperatorExpression.php
[3]: https://github.com/Dhii/espresso-abstract/blob/release/0.1/src/Expression/AbstractRightAssocOperatorExpression.php
[4]: https://github.com/Dhii/espresso-abstract/blob/release/0.1/src/Expression/AbstractBufferedExpression.php
[5]: https://github.com/Dhii/espresso-abstract/blob/release/0.1/src/Expression/AbstractOperatorExpression.php#L35