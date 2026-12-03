---
kernelspec:
  name: python3
  display_name: 'Python 3'
---

# 10.2 How Fast Does a Tank Drain?

In Chapter 10.1, we predicted the state of charge of a battery with Euler's
method. But the function `euler()` is not limited to charging: everything
that has to do with charging is in the right-hand side that we pass to it.
Now you will use it for a tank that drains through a valve at the bottom. Work
through the parts in pairs if possible, and in order.

## Project: Is the maintenance window long enough to drain the tank? (✩✩)

A CNC milling machine cools and lubricates the tool with **coolant**, an
emulsion of water and oil. The coolant is stored in an upright cylindrical
tank next to the machine. During maintenance, the tank is emptied and
cleaned. To do this, a worker opens the drain valve at the bottom, and the
coolant flows into a collection container placed below it.

| Quantity | Value |
| --- | --- |
| Diameter of the tank | $0.8\,\text{m}$ |
| Initial fill level | $1.0\,\text{m}$, which is about $500\,\text{L}$ |
| Diameter of the drain valve | $25\,\text{mm}$ |
| Discharge coefficient of the valve | $0.6$ |
| Time for draining according to the maintenance schedule | $10\,\text{min}$ |

The questions are when the tank will be empty and whether the
$10\,\text{min}$ in the maintenance schedule is enough. If not, a valve with a
diameter of $32\,\text{mm}$ could be installed.

How fast the coolant flows out depends on the fill level $h$. The fuller the
tank, the greater the pressure on the valve. According to
**Torricelli's law**, the coolant flows out at a velocity of $\sqrt{2 g h}$.
For a valve with cross-sectional area $a$, the volume flow rate is therefore

$$Q = \mu \, a \sqrt{2 g h}.$$

The **discharge coefficient** $\mu$ accounts for the fact that less liquid
flows out than in the lossless case, for example because the jet contracts and
friction slows it down. This flow leaves the tank. With $A$ as the
cross-sectional area of the tank, the fill level therefore drops at the rate

$$\dot{h}(t) = -\frac{\mu \, a}{A}\sqrt{2 g\,h(t)}, \qquad h(0) = 1\,\text{m}.$$

The minus sign shows that the fill level decreases. As with charging, the
right-hand side of the ODE depends only on the quantity we are looking for.

First run the following cell. It contains the tank data and the function
`euler()` from Chapter 10.1.

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt

# gravitational acceleration in m/s^2
g = 9.81
# discharge coefficient of the valve
discharge_coeff = 0.6
# cross-sectional areas of the tank and the valve in m^2
area_tank = np.pi * 0.8**2 / 4
area_valve = np.pi * 0.025**2 / 4
# initial fill level in m
level_start = 1.0

def euler(right_side, initial_value, dt, t_end):
    """Solves an autonomous first-order ODE with the explicit Euler method.

    dt must divide t_end evenly. Returns the times and the
    approximate values as arrays.
    """
    n_steps = round(t_end / dt)
    t = np.linspace(0, t_end, n_steps + 1)
    values = np.zeros(n_steps + 1)
    values[0] = initial_value
    for k in range(n_steps):
        values[k + 1] = values[k] + dt * right_side(values[k])
    return t, values
```

## Part 1: The right-hand side of the ODE

Write a function `sink_rate(level)` that returns the right-hand side of the
ODE in m/s for a fill level in m. If the tank is empty, that is, if the fill
level is zero or less, nothing flows out anymore. In that case, the function
returns `0.0`.

Call the function for the fill levels $1.0\,\text{m}$ and $0.25\,\text{m}$.
By how many millimeters per second does the liquid level drop in each case?
Why does it drop exactly half as fast at a quarter of the initial fill level?

```{code-cell} python
# code cell
```

## Part 2: When is the tank empty?

Use `euler()` to compute the fill level for the first $15\,\text{min}$, that
is, $900\,\text{s}$, with a step size of $10\,\text{s}$. Plot the fill level
over time. The plot code is already prepared; you only need to fill in the
blanks:

```python
# plot: fill level over time
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(___ / 60, ___, label='valve 25 mm')
ax.set_xlabel('Time in min')
ax.set_ylabel('Fill level in m')
ax.set_title('Draining the coolant')
ax.legend()
ax.grid(True)
plt.show()
```

Then find the first time at which the fill level is zero or less. How
accurate is this value? In practice, there is usually no exact solution to
compare with. So repeat the computation with a step size ten times smaller,
$1\,\text{s}$, and again find the first time at which the tank is empty. Does
Euler's method with $10\,\text{s}$ report the empty tank too early or too
late, and why?

```{code-cell} python
# code cell
```

## Part 3: A larger valve

Compute the fill level again for the $32\,\text{mm}$ valve. It has the same
discharge coefficient as the current valve. To do this, write a second
function `sink_rate_32(level)` with the cross-sectional area
`area_valve_32` of the larger valve. Do not overwrite `area_valve`. Otherwise,
`sink_rate()` will silently use the larger valve the next time you run the
cell from Part 2. Also store the results under new names so that the values
from Part 2 are not lost.

When will the tank be empty with the larger valve? Again, use a step size of
$10\,\text{s}$, and plot the results for both valves in a single figure.

```{code-cell} python
# code cell
```

## Closing question

1. Is the $10\,\text{min}$ in the maintenance schedule enough with the
   current valve? Is it worth switching to the larger valve? Is the step size
   of $10\,\text{s}$ accurate enough for this decision?
2. Use your plot for the $25\,\text{mm}$ valve to determine when the fill
   level has dropped to $0.5\,\text{m}$. Why does the second half take so much
   longer than the first?

## Bonus exercise: Forgotten refill (✩✩✩)

The tank is refilled from the plant's central coolant supply. During
maintenance, the worker forgot to turn off this refill. It keeps feeding
$30\,\text{L}$ of coolant per minute into the tank. The drain valve again has
a diameter of $25\,\text{mm}$.

1. Add the inflow to the right-hand side of the ODE. The inflow raises the
   fill level at the rate $Q_\text{in}/A$. To do this, write a new function
   `sink_rate_with_inflow(level)`.
2. Use Euler's method to compute the fill level over $30\,\text{min}$ with a
   step size of $10\,\text{s}$, and plot it.
3. Answer without code: what fill level does the tank approach? Compute it
   from the condition that inflow and outflow are equal, and compare it with
   your plot.

```{code-cell} python
# code cell
```
