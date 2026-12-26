# `objectof` type function

## Summary

Proposes the addition of a new built-in type function, `objectof`, which converts a `class` type to its corresponding `object` type.

## Motivation

Consider a function that takes a `class` and returns an `object` of the given `class`:
```luau
function findFirstChildOfClass(class: class): object?
end
```
When utilizing this function, we must cast the return type to the appropriate `object` subtype, since it can't be inferred from the `class` argument:
```luau
class Foo end

local child = findFirstChildOfClass(Foo) :: Foo?
```
The function could be significantly more expressive if its return type depended on the `class` argument:
```luau
function findFirstChildOfClass<T>(class: T): objectof<T>?
end
```
With this improved signature, we no longer need to cast the return type:
```luau
local child = findFirstChildOfClass(Foo)
-- child is inferred as `Foo?` through the argument, so no cast is needed
```

## Design

We introduce a new built-in type function, `objectof<T>`, which retrieves the `object` type associated with a `class` type `T`. The type argument must be `class` or a subtype of `class`. Passing a type that does not satisfy this requirement produces a type error.

When given the broad `class` type, `objectof` returns the broad `object` type.

When given a specific `class` subtype, `objectof` returns the specific `object` subtype associated with the given `class` subtype.

## Drawbacks

This adds another built-in type function to maintain.

## Alternatives

Do nothing and continue using the broad `object` type and casting to more specific `object` subtypes.

## Prior Art

TypeScript provides the built-in utility type `InstanceType<T>`, which retrieves the instance type corresponding to a constructor type.