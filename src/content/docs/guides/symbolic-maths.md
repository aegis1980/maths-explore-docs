---
title: Symbolic maths
description: Rearrange, factorise, differentiate and integrate expressions instead of just evaluating them, with simplify, expand, factor, derivative, solve and integrate in both the function-call and Mathcad arrow spellings, and rearrange to make another quantity the subject of a formula.
---

Most maths blocks produce a number. The symbolic operations, `simplify`, `expand`, `factor`, `derivative`, `solve`, `integrate` and `rearrange`, produce **another expression** instead, so you can tidy algebra, factorise a polynomial, differentiate or integrate a formula, find the roots of an equation, or turn a formula round to make another quantity its subject, without working them out by hand.

A symbolic result is shown after the usual $=$, as maths rather than a figure. Type `derivative(x^3 + 2x, x)` and the block reads:

$$
\operatorname{derivative}\left(x^3 + 2x,\; x\right) = 3x^2 + 2
$$

## The two rules

Nearly everything about symbolic maths follows from two rules. Both exist so that symbolic results behave like the rest of your calcsheet rather than as a separate world.

### 1. Names you have defined are substituted

Anything the sheet defines **above** the block is substituted into the expression before the operation runs: plain values as constants, and your own functions by their definitions.

So with $a := 3$ earlier on the sheet:

$$
\operatorname{derivative}\left(a \cdot x^2,\; x\right) = 6x
$$

The one exception is **the variable the operation is about**, the $x$ in `derivative(…, x)`. That one stays symbolic even if the sheet gives it a value, which is what makes the result meaningful.

### 2. The result becomes a number once nothing is unknown

While anything in the result is still unknown, the result stays an expression. As soon as every name in it is defined, it is evaluated and behaves exactly like any other numeric result.

That is why the shielded variable does not cost you anything. With $x := 5$ above the block:

$$
\operatorname{derivative}\left(x^3,\; x\right) = 75
$$

The differentiation still happens on $x^3$, giving $3x^2$ rather than the derivative of the constant $125$, and only then is $x := 5$ applied, to give $3 \times 25$.

The same block therefore changes character depending on what is defined. With only $b := 4$ on the sheet:

$$
\operatorname{derivative}\left(b \cdot y^2,\; y\right) = 8y
$$

Add $y := 3$ and the identical block reads $= 24$.

## simplify

Collects like terms, cancels what a numerator and denominator share, and knows the standard identities:

$$
\begin{aligned}
\operatorname{simplify}\left(2x + 3x\right) &= 5x \\
\operatorname{simplify}\left(\frac{x^2 + 2x + 1}{x + 1}\right) &= x + 1 \\
\operatorname{simplify}\left(\sin^2 x + \cos^2 x\right) &= 1 \\
\operatorname{simplify}\left(2\sin x \cos x\right) &= \sin\left(2x\right) \\
\operatorname{simplify}\left(\ln\left(e^x\right)\right) &= x
\end{aligned}
$$

The third has nothing unknown left in it, so by rule 2 it is a plain number, as usable as any other result.

Roots stay exact: $\operatorname{simplify}\left(\sqrt{8} \cdot x\right) = 2\sqrt{2}\,x$, rather than a decimal.

It never assumes a sign. As far as the calcsheet knows, any name could be negative, so $\sqrt{x^2}$ simplifies to $\left|x\right|$ and $\log\left(x^2\right)$ to $2\log\left|x\right|$ (correct, if not always what you wanted for a length).

## expand

Multiplies out brackets and powers of sums, then collects the terms that result:

$$
\begin{aligned}
\operatorname{expand}\left(\left(x + 1\right)^3\right) &= x^3 + 3x^2 + 3x + 1 \\
\operatorname{expand}\left(\left(x + y\right)\left(x - y\right)\right) &= x^2 - y^2
\end{aligned}
$$

## factor

The reverse of `expand`: it writes a polynomial as a product of factors.

$$
\begin{aligned}
\operatorname{factor}\left(x^2 - 4\right) &= \left(x - 2\right)\left(x + 2\right) \\
\operatorname{factor}\left(2x^2 + 4x\right) &= 2x\left(x + 2\right) \\
\operatorname{factor}\left(x^3 + 3x^2 + 3x + 1\right) &= \left(x + 1\right)^3 \\
\operatorname{factor}\left(x^4 + 4\right) &= \left(x^2 - 2x + 2\right)\left(x^2 + 2x + 2\right)
\end{aligned}
$$

