# Vector3

Describes a 3D vector

``` swift
public struct Vector3: Equatable, Codable, CustomDebugStringConvertible, Hashable
```

## Inheritance

`Codable`, `CustomDebugStringConvertible`, `Equatable`, `Hashable`

## Initializers

### `init(_:_:_:)`

Constructs a 3d vector with X, Y, and Z from three values.

``` swift
public init(_ x: Float, _ y: Float, _ z: Float)
```

#### Parameters

  - x: The x coordinate in 3d space.
  - y: The y coordinate in 3d space.
  - z: The z coordinate in 3d space.

### `init(_:)`

Constructs a 3D vector with X, Y, and Z set to the same value

``` swift
public init(_ value: Float)
```

#### Parameters

  - value: The x, y, and z coordinates in 3d space.

### `init(_:_:)`

Constructs a 3D vector with X, Y from a `Vector2` and Z from a scalar.

``` swift
public init(_ value: Vector2, _ z: Float)
```

#### Parameters

  - value: The x and y coordinates in 3d space.
  - z: The z coordinate in 3d space.

## Properties

### `zero`

Returns a `Vector3` with components `0, 0, 0`.

``` swift
let zero: Vector3
```

### `one`

Returns a `Vector3` with components `1, 1, 1`.

``` swift
let one: Vector3
```

### `unitX`

Returns a `Vector3` with components `1, 0, 0`.

``` swift
let unitX: Vector3
```

### `unitY`

Returns a `Vector3` with components `0, 1, 0`.

``` swift
let unitY: Vector3
```

### `unitZ`

Returns a `Vector3` with components `0, 0, 1`.

``` swift
let unitZ: Vector3
```

### `up`

Returns a `Vector3` with components `0, 1, 0`.

``` swift
let up: Vector3
```

### `down`

Returns a `Vector3` with components `0, -1, 0`.

``` swift
let down: Vector3
```

### `right`

Returns a `Vector3` with components `0, -1, 0`.

``` swift
let right: Vector3
```

### `left`

Returns a `Vector3` with components `-1, 0, 0`.

``` swift
let left: Vector3
```

### `forward`

Returns a `Vector3` with components `0, 0, -1`.

``` swift
let forward: Vector3
```

### `backward`

Returns a `Vector3` with components `0, 0, 1`.

``` swift
let backward: Vector3
```

### `x`

The *x* coordinate of this `Vector3`.

``` swift
var x: Float
```

### `y`

The *y* coordinate of this `Vector3`.

``` swift
var y: Float
```

### `z`

The *z* coordinate of this `Vector3`.

``` swift
var z: Float
```

### `debugDescription`

``` swift
var debugDescription: String
```

### `ceiling`

Round the members of this `Vector3` towards positive infinity.

``` swift
var ceiling: Vector3
```

#### Returns

The rounded vector

### `floor`

Returns a new vector that contains the members of the original vector rounded towards negative infinity.

``` swift
var floor: Vector3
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
var normalized: Vector3
```

### `rounded`

Returns a vector containing the members of this vector rounded to the nearest integer.

``` swift
var rounded: Vector3
```

## Methods

### `barycentric(_:_:_:amount1:amount2:)`

Creates a new `Vector3` that contains the cartesian coordinates of a vector specified in barycentric coordinates and relative to a 3d triangle.

``` swift
static func barycentric(_ value1: Vector3, _ value2: Vector3, _ value3: Vector3, amount1: Float, amount2: Float) -> Vector3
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

Creates a new `Vector3` that contains the cartesian coordinates of a vector specified in barycentric coordinates and relative to a 3d triangle.

``` swift
static func barycentric(_ value1: Vector3, _ value2: Vector3, _ value3: Vector3, amount1: Float, amount2: Float, result: inout Vector3)
```

#### Parameters

  - value1: The first vector of a 3d triangle.
  - value2: The second vector of a 3d triangle.
  - value3: The third vector of a 3d triangle.
  - amount1: Barycentric scalar **b2** which represents a weighting factor towards the second vector of the 3d triangle.
  - amount2: Barycentric scalar **b3** which represents a weighting factor towards the third vector of the 3d triangle.
  - result: The cartesian translation of barycentric coordinates as an `inout` parameter.

### `catmullRom(_:_:_:_:amount:)`

Creates a new `Vector3` that contains the Catmull Rom interpolation of the specified vectors.

``` swift
static func catmullRom(_ value1: Vector3, _ value2: Vector3, _ value3: Vector3, _ value4: Vector3, amount: Float) -> Vector3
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

