---
kernelspec:
  name: python3
  display_name: 'Python 3'
---

# 9.4 Compression Work from the p-V Diagram

In Chapter 9.3, we computed the volume of a wine barrel with the trapezoidal
rule, Simpson's rule and `quad()`. Now you use the same three tools in
thermodynamics: from pressure measurements in the cylinder of a compressor,
you compute how much work the piston does when compressing the air. Work
through the parts in pairs if possible, and in order.

````{admonition} Project: Which motor for the compressor? (✩✩)
:class: tip
A workshop is planning to buy a new piston compressor for its air tools. With
each revolution, the piston draws in $1.0\,\text{L}$ of air at
$1.0\,\text{bar}$. Then both valves close, and the piston compresses the air to
$0.2\,\text{L}$. Only then does the outlet valve open, and the piston pushes
the compressed air into the air receiver tank. All pressures are absolute
pressures.

On the manufacturer's test bench, a sensor measured the pressure in the
cylinder during compression. The measured values are recorded against the
volume, one value every $0.1\,\text{L}$.

| Quantity | Value |
| --- | --- |
| Speed | $1450$ revolutions per minute |
| Volume at the start of compression | $1.0\,\text{L}$ |
| Volume at the end of compression | $0.2\,\text{L}$ |
| Pressure at the start of compression | $1.0\,\text{bar}$ |
| Measured values | pressure in bar, nine values from $0.2$ to $1.0\,\text{L}$ |

We want to find the work the piston does on the air during one compression,
and the power the drive must provide for this alone. The manufacturer offers
motors rated at $5.5$ and $7.5\,\text{kW}$.
````

First run the following two cells. The first contains the measured values, and
the second plots the **p-V diagram**, that is, the pressure against the
volume.

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt

# volume in the cylinder in L, from 0.2 to 1.0 L in steps of 0.1 L
volume = np.linspace(0.2, 1.0, 9)
# measured pressure in bar
pressure = np.array([8.103, 4.783, 3.291, 2.462, 1.943,
                     1.590, 1.337, 1.147, 1.000])
```

```{code-cell} python
# plot: pressure against volume
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(volume, pressure, marker='o')
ax.set_xlabel('Volume in L')
ax.set_ylabel('Pressure in bar')
ax.set_title('p-V diagram during compression')
ax.grid(True)
plt.show()
```

During compression, the volume decreases, so in the plot the compression runs
from right to left. The work the piston does on the air is the area under the
curve between $0.2$ and $1.0\,\text{L}$:

$$W = \int_{0.2\,\text{L}}^{1.0\,\text{L}} p(V)\,\mathrm{d}V.$$

```{admonition} Part 1: Work with the trapezoidal rule
:class: tip
Compute the work $W$ in joules with `np.trapezoid()`. Pay attention to the
units: one joule is one pascal times one cubic meter, one bar is
$10^5\,\text{Pa}$, and one liter is $10^{-3}\,\text{m}^3$.

