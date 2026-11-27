---
kernelspec:
  name: python3
  display_name: 'Python 3'
---

# 9.2 State of Charge from the Charging Curve

In Chapter 9.1, you computed the energy charged from a fast charger's log. Now
the electric car stays at the charger longer, and you use the cumulative
energy to track the battery's state of charge minute by minute. Work through
the parts in pairs if possible, and in order.

````{admonition} Project: Charge to 80 percent or drive on? (✩✩)
:class: tip
A family is taking the electric car from Chapter 9.1 on vacation. At a highway
rest stop, the car arrives with a 10 percent state of charge. During the lunch
break, it is plugged into the fast charger for $45\,\text{min}$. When the
family leaves, the car shows 96 percent. This time, the charger's app logged
the charging power every minute. As in Chapter 9.1, we neglect charging
losses.

| Quantity | Value |
| --- | --- |
| Battery capacity | $75\,\text{kWh}$ |
| State of charge on arrival | 10 percent |
| State of charge shown after $45\,\text{min}$ | 96 percent |
| Log | charging power in kW, every minute from $0$ to $45\,\text{min}$ |

Many guides recommend charging only up to 80 percent on long trips. The
questions are when the battery reaches 80 and 95 percent, and whether it is
worth charging beyond 80 percent.
````

First run the following two cells. The first contains the battery data and the
charger's log, and the second plots the charging curve. In the code, `soc` is
short for state of charge.

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt

# battery capacity in kWh
capacity = 75.0
# state of charge on arrival and as shown on departure, in percent
soc_start = 10.0
soc_display = 96.0

# log at one-minute intervals: times in min and charging power in kW
t = np.linspace(0, 45, 46)
power = np.array([
    150.0, 150.0, 150.0, 150.0, 150.0, 150.0, 150.0, 150.0, 150.0, 150.0,
    150.0, 150.0, 150.0, 135.0, 122.7, 112.5, 103.8, 96.4, 90.0, 84.4,
    79.4, 75.0, 71.1, 67.5, 64.3, 61.4, 58.7, 56.3, 54.0, 51.9,
    50.0, 48.2, 46.6, 45.0, 43.5, 42.2, 40.9, 39.7, 38.6, 37.5,
    36.5, 35.5, 34.6, 33.8, 32.9, 32.1,
])
```

```{code-cell} python
# plot: charging power over time
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(t, power, marker='.')
ax.set_xlabel('Time in min')
ax.set_ylabel('Charging power in kW')
ax.set_title('Log of the fast charger at the rest stop')
ax.grid(True)
plt.show()
```

```{admonition} Part 1: Energy charged and cross-check
:class: tip
Use `np.trapezoid()` to compute the energy charged in the
$45\,\text{min}$. Pay attention to the unit.

As a cross-check, compute the energy a second time from the car's display:
from 10 to 96 percent, 86 percent of the capacity was added. Do the two values
agree? Why can't we expect them to agree exactly?
```

```{code-cell} python
# code cell
```

````{admonition} Hint Part 1
:class: tip
:class: dropdown
Proceed as in the last section of Chapter 9.1: first convert the times to
hours, then `np.trapezoid()` returns kilowatt-hours.
```python
# energy from the log with the trapezoidal rule
t_h = ___
energy_trapezoid = np.trapezoid(___, ___)

# energy from the car's display
energy_display = (___ - ___) / 100 * capacity

print(f'Energy according to the log:     {energy_trapezoid:.2f} kWh')
print(f'Energy according to the display: {energy_display:.2f} kWh')
```
````

````{admonition} Solution Part 1
:class: tip
:class: dropdown
```python
# energy from the log with the trapezoidal rule
t_h = t / 60
energy_trapezoid = np.trapezoid(power, t_h)

# energy from the car's display
energy_display = (soc_display - soc_start) / 100 * capacity

