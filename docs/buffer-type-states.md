# Buffer type states

## Summary

Implement static semantics to validate buffers by their total size using generic's syntax.

## Motivation

As of now, you can only distinguish types, such as tables, by their indexer and key types.
However, having two objects that point to a single uniform type, say buffer or number, is too imprecise.

Take the following example with the buffer type :

```luau
type object1 = buffer -- (id: u16, p: (f32,f32), v: (f32,f32)), 18 bytes.
type object2 = buffer -- (p: (f32,f32), v: (f32,f32)), 16 bytes.

type table1 = { [number]: object1 }
type table2 = { [number]: object2 }
```

table1 and table2 are the same type alias in this scenario even if they are different.

## Implementation

## Buffer type

The buffer type at the core level will have two default type parameters with its default being never.
Where T is a minimum bound and K is a maximum bound (see in Clamped Range Bounds section) :

```luau
type buffer<T=never,K=never> = bufferranged<T,K>
```

bufferranged is an underlying type with purpose to fullfill the ranged type.

### Syntax and semantics

A typed buffer will be instantiated using the following :

```luau
type foo = buffer<16>
```

The value between the generic brackets will define the total size of said buffer's contents in bytes.

This specific syntax is backwards compatible with previous code.
Perhaps, the type errors for said issues would be in the following format :
  > TypeError: expected buffer of size n, but got size k.

Here is a basic segment of code that utilizes buffer type states :

```luau
type foo = buffer<2>

const function write(b: foo): number
    return buffer.readu32(b, 0xFFFFF) -- illegal, buffer size is of <4.
end
```

### Generics

Interaction with generics is possible. There are 2 rules.
  > The generic must be constrained to a valid buffer size literal (singleton).
  > Generic buffers are a subtype of unsized buffers, but the vice-versa is not true.
    Any input that expects a sized buffer requires a type refinement.

```luau
type Packet<T> = {
  header: buffer<4>,
  payload: buffer<T>,
}

type foo = Packet<14> -- payload is a buffer of size 14.
```

```luau
const function readu32<N>(b: buffer<N>): number
    if buffer.len(b) < 4 then error("size of buffer must be >4 bytes.") end
    return buffer.readu32(b, 0)
end

readu32(buffer.create(5)) -- Element size is inferred if created, or otherwise the generic is instantiated.
```

### Clamped range bounds

Semantics will be implemented to describe buffers of =t, >t or <k elements.
A clamped/ranged generic buffer represents a buffer of size n and less or more, using the following syntax :

```luau
type foo<T> = buffer<T> -- buffer of size T only.
type bar<T> = buffer<0, T> -- buffer of size 0 up to T inclusive.
```

Further more, you can clamp both range bounds.

If T and K are the same, the value will act as a normal buffer constrained to a value T.
To define a value with an upwards bound, you must include the second parameter as shown below :

```luau
type foo<T, K> = buffer<T, K> -- buffer size is inclusive; { T ... K }
type bar = buffer<4, 16> -- buffer size is inclusive; { 4, 5, 6, ... 14, 15, 16 }

type turn = buffer<0, 0x40000000> -- buffer size is inclusive; { 0, 1, 2, ... 1024 MB }
```

Minimums and maximums must both be positive integers, and cannot exceed 1024 MB.
buffer of size zero will be permitted, for testing edge cases, empty payloads, sentinel values, etc.

### Parser & type solver

The size of a typed buffer during its instantiation will be treated as a singleton values.
Similar to constant values, the parser will directly replace the number with its direct number literal.
Bounds validation will be done during the type solver stage rather than the parsing stage.

### Conclusion

At the end, typed buffers help differentiate two *similar* types that point to the same underlying type.
Which in this case is *buffer*.

For now, only the above are the permitted operations to do with buffers.
Unions and intersections haven't had any impact on the build besides adding unnecessary complexity.

```luau
-- A union would've simplified to a buffer of size 4 to solve buffer read/write type errors.
type union = buffer<4> | buffer<8> 
type foo = buffer<4> -- buffer of size 4. 
```

## Drawbacks

This implementation is heavily backed by the number singletons RFC (#203) for all usage with generics, including clamped range bounds. 
The type solver cannot efficiently infer the minimum size of a generic at compile-time.
There must be constraints for valid buffer size literals, such as the size being more than or equal to zero, less than or equal to 1 MB, no fractional numbers.
There will have to be updates to the current ``buffer`` library, updating the type definition for each method.

## Alternatives

People can use a branding system to the type at the cost of having to use a table instead, as shown in the example below :
```luau
type foo = { b: buffer, brand: 8 }
```

As an alternative to the buffer<min_size, max_size>, a new ! operator, defined as a clamped bound range.
```luau
type foo = buffer<100!300> -- buffer of runtime size between 100 and 300 inclusive.
type bar = buffer<100,300> -- buffer of runtime size between 100 and 300 inclusive.
```

Otherwise, no designs can be implemented and ambiguity will remain across type aliases with buffer.
