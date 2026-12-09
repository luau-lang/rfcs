# Luau Import

## Summary

This proposal introduces an `import` statement to Luau, complementing the existing Export Values system and providing a more straightforward way to import values and types from modules.

It allows developers to selectively import exported values and types without having to access each one through a table returned by `require`.

## Motivation

While working with Luau modules, I started using Export Values to make values available to other modules. However, I think it would be useful to allow developers to select the elements they need directly when importing a module, rather than having to access them through a table.

This is useful in situations like:

```luau
const LuauLooper = require("luaulooper")
const Events = LuauLooper.EventService
const Classes = LuauLooper.Classes
const Resolvers = LuauLooper.Resolvers
```

The same result could be achieved with fewer declarations:

```luau
import Events, Classes, Resolvers from "luaulooper"
```

This reduces the amount of code needed and makes working with modules more straightforward.

## Design

The design is based on two main keywords: `import` and `from`.

### 1. Exporting values

Values can be individually exported using the `export` keyword.

```luau
-- module.luau

export const name = "Hina"

export function foo() end

export class Player
    public name()
        return "Johnny"
    end
end
```

### 2. Importing values

The `import` statement allows developers to select the values they want from a module.

```luau
import name, foo, Player from "module"

print(name)
print(foo())
print(Player.name())
```

Imported values are available directly in the importing module, without having to access an intermediate table.

### 3. Exporting types

Types can also be made available to other modules using `export type`.

```luau
-- module.luau

export type PlayerCache = {
    name: string,
    level: number
}
```

This allows modules to expose type definitions without exporting runtime values.

### 4. Importing types

The `import` statement can also be used to import types exported by other modules.

```luau
import PlayerCache from "module"

local player: PlayerCache = {
    name = "Hina",
    level = 10
}
```

Imported types should remain available to Luau's static type analysis, preserving their definitions and type information.

Values and types can also be imported in the same declaration, as long as their identifiers do not conflict.

```luau
import Player, PlayerCache from "module"
```

### 5. Re-exporting values and types

Imported values and types can also be exported again by another module.

This makes it possible to create intermediary modules, centralize exports, and expose elements from multiple modules.

One approach is to import and export them separately:

```luau
-- index.luau

import name, foo, PlayerCache from "module"

export name
export foo
export type PlayerCache
```

Another possibility is to allow both operations in a single declaration:

```luau
-- index.luau

export import name, foo from "module"
export import type PlayerCache from "module"
```

This would allow values and types to be re-exported directly, without requiring additional declarations.

### 6. Encapsulating values

When all values from a module need to be imported through a single reference, `*` can be used to encapsulate them.

```luau
import * :: module from "module"

module.Player.name()
module.name
module.version()
```

This provides the flexibility to work with modules in a way similar to the current behavior of `require`.

### 7. Executing a module

The current behavior of `require` remains available for situations where the goal is simply to load and execute a module.

```luau
require("module")
```

An alternative using only `import` could also be considered:

```luau
import "module"
```

In this case, its behavior would need to be defined, particularly regarding module initialization and what happens to its exported values.

## Semantics

The statement must begin with the `import` keyword, followed by an identifier or the `*` symbol.

When importing multiple identifiers, they must be separated by commas.

```luau
import Name, User, name, version from "module"
```

The source module must be specified using the `from` keyword, followed by a string containing the module path.

Module path resolution should follow the same behavior as `require`, without requiring the `.luau` extension.

### Identifier order

The order of imported elements should not affect the result. Importing a single element should also be allowed.

```luau
import foo from "module" -- Valid.

import Player, name from "module" -- Valid.
```

The order of identifiers in the declaration does not need to match the order in which they were exported by the module.

### Declaration placement

`import` statements must be declared at the beginning of a script, before any other declarations.

This restriction could be reconsidered in the future.

Invalid example:

```luau
function foo() end

import x from "module" -- Error.
```

Valid example:

```luau
import x from "module"

function foo() end
```

Imports should also not be allowed inside functions:

```luau
function foo()
    import x from "module" -- Error.
end
```

### Duplicate identifiers

Imports with duplicate local identifiers should be completely disallowed.

This prevents separate imports from overwriting or conflicting with existing identifiers.

```luau
import Name from "module"
import Name from "other" -- Error: duplicate identifier.
```

