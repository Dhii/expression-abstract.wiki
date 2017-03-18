**Classes:**

* [`Dhii\Expression\Expression\AbstractOperatorExpression`][1]
* [`Dhii\Expression\Expression\AbstractLeftAssocOperatorExpression`][2]
* [`Dhii\Expression\Expression\AbstractRightAssocOperatorExpression`][3]

## Description

The [`AbstractOperatorExpression`][1] is a variant of the [`AbstractBufferedExpression`][4] class that declares an [`_operator($left, $right, $ctx)`][5] method. This class is useful for expressions that represent operators that accept two terms.

The [`AbstractLeftAssocOperatorExpression`][2] and [`Dhii\Expression\Expression\AbstractRightAssocOperatorExpression`][3] classes are more specific versions that represent operator expressions for left associative and right associative operators respectively.

## Evaluation

Both left and right associative variants evaluate using a buffer under the hood. Therefore, for an expression with `n` terms, the `_operator()` method is called `n - 1` times. After each call, the `$left` parameter will consist of the current accumulated buffer value.

Consider an exponentiation expression with the terms `[2, 3, 4]`.

For a left-associative expression, the `_operator()` method will be called as follows:

* Terms: `[2, 3, 4]`
* `_operator(2, 3)` which gives `8`
* `_operator(8, 4)` which gives `4096`

For a right-associative expression, the terms are first reversed and the `_operator()` method will be called as follows:

* Reversed terms: `[4, 3, 2]`
* `_operator(4, 3)` which gives `64`
* `_operator(64, 2)` which gives `4096`

**Notes:**

1. The [`AbstractOperatorExpression`][1] and [`AbstractBufferedExpression`][4] classes behave as left associative operator expressions by default.

2. Implementations are not limited to processing the left operand "onto" the right operand. In fact, the above exponentiation examples are both incorrect. The correct solution is to use a right associative operator expression which, instead of performing `left^right`, returns `right^left`:

* Reversed terms: `[4, 3, 2]`
* `_operator(4, 3)` which gives `3^4 = 81`
* `_operator(81, 2)` which gives `2 ^ 81 = 2.4178516392293E+24`

[1]: https://github.com/Dhii/espresso-abstract/blob/release/0.1/src/Expression/AbstractOperatorExpression.php
[2]: https://github.com/Dhii/espresso-abstract/blob/release/0.1/src/Expression/AbstractLeftAssocOperatorExpression.php
[3]: https://github.com/Dhii/espresso-abstract/blob/release/0.1/src/Expression/AbstractRightAssocOperatorExpression.php
[4]: https://github.com/Dhii/espresso-abstract/blob/release/0.1/src/Expression/AbstractBufferedExpression.php
[5]: https://github.com/Dhii/espresso-abstract/blob/release/0.1/src/Expression/AbstractOperatorExpression.php#L35