print(f'Energy according to the log:     {energy_trapezoid:.2f} kWh')
print(f'Energy according to the display: {energy_display:.2f} kWh')
```
Output:

```text
Energy according to the log:     64.68 kWh
Energy according to the display: 64.50 kWh
```
The two values differ by only $0.18\,\text{kWh}$. The car displays the state of
charge rounded to whole percentages. A displayed 96 percent can mean
anything between 95.5 and 96.5 percent, which is between $64.13$ and
$64.88\,\text{kWh}$. The value from the log lies within this range, so the
cross-check works out. The display does not allow a more precise check of the
trapezoidal rule, because the rounding hides a small error of the
approximation.
````

````{admonition} Part 2: State of charge minute by minute
:class: tip
Add up the trapezoids in a loop as in the second section of Chapter 9.1.
Afterwards, `energy[k]` contains the energy charged up to the time `t[k]`.
This gives the state of charge in percent:

$$\text{state of charge} = 10 + \frac{\text{energy charged}}{75\,\text{kWh}}
\cdot 100.$$

Compute the array `soc` and plot it over time. The plot is already prepared;
you only need to fill in the gap:

```python
# plot: state of charge over time with lines at 80 and 95 percent
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(t, ___, marker='.', label='state of charge')
ax.plot([0, 45], [80, 80], color='gray', linestyle='--', label='80%')
ax.plot([0, 45], [95, 95], color='gray', linestyle=':', label='95%')
ax.set_xlabel('Time in min')
ax.set_ylabel('State of charge in %')
ax.set_title('State of charge at the rest stop')
ax.legend()
ax.grid(True)
plt.show()
```

Which state of charge did you compute after $45\,\text{min}$? How does the
slope of the curve change, and why?
````

```{code-cell} python
# code cell
```

````{admonition} Hint Part 2
:class: tip
:class: dropdown
The step size is now one minute, that is, $1/60\,\text{h}$. After the loop,
you compute the state of charge in a single line, because NumPy works on the
entire array `energy` at once.
```python
# step size in h
dt = ___

# cumulative energy in kWh
energy = np.zeros(len(power))
for k in range(len(power) - 1):
    trapezoid = ___
    energy[k + 1] = ___

# state of charge in percent
soc = ___
print(f'State of charge after 45 min: {soc[-1]:.1f}%')
```
````

````{admonition} Solution Part 2
:class: tip
:class: dropdown
```python
# step size in h
dt = 1 / 60

# cumulative energy in kWh
energy = np.zeros(len(power))
for k in range(len(power) - 1):
    trapezoid = (power[k] + power[k + 1]) / 2 * dt
    energy[k + 1] = energy[k] + trapezoid

# state of charge in percent
soc = soc_start + energy / capacity * 100
print(f'State of charge after 45 min: {soc[-1]:.1f}%')

# plot: state of charge over time with lines at 80 and 95 percent
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(t, soc, marker='.', label='state of charge')
ax.plot([0, 45], [80, 80], color='gray', linestyle='--', label='80%')
ax.plot([0, 45], [95, 95], color='gray', linestyle=':', label='95%')
ax.set_xlabel('Time in min')
ax.set_ylabel('State of charge in %')
ax.set_title('State of charge at the rest stop')
ax.legend()
ax.grid(True)
plt.show()
```
Output:

```text
State of charge after 45 min: 96.2%
```
The computed state of charge of 96.2 percent matches the display. It is based
on the same energy as in Part 1, because the loop does exactly the same
computation as `np.trapezoid()`. In the first $12\,\text{min}$, the state of
charge rises steadily by just over 3 percentage points per minute, because
$150\,\text{kW}$ for one minute is $2.5\,\text{kWh}$, and that is 3.33 percent
of $75\,\text{kWh}$. After $12\,\text{min}$, it thus reaches 50 percent. After
that, the curve becomes flatter and flatter. Its slope is proportional to the
charging power, which decreases as the battery fills up.
````

````{admonition} Part 3: When are 80 and 95 percent reached?
:class: tip
Use a loop to find the first time in the log at which the state of charge is
at least 80 percent. As soon as you find it, exit the loop with `break` as in
Chapter 8.1. In the same way, find the first time with at least 95 percent.

How long does it take to charge from 10 to 80 percent, and how long do the
next 15 percentage points up to 95 percent take?
````

```{code-cell} python
# code cell
```

````{admonition} Hint Part 3
:class: tip
:class: dropdown
The loop runs over all indices. You check the condition with `if`. For 95
percent, copy the loop and change the threshold.
```python
# first time with at least 80 percent
for k in range(len(soc)):
    if ___:
        t_80 = ___
        break