A common factor comes out front, a repeated factor becomes a power, and a factor with no real roots stays a quadratic.

It factorises **over the rationals**: every coefficient in a factor is a whole number or a fraction. So $x^2 - 2$ comes back exactly as you typed it. Its factors $\left(x - \sqrt{2}\right)\left(x + \sqrt{2}\right)$ exist, just not with rational coefficients.

What it won't do:

- **Much with two or more variables.** It finds a difference of two squares ($x^2 - y^2$), a perfect square ($x^2 + 2xy + y^2$) and a numeric common factor, and nothing else. $x^2 y + x y^2$ comes back unfactored, not as $xy\left(x + y\right)$. One variable is where it shines.
- **Tidy a leading coefficient.** It goes out front, so $6x^2 - x - 2$ gives $6\left(x - \tfrac{2}{3}\right)\left(x + \tfrac{1}{2}\right)$ rather than $\left(3x - 2\right)\left(2x + 1\right)$. Same polynomial.
- **Fractions.** Those are `simplify`'s job, which factorises the top and bottom and cancels: $\operatorname{simplify}\left(\dfrac{x^2 - 1}{x^2 + 2x + 1}\right) = \dfrac{x - 1}{x + 1}$.

## derivative

Differentiates an expression with respect to the variable you name last. The full chain rule applies:

$$
\operatorname{derivative}\left(\sin\left(x^2\right),\; x\right) = 2x\cos\left(x^2\right)
$$

### Reusing a derivative as a function

Because of rule 2, a derivative assigned to a function is a genuine, callable function: the variable is bound when you call it:

$$
\begin{aligned}
f(x) &:= x^3 + 2x \\
g(x) &:= \operatorname{derivative}\left(f(x),\; x\right) \\
g(2) &= 14
\end{aligned}
$$

This works through your own functions too, however deeply they are defined in terms of one another.

### Second derivatives

Differentiate a function that is itself a derivative, written exactly as you would expect:

$$
\begin{aligned}
f(x) &:= x^3 - 6x^2 + 9x \\
f_1(x) &:= \operatorname{derivative}\left(f(x),\; x\right) \\
f_2(x) &:= \operatorname{derivative}\left(f_1(x),\; x\right) \\
f_2(1) &= -6
\end{aligned}
$$

You can also nest the operations directly in one block, innermost first:

$$
\operatorname{simplify}\left(\operatorname{derivative}\left(x^3 + x^3,\; x\right)\right) = 6x^2
$$

## solve

Finds the roots of an equation in the variable you name last. Write it either as an expression that equals zero, or as an equation. Both give the same answer:

$$
\operatorname{solve}\left(x^2 - 4,\; x\right) \qquad \operatorname{solve}\left(x^2 = 4,\; x\right)
$$

Both return every root, as a vector, with the real roots in ascending order, $-2$ and $2$ here, so the result reads the same way each time.

:::note
`solve` handles **polynomials up to cubic** with a single remaining unknown. For anything else, such as a trigonometric equation, there is no closed form to give you, so `solve` says so and points you at `root(f, a, b)`, which finds a root numerically between two bounds you choose.
:::

