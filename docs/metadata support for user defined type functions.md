# Support for Type Metadata in User Defined Type Functions

## Summary

Adds `typemetadata` a new userdata in the UDTF runtime for interacting with the metadata that types have, i.e. documentation & attributes.\
(Note: This RFC uses `---` to indicate documentation comments, which isn't official Luau syntax but is used by
luau-lsp)

## Motivation

Currently whenever a type with documentation goes through a type function, its documentation gets fully stripped
away; regardless of the fact that the documentation could still be valid depending on the UDTF:

```luau
type Cat = {
	--- the name of the cat
	name: string,
}

type function noop(t: type): type
	return t
end

local cat: noop<Cat> = nil :: any
-- luau-lsp autocomplete doesn't show the documentation for cat.name when providing autocomplete or when hovering
-- over cat.name
local name = cat.name
```

For example, a `Partial` type function would benefit from allowing documentation to be kept, as it doesn't change
its input type in any way that should invalidate the documentation within the type:

```luau
type function Partial(t: type): type
	for key, value in t:properties() do
		if value.read then
			t:setreadproperty(key, types.optional(value.read))
		end

		if value.write then
			t:setwriteproperty(key, types.optional(value.write))
		end
	end

	return t
end
```

However even if type functions were to just pass through documentation, cases like making a properties table from a
Roblox Instance wouldn't benefit as they're making a whole new type. As cases like this in an ideal world should be
able to copy the documentation that the Roblox Instance has onto the newly made properties table. UDTFs like these
are commonly used in UI Frameworks like [vide](./extern-code-examples/ui-framework-vide.luau) &
[fluid](./extern-code-examples/ui-framework-fluid.luau).

```luau
type function Props(class: type): type
	local props = types.newtable()
	local current: type? = class

	while current do
		for key, prop in current:properties() do
			if prop.write and not props:readproperty(key) then
				props:setproperty(key, types.optional(prop.write))
			end
		end

		current = current:readparent()
	end

	return props
end
```

## Design

As a solution to these issues a new userdata called `typemetadata` will be added to UDTFs, which works as a pointer
for a types metadata that can be passed around to other types:

```luau
-- these types will be added as types that can be used inside of type functions, similar to the type `type` for type
-- instances
type typeattributeparameter =
	| { [string | number]: typeattributeparameter }
	| boolean
	| number
	| string
	| nil

-- this type should probably be automatically generated
type typeattributes = {
	deprecated: {
		reason: string?,
		use: string?
	}?,
	checked: {}?,
}

type function attributeparameters(attribute: type): type
	if attribute == types.string then		
		return types.newtable(nil, {
			writeresult = typeattributeparameter,
			readresult = typeattributeparameter,
			index = types.unionof(types.number, types.string),
		})
	elseif not attribute:issubtypeof(types.string) then
		error("attribute is not a string or a string singleton")
	end		
	
	local parameters = typeattributes:readproperty(attribute)
	return parameters:components()[1]
end
```

#### `typemetadata`

| Method | Return Type | Description |
| ------------- | ------------- | ------------- |
| `attribute<A>(attribute: A)` | `index<typeattributes, A>?` | returns a copy of the parameters for the `attribute`; returns `nil` if the metadata doesn't have the attribute |
| `attributes()` | `typeattributes` | returns the attributes for the metadata as a type attributes table |
| `setattribute<A>(attribute: A, parameters: attributeparameters<A>)` | `()` | sets the given attribute with the provided `parameters` |
| `setattributes(attributes: typeattributes?)` | `()` | replaces the attributes on the metadata with the given `attributes`; if `attributes` is nil, removes every attribute from the metadata |
| `setdocumentation(documentation: string)` | `()` | sets the documentation on the metadata to the provided `documentation` string, clearing the existing documentation on the metadata |
| `appenddocumentation(mode: "before" \| "after", documentation: string)` | `()` | appends the `documentation` string to either before or after the existing documentation |

There is one caveat with how type instances interact with `typemetadata` though; which is that metadata is stripped
automatically on types a UDTF is given from outside of the runtime for UDTFs when a type is mutated. The
stripping doesn't occur for the whole type, so say if only a property is modified then only that property's
documentation is stripped. This is because UDTFs do not know the context of the documentation on types that
are made outside of UDTFs, so a UDTF can modify the type that the documentation is describing in
such a way that it no longer makes sense:

```luau
type Cat = {
	--- a string with a character limit of 255
	name: string,
	--- how old the cat is
	age: number,
}

type function CatDiscombobulator(cat: type): type
	local name_key = types.singleton("name")
	local age_key = types.singleton("age")

	local name_value = cat:readproperty(name_key)
	cat:setproperty(name_key, cat:readproperty(age_key))
	cat:setproperty(age_key, name_value)
	return cat
end

local evil_scary_black_cat: CatDiscombobulator<Cat> = {
	name = 9_999_999_999_999,
	age = "Beatrice",
}

-- the documentation that appears for cat.name when hovering over it would make no sense now!
local name = evil_scary_black_cat.name
```

### `types` API Changes

#### `types` Library

