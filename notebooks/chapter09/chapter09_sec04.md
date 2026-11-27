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

## Project: Which motor for the compressor? (✩✩)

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

## Part 1: Work with the trapezoidal rule

Compute the work $W$ in joules with `np.trapezoid()`. Pay attention to the
units: one joule is one pascal times one cubic meter, one bar is
$10^5\,\text{Pa}$, and one liter is $10^{-3}\,\text{m}^3$.

Is the result above or below the actual work? Explain using the plot.

```{code-cell} python
# code cell
```

## Part 2: Simpson's rule and model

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

```{code-cell} python
# code cell
```

## Part 3: Power for compression

The piston compresses once per revolution. The power is the work per
compression times the number of compressions per second:

$$P = W \cdot \frac{1450}{60\,\text{s}}.$$

Compute the power in kilowatts for all three values of the work from Parts 1
and 2. How much does the result depend on which rule you use?

```{code-cell} python
# code cell
```

## Closing question

1. Your result from Part 3 is below $5.5\,\text{kW}$. Is the smaller motor
   enough? Think about what happens after compression, and describe what
   additional power the motor must provide. No calculation is needed.
2. In the future, the test bench will record 1000 pressure values per
   compression. Use the order of accuracy to estimate how far the
   trapezoidal rule will then deviate from the model. Is Simpson's rule worth
   it in this case?

## Bonus exercise: Placing the measuring points wisely (✩✩✩)

The test bench sensor can deliver only nine values per compression. But you
can choose the volumes at which it measures.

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

```{code-cell} python
# code cell
```
