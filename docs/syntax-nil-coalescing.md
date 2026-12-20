# `nil`-coalescing operators

## Summary

Add two `nil`-coalescing operators: a binary operator `?` that evaluates to its left operand when it is not `nil` and otherwise evaluates and returns its right operand, and a compound assignment operator `?=` that assigns its right operand to its left-hand target only when the target's current value is `nil`.

```luau
local a: boolean? = false
print(a ? true) -- false

local b: number? = nil
b ?= 20
b ?= 40
print(b) -- 20

local t = {}
t.x ?= 30
t.x ?= 60
print(t.x) -- 30
```

## Motivation

Luau code often needs to handle values that may be `nil`, either by selecting a fallback value or by conditionally updating a value. The `or` operator is a common shorthand for fallback behavior, but it treats all falsy values as absent. This can cause subtle bugs when `false` is a meaningful value, such as with optional booleans:
```luau
function f(enabled: boolean?)
    enabled = enabled or true
end
```
If `enabled` was `false` prior to being reassigned, this expression evaluates to `true` even though the user intended that `false` remain the value in this scenario, hence the subtle bug.

When only `nil` should trigger the fallback, an explicit check is required:
```luau
if enabled == nil then
    enabled = true
end
```
This is much more verbose and can get needlessly repetitive when many arguments must be conditionally reassigned.

Similar checks are also needed when conditionally reassigning table fields:
```luau
if config.enabled == nil then
    config.enabled = true
end
```

These patterns are common when handling optional arguments or `nil`-conditional reassignments. Providing dedicated `nil`-coalescing operators would make these operations more concise while preserving the distinction between `nil` and other values.

## Design

### Binary operator `?`

The `?` operator evaluates to its left operand if it is not `nil`. Otherwise, it evaluates and returns its right operand.

Only `nil` triggers the fallback. Values such as `false` are preserved:
```luau
local enabled: boolean? = false
print(enabled ? true) -- false

local timeout: number? = nil
print(timeout ? 30) -- 30
```

The right operand is evaluated lazily, only when the left operand is `nil`. The left operand is evaluated exactly once.

```luau
local result = cachedValue ? computeDefault()
```
In this example, `computeDefault()` is only called when `cachedValue` is `nil`.

### Compound assignment operator `?=`

The `?=` operator assigns its right operand to its left-hand target only when the target's current value is `nil`. Otherwise, the target is left unchanged.

The right operand is evaluated lazily, only when the target is `nil`.
```luau
local value: number? = nil
value ?= 20
value ?= 40
print(value) -- 20
```

The assignment target is evaluated exactly once, including any table receiver or index expressions.

```luau
local tbl = {}
tbl[getKey()] ?= computeDefault()
```
In this example, `getKey()` is evaluated exactly once, and `computeDefault()` is only called when the indexed value is `nil`.

When the target is not `nil`, no assignment is performed. This is important for table assignments, where performing an unnecessary write could invoke metamethods such as `__newindex`.

Consequently, `a ?= b` is not equivalent to `a = a ? b`, since the latter always performs an assignment.

Like other compound assignment operators, `?=` is only valid in an assignment statement. In a local declaration such as `local a: number?= nil`, `?` remains part of the type annotation and `=` begins the initializer.

### Precedence and associativity

The `?` operator is right-associative. Its interaction with `and` and `or` is illustrated below:
```luau
a ? b ? c   -- a ? (b ? c)
a ? b and c -- a ? (b and c)
a and b ? c -- (a and b) ? c
a ? b or c  -- (a ? b) or c
a or b ? c  -- a or (b ? c)
```

### Type checking and refinement

The type of `a ? b` is the union of the non-`nil` portion of `a` and the type of `b`. When the left operand is a refinable expression, it is refined to `nil` while the right operand is type-checked.

When used in a conditional, refinements account for which operand can produce the resulting truthiness:
```luau
local value: number? = nil

if value ? false then
    print(value + 1) -- value is refined to number
end
```

For `?=`, the right operand is checked with the target refined to `nil` and must be assignable to the target's type. After the assignment, the target is refined to the type of the coalesced result:
```luau
local value: string? = nil
value ?= "Hello"
print(value .. "!") -- value is refined to string
```

## Drawbacks

The addition of two operators increases the complexity of Luau's syntax and requires users to learn their behavior.

## Alternatives

- Use `or`. This is concise, but it also treats `false` as absent, so it does not provide `nil`-only behavior.
- Use explicit `nil` checks and conditional assignments. These provide the same behavior, but are more verbose. For more complex assignment targets, a temporary variable may be needed to ensure the target is evaluated only once.
- Use `??` and `??=` instead. These spellings are more common in other languages, but Luau has no ternary conditional syntax using `?`, so the shorter spellings are available.

## Prior Art

- `null`/`nil`-coalescing operators are established in several programming languages. Swift, C#, JavaScript, and Dart use `??` for `null`-coalescing expressions, and Kotlin provides similar behavior through its Elvis operator `?:`. The values that trigger the fallback vary slightly by language; for example, JavaScript's `??` falls back for both `null` and `undefined`.
- Compound `null`/`nil`-coalescing assignment is also supported by languages such as C#, JavaScript, and Dart through the `??=` operator. These operators conditionally assign a fallback value when the target is `null`/`nil`; JavaScript also does so when the target is undefined.