| Library Functions | Return Type | Description |
| ------------- | ------------- | ------------- |
| `newtable(props: {[type]: type \| { read: type?, write: type? } }?, indexer: { index: type, readresult: type, writeresult: type }?, metatable: type?, metadata: typemetadata?)` | `type` | returns a mutable instance of a table type; the keys of the table's property must be a singleton type; sets the table's metatable if one is provided; sets the type's metadata if `metadata` is provided |
| `newfunction(parameters: { head: {type}?, tail: type? }, returns: { head: {type}?, tail: type? }, metadata: typemetadata?)` | `type` | returns a mutable instance of a `function` type; sets the type's metadata if `metadata` is provided |
| `metadata(attributes: typeattributes?)` | `typemetadata` | returns a new mutable `typemetadata` with the given `attributes` |
| `copy(arg: type \| typemetadata)` | `type \| typemetadata` | returns a deep copy of the given `type` or `typemetadata`; if given a `typemetadata` the deep copy will be mutable |

(`types.copy` is typed like this because this format can't do overloaded functions that well)

#### `type` Instance

| Instance Methods | Return Type | Description |
| ------------- | ------------- | ------------- |
| `metadata()` | `typemetadata?` | returns the type's metadata; if the type has no metadata, returns nil; if called on an alias type the `typemetadata` is immutable |

#### Table `type` instance

| Instance Methods | Return Type | Description |
| ------------- | ------------- | ------------- |
| `setmetadata(metadata: typemetadata?)` | `()` | sets the table's metadata to `metadata`; if `metadata` is nil, clears the table's metadata; errors if called on an alias type |
| `propertymetadata(key: type)` | `typemetadata?` | returns the metadata for the property; if the key does not exist or has no metadata, returns nil; if called on an alias type the returned `typemetadata` is immutable |
| `setpropertymetadata(key: type, metadata: typemetadata?)` | `()` | sets the metadata of the property to `metadata`; if `metadata` is nil, clears the property's metadata; errors if the key does not exist or if called on an alias type |
| `properties()` | `{[type]: { read: type?, write: type?, metadata: typemetadata? } }` | returns a table mapping property keys to a table with that contains respective read and write types and the property's metadata |

#### Function `type` instance

| Instance Methods | Return Type | Description |
| ------------- | ------------- | ------------- |
| `setmetadata(metadata: typemetadata?)` | `()` | sets the function's metadata to `metadata`; if `metadata` is nil, clears the function's metadata; errors if called on an alias type |

#### Intersection `type` instance

| Instance Methods | Return Type | Description |
| ------------- | ------------- | ------------- |
| `setmetadata(metadata: typemetadata?)` | `()` | sets the intersection's metadata to `metadata`; if `metadata` is nil, clears the intersection's metadata; errors if called on an alias type |

#### Extern `type` instance

| Instance Methods | Return Type | Description |
| ------------- | ------------- | ------------- |
| `propertymetadata(key: type)` | `typemetadata?` | returns an immutable `typemetadata` for the `property`; if the key does not exist or has no metadata, returns nil |
| `properties()` | `{[type]: { read: type, write: type, metadata: typemetadata? } }` | returns a table mapping extern property keys to a table with their respective read and write types  |

### Internal changes to type metadata locations

This RFC changes how Luau stores the locations of metadata for types & their properties, so that they can also keep
up to 255 locations of where type functions changed their metadata, a limit developers are unlikely to ever hit.
With this change metadata locations are split into 2 kinds:

* **Primary**: Where the type or property was defined (current behavior). Types made by UDTFs use the definition of
  the UDTF being called instead.
* **Secondary**: Added by each call of `:setdocumentation()`, `:appenddocumentation()` or `:setattribute()`, and for
  attributes `:setattributes()` changes, storing where it was called within the UDTF, where the type
  function itself was called, and either the `documentation` string or the name of the attribute.

`setdocumentation()` clears the primary location and every secondary location with a documentation string before
adding its own, but keeps secondary locations for attributes, as they're only used to show where attributes were
changed.

This change is intended for better debugging by allowing developers to see the call sites where metadata changed.

## Alternatives

* Don't have a `typemetadata` userdata, and instead have metadata attached to types provided to UDTFs with no way of
  editing the metadata or passing the metadata around.

* Have `typemetadata:setattribute()` be an overloaded function to match attribute argument syntax, with the type looking like:
	```luau
	-- the deprecated attribute only takes in 1 parameter thats a table, but for the sake of an example lets imagine it doesn't
	type setattribute = (<A>(self: typemetadata, attribute: "deprecated", parameters: { reason: string?, use: string? }) -> ())
		& (<A>(self: typemetadata, attribute: "deprecated", reason: string?, use: string?) -> ())
	```
	Ended up not going with this as it'd be annoying to make work for little benefit, although could be good in the future 
	if there is attributes that types can use that take in more than 1 argument.
	This could also be implemented later, as making `:setattribute()` be an overloaded function shouldn't break backwards compatibility.

* Don't change documentation locations, and have a slightly worse developer experience because it's rare a type
  function will ever change documentation.

* Put the changes for documentation locations behind a flag that developers can flip if they need to debug their type
  function usage.

## Future Work

Allow for `typemetadata` on string singletons and unions for string enums, although this depends on those types
gaining the ability to have a documentation location if the developer experience is to be nice:

```luau
-- PartType example taken from: https://create.roblox.com/docs/en-us/reference/engine/enums/PartType

--- The PartType enum controls the Shape of a Part.
type PartType =
	--- A spherical shape.
	| "Ball"
	--- A block shape.
	| "Block"
	--- A cylinder shape oriented along the X axis.
	| "Cylinder"
	| "Wedge" --[[ A wedge shape with a slope on one side. ]]
	| "CornerWedge" --- A wedge shape with slopes on two sides.
```
