# class.create

## Summary

Adds the `class.create` function to the built-in class library, allowing users to construct classes with arbitrary fields during runtime.

## Motivation

At the moment, users can construct classes through syntax which defines them under a block construct. 
While this makes classes easy to understand and define, it does not allow users to define arbitrary fields or class names at runtime.

Runtime class definition would support several use cases:

* Schema-driven models: Create classes from schemas or configuration received at runtime, such as data from a source or plugin.
* Configurable class factories: Generate related classes from options without writing a separate class block for each variant.
* Extensible systems: Let plugins or modules register new classes at runtime without modifying the code that defines the existing classes. For example, a base class which a generated class extends from.
* Isolated classes: Create independent copies of a class, each with its own state, such as one per plugin, test or session.

A `class.create` function would provide a way to create these classes dynamically, making class factories and schema-based class generation possible.

## Design

The built-in class library will gain a new function, `class.create()`:

```luau
class.create: (name: string, fields: {string}?, methods: {[string]: (...any) -> (...any)}?, extends: class, open: boolean?) -> class
```

* The `fields` array only accepts strings as field names.
* The `methods` is a name to method map which allows the user to define methods for the class.
* Allowed metamethods can be defined under `methods`, alongside static methods such as `__init()`.
* `fields` and `methods` do not allow names prefixed with `_`. `_` is used by the compiler to access private fields, and since there is no VM fallback for it, `class.create` only permits defining public fields for now.
* `class.create` always creates a new class object. Meaning, two different class objects with the same name can be created.

### Examples

#### Creating a simple Point class:

```luau
local function makePoint(): any
    local Point: any
    Point = class.create("Point", { "x", "y" }, {
        length = function(self: any): number
            return math.sqrt(self.x * self.x + self.y * self.y)
        end,

        __add = function(self: any, other: any)
            return Point { x = self.x + other.x, y = self.y + other.y }
        end,

        __tostring = function(self: any): string
            return `Point \{ x = {self.x}, y = {self.y} \}`
        end,

        -- Defined as a static method
        new = function(x: number, y: number)
            return Point { x = x, y = y }
        end
    })
    return Point
end

local Point = makePoint()
local p = Point.new(3, 4)

print(`Check out my cool point: {p}  length = {p:length()}`)
print(p + Point.new(1, 1))

-- Each call makes a new, separate class
local Other = makePoint()
print(class.isa(p, Point), class.isa(p, Other)) -- true false
```

#### Inheritance

```luau
open class Animal
    public name: string

    function speak(self): string
        return `{self.name} makes a sound`
    end

    function greet(self): string
        return `Hi, I'm {self.name}. {self:speak()}`
    end
end

local Dog = class.create("Dog", { "breed" }, {
    speak = function(self: any): string
        return `{self.name} the {self.breed} barks`
    end,
}, Animal)

local rex = Dog { name = "Rex", breed = "beagle" }
print(rex:speak())   --> Rex the beagle barks
print(rex:greet())   --> Hi, I'm Rex. Rex the beagle barks
print(class.isa(rex, Animal)) --> true
```

## Drawbacks

### Typechecking

Dynamically created classes cannot be accurately typechecked. This is why `class.create` returns every class with the base `class` type. 

However, a smart solution would be to overload the signature of the function as:

```luau
class.create: (<C>(name: string, fields: {string}?, methods: {[string]: (...any) -> (...any)}?, extends: C & class, open: boolean?) -> C)
    & ((name: string, fields: {string}?, methods: {[string]: (...any) -> (...any)}?, extends: nil, open: boolean?) -> class)
```

Upcasting the dynamically created class to its base class type allows the class to be typechecked to a degree, and allows the user to potentially use intersections to extend its type for the new fields.

## Alternatives

* Extend the existing block construct syntax to better allow the definition of arbitrary fields and methods. How it may be done so exceeds the scope of this RFC for the moment.
* Do nothing. 

## Prior Art

* Python’s `types.new_class` creates a class at runtime from a name, base classes, and a callback that populates its namespace. It is similar in purpose to `class.create`, though Python’s API includes features that this proposal may not need.
* Luau’s `table.create` is a built-in function that creates a table with preallocated array capacity. The proposed `class.create` would also create a value at runtime, but would create a class rather than allocate a table.