Is the result above or below the actual work? Explain using the plot.
```

```{code-cell} python
# code cell
```

````{admonition} Hint Part 1
:class: tip
:class: dropdown
Proceed as in the first section of Chapter 9.3. There, we converted the
result from cubic meters to liters. Here, bar times liter gives
$10^5\,\text{Pa} \cdot 10^{-3}\,\text{m}^3 = 100\,\text{J}$.
```python
# work with the trapezoidal rule, converted from bar·L to J
work_trapezoid = np.trapezoid(___, ___) * ___
print(f'Trapezoidal rule: {work_trapezoid:.2f} J')
```
````

````{admonition} Solution Part 1
:class: tip
:class: dropdown
```python
# work with the trapezoidal rule, converted from bar·L to J
work_trapezoid = np.trapezoid(pressure, volume) * 100
print(f'Trapezoidal rule: {work_trapezoid:.2f} J')
```
Output:

```text
Trapezoidal rule: 211.05 J
```
According to the trapezoidal rule, the piston does just over $211\,\text{J}$
of work on the air with each compression. The result is above the actual
work. The pressure rises faster and faster toward small volumes, so the curve
sags like the one for the bucket in Chapter 9.3. The line segments between the
measured points run above the curve, and the trapezoids are too large. The
curve bends most strongly between $0.2$ and $0.3\,\text{L}$, which is also
where the trapezoid overshoots the most.
````

````{admonition} Part 2: Simpson's rule and model
:class: tip
Compute the work from the measured values with `simpson()`.

According to the manufacturer, the pressure during compression follows a
**polytropic process** quite closely:

$$p(V) = p_1 \cdot \Bigl(\frac{V_1}{V}\Bigr)^{n}$$

with $p_1 = 1.0\,\text{bar}$, $V_1 = 1.0\,\text{L}$ and the
**polytropic exponent** $n = 1.3$. The exponent lies between $1$ and $1.4$
because the air heats up during compression and gives off part of the heat to
the cylinder wall. Write the model as a Python function and compute the work
with `quad()`.

By how many joules are the trapezoidal rule and Simpson's rule above the value
of the model?
````

```{code-cell} python
# code cell
```

````{admonition} Hint Part 2
:class: tip
:class: dropdown
Both functions come from `scipy.integrate`. As in Chapter 9.3, `simpson()`
takes the points by name, as `x=`. For `quad()`, proceed as in the last section
of Chapter 9.3: first define the function, then call `quad()` with the
function without parentheses and the two limits.
```python
from scipy.integrate import simpson, quad

# work with Simpson's rule in J
work_simpson = simpson(___, x=___) * ___

# polytropic process as a model for the pressure
def pressure_model(v):
    """Pressure in bar at the volume v in L."""
    return ___

# work with quad() in J
result, error_estimate = quad(___, ___, ___)
work_quad = ___

# deviations from the model in J
deviation_trapezoid = work_trapezoid - work_quad
deviation_simpson = ___
print(f"Simpson's rule: {work_simpson:.2f} J")
print(f'quad():         {work_quad:.2f} J')
print(f'Deviation trapezoidal rule: {deviation_trapezoid:+.2f} J')
print(f"Deviation Simpson's rule:   {deviation_simpson:+.2f} J")
```
````

````{admonition} Solution Part 2
:class: tip
:class: dropdown
```python
from scipy.integrate import simpson, quad

# work with Simpson's rule in J
work_simpson = simpson(pressure, x=volume) * 100

# polytropic process as a model for the pressure
def pressure_model(v):
    """Pressure in bar at the volume v in L."""
    return 1.0 * (1.0 / v)**1.3

# work with quad() in J
result, error_estimate = quad(pressure_model, 0.2, 1.0)
work_quad = result * 100

# deviations from the model in J
deviation_trapezoid = work_trapezoid - work_quad
deviation_simpson = work_simpson - work_quad
print(f"Simpson's rule: {work_simpson:.2f} J")
print(f'quad():         {work_quad:.2f} J')
print(f'Deviation trapezoidal rule: {deviation_trapezoid:+.2f} J')
print(f"Deviation Simpson's rule:   {deviation_simpson:+.2f} J")
```
Output:

```text
Simpson's rule: 207.24 J
quad():         206.89 J
Deviation trapezoidal rule: +4.16 J
Deviation Simpson's rule:   +0.36 J
```
With the same nine measured values, Simpson's rule is only $0.36\,\text{J}$
above the model, and the trapezoidal rule $4.16\,\text{J}$. The parabolas of
Simpson's rule follow the bend of the curve much better than the line
segments. The deviation does not disappear completely, because even a
parabola does not match the strongly bent curve between $0.2$ and
$0.4\,\text{L}$ exactly. Compared to the work of just over $200\,\text{J}$,
however, both deviations are small: the trapezoidal rule is about 2 percent
too high, and Simpson's rule less than 0.2 percent.
````

````{admonition} Part 3: Power for compression
:class: tip
The piston compresses once per revolution. The power is the work per
compression times the number of compressions per second:

$$P = W \cdot \frac{1450}{60\,\text{s}}.$$

Compute the power in kilowatts for all three values of the work from Parts 1
and 2. How much does the result depend on which rule you use?
````

```{code-cell} python
# code cell
```

````{admonition} Hint Part 3
:class: tip
:class: dropdown
NumPy works on an entire array at once. Put the three values of the work into
an array, then one line is enough for all three powers.
```python
# compressions per second
per_second = ___

