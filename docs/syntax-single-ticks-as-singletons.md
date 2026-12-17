# Single Tick Strings Should Be Singletons

## Summary

Allow single-tick strings with no string sub stitutions to be typed as singletons.

## Motivation

Strict mode users use singleton strings for all kinds of things, like tagged unions.

```luau
export const ThemeEnum = {
    Dark = "Dark" :: "Dark",
    Light = "Light" :: "Light",
}
export type ThemeEnum = keyof<typeof(ThemeEnum)>
```

We propose adding syntax to slim this down:

```luau
export const ThemeEnum = {
    Dark = `Dark`,
    Light = `Light`,
}
```

## Design

The existing solver logic for string singletons already does all the complicated heavy lifting.  We just need to strip that logic off for template strings that have no substitutions in them.

## Drawbacks

This rule is a little bit subtle!  If the string literal has any substitution tokens in it, then it has to be typed `string`:

```luau
local a = `Hello` -- singleton
local b = `{a}, World!` -- string
```

## Alternatives

We've tried typing all string literals as singletons before.  It doesn't work well for unannotated code at all, mostly due to overconstraining tables when strings are inserted into them.

We once ran an experiment where we treated single-quoted strings as singletons.  This didn't work out because virtually all popular Luau code formatting tools will replace them with double-quoted strings.

We have also yet to allow paren-less function calls via backtick strings, so we could theoretically follow in Python's footsteps and use a preceding glyph to indicate a string that should be treated as a singleton.  eg:

```
local a = s`Hello`
```

## Prior Art

* TypeScript lets you write `let a = "hello" as const;` to indicate a singleton.
* Python has a number of prefix glyphs you can provide for different kinds of string literals:

```python
'ordinary unicode string'
b'bytes'
r'raw string'
f'formatted string'
```