print(f'80% after {t_80:.0f} min')
```
````

````{admonition} Solution Part 3
:class: tip
:class: dropdown
```python
# first time with at least 80 percent
for k in range(len(soc)):
    if soc[k] >= 80:
        t_80 = t[k]
        break

# first time with at least 95 percent
for k in range(len(soc)):
    if soc[k] >= 95:
        t_95 = t[k]
        break

print(f'80% after {t_80:.0f} min')
print(f'95% after {t_95:.0f} min')
print(f'From 80% to 95%: {t_95 - t_80:.0f} min')
```
Output:

```text
80% after 28 min
95% after 44 min
From 80% to 95%: 16 min
```
The battery needs $28\,\text{min}$ for the first 70 percentage points and
another $16\,\text{min}$ for the next 15 percentage points. Strictly
speaking, it reaches 80 percent between two log entries: after
$27\,\text{min}$, it is at 79.5 percent, and after $28\,\text{min}$, already at
80.7 percent. Our loop, however, only returns whole log minutes. If we connect
the two values with a straight line, we can estimate the time at about
$27.4\,\text{min}$. But this assumes that the state of charge rises steadily
between the two entries.
````

```{admonition} Closing question
:class: tip
1. On the highway, the car uses about $20\,\text{kWh}$ per $100\,\text{km}$.
   How many kilometers of range does it gain per minute of charging when
   charging from 10 to 80 percent, and how many when charging from 80 to 95
   percent? What do you advise the family if there is a fast charger about
   every $50\,\text{km}$ along the highway?
2. The charging electronics set the power based on the state of charge.
   Suppose you know this rule as a formula, but not a single measured value.
   How could you still predict the state of charge minute by minute? Describe
   the idea in words, without code.
