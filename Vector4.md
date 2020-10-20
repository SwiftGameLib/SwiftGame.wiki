# Vector4

Describes a 4D vector

``` swift
public struct Vector4: Equatable, Codable, CustomDebugStringConvertible, Hashable
```

## Inheritance

`Codable`, `CustomDebugStringConvertible`, `Equatable`, `Hashable`

## Initializers

### `init(_:_:_:_:)`

Constructs a 4d vector with X, Y, Z, and W from four values.

``` swift
public init(_ x: Float, _ y: Float, _ z: Float, _ w: Float)
```

#### Parameters

  - x: The x coordinate in 4d space.
  - y: The y coordinate in 4d space.
  - z: The z coordinate in 4d space.
  - w: The w coordinate in 4d space.

### `init(_:_:_:)`

Constructs a 4D vector with X, Y from a `Vector2` and Z and W from scalars.

``` swift
public init(_ value: Vector2, _ z: Float, _ w: Float)
```

#### Parameters

  - value: The x and y coordinates in 4d space.
  - z: The z coordinate in 4d space.
  - w: The w coordinate in 4d space.

### `init(_:_:)`

Constructs a 4D vector with X, Y, Z from a `Vector2` and W from a scalar.

``` swift
public init(_ value: Vector3, _ w: Float)
```

#### Parameters

  - value: The x, y and z coordinates in 4d space.
  - w: The w coordinate in 4d space.

### `init(_:)`

Constructs a 4D vector with X, Y, Z, and W set to the same value

``` swift
public init(_ value: Float)
```

#### Parameters

  - value: The x, y, z, and 3 coordinates in 4d space.

## Properties

### `zero`

Returns a `Vector4` with components `0, 0, 0, 0`.

``` swift
let zero: Vector4
```

### `one`

Returns a `Vector4` with components `1, 1, 1, 1`.

``` swift
let one: Vector4
```

### `unitX`

Returns a `Vector4` with components `1, 0, 0, 0`.

``` swift
let unitX: Vector4
```

### `unitY`

Returns a `Vector4` with components `0, 1, 0, 0`.

``` swift
let unitY: Vector4
```

### `unitZ`

Returns a `Vector4` with components `0, 0, 1, 0`.

``` swift
let unitZ: Vector4
```

### `unitW`

Returns a `Vector4` with components `0, 0, 0, 1`.

``` swift
let unitW: Vector4
```

### `x`

The *x* coordinate of this `Vector4`.

``` swift
var x: Float
```

### `y`

The *y* coordinate of this `Vector4`.

``` swift
var y: Float
```

### `z`

The *z* coordinate of this `Vector4`.

``` swift
var z: Float
```

### `w`

The *w* coordinate of this `Vector4`.

``` swift
var w: Float
```

### `debugDescription`

``` swift
var debugDescription: String
```

### `ceiling`

Round the members of this `Vector4` towards positive infinity.

``` swift
var ceiling: Vector4
```

#### Returns

The rounded vector

### `floor`

Returns a new vector that contains the members of the original vector rounded towards negative infinity.

``` swift
var floor: Vector4
```

### `length`

The length of this vector.

``` swift
var length: Float
```

### `lengthSquared`

The squared length of this vector.

``` swift
var lengthSquared: Float
```

### `normalized`

Returns a vector containing the normalized vector for a vector.

``` swift
var normalized: Vector4
```

### `rounded`

Returns a vector containing the members of this vector rounded to the nearest integer.

``` swift
var rounded: Vector4
```

## Methods

### `barycentric(_:_:_:amount1:amount2:)`

Creates a new `Vector4` that contains the cartesian coordinates of a vector specified in barycentric coordinates and relative to a 4d triangle.

``` swift
static func barycentric(_ value1: Vector4, _ value2: Vector4, _ value3: Vector4, amount1: Float, amount2: Float) -> Vector4
```

#### Parameters

  - value1: The first vector of a 3d triangle.
  - value2: The second vector of a 3d triangle.
  - value3: The third vector of a 3d triangle.
  - amount1: Barycentric scalar **b2** which represents a weighting factor towards the second vector of the 3d triangle.
  - amount2: Barycentric scalar **b3** which represents a weighting factor towards the third vector of the 3d triangle.

#### Returns

The cartesian translation of barycentric coordinates.

### `barycentric(_:_:_:amount1:amount2:result:)`

Creates a new `Vector4` that contains the cartesian coordinates of a vector specified in barycentric coordinates and relative to a 3d triangle.

``` swift
static func barycentric(_ value1: Vector4, _ value2: Vector4, _ value3: Vector4, amount1: Float, amount2: Float, result: inout Vector4)
```

#### Parameters

  - value1: The first vector of a 3d triangle.
  - value2: The second vector of a 3d triangle.
  - value3: The third vector of a 3d triangle.
  - amount1: Barycentric scalar **b2** which represents a weighting factor towards the second vector of the 3d triangle.
  - amount2: Barycentric scalar **b3** which represents a weighting factor towards the third vector of the 3d triangle.
  - result: The cartesian translation of barycentric coordinates as an `inout` parameter.

