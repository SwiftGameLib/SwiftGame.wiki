# Vector2

Describes a 2D vector

``` swift
public struct Vector2: Equatable, Codable, CustomDebugStringConvertible, Hashable
```

## Inheritance

`Codable`, `CustomDebugStringConvertible`, `Equatable`, `Hashable`

## Initializers

### `init(_:_:)`

Constructs a 2d vector with X and Y from two values.

``` swift
public init(_ x: Float, _ y: Float)
```

#### Parameters

  - x: The x coordinate in 2d space.
  - y: The x coordinate in 2d space.

### `init(_:)`

Constructs a 2D vector with X and Y set to the same value

``` swift
public init(_ value: Float)
```

#### Parameters

  - value: The x and y coordinates in 2d space.

## Properties

### `zero`

Returns a `Vector2` with components `0, 0`.

``` swift
let zero: Vector2
```

### `one`

Returns a `Vector2` with components `1, 1`.

``` swift
let one: Vector2
```

### `unitX`

Returns a `Vector2` with components `1, 0`.

``` swift
let unitX: Vector2
```

### `unitY`

Returns a `Vector2` with components `0, 1`.

``` swift
let unitY: Vector2
```

### `x`

The *x* coordinate of this `Vector2`.

``` swift
var x: Float
```

### `y`

The *y* coordinate of this `Vector2`.

``` swift
var y: Float
```

### `debugDescription`

``` swift
var debugDescription: String
```

### `ceiling`

Round the members of this `Vector2` towards positive infinity.

``` swift
var ceiling: Vector2
```

#### Returns

The rounded vector

### `floor`

Returns a new vector that contains the members of the original vector rounded towards negative infinity.

``` swift
var floor: Vector2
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
var normalized: Vector2
```

### `rounded`

Returns a vector containing the members of this vector rounded to the nearest integer.

``` swift
var rounded: Vector2
```

## Methods

### `barycentric(_:_:_:amount1:amount2:)`

Creates a new `Vector2` that contains the cartesian coordinates of a vector specified in barycentric coordinates and relative to a 2d triangle.

``` swift
static func barycentric(_ value1: Vector2, _ value2: Vector2, _ value3: Vector2, amount1: Float, amount2: Float) -> Vector2
```

#### Parameters

  - value1: The first vector of a 2d triangle.
  - value2: The second vector of a 2d triangle.
  - value3: The third vector of a 2d triangle.
  - amount1: Barycentric scalar **b2** which represents a weighting factor towards the second vector of the 2d triangle.
  - amount2: Barycentric scalar **b3** which represents a weighting factor towards the third vector of the 2d triangle.

#### Returns

The cartesian translation of barycentric coordinates.

### `barycentric(_:_:_:amount1:amount2:result:)`

Creates a new `Vector2` that contains the cartesian coordinates of a vector specified in barycentric coordinates and relative to a 2d triangle.

``` swift
static func barycentric(_ value1: Vector2, _ value2: Vector2, _ value3: Vector2, amount1: Float, amount2: Float, result: inout Vector2)
```

#### Parameters

  - value1: The first vector of a 2d triangle.
  - value2: The second vector of a 2d triangle.
  - value3: The third vector of a 2d triangle.
  - amount1: Barycentric scalar **b2** which represents a weighting factor towards the second vector of the 2d triangle.
  - amount2: Barycentric scalar **b3** which represents a weighting factor towards the third vector of the 2d triangle.
  - result: The cartesian translation of barycentric coordinates as an `inout` parameter.

### `catmullRom(_:_:_:_:amount:)`

Creates a new `Vector2` that contains the Catmull Rom interpolation of the specified vectors.

``` swift
static func catmullRom(_ value1: Vector2, _ value2: Vector2, _ value3: Vector2, _ value4: Vector2, amount: Float) -> Vector2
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

Creates a new `Vector2` that contains the Catmull Rom interpolation of the specified vectors.

``` swift
static func catmullRom(_ value1: Vector2, _ value2: Vector2, _ value3: Vector2, _ value4: Vector2, amount: Float, result: inout Vector2)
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
func clamped(between min: Vector2, and max: Vector2) -> Vector2
```

#### Parameters

  - min: The minimum component values.
  - max: The maximum component values.

#### Returns

The clamped vector.

### `clamp(between:and:)`

Clamp the components of the vector within a specified range.

``` swift
mutating func clamp(between min: Vector2, and max: Vector2)
```

#### Parameters

  - min: The minimum component values.
  - max: The maximum component values.

### `distance(_:_:)`

Returns the distance between two vectors.

``` swift
static func distance(_ value1: Vector2, _ value2: Vector2) -> Float
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.

#### Returns

The distance between two vectors

### `distance(_:_:result:)`

Returns the distance between two vectors.

``` swift
static func distance(_ value1: Vector2, _ value2: Vector2, result: inout Float)
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - result: The distance between two vectors as an `inout` parameter.

### `distanceSquared(_:_:)`

Returns the squared distance between two vectors.

``` swift
static func distanceSquared(_ value1: Vector2, _ value2: Vector2) -> Float
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.

#### Returns

The squared distance between two vectors.

### `distanceSquared(_:_:result:)`

Returns the squared distance between two vectors.

``` swift
static func distanceSquared(_ value1: Vector2, _ value2: Vector2, result: inout Float)
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - result: The squared distance between two vectors as an `inout` parameter.

### `dot(_:_:)`

Returns the dot product of two vectors.

``` swift
static func dot(_ value1: Vector2, _ value2: Vector2) -> Float
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.

#### Returns

The dot product of the two vectors.

### `dot(_:_:result:)`

Returns the dot product of two vectors.