# work in J: trapezoidal rule, Simpson's rule, quad()
work = np.array([___, ___, ___])

# power in kW
power = ___
print('Power in kW:', np.round(power, 2))
```
````

````{admonition} Solution Part 3
:class: tip
:class: dropdown
```python
# compressions per second
per_second = 1450 / 60

# work in J: trapezoidal rule, Simpson's rule, quad()
work = np.array([work_trapezoid, work_simpson, work_quad])

# power in kW
power = work * per_second / 1000
print('Power in kW:', np.round(power, 2))
```
Output:

```text
Power in kW: [5.1  5.01 5.  ]
```
At $1450$ revolutions per minute, the piston compresses just over 24 times
per second. For compression alone, the drive must therefore provide about
$5.0\,\text{kW}$. The trapezoidal rule gives $5.1\,\text{kW}$, only about
$0.1\,\text{kW}$ more. For choosing the motor, it hardly matters here which
rule we use.
````

```{admonition} Closing question
:class: tip
1. Your result from Part 3 is below $5.5\,\text{kW}$. Is the smaller motor
   enough? Think about what happens after compression, and describe what
   additional power the motor must provide. No calculation is needed.
2. In the future, the test bench is to record the pressure with 1000 values
   per compression. Use the order of accuracy to estimate how far the
   trapezoidal rule will then deviate from the model. Is Simpson's rule worth
   it in this case?
