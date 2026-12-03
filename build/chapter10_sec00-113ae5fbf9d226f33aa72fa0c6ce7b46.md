---
kernelspec:
  name: python3
  display_name: 'Python 3'
---

# Preparation

In Chapters 10.1 to 10.4, we solve differential equations numerically, first
with Euler's method and then with `solve_ivp()` from SciPy. To follow along,
you need some math, Python and physics from earlier semesters and chapters.
Before the
lecture, take the quiz on this page to check whether you are up to speed. It
takes about ten minutes. Below the quiz, you will find review material for any
topics you had trouble with.

## What you should already know

In **math**, you should be able to:

* interpret the derivative as a rate of change with a unit, for example in
  kelvins per second, and use it to estimate how much a quantity changes in a
  short time
* compute the forward difference quotient from measured values
* evaluate a decaying exponential function such as $20 + 25\,e^{-t/20}$
* use a method's order of accuracy to predict how the error changes when you
  halve the step size

In **Python**, you should be able to:

* pass a function as an argument to another function, without parentheses
* use `for`, `if` and `break` to find the first entry that meets a condition
* create an array with `np.zeros()` and fill it in a loop in which each entry
  follows from the previous one
* read off the shape of a two-dimensional array with `.shape` and access an
  entry with `y[0, -1]`

In **physics**, you should be able to:

* compute the heat from a power and a time span, and then use the heat
  capacity to get the change in temperature
* apply Newton's second law $m\,a = F$ when two forces act in opposite
  directions

The applications in Chapter 10 (charging the electric car, a tank, an electric
motor and a parcel drop) are explained where they come up. You do not need to
know Torricelli's law, thermal resistance or air resistance beforehand.

## Prerequisite check

The quiz asks ten questions on the three topics. At the end, you will see how
many questions you answered correctly for each topic. Your progress is saved in
your browser. The next time you take the quiz, the questions you got wrong
come first. Click the image to start the quiz, and click the X in the
upper right corner to close it.

% <!-- markdownlint-disable -->
<details class="applet-overlay">
<summary>
<img src="pics/chap10_sec00_quiz_preview.png"
  alt="Preview of the prerequisite check. Click to start the quiz.">
</summary>
<div class="applet-container">
<iframe
  title="Prerequisite check for Chapter 10"
  src="https://gramschs.github.io/thma_anm_assets/interactive/chapter10/chap10_sec00_quiz.html?lang=en"
  width="100%"
  frameborder="0"
  scrolling="auto">
</iframe>
</div>
</details>

% <!-- markdownlint-enable -->

## What to review

### Math

```{admonition} Math refresher: rate of change, exponential function, order of accuracy
:class: note
The derivative $\dot{T}(t)$ tells us how fast a quantity $T$ changes at time
$t$. Its unit is the unit of $T$ divided by the unit of time, for example
kelvins per second. If the rate of change stays roughly the same for a short
time $\Delta t$, then $T$ changes by roughly $\dot{T} \cdot \Delta t$. With
$\dot{T} = 0.05\,\text{K/s}$, so the temperature rises by about
$0.05\,\text{K/s} \cdot 60\,\text{s} = 3\,\text{K}$ in one minute.

If we only have measurements taken at intervals of $\Delta t$, we replace the
derivative with the **forward difference quotient**:

$$\dot{s}(t_k) \approx \frac{s_{k+1} - s_k}{\Delta t}.$$

It uses the value at time $t_k$ and the next value. The backward
difference quotient uses the previous value instead, and the central
difference quotient uses the previous and the next value.

A **decaying exponential function** such as $T(t) = 20 + 25\,e^{-t/20}$
starts at $T(0) = 20 + 25 = 45$ and approaches $20$ more and more
slowly as $t$ grows, without ever reaching it. Because $e^{-1} \approx 0.37$,
just over a third of the gap is left after $t = 20$:
$T(20) = 20 + 25\,e^{-1} \approx 29.2$.

If a method has **order of accuracy** $p$, its error is roughly proportional
to $\Delta t^p$. If we halve the step size, the error drops to about $1/2^p$
of its value, that is, to a quarter for order of accuracy 2.
```

### Python

All the tools you need came up in earlier chapters. Review the ones you had
trouble with in the quiz:

* passing a function as an argument, `central()`: section "How accurate is
  the difference quotient?" in [Chapter 7.2](../chapter07/chapter07_sec02.md)
* exiting a loop with `break`: section "When have we reached the minimum?" in
  [Chapter 8.1](../chapter08/chapter08_sec01.md) and Part 3 in
  [Chapter 9.2](../chapter09/chapter09_sec02.md)
* creating an array with `np.zeros()` and adding up values one by one:
  section "Rectangles or trapezoids?" in
  [Chapter 9.1](../chapter09/chapter09_sec01.md) and Part 2 in
  [Chapter 9.2](../chapter09/chapter09_sec02.md)
* matrices and two-dimensional arrays: section "How do we write a system of
  equations as a matrix?" in [Chapter 3.1](../chapter03/chapter03_sec01.md)
* everything at a glance: [Python cheat sheet](../chapter01/chapter01_sec06.md)

### Physics

```{admonition} Physics refresher: heat and forces
:class: note
If a body absorbs heat at a constant rate $P$ for a time $\Delta t$, it takes
in the heat $Q = P \cdot \Delta t$. If it does not give off any heat, its
temperature rises by

$$\Delta T = \frac{Q}{C}.$$

The **heat capacity** $C$ tells us how much energy it takes to warm the body
by one kelvin. For example, $600\,\text{W}$ over $60\,\text{s}$ gives
$36{,}000\,\text{J}$ of heat. With $C = 12{,}000\,\text{J/K}$, the temperature
thus rises by $3\,\text{K}$.

According to **Newton's second law**, mass times acceleration equals the net
force, $m\,a = F$. If two forces act in opposite directions, one of
them counts as negative. A falling body is pulled down by its weight $m\,g$
with $g = 9.81\,\text{m/s}^2$ and slowed down by air resistance $F_D$ acting
upward. If we take downward as positive, then

$$m\,a = m\,g - F_D.$$
```
