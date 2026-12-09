---
title: Symbolic functions
description: The symbolic operations simplify, expand, factor, derivative, solve and rearrange, one entry each with signature, parameters, returns, errors and an example. Integrate, symbolic and numerical, is in the functions reference.
tableOfContents:
  minHeadingLevel: 2
  maxHeadingLevel: 2
---

For how these behave on a calcsheet, including the substitution rules, the arrow spelling and the toolbar, see [Symbolic maths](/guides/symbolic-maths/). One more, `integrate`, is a formula without limits and a number with them, so its entry is with the other functions: [integrate](/reference/functions/#integrate).

## simplify

```text
simplify(expression)
expression → simplify
expression →
```

Simplifies an expression: collects like terms, cancels factors common to a numerator and denominator, applies the trigonometric, exponential and logarithm identities, and keeps roots exact. Names the sheet defines above the block are substituted in first; the result stays an expression while anything in it is unknown, and becomes a value once nothing is.

### Parameters

| Parameter | Meaning |
| :-- | :-- |
| `expression` | Any expression. Sheet-defined names in it are substituted: plain numbers as constants, your own functions by their bodies. A name holding units, a matrix or another symbolic result stays as a symbol. |

### Returns

The simplified expression, or its value once every name in it is defined. No sign is assumed for a name, so $\sqrt{x^2}$ simplifies to $\left|x\right|$, not $x$. The answer is checked numerically against the expression before it is shown; if the check fails, a plainer simplification that mostly collects like terms is shown instead.

### Errors

| Message | When |
| :-- | :-- |
| *simplify expects 1 argument: simplify(expression)* | Wrong number of arguments |
| *A definition used here refers to itself, so it cannot be worked out symbolically* | A function in the expression refers to itself, or definitions nest more than eight deep |

### Example

$$
\operatorname{simplify}\left(2x + 3x\right) = 5x
$$

$$
\operatorname{simplify}\left(\frac{x^2 + 2x + 1}{x + 1}\right) = x + 1
$$

$$
\operatorname{simplify}\left(\sin^2 x + \cos^2 x\right) = 1
$$

## expand

```text
expand(expression)
expression → expand
```

Multiplies out brackets and powers of sums, and collects the terms that result. Substitution and evaluation behave as for `simplify`.

### Parameters

| Parameter | Meaning |
| :-- | :-- |
| `expression` | Any expression. Sheet-defined names are substituted as for `simplify`. |

### Returns

The expanded expression, or its value once every name in it is defined. The answer is checked numerically against the expression before it is shown; if the check fails, the brackets are multiplied out without collecting terms that mix two names.

### Errors

| Message | When |
| :-- | :-- |
| *expand expects 1 argument: expand(expression)* | Wrong number of arguments |
| *A definition used here refers to itself, so it cannot be worked out symbolically* | A function in the expression refers to itself, or definitions nest more than eight deep |

### Example

$$
\operatorname{expand}\left(\left(x + 1\right)^3\right) = x^3 + 3x^2 + 3x + 1
$$

$$
\operatorname{expand}\left(\left(x + y\right)\left(x - y\right)\right) = x^2 - y^2
$$

## factor

```text
factor(expression)
expression → factor
```

Factorises a polynomial over the rational numbers: a common factor is taken out, a repeated factor is gathered into a power, and a factor with no real roots is kept as a quadratic. Substitution and evaluation behave as for `simplify`.

### Parameters

| Parameter | Meaning |
| :-- | :-- |
| `expression` | A polynomial. Sheet-defined names are substituted as for `simplify`. |

### Returns

The factorised expression, or its value once every name in it is defined. A leading coefficient is taken out in front, so $6x^2 - x - 2$ gives $6\left(x - \tfrac{2}{3}\right)\left(x + \tfrac{1}{2}\right)$. A polynomial with no factors over the rationals, such as $x^2 - 2$, is returned unfactored, as is anything that is not a polynomial. In more than one variable only a difference of two squares, a perfect square and a numeric common factor are found. A fraction is not factorised; `simplify` cancels its common factors instead. The answer is checked numerically against the expression before it is shown; if the check fails, the expression is returned as written.

### Errors

| Message | When |
| :-- | :-- |
| *factor expects 1 argument: factor(expression)* | Wrong number of arguments |
| *A definition used here refers to itself, so it cannot be worked out symbolically* | A function in the expression refers to itself, or definitions nest more than eight deep |

### Example

$$
\operatorname{factor}\left(x^2 - 4\right) = \left(x - 2\right)\left(x + 2\right)
$$

$$
\operatorname{factor}\left(x^4 + 4\right) = \left(x^2 - 2x + 2\right)\left(x^2 + 2x + 2\right)
$$

$$
\operatorname{factor}\left(x^3 + 3x^2 + 3x + 1\right) = \left(x + 1\right)^3
$$

## derivative

```text
derivative(expression, variable)
expression → derivative, variable
```

Differentiates `expression` with respect to `variable`, applying the chain rule. The variable is shielded from substitution, staying symbolic even when the sheet defines it, and its definition, if any, is applied to the result afterwards.

### Parameters

| Parameter | Meaning |
| :-- | :-- |
| `expression` | Any expression. Sheet-defined names are substituted as for `simplify`, except `variable`. |
| `variable` | A plain name. Shielded from substitution. |

### Returns

The derivative as an expression, or its value once nothing in it is unknown. Assigned to a function, $g(x) := \operatorname{derivative}(f(x),\, x)$, the result is a genuinely callable function.

### Errors

| Message | When |
| :-- | :-- |
| *derivative expects 2 arguments: derivative(expression, variable)* | Wrong number of arguments |
| *derivative expects a variable name as its last argument, as in derivative(expression, x)* | The last argument is not a plain name, or the toolbar's placeholder is still empty |
| *A definition used here refers to itself, so it cannot be worked out symbolically* | A function in the expression refers to itself, or definitions nest more than eight deep |

### Example

$$
\operatorname{derivative}\left(\sin\left(x^2\right),\; x\right) = 2x\cos\left(x^2\right)
$$

With $x := 5$ defined above the block, the variable is still differentiated symbolically and the definition applied afterwards:

$$
\operatorname{derivative}\left(x^3,\; x\right) = 75
$$

## solve

```text
solve(equation, variable)
expression → solve, variable
```

Finds every root of a polynomial equation in `variable`. The equation may be written as an equation ($x^2 = 4$) or as an expression taken as equal to zero ($x^2 - 4$).

### Parameters

| Parameter | Meaning |
| :-- | :-- |
| `equation` | A polynomial in `variable` of degree 1, 2 or 3, with no other unknown left once sheet-defined names are substituted. |
| `variable` | A plain name. Shielded from substitution. |

### Returns

A vector of every root: the real roots in ascending order, followed by any complex roots.

### Errors

| Message | When |
| :-- | :-- |
| *solve expects 2 arguments: solve(equation, variable)* | Wrong number of arguments |
| *solve expects a variable name as its last argument, as in solve(expression, x)* | The last argument is not a plain name, or the toolbar's placeholder is still empty |
| *solve has no closed form for this equation in x — to find a root numerically over a bracket, use root(f, a, b)* | Not a polynomial of degree 1–3 |
| *solve can only work out x when it is the only unknown left* | Another unknown remains after substitution |
| *solve found no root for x* | The equation has no root |
| *A definition used here refers to itself, so it cannot be worked out symbolically* | A function in the equation refers to itself, or definitions nest more than eight deep |

### Example

$$
\operatorname{solve}\left(x^2 - 4,\; x\right) = \begin{bmatrix} -2 & 2 \end{bmatrix}
$$

$\operatorname{solve}\left(x^2 = 4,\; x\right)$ gives the same result.

## rearrange

```text
rearrange(f, parameter)
rearrange(f, parameter, n)
rearrange(f, parameter, true)
rearrange(f, parameter, n, true)
```

Makes one parameter of a function you have defined the subject of its formula. The formula is written in the function's own name, which stands for its value, and its other parameters, so it is used as the right-hand side of a new function that takes those as its parameters.

### Parameters

| Parameter | Meaning |
| :-- | :-- |
| `f` | One of the sheet's own functions, defined above the block, by name alone: `z`, not `z(x, y)`. |
| `parameter` | The parameter of `f` to make the subject. A plain name. |
| `n` | Optional. Which solution to take when there are several: a whole number from 1, with the solutions counted smallest first. |
| `true` | Optional, always last. Shows the working in place of the formula. |

### Returns

The formula for `parameter`, as an expression. As the whole right-hand side of a function definition it defines that function, and the formula is shown beside the definition. The new function's parameters must include every name in the formula, in any order. On its own the call shows the formula and defines nothing.

The function it defines is an ordinary one: it follows `f` when `f` changes, accepts values with units, and can be used in the other symbolic operations.

Complex solutions are left out, so a cube has one solution and a square two. Each formula is checked numerically against `f` before it is shown. A formula reached by undoing a square root or a trigonometric function holds only where `f` has a solution: $y = z^2 - x$ from $z = \sqrt{x + y}$ is right for $z \ge 0$.

With `true` last, the block shows the working: the function's formula, one line for each operation undone, and `parameter` on its own. The steps are shown where `parameter` appears once in the formula; where it appears more than once, the working is the first and last of those lines. The function defined is the same either way.

### Errors

| Message | When |
| :-- | :-- |
| *rearrange expects 2 arguments, rearrange(function, parameter), then a number to choose between several solutions, rearrange(function, parameter, 2), and true last to show the working: rearrange(function, parameter, true)* | Wrong number of arguments, or the number and `true` in the wrong order |
| *rearrange takes a function by its name, without its brackets, as in rearrange(z, x)* | The first argument is written with its brackets, or is not a name |
| *rearrange expects the parameter to make the subject as its second argument, as in rearrange(z, x)* | The second argument is not a plain name |
| *q is not a function the sheet defines above this — rearrange works on one of the sheet's own functions, by name, as in rearrange(f, x)* | The first argument names a variable, a built-in function, or nothing defined above the block |
| *t is not a parameter of z(x, y)* | The second argument is not one of the function's parameters |
| *rearrange(z, y) is a formula in z and x, so the function it defines takes those as its parameters: y(z, x) := rearrange(z, y)* | The function being defined does not take every name in the formula as a parameter |
| *y has 2 solutions: 1: -sqrt(f / x), 2: sqrt(f / x) — write rearrange(f, y, 2) to choose one* | There are several solutions and no number chooses one |
| *y has 2 solutions here, so the third argument is a whole number from 1 to 2* | The number names no solution |
| *y has one solution here, so rearrange needs no number to choose it* | A number other than 1 is given where there is one solution |
| *rearrange cannot make y the subject of h — h(x, y) does not use y* | The function's formula does not contain the parameter |
| *rearrange cannot make y the subject of h — it cannot undo if(…)* | The parameter is inside a function with no inverse here, such as `if`, `max` or `min` |
| *rearrange cannot make y the subject of h — for a value, search a range with root(f, a, b)* | No formula exists or none was found, as for $y + x \sin y$ |
| *A definition used here refers to itself, so it cannot be worked out symbolically* | A function in the formula refers to itself, or definitions nest more than eight deep |

### Example

$$
\begin{aligned}
z(x, y) &:= 2x + 2y \\
y(z, x) &:= \operatorname{rearrange}\left(z,\; y\right) = \frac{z}{2} - x \\
y(10, 2) &= 3
\end{aligned}
$$

Where there are two solutions, the number takes one:

$$
\begin{aligned}
f(x, y) &:= x \cdot y^2 \\
y(f, x) &:= \operatorname{rearrange}\left(f,\; y,\; 2\right) = \sqrt{\frac{f}{x}}
\end{aligned}
$$

With the working shown, $y(z, x) := \operatorname{rearrange}\left(z,\; y,\; \mathrm{true}\right)$ reads:

$$
\begin{aligned}
z &= 2 \cdot x + 2 \cdot y \\
z - 2 \cdot x &= 2 \cdot y \\
\frac{z - 2 \cdot x}{2} &= y \\
y &= \frac{z}{2} - x
\end{aligned}
$$