### `catmullRom(_:_:_:_:amount:)`

Creates a new `Vector4` that contains the Catmull Rom interpolation of the specified vectors.

``` swift
static func catmullRom(_ value1: Vector4, _ value2: Vector4, _ value3: Vector4, _ value4: Vector4, amount: Float) -> Vector4
```

#### Parameters

  - value1: The first vector in the interpolation.
  - value2: The second vector in the interpolation.
  - value3: The third vector in the interpolation.
  - value4: The fourth vector in the interpolation.
  - amount: Weighting factor.

#### Returns

The result of the interpolation.

### `catmullRom(_:_:_:_:amount:result:)`

Creates a new `Vector4` that contains the Catmull Rom interpolation of the specified vectors.

``` swift
static func catmullRom(_ value1: Vector4, _ value2: Vector4, _ value3: Vector4, _ value4: Vector4, amount: Float, result: inout Vector4)
```

#### Parameters

  - value1: The first vector in the interpolation.
  - value2: The second vector in the interpolation.
  - value3: The third vector in the interpolation.
  - value4: The fourth vector in the interpolation.
  - amount: Weighting factor.
  - result: The result of the interpolation as an `inout` parameter.

### `clamped(between:and:)`

Clamp the components of the vector within a specified range.

``` swift
func clamped(between min: Vector4, and max: Vector4) -> Vector4
```

#### Parameters

  - min: The minimum component values.
  - max: The maximum component values.

#### Returns

The clamped vector.

### `clamp(between:and:)`

Clamp the components of the vector within a specified range.

``` swift
mutating func clamp(between min: Vector4, and max: Vector4)
```

#### Parameters

  - min: The minimum component values.
  - max: The maximum component values.

### `distance(_:_:)`

Returns the distance between two vectors.

``` swift
static func distance(_ value1: Vector4, _ value2: Vector4) -> Float
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.

#### Returns

The distance between two vectors

### `distance(_:_:result:)`

Returns the distance between two vectors.

``` swift
static func distance(_ value1: Vector4, _ value2: Vector4, result: inout Float)
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - result: The distance between two vectors as an `inout` parameter.

### `distanceSquared(_:_:)`

Returns the squared distance between two vectors.

``` swift
static func distanceSquared(_ value1: Vector4, _ value2: Vector4) -> Float
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.

#### Returns

The squared distance between two vectors.

### `distanceSquared(_:_:result:)`

Returns the squared distance between two vectors.

``` swift
static func distanceSquared(_ value1: Vector4, _ value2: Vector4, result: inout Float)
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - result: The squared distance between two vectors as an `inout` parameter.

### `dot(_:_:)`

Returns the dot product of two vectors.

``` swift
static func dot(_ value1: Vector4, _ value2: Vector4) -> Float
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.

#### Returns

The dot product of the two vectors.

### `dot(_:_:result:)`

Returns the dot product of two vectors.

``` swift
static func dot(_ value1: Vector4, _ value2: Vector4, result: inout Float)
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - result: The dot product of the two vectors as an `inout` parameter.

### `hermite(_:tangent1:_:tangent2:amount:)`

Creates a new `Vector4` that contains a hermite spline interpolation.

``` swift
static func hermite(_ value1: Vector4, tangent1: Vector4, _ value2: Vector4, tangent2: Vector4, amount: Float) -> Vector4
```

#### Parameters

  - value1: The first position vector.
  - tangent1: The first tangent vector.
  - value2: The second position vector.
  - tangent2: The second tangent vector.
  - amount: Weighting factor.

#### Returns

The hermite spline interpolated vector.

### `hermite(_:tangent1:_:tangent2:amount:result:)`

Creates a new `Vector4` that contains a hermite spline interpolation.

``` swift
static func hermite(_ value1: Vector4, tangent1: Vector4, _ value2: Vector4, tangent2: Vector4, amount: Float, result: inout Vector4)
```

#### Parameters

  - value1: The first position vector.
  - tangent1: The first tangent vector.
  - value2: The second position vector.
  - tangent2: The second tangent vector.
  - amount: Weighting factor.
  - result: The hermite spline interpolated vector as an `inout` value.

### `lerp(_:_:amount:)`

Creates a vector that contains the linear interpolation of the specified vectors.

``` swift
static func lerp(_ value1: Vector4, _ value2: Vector4, amount: Float) -> Vector4
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - amount: Weighting value (between 0.0 and 1.0).

#### Returns

The result of the linear interpolation of the specified vectors.

### `lerp(_:_:amount:result:)`

Creates a vector that contains the linear interpolation of the specified vectors.

``` swift
static func lerp(_ value1: Vector4, _ value2: Vector4, amount: Float, result: inout Vector4)
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - amount: Weighting value (between 0.0 and 1.0).
  - result: The result of the linear interpolation of the specified vectors as an `inout` parameter.

### `lerpPrecise(_:_:amount:)`

Creates a vector that contains the linear interpolation of the specified vectors.
Uses `MathHelper.lerpPrecise` for the interpolation for less efficient but more accurate results.

