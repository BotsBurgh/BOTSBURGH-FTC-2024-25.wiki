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

### Theory

Note that I will be using [Lagrange's notation](https://en.wikipedia.org/wiki/Notation_for_differentiation#Lagrange's_notation), so $f'(x)$ is the first derivative of $x$, $f''(x)$ is the second, and so on.

To begin, you must know 3 rules:

#### The sum rule

$$(f(x) + g(x))' = f'(x) + g'(x)$$

The sum rule lets you distribute the derivative to functions that are being summed together.

#### The product rule

$$(f(x) \cdot g(x))' = f'(x) \cdot g(x) + f(x) \cdot g'(x)$$

The derivative of two functions can be found by adding two products, where each function takes turns being a derivative.

#### The chain rule

$$f(g(x)) = f'(g(x)) \cdot g'(x)$$

The derivative of a function whose input is a function requires extracting that input and multiplying by the derivative of it.