```

````{admonition} Solution closing question
:class: tip
:class: dropdown
1. No. Part 3 covers only the compression. After that, the piston pushes the
   air into the tank against just over $8\,\text{bar}$. If it pushes it out
   completely, this is a rectangle in the p-V diagram with a height of
   $8.1\,\text{bar}$ and a width of $0.2\,\text{L}$, which is just over
   another $160\,\text{J}$. During intake, on the other hand, the incoming air
   pushes on the piston at $1\,\text{bar}$ and returns $100\,\text{J}$.
   Without losses, the drive therefore needs about
   $207 + 162 - 100 = 269\,\text{J}$ per revolution, which is about
   $6.5\,\text{kW}$. So the motor with $5.5\,\text{kW}$ is not enough. Of the
   two motors offered, only the one with $7.5\,\text{kW}$ is an option.
   Whether its reserve is sufficient for the friction of the piston and the
   bearings is something the workshop must clarify with the manufacturer.
2. With 1000 values, there are 999 intervals instead of eight. The step size
   is about 125 times smaller. With order of accuracy 2, the deviation of the
   trapezoidal rule becomes about $125^2 \approx 15{,}600$ times smaller, that
   is, $4.16\,\text{J} / 15{,}600 \approx 3 \cdot 10^{-4}\,\text{J}$. With a
   work of just over $200\,\text{J}$, this no longer matters. With real
   measured values, the measurement accuracy of the sensor then limits the
   result more than the rule does. Both rules are then equally suitable.
   Simpson's rule pays off mainly when only a few measured values are
   available, as with the nine values in this project.
````

````{admonition} Bonus exercise: Placing the measuring points wisely (✩✩✩)
:class: tip
The test bench sensor can deliver only nine values per compression. But you
may choose yourself at which volumes it measures.

1. For each of the eight intervals, compute the area of the trapezoid from the
   measured values and, with `quad()`, the area under the model
   `pressure_model()` from Part 2, both in joules. In which interval does the
   trapezoidal rule deviate the most, and what share of the $4.16\,\text{J}$
   from Part 2 does this interval account for?
2. Place the nine volumes more densely where the pressure curve bends
   strongly, for example like this:

   ```python
   # nine volumes in L, dense at small volumes
   volume_new = np.array([0.2, 0.25, 0.3, 0.35, 0.4, 0.5, 0.6, 0.8, 1.0])
   ```

   Compute the pressure at these points with `pressure_model()` and the work
   with `np.trapezoid()`. How large is the deviation from the value from
   `quad()` now?
3. Also compute the work at the points `volume_new` with `simpson()`. Does the
   new placement help Simpson's rule as well?
````

```{code-cell} python
# code cell
```

````{admonition} Solution bonus exercise
:class: tip
:class: dropdown
1. In a loop, we compute both areas for each interval:

   ```python
   # task 1: trapezoid and model for each interval, in J
   for k in range(len(volume) - 1):
       width = volume[k + 1] - volume[k]
       trapezoid = (pressure[k] + pressure[k + 1]) / 2 * width * 100
       area_model, error = quad(pressure_model, volume[k], volume[k + 1])
       deviation = trapezoid - area_model * 100
       print(f'{volume[k]:.1f} to {volume[k + 1]:.1f} L: '
             f'deviation {deviation:+.3f} J')
   ```

   Output:

   ```text
   0.2 to 0.3 L: deviation +2.557 J
   0.3 to 0.4 L: deviation +0.818 J
   0.4 to 0.5 L: deviation +0.352 J
   0.5 to 0.6 L: deviation +0.181 J
   0.6 to 0.7 L: deviation +0.106 J
   0.7 to 0.8 L: deviation +0.068 J
   0.8 to 0.9 L: deviation +0.046 J
   0.9 to 1.0 L: deviation +0.031 J
   ```

   All trapezoids are too large. The first interval from $0.2$ to
   $0.3\,\text{L}$ alone contributes $2.56\,\text{J}$, which is just over 60
   percent of the total deviation. This is where the pressure curve bends
   most strongly.
2. We evaluate the model at the new points:

   ```python
   # task 2: nine volumes in L, dense at small volumes
   volume_new = np.array([0.2, 0.25, 0.3, 0.35, 0.4, 0.5, 0.6, 0.8, 1.0])
   pressure_new = pressure_model(volume_new)

   # task 2: trapezoidal rule and deviation from the model, in J
   work_new = np.trapezoid(pressure_new, volume_new) * 100
   deviation_new = work_new - work_quad
   print(f'Trapezoidal rule: {work_new:.2f} J')
   print(f'Deviation:        {deviation_new:+.2f} J')
   ```

   Output:

   ```text
   Trapezoidal rule: 209.24 J
   Deviation:        +2.35 J
   ```

   With the same number of measured values, the deviation drops from $4.16$
   to $2.35\,\text{J}$. The additional values at small volumes reduce the
   large trapezoid errors there. The wider intervals at large volumes cost
   little, because the pressure curve bends only slightly there.
3. Like `np.trapezoid()`, `simpson()` can handle unequal spacing:

   ```python
   # task 3: Simpson's rule at the new points, in J
   work_new_simpson = simpson(pressure_new, x=volume_new) * 100
   deviation_new_simpson = work_new_simpson - work_quad
   print(f"Simpson's rule: {work_new_simpson:.2f} J")
   print(f'Deviation:      {deviation_new_simpson:+.2f} J')
   ```

   Output:

   ```text
   Simpson's rule: 206.99 J
   Deviation:      +0.10 J
   ```

   Simpson's rule benefits as well: its deviation drops from $0.36$ to
   $0.10\,\text{J}$. So placing the measuring points densely where the curve
   bends strongly helps both rules. With nine wisely placed values, Simpson's
   rule remains considerably more accurate than the trapezoidal rule.
````
