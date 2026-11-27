---
kernelspec:
  name: python3
  display_name: 'Python 3'
---

# Preparation

In Chapters 9.1 to 9.4, we compute integrals numerically, mostly from measured
values for which no formula is available. For this, you need some math,
Python and physics from earlier semesters and chapters. Before the lecture,
take the quiz on this page to check whether you are up to speed. It takes
about ten minutes. Below the quiz, you will find review material for any
topics you had trouble with.

## What you should already know

In **math**, you should be able to:

* interpret a definite integral as the area between the graph and the axis,
  and know that areas below the axis count as negative
* compute a simple definite integral with an antiderivative
* compute the area of a trapezoid
* compute the volume of a cylinder and convert between cubic centimeters,
  liters and cubic meters

In **Python**, you should be able to:

* select part of an array with slicing such as `a[::2]` or `a[:-1]`
* write a loop with `range(len(values) - 1)` that accesses `values[k]` and
  `values[k + 1]`
* generate values with `np.linspace()`, and create an array with `np.zeros()`
  and fill it in a loop
* write your own function that works on an entire array
* store the two return values of a function in two variables with
  `a, b = function()`

From **physics** you should know the following and be able to use it:

* compute the energy from a constant power and a time span, converting
  minutes to hours
* compute the work at constant pressure as pressure times displaced volume,
  converting bar to pascals and liters to cubic meters
* compute the power as work per unit time

The applications in Chapter 9 (fast charging, wine barrel and piston
compressor) are explained where they come up. You do not need any further
background in electrical engineering or thermodynamics.

## Prerequisite check

The quiz asks ten questions on the three topics. At the end, you see how many
questions you answered correctly for each topic. Your progress is saved in
your browser. The next time you take the quiz, the questions you got wrong
come first. Click the image to start the quiz, and click the cross in the
upper right corner to close it.

% <!-- markdownlint-disable -->
<details class="applet-overlay">
<summary>
<img src="pics/chap09_sec00_quiz_preview.png"
  alt="Preview of the prerequisite check. Click to start the quiz.">
</summary>
<div class="applet-container">
<iframe
  title="Prerequisite check for Chapter 9"
  src="https://gramschs.github.io/thma_anm_assets/interactive/chapter09/chap09_sec00_quiz.html?lang=en"
  width="100%"
  frameborder="0"
  scrolling="auto">
</iframe>
</div>
</details>

% <!-- markdownlint-enable -->

## What to review

### Math

```{admonition} Math refresher: integral, trapezoid, cylinder
:class: note
The definite integral $\int_a^b f(x)\,\mathrm{d}x$ is the area between the
graph of $f$ and the $x$-axis from $a$ to $b$. Parts where the graph lies
below the axis count as negative. If we know an **antiderivative** $F$, that
is, a function with $F' = f$, then

$$\int_a^b f(x)\,\mathrm{d}x = F(b) - F(a).$$

For example, $F(x) = x^3$ is an antiderivative of $f(x) = 3x^2$, because
$F'(x) = 3x^2$. So $\int_0^2 3x^2\,\mathrm{d}x = 2^3 - 0^3 = 8$.
You can find the antiderivatives of other functions in the
[lists of integrals](https://en.wikipedia.org/wiki/Lists_of_integrals).

A **trapezoid** with the parallel sides $a$ and $c$ and the distance $h$
between them has the area

$$A = \frac{a + c}{2} \cdot h.$$

So the area is the mean of the two parallel sides times their distance. It
lies between the areas of the rectangles $a \cdot h$ and $c \cdot h$.

A **cylinder** with radius $r$ and height $h$ has the volume
$V = \pi\,r^2 \cdot h$, that is, base area times height. For the conversion,
$1\,\text{L} = 1\,\text{dm}^3 = 1000\,\text{cm}^3 = 10^{-3}\,\text{m}^3$.
```

### Python

All the tools you need came up in earlier chapters. Go back to whatever gave
you trouble in the quiz:

* computing element-wise and `np.linspace()`: section "Vector operations and
  mathematical functions" in [Chapter 2.1](../chapter02/chapter02_sec01.md)
* writing your own functions: section "How do we encapsulate calculations in
  functions?" in [Chapter 1.3](../chapter01/chapter01_sec03.md)
* slicing with `arm[0:2]`: section "Chaining transformations" in
  [Chapter 5.3](../chapter05/chapter05_sec03.md)
* two return values of a function: Part 1 in
  [Chapter 5.4](../chapter05/chapter05_sec04.md)
* a loop with `range(len(s) - 1)`, creating an array with `np.zeros()` and
  filling it, every other value with `[::2]`:
  [Chapter 7.1](../chapter07/chapter07_sec01.md)
* everything at a glance: [Python Cheat Sheet](../chapter01/chapter01_sec06.md)

### Physics

```{admonition} Physics refresher: energy, work and power
:class: note
If a device draws a constant power $P$ over the time $\Delta t$, the energy is
$E = P \cdot \Delta t$. With $P$ in kilowatts and $\Delta t$ in hours, we get
the energy in kilowatt-hours. So we first convert minutes to hours, for
example $45\,\text{min} = 45/60\,\text{h} = 0.75\,\text{h}$.
If the power changes, the product becomes an integral. That is the topic of
Chapter 9.1.

If a piston displaces the volume $\Delta V$ at a constant pressure $p$, it
does the work $W = p \cdot \Delta V$. One pascal times one cubic meter is one
joule. With $1\,\text{bar} = 10^5\,\text{Pa}$ and
$1\,\text{L} = 10^{-3}\,\text{m}^3$, we therefore have

$$1\,\text{bar} \cdot 1\,\text{L} = 10^5\,\text{Pa} \cdot 10^{-3}\,\text{m}^3
= 100\,\text{J}.$$

If the pressure changes, the work is the area under the curve in the p-V
diagram. That is the topic of Chapter 9.4.

**Power** is work per unit time. If a machine does the work $200\,\text{J}$
25 times per second, it needs on average
$200\,\text{J} \cdot 25/\text{s} = 5000\,\text{W} = 5\,\text{kW}$.
```