Creates a new `Vector3` that contains the Catmull Rom interpolation of the specified vectors.

``` swift
static func catmullRom(_ value1: Vector3, _ value2: Vector3, _ value3: Vector3, _ value4: Vector3, amount: Float, result: inout Vector3)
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
func clamped(between min: Vector3, and max: Vector3) -> Vector3
```

#### Parameters

  - min: The minimum component values.
  - max: The maximum component values.

#### Returns

The clamped vector.

### `clamp(between:and:)`

Clamp the components of the vector within a specified range.

``` swift
mutating func clamp(between min: Vector3, and max: Vector3)
```

#### Parameters

  - min: The minimum component values.
  - max: The maximum component values.

### `cross(_:_:)`

Computes the cross product of two vectors.

``` swift
static func cross(_ value1: Vector3, _ value2: Vector3) -> Vector3
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.

#### Returns

The cross product of the two vectors.

### `cross(_:_:result:)`

Computes the cross product of two vectors.

``` swift
static func cross(_ value1: Vector3, _ value2: Vector3, result: inout Vector3)
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - result: The cross product of the two vectors as an `inout` parameter.

### `cross(_:)`

Computes the cross product of this and an other vector.

``` swift
func cross(_ other: Vector3) -> Vector3
```

#### Parameters

  - other: The second vector.

#### Returns

The cross product of the two vectors.

### `distance(_:_:)`

Returns the distance between two vectors.

``` swift
static func distance(_ value1: Vector3, _ value2: Vector3) -> Float
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.

#### Returns

The distance between two vectors

### `distance(_:_:result:)`

Returns the distance between two vectors.

``` swift
static func distance(_ value1: Vector3, _ value2: Vector3, result: inout Float)
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - result: The distance between two vectors as an `inout` parameter.

### `distanceSquared(_:_:)`

Returns the squared distance between two vectors.

``` swift
static func distanceSquared(_ value1: Vector3, _ value2: Vector3) -> Float
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.

#### Returns

The squared distance between two vectors.

### `distanceSquared(_:_:result:)`

Returns the squared distance between two vectors.

``` swift
static func distanceSquared(_ value1: Vector3, _ value2: Vector3, result: inout Float)
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - result: The squared distance between two vectors as an `inout` parameter.

### `dot(_:_:)`

Returns the dot product of two vectors.

``` swift
static func dot(_ value1: Vector3, _ value2: Vector3) -> Float
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.

#### Returns

The dot product of the two vectors.

### `dot(_:_:result:)`

Returns the dot product of two vectors.

``` swift
static func dot(_ value1: Vector3, _ value2: Vector3, result: inout Float)
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - result: The dot product of the two vectors as an `inout` parameter.

### `hermite(_:tangent1:_:tangent2:amount:)`

Creates a new `Vector3` that contains a hermite spline interpolation.

``` swift
static func hermite(_ value1: Vector3, tangent1: Vector3, _ value2: Vector3, tangent2: Vector3, amount: Float) -> Vector3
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

Creates a new `Vector3` that contains a hermite spline interpolation.

``` swift
static func hermite(_ value1: Vector3, tangent1: Vector3, _ value2: Vector3, tangent2: Vector3, amount: Float, result: inout Vector3)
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
static func lerp(_ value1: Vector3, _ value2: Vector3, amount: Float) -> Vector3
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
static func lerp(_ value1: Vector3, _ value2: Vector3, amount: Float, result: inout Vector3)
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
static func lerpPrecise(_ value1: Vector3, _ value2: Vector3, amount: Float) -> Vector3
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
static func lerpPrecise(_ value1: Vector3, _ value2: Vector3, amount: Float, result: inout Vector3)
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - amount: Weighting value (between 0.0 and 1.0).
  - result: The result of the linear interpolation of the specified vectors as an `inout` parameter.

### `max(_:_:)`

Returns a vector that contains the maximal component values from two vectors.

