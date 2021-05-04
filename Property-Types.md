# Property Types 

Every property in a Bin tree has its so called "property type". 

This type is what enforces the type of the value which is stored inside the property.

* [None](#None)
* [Bool](#Bool)
* [SByte](#SByte)
* [Byte](#Byte)
* [Int16](#Int16)
* [UInt16](#UInt16)
* [Int32](#Int32)
* [UInt32](#UInt32)
* [Int64](#Int64)
* [UInt64](#UInt64)
* [Float](#Float)
* [Vector2](#Vector2)
* [Vector3](#Vector3)
* [Vector4](#Vector4)
* [Matrix44](#Matrix44)
* [Color](#Color)
* [String](#String)
* [Hash](#Hash)
* [WadEntryLink](#WadEntryLink)
* [Container](#Container)
* [UnorderedContainer](#UnorderedContainer)
* [Structure](#Structure)
* [Embedded](#Embedded)
* [ObjectLink](#ObjectLink)
* [Optional](#Optional)
* [Map](#Map)
* [BitBool](#BitBool)

# None
Represents a value which does not contain any data

# Bool
Represents a value which contains a boolean (true/false) value

# SByte
Represents a value which contains a signed 8-bit value

# Byte
Represents a value which contains an unsigned 8-bit value

# Int16
Represents a value which contains a signed 16-bit value

# UInt16
Represents a value which contains an unsigned 16-bit value

# Int32
Represents a value which contains a signed 32-bit value

# UInt32
Represents a value which contains an unsigned 32-bit value

# Int64
Represents a value which contains a signed 64-bit value

# UInt64
Represents a value which contains an unsigned 64-bit value

# Float
Represents a value which contains a 32-bit floating point value

# Vector2
Represents a value which contains a Vector of 2 32-bit floats

# Vector3
Represents a value which contains a Vector of 3 32-bit floats

# Vector4
Represents a value which contains a Vector of 4 32-bit floats

**This value type can also be used as a way to store normalized RGBA values**

# Matrix44
Represents a value which contains a traditional row-major transformation matrix

# Color
Represents a value which contains normalized RGBA values

# String
Represents a value which contains text data

# Hash
Represents a value which stores a hashed string

# WadEntryLink
Represents a value which stores a hashed Wad Entry name

# Container
Represents a value which contains a collection of Bin Properties

The children of a collection are bound to be of the same type

# UnorderedContainer
Same as a [Container](#Container)

# Structure
Represents a value which contains a collection of Bin Properties

Every structure also has a Meta Class variable which defines the type of the given structure

The properties contained within a structure can be of any type

# Embedded
Same as a [Structure](#Structure)

# ObjectLink
Represents a value which contains a hashed string that points to a different Bin Object in the same Tree or a linked file

# Optional
Represents a value which contains an additional optional Property

This value can be either enabled or disabled, thus being Optional

# Map
Represents a value which contains a traditional Map/Dictionary which stores its items in a Key/Value structure where every Property is also assigned a Key which is a primitive Property such as a [String](#String) or a [Hash](#Hash)

# BitBool
Represents a value which is an 8-bit unsigned integer that's either 1 or 0 (true/false)