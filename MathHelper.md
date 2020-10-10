# MathHelper

Contains commonly used values and mathematical operations

``` swift
public final class MathHelper
```

## Properties

### `e`

Represents the mathematical constant e (`2.71828175`).

``` swift
let e: Float
```

### `log10E`

Represents the log base ten of e (`0.4342945`).

``` swift
let log10E: Float = 0.4342945
```

### `log2E`

Represents the log base two of e (`1.442695`).

``` swift
let log2E: Float = 1.442695
```

### `pi`

Represents the value of pi (`3.14159274`).

``` swift
let pi: Float
```

### `piOver2`

Represents the value of pi divided by two (`1.57079637`).

``` swift
let piOver2: Float = Float(Float64.pi) / 2.0
```

### `piOver4`

Represents the value of pi divided by 4 (`0.7853982`).

``` swift
let piOver4: Float = Float(Float64.pi) / 4.0
```

### `twoPi`

Represents the value of pi times two (`6.28318548`).

``` swift
let twoPi: Float = Float(Float64.pi) * 2.0
```

### `tau`

Represents the value of pi times two (`6.28318548`).
This is an alias of twoPi.

``` swift
let tau: Float = twoPi
```

## Methods

### `barycentric(_:_:_:amount1:amount2:)`

Returns the Cartesian coordinate for one axis of a point that is defined by a given triangle and two normalized barycentric (areal) coordinates.

``` swift
public static func barycentric(_ value1: Float, _ value2: Float, _ value3: Float, amount1: Float, amount2: Float) -> Float
```

#### Parameters

  - value1: The coordinate on one axis of vertex 1 of the defining triangle.
  - value2: The coordinate on the same axis of vertex 2 of the defining triangle.
  - value3: The coordinate on the same axis of vertex 3 of the defining triangle.
  - amount1: The normalized barycentric (areal) coordinate b2, equal to the weighting factor for vertex 2, the coordinate of which is specified in `value2`.
  - amount2: The normalized barycentric (areal) coordinate b3, equal to the weighting factor for vertex 3, the coordinate of which is specified in `value3`.

#### Returns

Cartesian coordinate of the specified point with respect to the axis being used.

### `catmullRom(_:_:_:_:amount:)`

Performs a Catmull-Rom interpolation using the specified positions.

``` swift
public static func catmullRom(_ value1: Float, _ value2: Float, _ value3: Float, _ value4: Float, amount: Float) -> Float
```

#### Parameters

  - value1: The first position in the interpolation.
  - value2: The second position in the interpolation.
  - value3: The third position in the interpolation.
  - value4: The fourth position in the interpolation.
  - amount: Weighting factor

#### Returns

A position that is the result of the Catmull-Rom interpolation.

### `clamp(_:min:max:)`

Restricts a value to be within a specified range.

``` swift
public static func clamp(_ value: Float, min: Float, max: Float) -> Float
```

#### Parameters

  - value: The value to clamp.
  - min: The minimum value. If `value` is less than `min`, `min` will be returned.
  - max: The maximum value. If `value` is greater than `max`, `max` will be returned.

#### Returns

The clamped value.

### `clamp(_:min:max:)`

Restricts a value to be within a specified range.

``` swift
public static func clamp(_ value: Int, min: Int, max: Int) -> Int
```

#### Parameters

  - value: The value to clamp.
  - min: The minimum value. If `value` is less than `min`, `min` will be returned.
  - max: The maximum value. If `value` is greater than `max`, `max` will be returned.

#### Returns

The clamped value.

### `distance(_:_:)`

Calculates the absolute value of the difference of two values.

``` swift
public static func distance(_ value1: Float, _ value2: Float) -> Float
```

#### Parameters

  - value1: Source value.
  - value2: Source value.

#### Returns

Distance between the two values.

### `hermite(_:tangent1:_:tangent2:amount:)`

Performs a Hermite spline interpolation.

``` swift
public static func hermite(_ value1: Float, tangent1: Float, _ value2: Float, tangent2: Float, amount: Float) -> Float
```

#### Parameters

  - value1: Source position.
  - tangent1: Source tangent.
  - value2: Destination position.
  - tangent2: Destination tangent.
  - amount: Weighting factor.

#### Returns

The result of the Hermite spline interpolation.

### `lerp(_:_:amount:)`

Linearly interpolates between two values.

``` swift
public static func lerp(_ value1: Float, _ value2: Float, amount: Float) -> Float
```

> 

``` 
value1 + (value2 - value1) * amount
```

Passing `amount` a value of 0 will cause `value1` to be returned, a value of 1 will cause `value2` to be returned.

See `lerpPrecise()` for a less efficient version with more precision around edge cases.

#### Parameters

  - value1: Source value.
  - value2: Destination value.
  - amount: Value between 0 and 1 indicating the weight of `value2`.

#### Returns

Interpolated value.

### `lerpPrecise(_:_:amount:)`

Linearly interpolates between two values.
This method is a less efficient, more precise version of `lerp()`.
See remarks for more info.

``` swift
public static func lerpPrecise(_ value1: Float, _ value2: Float, amount: Float) -> Float
```

> 

``` 
((1 - amount) * value1) + (value2 * amount)
```

Passing `amount` a value of 0 will cause `value1` to be returned, a value of 1 will cause `value2` to be returned.
This method does not have the floating point precision issuea that `lerp()` has.
i.e. If there is a big gap between `value1` and `value2` in magnitude (e.g. `value1=10000000000000000, value2=1`),
right at the edge of the interpolation range (`amount=1`), `lerp()` will return 0 (whereas it should return 1).
This also holds for `value1=10^17, value2=10; value1=10^18, value2=10^2...` and so on.

For an in depth explanation of the issue, see below references:

[Relevant Wikipedia Article](https://en.wikipedia.org/wiki/Linear_interpolation#Programming_language_support)

[Relevant StackOverflow Answer](http://stackoverflow.com/questions/4353525/floating-point-linear-interpolation#answer-23716956)

#### Parameters

  - value1: Source value.
  - value2: Destination value.
  - amount: Value between 0 and 1 indicating the weight of `value2`.

#### Returns

Interpolated value.

### `smoothStep(_:_:amount:)`

Interpolates between two values using a cubic equation.

``` swift
public static func smoothStep(_ value1: Float, _ value2: Float, amount: Float) -> Float
```

#### Parameters

  - value1: Source value.
  - value2: Destination value.
  - amount: Weighting value.

#### Returns

Interpolated value.

### `wrapAngle(_:)`

Reduces a given angle to a value between π and -π.

``` swift
public static func wrapAngle(_ angle: Float) -> Float
```

#### Parameters

  - angle: The angle to reduce, in radians.

#### Returns

The new angle, in radians.
