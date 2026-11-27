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

## Project: Charge to 80 percent or drive on? (✩✩)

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

## Part 1: Energy charged and cross-check

Use `np.trapezoid()` to compute the energy charged in the
$45\,\text{min}$. Pay attention to the unit.

As a cross-check, compute the energy a second time from the car's display:
from 10 to 96 percent, 86 percent of the capacity was added. Do the two values
agree? Why can't we expect them to agree exactly?

```{code-cell} python
# code cell
```

## Part 2: State of charge minute by minute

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

```{code-cell} python
# code cell
```

## Part 3: When are 80 and 95 percent reached?

Use a loop to find the first time in the log at which the state of charge is
at least 80 percent. As soon as you find it, exit the loop with `break` as in
Chapter 8.1. In the same way, find the first time with at least 95 percent.

How long does it take to charge from 10 to 80 percent, and how long do the
next 15 percentage points up to 95 percent take?

```{code-cell} python
# code cell
```

## Closing question

1. On the highway, the car uses about $20\,\text{kWh}$ per $100\,\text{km}$.
   How many kilometers of range does it gain per minute of charging when
   charging from 10 to 80 percent, and how many when charging from 80 to 95
   percent? What do you advise the family if there is a fast charger about
   every $50\,\text{km}$ along the highway?
2. The charging electronics set the power based on the state of charge.
   Suppose you know this rule as a formula, but not a single measured value.
   How could you still predict the state of charge minute by minute? Describe
   the idea in words, without code.

## Bonus exercise: Log with gaps (✩✩✩)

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

```{code-cell} python
# code cell
```