```

````{admonition} Solution closing question
:class: tip
:class: dropdown
1. From 10 to 80 percent, the battery takes in 70 percent of $75\,\text{kWh}$,
   that is, $52.5\,\text{kWh}$. This is enough for
   $52.5 / 20 \cdot 100\,\text{km} = 262.5\,\text{km}$. Spread over
   $28\,\text{min}$, this is about $9.4\,\text{km}$ per minute. From 80 to 95
   percent, only $11.25\,\text{kWh}$ is added, enough for about
   $56\,\text{km}$. Spread over $16\,\text{min}$, this is only about
   $3.5\,\text{km}$ per minute, just over a third of the first rate.

   If there is a charger every $50\,\text{km}$, the family should drive on at
   80 percent and not charge again until the battery is at about 20 percent.
   With 20 percent, that is, $15\,\text{kWh}$, the car can still go about
   $75\,\text{km}$ and reaches the next charger with some to spare. Below 50
   percent, the state of charge rises by just over 3 percentage points per
   minute. There, the same 15 percentage points take only $4.5\,\text{min}$
   instead of $16\,\text{min}$. Charging beyond 80 percent pays off mainly if
   the next charger is far away or the break takes longer anyway, as with the
   lunch break here.
2. We start with the known state of charge of 10 percent. The rule gives the
   power at the start. If we assume that it stays the same for one minute, we
   know the energy the battery takes in during this minute. That is exactly
   one rectangle of the left sum from Chapter 9.1. This gives us the state of
   charge after one minute, from that the new power, and so on. We cannot use
   the trapezoidal rule directly here, because it needs the value at the
   right end, and we only know that after the step. This idea is called
   **Euler's method**. We will learn about it in Chapter 10.
````

````{admonition} Bonus exercise: Log with gaps (✩✩✩)
:class: tip
Imagine that, because of a dead zone in the cell network, the app had stored
only seven entries of the same charging session, at unequal intervals:

```python
# log with gaps: times in min and charging power in kW
t_gap = np.array([0.0, 5.0, 10.0, 15.0, 20.0, 30.0, 45.0])
power_gap = np.array([150.0, 150.0, 150.0, 112.5, 79.4, 50.0, 32.1])
```

1. Compute the energy charged with `np.trapezoid()` and compare it with the
   result from Part 1.
2. The loop from Part 2 assumes equal intervals. Change it so that each
   trapezoid has its own width `t_gap[k + 1] - t_gap[k]`. Check that you get
   the same result as with `np.trapezoid()`.
3. Answer without code: in which intervals do the trapezoids give too much
   energy, and in which too little? Think of the kink in the charging curve at
   $12\,\text{min}$.
4. Add an entry at $12\,\text{min}$ with $150\,\text{kW}$. First guess without
   code: does the result move closer to the complete log from Part 1? Then
   check your guess with `np.trapezoid()`.
````

```{code-cell} python
# code cell
```

````{admonition} Solution bonus exercise
:class: tip
:class: dropdown
1. `np.trapezoid()` computes the width of each trapezoid itself from the
   times:

   ```python
   # task 1: log with gaps
   t_gap = np.array([0.0, 5.0, 10.0, 15.0, 20.0, 30.0, 45.0])
   power_gap = np.array([150.0, 150.0, 150.0, 112.5, 79.4, 50.0, 32.1])
   energy_gap = np.trapezoid(power_gap, t_gap / 60)
   print(f'Energy with gaps: {energy_gap:.2f} kWh')
   ```

   Output:

   ```text
   Energy with gaps: 64.98 kWh
   ```

   That is only $0.30\,\text{kWh}$ more than with the complete log, even
   though there are seven values instead of 46.
2. In the loop, we compute the width of each interval separately, in hours:

   ```python
   # task 2: trapezoids with their own width
   energy_loop = np.zeros(len(power_gap))
   for k in range(len(power_gap) - 1):
       width = (t_gap[k + 1] - t_gap[k]) / 60
       trapezoid = (power_gap[k] + power_gap[k + 1]) / 2 * width
       energy_loop[k + 1] = energy_loop[k] + trapezoid
   print('Cumulative energy in kWh:', np.round(energy_loop, 2))
   ```

   Output:

   ```text
   Cumulative energy in kWh: [ 0.   12.5  25.   35.94 43.93 54.72 64.98]
   ```

   The last value matches `np.trapezoid()`.
3. The kink lies between $10$ and $15\,\text{min}$. The line segment from
   $150$ to $112.5\,\text{kW}$ cuts off the corner, so the trapezoid is about
   $0.55\,\text{kWh}$ too small. After that, the charging curve sags, and the
   line segments between two entries run above the curve. There, the
   trapezoids are too large. This matters most in the two long intervals:
   from $20$ to $30\,\text{min}$, it is about $0.37\,\text{kWh}$, and from
   $30$ to $45\,\text{min}$, about $0.32\,\text{kWh}$. The errors partly
   cancel each other out.
4. We insert the entry at the right position in both arrays:

   ```python
   # task 4: additional entry at 12 min
   t_with_12 = np.array([0.0, 5.0, 10.0, 12.0, 15.0, 20.0, 30.0, 45.0])
   power_with_12 = np.array([150.0, 150.0, 150.0, 150.0, 112.5, 79.4, 50.0,
                             32.1])
   energy_with_12 = np.trapezoid(power_with_12, t_with_12 / 60)
   print(f'Energy with entry at 12 min: {energy_with_12:.2f} kWh')
   ```

   Output:

   ```text
   Energy with entry at 12 min: 65.60 kWh
   ```

   The result gets worse: it is now $0.92\,\text{kWh}$ instead of
   $0.30\,\text{kWh}$ above the complete log. The new entry does remove the
   cut-off corner, and the trapezoid from $12$ to $15\,\text{min}$ is now only
   about $0.08\,\text{kWh}$ too large. Before, however, the too-small area at
   the corner partly compensated for the too-large trapezoids after
   $15\,\text{min}$. This compensation is now missing. So a good overall
   result does not mean that every single trapezoid is good, and an
   additional measured value does not automatically make the result more
   accurate.
````