`solve` hands back numbers. To turn a formula round and get another formula, with the other quantities still unknown, use [rearrange](#rearrange).

## integrate

Finds the antiderivative of an expression with respect to the variable you name last, with no constant of integration:

$$
\operatorname{integrate}\left(x \cdot \sin\left(x\right),\; x\right) = -x \cdot \cos\left(x\right) + \sin\left(x\right)
$$

Because of rule 2, $F(x) := \operatorname{integrate}(f(x),\, x)$ is a callable function, and $F(b) - F(a)$ an exact definite integral. Integration also nests with the other operations: differentiate the result and you get the expression back.

With limits, `integrate(expression, x, a, b)` is a different thing: a definite integral, worked out numerically, so its answer is always a number. [Integrals](/guides/integrals/) covers both, including the integral sign as a third spelling and what the formula can't do.

## rearrange

A formula gives one quantity from the others. The job often wants it the other way round: the load for a deflection, not the deflection for a load. `rearrange` takes one of your own functions and makes one of its parameters the subject:

$$
\begin{aligned}
z(x, y) &:= 2x + 2y \\
y(z, x) &:= \operatorname{rearrange}\left(z,\; y\right) = \frac{z}{2} - x \\
y(10, 2) &= 3
\end{aligned}
$$

Three things set it apart from the other operations:

- **The function goes in by name alone**: `z`, not `z(x, y)`, which would be its value.
- **The formula is written in the function's own name and its other parameters.** The name stands for the function's value, so those are the parameters the new function takes: $y(z, x)$ here, in either order. Get the left-hand side wrong and the block gives you the line to write.
- **The formula shows beside the definition without being asked.** Other function definitions hide their evaluation; this formula appears nowhere else on the sheet. Right-click and choose **Hide Evaluation** if you would rather not see it.

What you get is an ordinary function. It follows the original when you edit it, carries units ($y(10\ \mathrm{m},\; 2\ \mathrm{m}) = 3\ \mathrm{m}$, which `solve` cannot do), and works inside the other operations: differentiate it, or rearrange it back. On its own, without the $y(z, x) :=$ in front, the call shows the formula and defines nothing.

### When there are several solutions

A square has two roots, and `rearrange` will not pick one for you. With $f(x, y) := x \cdot y^2$, asking for $y$ gets:

*y has 2 solutions: 1: -sqrt(f / x), 2: sqrt(f / x) — write rearrange(f, y, 2) to choose one*

Add the number as a third argument. Solutions are numbered smallest first, so of a plus-or-minus pair the negative is 1 and the positive is 2:

$$
y(f, x) := \operatorname{rearrange}\left(f,\; y,\; 2\right) = \sqrt{\frac{f}{x}}
$$

Complex roots are left out, so a cube gives its one real root and needs no number.

### Showing the working

Put `true` last and the block shows how it got there, one operation undone per line. $y(z, x) := \operatorname{rearrange}\left(z,\; y,\; \mathrm{true}\right)$ reads:

$$
\begin{aligned}
z &= 2 \cdot x + 2 \cdot y \\
z - 2 \cdot x &= 2 \cdot y \\
\frac{z - 2 \cdot x}{2} &= y \\
y &= \frac{z}{2} - x
\end{aligned}
$$

With a solution number, the number comes first: `rearrange(f, y, 2, true)`. The working changes what is shown, never the function.

### What it can't do

- **Steps need the parameter to appear once.** Where it appears twice, as in $x \cdot y + k \cdot y$, the formula is still found, but the working is only its first and last line.
- **Some formulas have no rearrangement.** $y + x \sin y$ has no closed form for $y$. `rearrange` says so and points you at `root(f, a, b)`. It also stops at a function it cannot undo, such as `if`, `max` or `min`, and names the one in its way.
- **A square root only runs one way.** From $z = \sqrt{x + y}$ you get $y = z^2 - x$, which is right for $z \ge 0$. Give it $z = -3$ and it still returns a number – one that means nothing, because no $y$ has a square root of $-3$. The same goes for the inverse trigonometric functions outside their range.
- **Every formula is checked** numerically against your function before it is shown, and one that fails is never shown.

## The arrow spelling

Every operation has a second spelling: Mathcad's symbolic arrow, written $\text{expression} \to \text{keyword}$ (if you grew up on Mathcad, your thumbs already know it). Type `->` in a maths block, or use the toolbar, and the operation goes **after** the expression:

$$
\begin{aligned}
\left(x + 1\right)^3 \to \operatorname{expand} &= x^3 + 3x^2 + 3x + 1 \\
2x + 3x \to \operatorname{simplify} &= 5x \\
x^2 - 4 \to \operatorname{factor} &= \left(x - 2\right)\left(x + 2\right)
\end{aligned}
$$

Where the operation needs a variable, it follows the keyword after a comma:

$$
\begin{aligned}
x^3 + 2x &\to \operatorname{derivative}, x &&= 3x^2 + 2 \\
x \cdot e^x &\to \operatorname{integrate}, x &&= x \cdot e^x - e^x \\
x^2 - 4 &\to \operatorname{solve}, x
\end{aligned}
$$

This is only a different way of writing the same operations, not a different feature, and both spellings behave identically. An arrow works on the right-hand side of a definition, and makes a callable function just as the function-call form does:

$$
\begin{aligned}
y &:= \left(x + 1\right)^3 \to \operatorname{expand} \\
g(x) &:= f(x) \to \operatorname{derivative}, x
\end{aligned}
$$

### A bare arrow means simplify

An arrow with no keyword after it asks for the expression to be worked out symbolically, which here means `simplify`:

$$
2x + 3x \to \;= 5x
$$

### Chaining arrows

Several arrows apply left to right, so this expands first and then simplifies the result:

$$
\left(x + 1\right)^2 \to \operatorname{expand} \to \operatorname{simplify} = x^2 + 2x + 1
$$

### What counts as an arrow

Only an arrow at the **top level** of the expression is the symbolic operator. An arrow inside brackets belongs to whatever you wrote it for and is left alone.

If you use a keyword the arrow does not recognise, the block tells you which six it does know: `simplify`, `expand`, `factor`, `derivative`, `solve` and `integrate`. `rearrange` is not one of them: it has the function-call spelling only.

## Inserting from the toolbar

The maths toolbar has a **Symbolics** group containing both spellings:

- **→** on its own, then **→simplify**, **→expand**, **→factor**, **→solve**, **→derivative** and **→integrate** for the arrow form. Each keyword button writes the whole $\to \text{keyword}$, which also keeps the keyword upright rather than leaving it in the italic maths face.
- **derivative()**, **integrate()**, **solve()**, **rearrange()**, **simplify()**, **expand()** and **factor()** for the function-call form: the spelling that nests inside another operation, and the one autosuggest offers as you type.
- **∫dx**, the integral sign without limits: the antiderivative written as typeset maths.

For **→solve**, **→derivative** and **→integrate**, the variable is left as an empty placeholder for you to fill in.

## Switching between the two spellings

Right-click a maths block whose result is a symbolic operation and choose **Show as Arrow** or **Show as Function Call** to rewrite it the other way. Nested operations are unwrapped as it goes, so $\operatorname{simplify}(\operatorname{expand}(e))$ becomes the chain $e \to \operatorname{expand} \to \operatorname{simplify}$ rather than a half-converted mixture.

The toggle appears only when the operation is the whole expression, or the whole right-hand side of a definition. One buried inside a larger expression has no arrow spelling of its own. Switching is a normal edit: one undo step, and autosaved like any other change.

## Working with units

A name holding a value with units stays symbolic through the operation, then has its value worked back in once nothing else is unknown. The same goes for a name holding a matrix or another symbolic result: only plain numbers and your own functions are substituted into the expression itself. With `L := 3.m` on the sheet:

$$
\operatorname{derivative}\left(L \cdot x^2,\; x\right) = 2Lx
$$

Add $x := 2$ and the same block gives $= 12\ \mathrm{m}$, units and all.

## Things to know

- **A symbolic result is not a number.** If you use a name holding an expression where a number is wanted, the block tells you so, and names what the expression is still waiting to know. Define the remaining unknowns and it resolves itself.
- **`simplify`, `expand` and `factor` check their answers.** Each answer is tested numerically against your expression before it is shown, and one that fails is never shown. You get a plainer answer instead, with no error: for `factor`, your expression as written.
- **Decimal places and result-unit overrides do not apply** while a result is still an expression: there is no figure to round and no value to convert. Both come back as soon as the result evaluates to a number. A decimal coefficient inside an expression is shown to six significant figures.
- **Subscripted and Greek names are preserved** in the result, so typing `F_cy` comes back as $F_{cy}$, exactly as you typed it.
- **A definition that refers to itself**, or definitions nested more than eight deep, cannot be worked out symbolically – the block says so rather than hanging.
- **A sheet variable named after an operation shadows it**, exactly as it does for any other built-in function.

## See also

- [Symbolic functions](/reference/symbolic-functions/): signatures, limits and messages at a glance
- [Integrals](/guides/integrals/): the antiderivative in full, and the numerical definite integral
