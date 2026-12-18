# Compound assignment for `or=` and `and=`

## Summary

Add `or=` and `and=` to the existing set of compound assignment operators, so that `a or= b` can be written instead of `a = a or b`, and `a and= b` instead of `a = a and b`. Like the `or` and `and` operators themselves, they short-circuit: the right-hand side is only evaluated, and the assignment only happens when it would change the result.

## Motivation

`x = x or y` is one of the most common idioms in Luau. It shows up whenever a value needs a default:

```luau
local function CreateButton(Props: ButtonProps?)
    Props = Props or {}
    -- ...
end
```

whenever something is created lazily:

```luau
local function GetConnections(Object: Instance)
    Connections[Object] = Connections[Object] or {}
    return Connections[Object]
end
```

and, in its `and` form, whenever a flag is accumulated over several checks:

```luau
local Valid = true
for _, Item in Items do
    Valid = Valid and ValidateItem(Item)
end
```

Luau already has compound assignment for arithmetic and concatenation, so `Data[Index].Cost = Data[Index].Cost + 1` can be written as `Data[Index].Cost += 1`.
The same reasoning applies to `or` and `and`, but without a shorthand, the left-hand side has to be written twice. With short names this is minor, but with longer paths it hurts readability, and makes edits error-prone if one side is updated without the other:

```luau
self.PlayerData[Player.UserId].Inventory = self.PlayerData[Player.UserId].Inventory or {}
```

With this proposal the same line reads as:

```luau
self.PlayerData[Player.UserId].Inventory or= {}
```

The expected outcome is that defaults, lazy initialization and accumulated flags can be written without repeating the left-hand side, the same way arithmetic updates already can.

## Design

This proposal adds two compound assignment operators, `or=` and `and=`. They follow the same rules as the existing ones: the left-hand side is evaluated once, only one value can be on each side, and they are statements, not expressions.

```luau
a or= b -- same as a = a or b
a and= b -- same as a = a and b
```

Since `or` and `and` short-circuit, so do these operators. `a or= b` only evaluates `b` and assigns it when `a` is falsy, and `a and= b` only does so when `a` is truthy. Otherwise, nothing is evaluated or written.

```luau
Data[GetKey()].Cache or= BuildCache()
```

is equivalent to

```luau
local t = Data[GetKey()]
if not t.Cache then
    t.Cache = BuildCache()
end
```

The examples from the motivation become:

```luau
local function CreateButton(Props: ButtonProps?)
    Props or= {}
    -- ...
end

local function GetConnections(Object: Instance)
    Connections[Object] or= {}
    return Connections[Object]
end

local Valid = true
for _, Item in Items do
    Valid and= ValidateItem(Item)
end
```

The type checker treats `a or= b` the same as `a = a or b`, and `a and= b` the same as `a = a and b`.

Each operator is a single token, like `+=`. `or` and `and` are reserved keywords and can't follow an expression statement, so `a or= b` and `a and= b` are syntax errors today, and this change is backwards compatible.

No new opcodes or metamethods are needed, because the compiler can emit the same jumps it already uses for the `or` and `and` expressions.

## Drawbacks

Every new operator is something more to learn. `or=` and `and=` only save writing the left-hand side twice and don't add any new capability.

Tools that parse Luau, such as syntax highlighters, formatters and linters, will need to recognize the new tokens.

## Alternatives

Do nothing. `x = x or y` works, and people are used to it. The impact of not doing this is that `or` and `and` stay the only common binary operators without a compound form, and the left-hand side keeps being written, and evaluated, twice.

We could add only `or=`, since it is far more common than `and=`. But having one without the other would be surprising, and `and=` costs very little once `or=` exists.

## Prior Art

JavaScript has `||=` and `&&=`, and Ruby and Perl have had `||=` and `&&=` for a long time. They work the same way as this proposal: the left-hand side is evaluated once, and the assignment only happens when the left-hand side doesn't already decide the result. The main difference is spelling. Those languages write their logical operators as symbols, while Luau writes them as the keywords `or` and `and`, so the compound forms here are `or=` and `and=`.

JavaScript also has `??=`, which assigns only when the left-hand side is `null` or `undefined`, and it is usually used alongside `||=`. This proposal doesn't include it, since Luau has no `??` operator for it to be based on. There is a separate open RFC for it ([#220](https://github.com/luau-lang/rfcs/pull/220)).

Within Luau, this extends the existing compound assignment operators from [syntax-compound-assignment.md](syntax-compound-assignment.md), and uses the same rules for evaluating the left-hand side.