``` swift
static func dot(_ value1: Vector2, _ value2: Vector2, result: inout Float)
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - result: The dot product of the two vectors as an `inout` parameter.

### `hermite(_:tangent1:_:tangent2:amount:)`

Creates a new `Vector2` that contains a hermite spline interpolation.

``` swift
static func hermite(_ value1: Vector2, tangent1: Vector2, _ value2: Vector2, tangent2: Vector2, amount: Float) -> Vector2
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

Creates a new `Vector2` that contains a hermite spline interpolation.

``` swift
static func hermite(_ value1: Vector2, tangent1: Vector2, _ value2: Vector2, tangent2: Vector2, amount: Float, result: inout Vector2)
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
static func lerp(_ value1: Vector2, _ value2: Vector2, amount: Float) -> Vector2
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
static func lerp(_ value1: Vector2, _ value2: Vector2, amount: Float, result: inout Vector2)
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
static func lerpPrecise(_ value1: Vector2, _ value2: Vector2, amount: Float) -> Vector2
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
static func lerpPrecise(_ value1: Vector2, _ value2: Vector2, amount: Float, result: inout Vector2)
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - amount: Weighting value (between 0.0 and 1.0).
  - result: The result of the linear interpolation of the specified vectors as an `inout` parameter.

### `max(_:_:)`

Returns a vector that contains the maximal component values from two vectors.

``` swift
static func max(_ value1: Vector2, _ value2: Vector2) -> Vector2
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.

#### Returns

A Vector containing the maximal components from each source vector.

### `max(_:_:result:)`

Returns a vector that contains the maximal component values from two vectors.

``` swift
static func max(_ value1: Vector2, _ value2: Vector2, result: inout Vector2)
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - result: A Vector containing the maximal components from each source vector as an `inout` parameter.

### `min(_:_:)`

Returns a vector that contains the minimal component values from two vectors.

``` swift
static func min(_ value1: Vector2, _ value2: Vector2) -> Vector2
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.

#### Returns

A Vector containing the minimal components from each source vector.

### `min(_:_:result:)`

Returns a vector that contains the minimal component values from two vectors.

``` swift
static func min(_ value1: Vector2, _ value2: Vector2, result: inout Vector2)
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - result: A Vector containing the minimal components from each source vector as an `inout` parameter.

### `reflect(by:)`

Creates a new vector that contains the reflected vector of this vector and the provided normal.

``` swift
func reflect(by normal: Vector2) -> Vector2
```

#### Parameters

  - normal: Reflection normal.

#### Returns

Reflected vector.

### `smoothStep(_:_:amount:)`

Creates a vector that contains the cubic interpolation of the specified vectors.

``` swift
static func smoothStep(_ value1: Vector2, _ value2: Vector2, amount: Float) -> Vector2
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
static func smoothStep(_ value1: Vector2, _ value2: Vector2, amount: Float, result: inout Vector2)
```

#### Parameters

  - value1: The first vector.
  - value2: The second vector.
  - amount: Weighting value (between 0.0 and 1.0).
  - result: The result of the cubic interpolation of the specified vectors as an `inout` parameter.

### `-(vector:)`

Inverts the values in the `Vector2`.

``` swift
@inlinable static prefix func -(vector: Vector2) -> Vector2
```

#### Parameters

  - vector: Source `Vector2` on the right of the negative sign.

#### Returns

Result of the inversion.

### `+(left:right:)`

Adds two vectors.

``` swift
@inlinable static func +(left: Vector2, right: Vector2) -> Vector2
```

#### Parameters

  - left: Source `Vector2` on the left of the plus sign.
  - right: Source `Vector2` on the right of the plus\] sign.

#### Returns

Sum of the vectors.

### `-(left:right:)`

Subtracts a `Vector2` from a `Vector2`.

``` swift
@inlinable static func -(left: Vector2, right: Vector2) -> Vector2
```

#### Parameters

  - left: Source `Vector2` on the left of the minus sign.
  - right: Source `Vector2` on the right of the minus sign.

#### Returns

Result of the vector subtraction.

### `*(left:right:)`

Multiplies the components of two `Vector2`s by each other.

``` swift
@inlinable static func *(left: Vector2, right: Vector2) -> Vector2
```

#### Parameters

  - left: Source `Vector2` on the left of the multiplication sign.
  - right: Source `Vector2` on the right of the multiplication sign.

#### Returns

Result of the vector multiplication.

### `*(left:right:)`

Multiplies the components of a`Vector2` by a scalar.

``` swift
@inlinable static func *(left: Vector2, right: Float) -> Vector2
```

#### Parameters

  - left: Source `Vector2` on the left of the multiplication sign.
  - right: Scalar value on the right of the multiplication sign.

#### Returns

Result of the vector multiplication by a scalar.

### `*(left:right:)`

Multiplies the components of a`Vector2` by a scalar.

``` swift
@inlinable static func *(left: Float, right: Vector2) -> Vector2
```

#### Parameters

  - left: Scalar value on the left of the multiplication sign.
  - right: Source `Vector2` on the right of the multiplication sign.

#### Returns

Result of the vector multiplication by a scalar.

### `/(left:right:)`

Divides the components of two `Vector2`s by each other.

``` swift
@inlinable @inline(__always) static func /(left: Vector2, right: Vector2) -> Vector2
```

#### Parameters

  - left: Source `Vector2` on the left of the division sign.
  - right: Source `Vector2` on the right of the division sign.

#### Returns

Result of the vector division.

### `/(left:right:)`

Divides the components of a`Vector2` by a scalar.

``` swift
@inlinable @inline(__always) static func /(left: Vector2, right: Float) -> Vector2
```

#### Parameters

  - left: Source `Vector2` on the left of the division sign.
  - right: Scalar value on the right of the division sign.

#### Returns

Result of the vector division by a scalar.
