# Variable Assignment Groups

## Summary

Allow the left side of variable/member/type assignments to use parentheses to mass-assign the same values and types to multiple variables at once. 

## Motivation

In programming, there are times when you will want to create multiple variables at once. You can already somewhat do this in Luau by making a comma-separated list during assignment:
```luau
local a, b, c, d
```
But it is frustratingly limited when you want to assign multiple variables to the *same* arbitrary value. If you wanted to do something like that in today's syntax, you would have to either:

1. Type out every value by hand:
```luau
local a, b, c, d = "value", "value", "value", "value"
```
2. Make a factory function:
```luau
function massAssign(num: number, value: any)
  return table.unpack(table.create(num, value))
end

local a, b, c, d = massAssign(4, "test")
```
1 is cumbersome, 2 is unperformant (as you are making an array that immediately gets discarded), and both are error-prone since you have to self-report how many variables you are assigning. This can be especially troublesome, since both approaches can lead to invisible bugs if you provide fewer values than there are variables to assign (they will silently become nil at runtime instead of 10).

## Design

Luau would allow assignment to be done with parentheses, similarly to how you might scope individual `and` and `or`s in a conditional:
```luau
local (a, b, c, d) = 10
const (a, b, c, d) = 10
(a, b, c, d) = 10
```
This would make `a`, `b`, `c`, and `d` all equal to 10. Today's behavior of parentheses-less assignment would be identical to a variable group with only 1 variable in it:
```luau
local a, b, c = 10, 10, 10
-- is the same as
local (a), (b), (c) = 10, 10, 10
```

Crucially, variable groups are treated the exact same as a single variable when it comes to assignment. Nothing ever gets cloned when assigning to variables inside a variable group. For example, if a function is on the right-hand side:
```luau
local (a, b, c, d) = vector.create(0, 0, 0)
```
`vector.create` would be called only once, and its vector return value would be distributed to every variable in the variable group. Something similar would happen with right-hand side tables:

```luau
local (a, b, c, d) = { 10 }
```
The table is only made once, and `a`, `b`, `c`, and `d` all share the same reference to it.

Group-based assignment would be in parity with normal assignment, so it would work in conjunction with normal assignment in all scenarios where comma-separated assignment normally works in:
```luau
local function ABC() return 'a', 'b', 'c' end

-- unpacked values are distributed to each group as well as each variable
local return1, return2, return3 = ABC()
-- return1 = a, return2 = b, return3 = c

local (return1A, return1B), return_2, (return_3) = ABC()
-- return1A and 1B = a, return_2 = b, return_3 = c
```
Extra parameters being assigned as `nil` happens with extra groups, just as they happen with normal comma-separated assignment: 
```luau
-- extra groups where there are not enough values to unpack still return nil for the stragglers
local return1, return2, return3, return4 = ABC() --return4 is nil

local (return1A, return1B), return2, (return3), (return4A, reutrn4B) = ABC() -- return4A and return4B are both nil
```
This includes situations where you wrap values on the right side with parentheses. Those will continue using the same behavior as they do now:

```luau
local (return1A, return1B), return2, (return3), (return4A, reutrn4B) = (ABC())
-- return1A and return1B equal a, while everything else (return2, return3, return4A, and return5A) are nil
```

Table assignment could benefit from this in two ways. Once for individual field declarations:
```luau
-- table member assignment is also supported by grouped variables
local t

t.a, t.b, t.c = ABC() -- creates {a = a, b = b, c = c}

(t.1a, t.2a), t.b, (t.c) = ABC() -- creates {a1 = a, a2 = a, b = b, c = c}
```

And again for full-on table construction:
```luau
local table = { (a, b, c) = 10 }
-- versus
local table = { a = 10, b = 10, c = 10 }
```
Defining them in types would work very similarly, with any keyword prefixes staying outside the parentheses:
```luau
type myType = {
  (a, b): string,
  read (c, d): number
}
-- is the same as...
type myType = {
  a: string,
  b: string,
  read c: number,
  read d: number
}
```

