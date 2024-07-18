If you're reading this, then I am sorry because you are probably trying to understand Road Runner's dual numbers and how it relates to our custom `Polar2dDual` and `DualNum.atan()` implementations. You're in for a ride of Calculus, lengthy equations, and 🇫🇷🥖. I'll try to keep it short and to the point, linking to appropriate documentation and resources. Good luck.

## What are dual numbers?

[Wikipedia](https://en.wikipedia.org/wiki/Dual_number)

Dual numbers are a number system similar to imaginary numbers. While imaginary numbers are defined as $a + bi$ where $i = \sqrt{-1}$, dual numbers are defined as $a + b\varepsilon$ where $\varepsilon^2 = 0$ and $\varepsilon \ne 0$.

Unfortunately, this information has little applicability to robotics. In fact, the only property of dual numbers that you really need to know is this:

$$f(a + b\varepsilon) = f(a) + bf'(a)\varepsilon$$

In other words, calculating $f(a + b\varepsilon)$ will automatically calculate the derivative (slope) $f'(a)$ for the coefficient $b$. **You can calculate the value and the derivative at the same time.** (This is known as automatic differentiation.)

Road Runner specifically implements higher-order dual numbers (which should be honestly named triple numbers and quadruple numbers, but I digress). This means that Road Runner's `DualNum` internally stores a `DoubleArray` of up to 4 numbers, or up to the third derivative.

## Why are dual numbers useful?

Road Runner uses dual numbers to apply a transformation to the position $x$ of the robot and automatically calculate the velocity $v$, acceleration $a$, and jerk $j$, since each is the derivative of the prior.

## Automatic differentiation

[Wikipedia](https://en.wikipedia.org/wiki/Automatic_differentiation)

By now you hopefully understand what dual numbers are and why we use them. Now, it is time to learn how to implement them.

Note that I will be using [Lagrange's notation](https://en.wikipedia.org/wiki/Notation_for_differentiation#Lagrange's_notation), so $f'(x)$ is the first derivative of $x$, $f''(x)$ is the second, and so on.

### Rules

To begin, you must know 3 rules:

$$(f(x) + g(x))' = f'(x) + g'(x)$$

The sum rule lets you distribute the derivative to functions that are being summed together.

$$(f(x) \cdot g(x))' = f'(x) \cdot g(x) + f(x) \cdot g'(x)$$

The product rule says that the derivative of two functions can be found by adding two products, where each function takes turns being a derivative.

$$f(g(x)) = f'(g(x)) \cdot g'(x)$$

The chain rule says that the derivative of a function whose input is a function requires extracting that input and multiplying by the derivative of it.

### Theory

A function that transforms a dual number calculates the value of that function, then the derivative of that function, then the derivative of the derivative, and so on. To begin, let us define a dual number composed of $[x, x', x'', x''']$ and say we want to transform it with $f(x)$.

Calculating the first output $y$ is quite easy, because you just apply $f(x)$:

$$y \leftarrow f(x)$$

Calculating the second output $y'$ should also be simple: it's just $f'(x)$, right?

Well... not quite. See, what if you need to apply multiple functions to a dual number?

$$y = tan^{-1}(sin(x))$$

In this case, $tan^{-1}$ would actually be finding the derivative of another function $sin$, not a number! Because you can apply multiple functions to a dual number, you need to use the chain rule.

$$y' \leftarrow f'(x) \cdot x'$$

Thankfully, this weird behavior will not appear for the higher-order derivatives. In order to find the second derivative, you need to use the product rule:

$$y'' \leftarrow f''(x) \cdot x' + f'(x) \cdot x''$$

The third derivative is in a similar fashion, except you need to also use the sum rule:

$$y''' \leftarrow (f'''(x) \cdot x' + f''(x) \cdot x'') + (f''(x) \cdot x'' + f'(x) \cdot x''')$$

### Application

And now, let's put it into code! Let's implement inverse tangent $tan^{-1}$ for `DualNum`.

```kotlin
fun <Param> DualNum<Param>.atan(): DualNum<Param> {
```

To begin, let's implement an [extension function](https://kotlinlang.org/docs/extensions.html#extension-functions) named `atan()`. `Param` is a generic type that abstracts over what derivative is being being found, such as `Time`. It does not affect the logic and can be generally ignored.

```kotlin
val x = this.values().toDoubleArray()
val y = DoubleArray(x.size)

if (y.isEmpty()) return y.toDual()
```

Next, we define our input `x` and output `y` variables. They are both arrays of `Double`s of the same length, and `y` will eventually be returned as a `DualNum`. Note that `DualNum`s can have a size between 0 and 4, so there will be occasional `if` statements returning early if all required numbers have been calculated.

```kotlin
y[0] = kotlin.math.atan(x[0])

if (y.size == 1) return y.toDual()
```

And now we make our first calculation: a simple $y \leftarrow tan^{-1}(x)$.

```kotlin
val firstDeriv = 1 / (x[0].squared() + 1)
y[1] = firstDeriv * x[1]

if (y.size == 2) return y.toDual()
```

Now we calculate the first derivative $tan'^{-1}(x) = \frac{1}{x^2 + 1}$, then use the chain rule to find $y' \leftarrow tan'^{-1}(x) \cdot x'$.

```kotlin
val secondDeriv = (-2 * x[0]) / (x[0].squared() + 1).squared()
y[2] = secondDeriv * x[1] + firstDeriv * x[2]

if (y.size == 3) return y.toDual()
```

Next, we calculate the second derivative $tan''^{-1}(x) = \frac{-2x}{(x^2 + 1)^2}$ and use the product rule to find $y'' \leftarrow tan''^{-1}(x) \cdot x' + tan'^{-1}(x) \cdot x''$.

```kotlin
val thirdDeriv = (6 * x[0].squared() - 2) / (x[0].squared() + 1).cubed()
y[3] = thirdDeriv * x[1] + secondDeriv * x[2] + secondDeriv * x[2] + firstDeriv * x[3]

return y.toDual()
```

Finally, we calculate the third derivative $tan'''^{-1}(x) = \frac{6x^2 - 2}{(x^2 + 1)^3}$ and use both the sum and product rules to find $y''' \leftarrow tan'''^{-1}(x) \cdot x' + tan''^{-1}(x) \cdot x'' + tan''^{-1}(x) \cdot x'' + tan'^{-1}(x) \cdot x'''$.

And just like that, we did it! We created a working dual number function, which finished looks like this:

```kotlin
fun <Param> DualNum<Param>.atan(): DualNum<Param> {
    val x = this.values().toDoubleArray()
    val y = DoubleArray(x.size)

    if (y.isEmpty()) return y.toDual()

    // Constant value
    y[0] = kotlin.math.atan(x[0])
    if (y.size == 1) return y.toDual()

    // First derivative
    val firstDeriv = 1 / (x[0].squared() + 1)
    y[1] = firstDeriv * x[1]
    if (y.size == 2) return y.toDual()

    // Second derivative
    val secondDeriv = (-2 * x[0]) / (x[0].squared() + 1).squared()
    y[2] = secondDeriv * x[1] + firstDeriv * x[2]
    if (y.size == 3) return y.toDual()

    // Third derivative
    val thirdDeriv = (6 * x[0].squared() - 2) / (x[0].squared() + 1).cubed()
    y[3] = thirdDeriv * x[1] + secondDeriv * x[2] + secondDeriv * x[2] + firstDeriv * x[3]

    return y.toDual()
}
```