``` swift
static func max(_ value1: Vector3, _ value2: Vector3) -> Vector3
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.

#### Returns

A Vector containing the maximal components from each source vector.

### `max(_:_:result:)`

Returns a vector that contains the maximal component values from two vectors.

``` swift
static func max(_ value1: Vector3, _ value2: Vector3, result: inout Vector3)
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - result: A Vector containing the maximal components from each source vector as an `inout` parameter.

### `min(_:_:)`

Returns a vector that contains the minimal component values from two vectors.

``` swift
static func min(_ value1: Vector3, _ value2: Vector3) -> Vector3
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.

#### Returns

A Vector containing the minimal components from each source vector.

### `min(_:_:result:)`

Returns a vector that contains the minimal component values from two vectors.

``` swift
static func min(_ value1: Vector3, _ value2: Vector3, result: inout Vector3)
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - result: A Vector containing the minimal components from each source vector as an `inout` parameter.

### `reflect(by:)`

Creates a new vector that contains the reflected vector of this vector and the provided normal.

``` swift
func reflect(by normal: Vector3) -> Vector3
```

#### Parameters

  - normal: Reflection normal.

#### Returns

Reflected vector.

### `smoothStep(_:_:amount:)`

Creates a vector that contains the cubic interpolation of the specified vectors.

``` swift
static func smoothStep(_ value1: Vector3, _ value2: Vector3, amount: Float) -> Vector3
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
static func smoothStep(_ value1: Vector3, _ value2: Vector3, amount: Float, result: inout Vector3)
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - amount: Weighting value (between 0.0 and 1.0).
  - result: The result of the cubic interpolation of the specified vectors as an `inout` parameter.

### `-(vector:)`

Inverts the values in the `Vector3`.

``` swift
@inlinable static prefix func -(vector: Vector3) -> Vector3
```

#### Parameters

  - vector: Source `Vector3` on the right of the negative sign.

#### Returns

Result of the inversion.

### `+(left:right:)`

Adds two vectors.

``` swift
@inlinable static func +(left: Vector3, right: Vector3) -> Vector3
```

#### Parameters

  - left: Source `Vector3` on the left of the plus sign.
  - right: Source `Vector3` on the right of the plus\] sign.

#### Returns

Sum of the vectors.

### `-(left:right:)`

Subtracts a `Vector3` from a `Vector3`.

``` swift
@inlinable static func -(left: Vector3, right: Vector3) -> Vector3
```

#### Parameters

  - left: Source `Vector3` on the left of the minus sign.
  - right: Source `Vector3` on the right of the minus sign.

#### Returns

Result of the vector subtraction.

### `*(left:right:)`

Multiplies the components of two `Vector3`s by each other.

``` swift
@inlinable static func *(left: Vector3, right: Vector3) -> Vector3
```

#### Parameters

  - left: Source `Vector3` on the left of the multiplication sign.
  - right: Source `Vector3` on the right of the multiplication sign.

#### Returns

Result of the vector multiplication.

### `*(left:right:)`

Multiplies the components of a`Vector3` by a scalar.

``` swift
@inlinable static func *(left: Vector3, right: Float) -> Vector3
```

#### Parameters

  - left: Source `Vector3` on the left of the multiplication sign.
  - right: Scalar value on the right of the multiplication sign.

#### Returns

Result of the vector multiplication by a scalar.

### `*(left:right:)`

Multiplies the components of a`Vector3` by a scalar.

``` swift
@inlinable static func *(left: Float, right: Vector3) -> Vector3
```

#### Parameters

  - left: Scalar value on the left of the multiplication sign.
  - right: Source `Vector3` on the right of the multiplication sign.

#### Returns

Result of the vector multiplication by a scalar.

### `/(left:right:)`

Divides the components of two `Vector3`s by each other.

``` swift
@inlinable @inline(__always) static func /(left: Vector3, right: Vector3) -> Vector3
```

#### Parameters

  - left: Source `Vector3` on the left of the division sign.
  - right: Source `Vector3` on the right of the division sign.

#### Returns

Result of the vector division.

### `/(left:right:)`

Divides the components of a`Vector3` by a scalar.

``` swift
@inlinable @inline(__always) static func /(left: Vector3, right: Float) -> Vector3
```

#### Parameters

  - left: Source `Vector3` on the left of the division sign.
  - right: Scalar value on the right of the division sign.

#### Returns

Result of the vector division by a scalar.