``` swift
static func lerpPrecise(_ value1: Vector4, _ value2: Vector4, amount: Float) -> Vector4
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - amount: Weighting value (between 0.0 and 1.0).

#### Returns

The result of the linear interpolation of the specified vectors.

### `lerpPrecise(_:_:amount:result:)`

Creates a vector that contains the linear interpolation of the specified vectors.
Uses `MathHelper.lerpPrecise` for the interpolation for less efficient but more accurate results.

``` swift
static func lerpPrecise(_ value1: Vector4, _ value2: Vector4, amount: Float, result: inout Vector4)
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - amount: Weighting value (between 0.0 and 1.0).
  - result: The result of the linear interpolation of the specified vectors as an `inout` parameter.

### `max(_:_:)`

Returns a vector that contains the maximal component values from two vectors.

``` swift
static func max(_ value1: Vector4, _ value2: Vector4) -> Vector4
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.

#### Returns

A Vector containing the maximal components from each source vector.

### `max(_:_:result:)`

Returns a vector that contains the maximal component values from two vectors.

``` swift
static func max(_ value1: Vector4, _ value2: Vector4, result: inout Vector4)
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - result: A Vector containing the maximal components from each source vector as an `inout` parameter.

### `min(_:_:)`

Returns a vector that contains the minimal component values from two vectors.

``` swift
static func min(_ value1: Vector4, _ value2: Vector4) -> Vector4
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.

#### Returns

A Vector containing the minimal components from each source vector.

### `min(_:_:result:)`

Returns a vector that contains the minimal component values from two vectors.

``` swift
static func min(_ value1: Vector4, _ value2: Vector4, result: inout Vector4)
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - result: A Vector containing the minimal components from each source vector as an `inout` parameter.

### `smoothStep(_:_:amount:)`

Creates a vector that contains the cubic interpolation of the specified vectors.

``` swift
static func smoothStep(_ value1: Vector4, _ value2: Vector4, amount: Float) -> Vector4
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - amount: Weighting value (between 0.0 and 1.0).

#### Returns

The result of the cubic interpolation of the specified vectors.

### `smoothStep(_:_:amount:result:)`

Creates a vector that contains the cubic interpolation of the specified vectors.

``` swift
static func smoothStep(_ value1: Vector4, _ value2: Vector4, amount: Float, result: inout Vector4)
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - amount: Weighting value (between 0.0 and 1.0).
  - result: The result of the cubic interpolation of the specified vectors as an `inout` parameter.

### `-(vector:)`

Inverts the values in the `Vector4`.

``` swift
@inlinable static prefix func -(vector: Vector4) -> Vector4
```

#### Parameters

  - vector: Source `Vector4` on the right of the negative sign.

#### Returns

Result of the inversion.

### `+(left:right:)`

Adds two vectors.

``` swift
@inlinable static func +(left: Vector4, right: Vector4) -> Vector4
```

#### Parameters

  - left: Source `Vector4` on the left of the plus sign.
  - right: Source `Vector4` on the right of the plus\] sign.

#### Returns

Sum of the vectors.

### `-(left:right:)`

Subtracts a `Vector4` from a `Vector4`.

``` swift
@inlinable static func -(left: Vector4, right: Vector4) -> Vector4
```

#### Parameters

  - left: Source `Vector4` on the left of the minus sign.
  - right: Source `Vector4` on the right of the minus sign.

#### Returns

Result of the vector subtraction.

### `*(left:right:)`

Multiplies the components of two `Vector4`s by each other.

``` swift
@inlinable static func *(left: Vector4, right: Vector4) -> Vector4
```

#### Parameters

  - left: Source `Vector4` on the left of the multiplication sign.
  - right: Source `Vector4` on the right of the multiplication sign.

#### Returns

Result of the vector multiplication.

### `*(left:right:)`

Multiplies the components of a`Vector4` by a scalar.

``` swift
@inlinable static func *(left: Vector4, right: Float) -> Vector4
```

#### Parameters

  - left: Source `Vector4` on the left of the multiplication sign.
  - right: Scalar value on the right of the multiplication sign.

#### Returns

Result of the vector multiplication by a scalar.

### `*(left:right:)`

Multiplies the components of a`Vector4` by a scalar.

``` swift
@inlinable static func *(left: Float, right: Vector4) -> Vector4
```

#### Parameters

  - left: Scalar value on the left of the multiplication sign.
  - right: Source `Vector4` on the right of the multiplication sign.

#### Returns

Result of the vector multiplication by a scalar.

### `/(left:right:)`

Divides the components of two `Vector4`s by each other.

``` swift
@inlinable @inline(__always) static func /(left: Vector4, right: Vector4) -> Vector4
```

#### Parameters

  - left: Source `Vector4` on the left of the division sign.
  - right: Source `Vector4` on the right of the division sign.

#### Returns

Result of the vector division.

### `/(left:right:)`

Divides the components of a`Vector4` by a scalar.

``` swift
@inlinable @inline(__always) static func /(left: Vector4, right: Float) -> Vector4
```

#### Parameters

  - left: Source `Vector4` on the left of the division sign.
  - right: Scalar value on the right of the division sign.

#### Returns

Result of the vector division by a scalar.
