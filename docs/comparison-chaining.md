
# Comparison Chaining

## Summary

Allowing the `<`, `<=`, `>`, and `>=` operators to be chained successively in one direction.

## Motivation

Checks between bounds commonly repeat a value with two comparisons:
```luau
if min <= value and value <= max then
    -- etc
end
```

Comparison chaining expresses the same condition more clearly:
```luau
if min <= value <= max then
    -- etc
end
```

Repeating an expression can also repeat work or produce different values. For example, checking the result of a function against two bounds currently requires storing its result when it has to be evaluated only once:
```luau
local value = getValue()
if minimum <= value and value < maximum then
    -- ...
end
```

With chaining, the condition can be written directly:
```luau
if minimum <= getValue() < maximum then
    -- ...
end
```

## Design

A chain compares each pair of adjacent operand values from left to right. Each operand is evaluated only once, and evaluation short-circuits at the first false comparison. The result is `true` if every comparison succeeds, and `false` otherwise.

For example:
```luau
return first() < middle() <= last()
```

is equivalent to:
```luau
local a = first()
local b = middle()
return a < b and b <= last()
```

Mixed directions are not allowed: `a < b > c` will produce a parsing error.

Each comparison follows any existing type checking and metamethod rules for its designated operator.

Parentheses preserve explicit grouping. `(a < b) < c` remains a comparison between the boolean result of `a < b` and `c` (which is an error).

Only `<`, `<=`, `>`, and `>=` participate in chaining. The grouping of expressions with no parentheses mixing chains with `==` or `~=` isn't backwards compatible (`x == y == z` and `x ~= y ~= z` are technically legal in Luau as of writing this RFC).

A chain may not be combined with `==` or `~=` without parentheses: `a == b < c < d` and `a < b < c == d` produce a parsing error. Expressions with a single relational operator, such as `a == b < c`, are unaffected.

## Drawbacks

Chaining introduces evaluation rules that readers and language tooling must understand. Long chains may be harder to read.

`a < b < c`  is valid syntax in Luau today, thus, this would technically, potentially, modify how existing programs are parsed. However, there is not a significant concern as such an expression is not possible to execute without raising a runtime exception, when it is reached, with the current rules.

## Alternatives
Pattern matching can do the same job, but has a much bigger scope than chained comparisons.

## Prior Art

[Python](https://docs.python.org/3/reference/expressions.html#comparisons) supports comparison chaining with short-circuiting, single evaluation of shared operands, and mixed directions. It also allows equality, identity, and membership operators in chains.

[Julia](https://docs.julialang.org/en/v1/manual/mathematical-operations/) also supports chained comparisons with short-circuiting and single evaluation of shared operands, but lacks support for membership operators or a defined chain order.  
