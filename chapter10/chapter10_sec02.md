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

````{admonition} Project: Is the maintenance window long enough to drain the tank? (✩✩)
:class: tip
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
````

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

````{admonition} Part 1: The right-hand side of the ODE
:class: tip
Write a function `sink_rate(level)` that returns the right-hand side of the
ODE in m/s for a fill level in m. If the tank is empty, that is, if the fill
level is zero or less, nothing flows out anymore. In that case, the function
returns `0.0`.

Call the function for the fill levels $1.0\,\text{m}$ and $0.25\,\text{m}$.
By how many millimeters per second does the liquid level drop in each case?
Why does it drop exactly half as fast at a quarter of the initial fill level?
````

```{code-cell} python
# code cell
```

````{admonition} Hint Part 1
:class: tip
:class: dropdown
Proceed as with `charging_power()` in Chapter 10.1: an `if` statement
distinguishes two cases. `np.sqrt()` computes the square root.
```python
def sink_rate(level):
    """Rate of change of the fill level in m/s for a fill level in m."""
    if ___:
        return 0.0
    else:
        return ___

# sink rate at full and at a quarter of the initial fill level in mm/s
rate_full = sink_rate(___) * 1000
rate_quarter = sink_rate(___) * 1000
print(f'Fill level 1.00 m: {rate_full:.2f} mm/s')
print(f'Fill level 0.25 m: {rate_quarter:.2f} mm/s')
```
````

````{admonition} Solution Part 1
:class: tip
:class: dropdown
```python
def sink_rate(level):
    """Rate of change of the fill level in m/s for a fill level in m."""
    if level <= 0:
        return 0.0
    else:
        factor = discharge_coeff * area_valve / area_tank
        return -factor * np.sqrt(2 * g * level)

# sink rate at full and at a quarter of the initial fill level in mm/s
rate_full = sink_rate(1.0) * 1000
rate_quarter = sink_rate(0.25) * 1000
print(f'Fill level 1.00 m: {rate_full:.2f} mm/s')
print(f'Fill level 0.25 m: {rate_quarter:.2f} mm/s')
```
Output:

```text
Fill level 1.00 m: -2.60 mm/s
Fill level 0.25 m: -1.30 mm/s
```
When the tank is full, the liquid level drops by $2.6\,\text{mm}$ per second,
which is just over $15\,\text{cm}$ per minute. At a quarter of the initial
fill level, it is only $1.3\,\text{mm/s}$. The fill level appears under the
square root, and $\sqrt{1/4} = 1/2$. The emptier the tank, the more slowly the
coolant flows out.
````

````{admonition} Part 2: When is the tank empty?
:class: tip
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
````

```{code-cell} python
# code cell
```

````{admonition} Hint Part 2
:class: tip
:class: dropdown
Call `euler()` as in Chapter 10.1 and pass `sink_rate` without parentheses.
You can find the first time at which the tank is empty in the same way you
found the 80 percent mark in Part 3 of Chapter 9.2, with `for`, `if` and
`break`. For the comparison, copy both steps and change the step size and the
variable names.
```python
# Euler's method with a step size of 10 s
t, level = euler(___, ___, ___, ___)

# first time at which the tank is empty
for k in range(len(level)):
    if ___:
        t_empty = ___
        break

# for comparison: step size 1 s
t_fine, level_fine = euler(___, ___, ___, ___)
for k in range(len(level_fine)):
    if ___:
        t_empty_fine = ___
        break

print(f'Step size 10 s: empty after {t_empty:.0f} s')
print(f'Step size  1 s: empty after {t_empty_fine:.0f} s')
```
````

````{admonition} Solution Part 2
:class: tip
:class: dropdown
```python
# Euler's method with a step size of 10 s
t, level = euler(sink_rate, level_start, 10.0, 900.0)

# first time at which the tank is empty
for k in range(len(level)):
    if level[k] <= 0:
        t_empty = t[k]
        break

# for comparison: step size 1 s
t_fine, level_fine = euler(sink_rate, level_start, 1.0, 900.0)
for k in range(len(level_fine)):
    if level_fine[k] <= 0:
        t_empty_fine = t_fine[k]
        break

print(f'Step size 10 s: empty after {t_empty:.0f} s')
print(f'Step size  1 s: empty after {t_empty_fine:.0f} s')

# plot: fill level over time
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(t / 60, level, label='valve 25 mm')
ax.set_xlabel('Time in min')
ax.set_ylabel('Fill level in m')
ax.set_title('Draining the coolant')
ax.legend()
ax.grid(True)
plt.show()
```
Output:

```text
Step size 10 s: empty after 750 s
Step size  1 s: empty after 767 s
```
With a step size of $10\,\text{s}$, the tank is empty after
$750\,\text{s} = 12.5\,\text{min}$; with $1\,\text{s}$, not until
$767\,\text{s}$. With a smaller step size, Euler's method is more accurate.
So with $10\,\text{s}$, it reports the empty tank too early. Each step uses
the sink rate at the start of the step. Because the level drops more and more
slowly, it drops fastest at the start of the step, and the fill level falls
too quickly. The cause is the same as for charging in Chapter 10.1, except
that there the state of charge rose too quickly.

Because this ODE is also autonomous, the workaround from Chapter 10.1 works.
Here, we can even evaluate the integral by hand. The result is that the tank
is empty after

$$T = \frac{A}{\mu\,a}\sqrt{\frac{2 h_0}{g}} = 771\,\text{s},$$

where $h_0$ is the initial fill level. So with $10\,\text{s}$, Euler's method
is off by $21\,\text{s}$, and with $1\,\text{s}$, by only $4\,\text{s}$. The
difference of $17\,\text{s}$ between the two computations was already a good
indication of the error.

The curve drops steeply at first and then becomes flatter and flatter. In the
last step, the fill level slips slightly below zero, to $-0.2\,\text{mm}$.
After that, `sink_rate()` returns zero, and the fill level stays the same.
This is not visible in the plot.
````

````{admonition} Part 3: A larger valve
:class: tip
Compute the fill level again for the $32\,\text{mm}$ valve. It has the same
discharge coefficient as the current valve. To do this, write a second
function `sink_rate_32(level)` with the cross-sectional area
`area_valve_32` of the larger valve. Do not overwrite `area_valve`. Otherwise,
`sink_rate()` will silently use the larger valve the next time you run the
cell from Part 2. Also store the results under new names so that the values
from Part 2 are not lost.

When will the tank be empty with the larger valve? Again, use a step size of
$10\,\text{s}$, and plot the results for both valves in a single figure.
````

```{code-cell} python
# code cell
```

````{admonition} Hint Part 3
:class: tip
:class: dropdown
Copy `sink_rate()` from Part 1 and change the name and the cross-sectional
area of the valve. Then copy your code from Part 2 for the step size
$10\,\text{s}$ and change the names of the results. In the plot, draw both
curves with two calls to `ax.plot()`.
```python
# cross-sectional area of the larger valve in m^2
area_valve_32 = ___

def sink_rate_32(level):
    """Rate of change of the fill level in m/s for the 32 mm valve."""
    if level <= 0:
        return 0.0
    else:
        factor = discharge_coeff * ___ / area_tank
        return -factor * np.sqrt(2 * g * level)

# Euler's method for the larger valve
t_32, level_32 = euler(___, ___, ___, ___)

# first time at which the tank is empty
for k in range(len(level_32)):
    if ___:
        t_empty_32 = ___
        break

print(f'Valve 32 mm: empty after {t_empty_32:.0f} s')

# plot: fill level over time for both valves
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(t / 60, level, label='valve 25 mm')
ax.plot(___, ___, label='valve 32 mm')
ax.set_xlabel('Time in min')
ax.set_ylabel('Fill level in m')
ax.set_title('Draining the coolant')
ax.legend()
ax.grid(True)
plt.show()
```
````

````{admonition} Solution Part 3
:class: tip
:class: dropdown
```python
# cross-sectional area of the larger valve in m^2
area_valve_32 = np.pi * 0.032**2 / 4

def sink_rate_32(level):
    """Rate of change of the fill level in m/s for the 32 mm valve."""
    if level <= 0:
        return 0.0
    else:
        factor = discharge_coeff * area_valve_32 / area_tank
        return -factor * np.sqrt(2 * g * level)

# Euler's method for the larger valve
t_32, level_32 = euler(sink_rate_32, level_start, 10.0, 900.0)

# first time at which the tank is empty
for k in range(len(level_32)):
    if level_32[k] <= 0:
        t_empty_32 = t_32[k]
        break

print(f'Valve 32 mm: empty after {t_empty_32:.0f} s')

# plot: fill level over time for both valves
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(t / 60, level, label='valve 25 mm')
ax.plot(t_32 / 60, level_32, label='valve 32 mm')
ax.set_xlabel('Time in min')
ax.set_ylabel('Fill level in m')
ax.set_title('Draining the coolant')
ax.legend()
ax.grid(True)
plt.show()
```
Output:

```text
Valve 32 mm: empty after 450 s
```
With the larger valve, Euler's method reports the empty tank after
$450\,\text{s} = 7.5\,\text{min}$. As in Part 2, this is a little too early.
The exact formula from the solution of Part 2 gives $470\,\text{s}$, just
under $7.9\,\text{min}$. The cross-sectional area of the valve grows with the
square of the diameter, that is, by a factor of $(32/25)^2 = 1.64$. At every
fill level, 1.64 times as much coolant therefore flows out, so the time it
takes to empty the tank drops by exactly this factor:
$771 / 1.64 = 470\,\text{s}$.
````

```{admonition} Closing question
:class: tip
1. Is the $10\,\text{min}$ in the maintenance schedule enough with the
   current valve? Is it worth switching to the larger valve? Is the step size
   of $10\,\text{s}$ accurate enough for this decision?
2. Use your plot for the $25\,\text{mm}$ valve to determine when the fill
   level has dropped to $0.5\,\text{m}$. Why does the second half take so much
   longer than the first?
```

````{admonition} Solution closing question
:class: tip
:class: dropdown
1. With the current valve, draining takes almost $13\,\text{min}$, so the
   $10\,\text{min}$ in the maintenance schedule is not enough. With the
   $32\,\text{mm}$ valve, the tank is empty after $7.5$ to just under
   $8\,\text{min}$, leaving more than $2\,\text{min}$ to spare. Switching is
   worthwhile if the maintenance window is to stay the same. The step size of
   $10\,\text{s}$ is good enough for this decision. Reducing the step size by
   a factor of ten shifted the time in Part 2 by only $17\,\text{s}$. The
   results for both valves, however, differ from the $10\,\text{min}$ by more
   than $2\,\text{min}$.
2. After just under $4\,\text{min}$ ($226\,\text{s}$, to be exact), the fill
   level has dropped to $0.5\,\text{m}$. The second half takes about another
   $9\,\text{min}$, more than twice as long. The lower the
   level, the lower the pressure on the valve and the more slowly the coolant
   flows out. The same amount flows out in both halves, but in the second half
   at a much smaller volume flow rate.
````

````{admonition} Bonus exercise: Forgotten refill (✩✩✩)
:class: tip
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
````

```{code-cell} python
# code cell
```

````{admonition} Solution bonus exercise
:class: tip
:class: dropdown
1. The inflow of $30\,\text{L/min}$ corresponds to
   $0.0005\,\text{m}^3/\text{s}$. It is added to the original sink rate as a
   positive term:

   ```python
   # task 1: inflow in m^3/s
   inflow = 30 / 1000 / 60

   def sink_rate_with_inflow(level):
       """Rate of change of the fill level in m/s with refill inflow."""
       return inflow / area_tank + sink_rate(level)
   ```

2. We compute $1800\,\text{s}$ with the same step size as before:

   ```python
   # task 2: Euler's method for 30 min
   t_in, level_in = euler(sink_rate_with_inflow, level_start, 10.0, 1800.0)
   print(f'Fill level after 30 min: {level_in[-1]:.3f} m')

   # task 2: plot
   fig, ax = plt.subplots(figsize=(7, 4))
   ax.plot(t_in / 60, level_in, label='with inflow 30 L/min')
   ax.set_xlabel('Time in min')
   ax.set_ylabel('Fill level in m')
   ax.set_title('Draining while the refill is running')
   ax.legend()
   ax.grid(True)
   plt.show()
   ```

   Output:

   ```text
   Fill level after 30 min: 0.152 m
   ```

   The tank never empties. The fill level drops more and more slowly
   and approaches a fixed value.
3. The fill level stops changing when exactly as much flows out as flows in:
   $Q_\text{in} = \mu\,a\sqrt{2 g h}$. Solving for $h$ gives

   $$h = \frac{1}{2g}\Bigl(\frac{Q_\text{in}}{\mu\,a}\Bigr)^2
   = \frac{1}{2 \cdot 9.81}\Bigl(\frac{0.0005}{0.6 \cdot 0.000491}\Bigr)^2
   \approx 0.147\,\text{m}.$$

   This matches the plot, which approaches this value from above and is at
   $0.152\,\text{m}$ after $30\,\text{min}$. So as long as the refill is
   running, about $15\,\text{cm}$ of coolant remains in the tank, roughly
   $74\,\text{L}$.
````