When importing values from different modules that share the same identifier, developers can encapsulate one of the modules or use `require`.

```luau
import Name, Player from "module"

import * :: other from "other"

other.Name
other.Player
```

This restriction should also account for conflicts with other declarations in the same scope.

### Importing types

The `import` statement should recognize both values and types exported by a module.

Imported types should not create runtime references or values. They should only be used by the type system.

```luau
-- module.luau

export type PlayerCache = {
    name: string,
    level: number
}
```

```luau
-- main.luau

import PlayerCache from "module"

local player: PlayerCache = {
    name = "Hina",
    level = 10
}
```

Type imports should preserve their type information, including properties, parameters, return types, and other definitions associated with the exported type.

## Type System

The types of imported values should be automatically inferred by Luau's type system.

For example:

- `name` should be inferred as `string`.
- `foo` should be inferred as a function.
- `Player` should preserve its class type.
- `PlayerCache` should preserve its type definition.

Importing should not require additional annotations for the type system to recognize the values and types made available by a module.

Imported types should remain available for static analysis without needing to exist at runtime.

## Production Examples

### TweenService

```luau
import RunService from "RunService"
import Workspace from "Workspace"
import Tween, Info, EasingStyle, EasingDirection from "TweenService"

const info = Info(2, EasingStyle.Quad, EasingDirection.Out)

const tween = Tween(info, Workspace.Part, {
    Position = Vector3.new(0, 10, 0)
})
```

### Geometry

```luau
import Geometry from "@game/internal"

const point = Geometry.Vector3.new(10, 20, 30)

print(point.Magnitude)
```

### Shared types

```luau
-- types.luau

export type PlayerCache = {
    name: string,
    level: number
}

export type PlayerData = {
    cache: PlayerCache,
    createdAt: number
}
```

```luau
-- main.luau

import PlayerCache, PlayerData from "types"

local cache: PlayerCache = {
    name = "Hina",
    level = 10
}

local data: PlayerData = {
    cache = cache,
    createdAt = os.time()
}
```

### Re-exporting types

```luau
-- index.luau

export import type PlayerCache, PlayerData from "types"
```

```luau
-- main.luau

import PlayerCache, PlayerData from "index"

local cache: PlayerCache = {
    name = "Hina",
    level = 10
}
```

## Drawbacks

### Grammar complexity

Introducing a new import construct requires changes to the parser and language grammar.

The interaction between `import`, `export`, `export type`, and `export import` would also need to be defined.

### Module resolution

The compiler or runtime would need to resolve modules and verify that the requested identifiers are actually exported.

It would also be necessary to define how exported values and types are made available to the import system.

### Compatibility with the current system

The new feature would need to coexist with `require` without changing its current behavior or introducing inconsistencies between the two mechanisms.

### Error diagnostics

The implementation would need to handle cases such as:

- Imported identifiers that do not exist.
- Duplicate identifiers.
- Imported types that do not exist.
- Imports declared outside the script header.
- Invalid exports.
- Conflicts between imported identifiers and other declarations.
- Invalid re-exports.

## Alternatives

### 1. Using `::` to specify the module

Instead of using `from` to specify the module, the `::` operator could be used.

```luau
import foo :: "module"
```

However, this could create conceptual conflicts with the use of `::` for encapsulation and its existing association with Luau's type syntax.

It could also make declarations less intuitive to read.

### 2. Encapsulation without `*`

Another possibility would be to remove the need for `*` when encapsulating a module, keeping only `::`.

```luau
import :: module from "module"
```

This alternative reduces the number of required symbols and could make the syntax simpler.

A keyword such as `as` could also be used:

```luau
import * as module from "module"
```

Although more explicit, this option introduces another construct to the grammar.

### 3. Grouping identifiers with delimiters

Another option is to use delimiters to group imported identifiers.

Using braces:

```luau
import { Name, foo } from "module"
```

Or brackets:

```luau
import [ Name, foo ] from "module"
```

Both alternatives make imported values easier to group visually, although they add grammar rules and make the syntax more similar to that of other languages.

## Prior Art

Several programming languages provide mechanisms for selectively importing or exporting values.

Some examples include:

- **JavaScript:** Uses `import` and `export` to import and expose named values.
- **Haskell:** Allows modules to explicitly specify which identifiers they expose.
- **Dart:** Provides `show` and `hide` to control which identifiers are made available when importing and exporting