You may also type the ending parenthesis of groups to give all variables inside it the same type:
```luau
local (a, b): string
-- is the same as...
local a: string, b: string
```

Loops, iterators, and if/while local syntax are still respected the same way as well:
```luau

for (key, anotherKey), (value, anotherValue) in someTable do
  assert(key == anotherKey) -- should be true
  assert(value == anotherValue) -- also true
end

for (i, j) = 1, 10 do
  assert(i == j) -- true
end
```

The only exception is if/while local, as the scope in the RFCs for those features specifically forbids multiple variables:
```luau
if local (a, b) = someThing then -- error like normal
  --...
end
```

## Drawbacks

- Readability of this syntax can be messy if there are a lot of them, and it can be easy to miss that a parenthesized left-hand side with 2 variables actually reads the same value. It may be hard to intuit the full meaning of this RFC simply by looking at the code. Especially for tables, as someone might think this is table deconstruction when it is not.
- The required changes to complete this RFC are huge and mess with core systems for what is admittedly not a very essential feature
- This might see limited use, as it is rare enough as it is to see comma-separated assignment lists larger than 2 or 3 variables in the wild 

## Alternatives

Of course, there is always the option to do nothing and maintain the status quo. Making the factory function in the motivation isn't hard, and while it is frustrating and annoying to manually type out every value, it is only mildly so, and only occasionally when someone might need to use a feature like this in their code.

Instead of using parentheses, using brackets was another real contender for the syntax instead:
``luau
local [a, b, c]: vector = vector.create(0, 0, 0)
```
It is mainly because using brackets could allow for mass table assignment to also enjoy more syntax sugar:
```luau
table[a, b, c, d]: number = 10
-- the same as:
type tableNum = {a: number, b: number, c: number, d: number}
table: tableNum = {a = 10, b = 10, c = 10, d = 10}
```
However, it somewhat implied that this would be allowed too:
```luau
print(table[a, b, c, d])
```
Worse, it also left some confusing questions about what types would look like, as [] on the left-hand side for types already means something else:
```luau
type ambiguous = {[a]: number} 
-- does this mean it's a table with a number field called "a", or 
-- is it a table that takes a as a key and number as a value?
```

Curly braces could also be used, though they could, once again, lead to readability problems in type definitions (more of a cosmetic problem than a functional one, unlike brackets).

Another, more popular RFC (#260) also wants to use curly brackets on the left-hand side for table destruction syntax, so that would cause collisions unless these RFCs are merged. By making them parentheses, they could coexist with this if they are absorbed into the language.

## Prior Art

Python and C# are able to solve this problem through their chain assignment:
```python
a = b = c = vector.create(0, 0, 0)
```
This is a fine way to approach the problem, as it makes what's going on clearer and requires less typing by eliminating parentheses. However, this has the problem of not synergizing well with Luau's comma-separated syntax:
```luau
local a = b = c, d = 10, 20
```
When trying to combine it with commas, everything becomes unreadable. You could reintroduce parentheses to make it clearer:
```luau
local (a = b = c), (d) = 10, 20
```
But now it's more typing than doing `local (a, b, c), d = 10, 20` instead. The comma key is also closer to the average person's fingers on the average QWERTY keyboard.

JavaScript also has a form of chain assignment, but only for reassigning preexisting variables. When declaring new variables, chain assignment works similarly to Luau's current assignment rules, but with its own twist: it assigns one of them and makes the other variables global. They have since made such use emit a reference error in their equivalent of strict mode.

Outside of chain assignment, MATLAB reproduces this feature nearly verbatim via its deal function:
```matlab
[a, b, c] = deal(10)
```
The only true differences are the use of brackets instead of parentheses and the lack of Lua/Luau's comma-separated assignment.
