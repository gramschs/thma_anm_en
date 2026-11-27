---
kernelspec:
  name: python3
  display_name: 'Python 3'
---

# 9.1 Energy from the Charging Curve

In Chapter 7.1, we computed the velocity of the AGV from the distance it
traveled, that is, we differentiated. Now we go the other way. An electric car
is charging at a fast charger. The charger's app logs the charging power in
kilowatts every five minutes. The bill, however, shows the energy charged in
kilowatt-hours. *How do we compute the energy charged from the logged power
values?*

The energy is the integral of the power over time, or, visually, the area
under the charging curve. But we only know the power at individual points in
time, as a sequence of numbers and not as a formula. So we approximate the
integral from the measured values. This approximation is called **numerical
integration** or **quadrature**.

## Learning objectives

```{admonition} Learning objectives
:class: attention
* [ ] You can interpret the energy as the area under the power curve and
  approximate it with the **left sum** and the **right sum**.
* [ ] You can explain which of the two sums gives too much energy and which
  gives too little when the power is decreasing.
* [ ] You can explain the **trapezoidal rule** and program it as a loop that
  adds up the energy step by step.
* [ ] You can use `np.trapezoid()` and know what unit the result is in.
```

## How much energy was charged?

The electric car has a $75\,\text{kWh}$ battery and arrives at the charger
with a 10 percent state of charge. The **state of charge** tells us what
fraction of the $75\,\text{kWh}$ is stored in the battery. After half an
hour, the car drives on. The charger's bill shows $54.72\,\text{kWh}$. A meter
in the charger measures this value continuously, not just every five minutes.
We check whether the app's log matches it. We neglect charging losses: all the
energy the charger delivers ends up in the battery.

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt

# times of the log entries in min
t = np.array([0.0, 5.0, 10.0, 15.0, 20.0, 25.0, 30.0])
# charging power in kW
power = np.array([150.0, 150.0, 150.0, 112.5, 79.4, 61.4, 50.0])
```

A plot shows how the charging power changes during the half hour.

```{code-cell} python
# plot: charging power over time
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(t, power, marker='o')
ax.set_xlabel('Time in min')
ax.set_ylabel('Charging power in kW')
ax.set_title('Fast charger log')
ax.grid(True)
plt.show()
```

For the first ten minutes, the log shows full power. After that, the power
drops as the battery fills up. During fast charging, the charging electronics
reduce the current above a certain state of charge to protect the battery. For
this car, the threshold is 50 percent.

At constant power, the energy is simply power times time. In the first ten
minutes, that is, in $1/6\,\text{h}$, the battery therefore takes in this
energy:

$$E = 150\,\text{kW} \cdot \frac{1}{6}\,\text{h} = 25\,\text{kWh}.$$

In the plot, this is the area of a rectangle with a height of $150\,\text{kW}$
and a width of $10\,\text{min}$. If the power changes, the rectangle becomes
the area under the curve. Mathematically, this is a definite integral:

$$E = \int_{0}^{T} P(t)\,\mathrm{d}t.$$

```{admonition} Math refresher: the integral as an area
:class: note
The definite integral $\int_a^b f(t)\,\mathrm{d}t$ is the area between the
graph of $f$ and the $t$-axis from $a$ to $b$. Where the graph lies below the
axis, the area counts as negative. If the integrand has a unit, the integral
has the unit of the integrand times the unit of $t$, here kilowatts times
hours. You can review the basics in the
[Preparation](chapter09_sec00.md).
```

The simplest approximation splits the area into rectangles, one for each time
interval between two log entries. For the height, we use the power at the
beginning of the interval, that is, at its left end. This gives the
**left sum**. With $n$ intervals of width $\Delta t$ and the measured values
$P_0, P_1, \dots, P_n$, it is

$$E \approx \bigl(P_0 + P_1 + \dots + P_{n-1}\bigr)\,\Delta t.$$

The last measured value $P_n$ does not appear, because it is the right end of
the last interval. To get kilowatt-hours, we convert the step size from
minutes to hours.

```{code-cell} python
# step size in h: 5 min is 5/60 h
dt = 5 / 60

# left sum: rectangle height is the power at the start of the interval
energy_left = 0.0
for k in range(len(power) - 1):
    energy_left = energy_left + power[k] * dt
print(f'Left sum: {energy_left:.2f} kWh')
```

The left sum gives $58.61\,\text{kWh}$, almost $4\,\text{kWh}$ more than the
bill. To see where the difference comes from, we draw the rectangles.
`ax.bar()` draws bars at the positions `t[:-1]`, which are all times except
the last one. With `align='edge'`, each bar starts at its time, and with
`width=5`, it is five minutes wide.

```{code-cell} python
# plot: rectangles of the left sum and measured values
fig, ax = plt.subplots(figsize=(7, 4))
ax.bar(t[:-1], power[:-1], width=5, align='edge', alpha=0.3,
       edgecolor='black', label='rectangles of the left sum')
ax.plot(t, power, marker='o', label='measured values')
ax.set_xlabel('Time in min')
ax.set_ylabel('Charging power in kW')
ax.set_title('Left sum')
ax.legend()
ax.grid(True)
plt.show()
```

From $10\,\text{min}$ on, the rectangles stick out above the curve. Because the
power is decreasing, the value at the left end is the largest in the interval.
So when the power is decreasing, the left sum gives too much energy.

```{admonition} Mini-exercise (✩)
:class: tip
1. Using the power at the end of each interval as the height of the rectangle
   gives the **right sum**. Change the loop and compute the right sum.
2. Answer without code: does the right sum give too much or too little energy?
   Explain in one sentence.
3. Answer without code: why are the rectangles of the left sum and the right
   sum the same in the first ten minutes?
```

```{code-cell} python
# code cell
```

````{admonition} Solution
:class: tip
:class: dropdown
1. Instead of `power[k]`, we use `power[k + 1]`, the value at the right end of
   the interval:

   ```python
   # task 1: right sum
   energy_right = 0.0
   for k in range(len(power) - 1):
       energy_right = energy_right + power[k + 1] * dt
   print(f'Right sum: {energy_right:.2f} kWh')
   ```

   The right sum gives $50.27\,\text{kWh}$.
2. The right sum gives too little energy. When the power is decreasing, the
   value at the right end is the smallest in the interval, so the rectangles
   stay below the curve.
3. In the first ten minutes, the power is a constant $150\,\text{kW}$. The left
   and right ends have the same value, so both rectangles have the same height
   and match the area under the curve exactly.
````

## Rectangles or trapezoids?

The left sum gives too much, the right sum too little. The plot itself
suggests a better idea: `ax.plot()` connects neighboring measured points with
line segments. The area under such a line segment is a **trapezoid**. Its area
is the mean of the two end values times the width:

$$\Delta E_k = \frac{P_k + P_{k+1}}{2}\,\Delta t.$$

Adding up all the trapezoids gives the **trapezoidal rule**:

$$E \approx \Bigl(\frac{P_0}{2} + P_1 + \dots + P_{n-1} + \frac{P_n}{2}\Bigr)
\,\Delta t.$$

The interior measured values belong to two trapezoids and count in full. The
two end values belong to only one trapezoid each and count only half.

We add up the trapezoids in a loop. After each interval, we record how much
energy has been charged so far. For this, we first create the array `energy`
with `np.zeros()`. At the start, no energy has been charged yet, so
`energy[0]` stays zero. Each subsequent entry is the previous one plus the next
trapezoid.

```{code-cell} python
# cumulative energy: energy[k] is the energy in kWh charged up to the time t[k]
energy = np.zeros(len(power))
for k in range(len(power) - 1):
    trapezoid = (power[k] + power[k + 1]) / 2 * dt
    energy[k + 1] = energy[k] + trapezoid
print('Cumulative energy in kWh:', np.round(energy, 2))
```

According to the trapezoidal rule, $54.44\,\text{kWh}$ has been charged after
$30\,\text{min}$. That is only $0.28\,\text{kWh}$ less than what the
charger's meter measures. The left sum was off by almost $4\,\text{kWh}$, the
right sum by just over $4\,\text{kWh}$. The plot shows the trapezoids at the
top and the cumulative energy at the bottom. `ax.fill_between()` fills the
area between the line segments and the time axis, which is exactly the
trapezoids. `ax.vlines()` draws a vertical line from zero to the measured value
at each measurement time, separating the trapezoids from each other.

```{code-cell} python
# plot: trapezoids under the charging curve and cumulative energy
fig, ax = plt.subplots(nrows=2, ncols=1, figsize=(7, 6), sharex=True)

ax[0].fill_between(t, power, alpha=0.3, label='trapezoids')
ax[0].vlines(t, 0, power, color='gray', linewidth=1)
ax[0].plot(t, power, marker='o', label='measured values')
ax[0].set_ylabel('Charging power in kW')
ax[0].set_title('Trapezoidal rule')

ax[1].plot(t, energy, marker='o', label='trapezoidal rule')
ax[1].plot(30, 54.72, marker='D', color='gray', label='bill')
ax[1].set_xlabel('Time in min')
ax[1].set_ylabel('Energy charged in kWh')

for single_axis in ax:
    single_axis.legend()
    single_axis.grid(True)
plt.tight_layout()
plt.show()
```

The cumulative energy rises steadily during the first ten minutes and then
more and more slowly. The slope of each line segment is the average charging
power in the interval. So the higher the power, the faster the energy grows.
For the actual energy charged as a function of time, even more is true: its
derivative is the charging power. Integration and differentiation are inverse
operations.

```{admonition} Mini-exercise (✩)
:class: tip
An electric van is charging at the company's wallbox. The wallbox logs the
charging power every $30\,\text{min}$:

| Time in min | 0 | 30 | 60 | 90 |
|---|---|---|---|---|
| Charging power in kW | 11 | 11 | 7 | 3 |

1. Without code, compute the three trapezoid areas and the total energy
   charged. Pay attention to the unit of the step size.
2. Check your result with the loop from this section.
3. Answer without code: why does the trapezoidal rule always give exactly the
   mean of the left sum and the right sum?
```

```{code-cell} python
# code cell
```

````{admonition} Solution
:class: tip
:class: dropdown
1. The step size is $30\,\text{min} = 0.5\,\text{h}$. The three trapezoids
   have the areas $(11 + 11)/2 \cdot 0.5 = 5.5\,\text{kWh}$,
   $(11 + 7)/2 \cdot 0.5 = 4.5\,\text{kWh}$ and
   $(7 + 3)/2 \cdot 0.5 = 2.5\,\text{kWh}$. Together, that is
   $12.5\,\text{kWh}$.
2. We reuse the loop with the new measured values:

   ```python
   # task 2: measured values of the wallbox, step size in h
   power_wallbox = np.array([11.0, 11.0, 7.0, 3.0])
   dt_wallbox = 0.5

   # task 2: cumulative energy with the trapezoidal rule
   energy_wallbox = np.zeros(len(power_wallbox))
   for k in range(len(power_wallbox) - 1):
       trapezoid = (power_wallbox[k] + power_wallbox[k + 1]) / 2 * dt_wallbox
       energy_wallbox[k + 1] = energy_wallbox[k] + trapezoid
   print('Cumulative energy in kWh:', energy_wallbox)
   ```

   The output `[ 0.   5.5 10.  12.5]` confirms the calculation by hand.
3. Each trapezoid has the area $(P_k + P_{k+1})/2 \cdot \Delta t$. This is the
   mean of the left-sum rectangle $P_k\,\Delta t$ and the right-sum rectangle
   $P_{k+1}\,\Delta t$. Since this holds for every interval, it also holds for
   the sum. For the fast charger, we get
   $(58.61 + 50.27)/2 = 54.44\,\text{kWh}$.
````

## What does np.trapezoid() return?

NumPy provides the trapezoidal rule as the function `np.trapezoid(y, x)`. Its
first argument is the function values, and its second argument is the points
they belong to. The function computes the step size itself from the distances
between the points. In NumPy versions before 2.0, the function is called
`np.trapz()`. We pass in the charger's log as it is.

```{code-cell} python
# trapezoidal rule with NumPy: first the function values, then the times
energy_np = np.trapezoid(power, t)
print(f'np.trapezoid(): {energy_np:.1f}')
```

The result $3266.5$ is about sixty times as large as that of our loop. *Did
NumPy make a mistake?* No. The times in `t` are in minutes, so the result has
the unit kilowatts times minutes. Dividing by 60 gives $54.44\,\text{kWh}$
again. In our loop, we converted the step size to hours. With
`np.trapezoid()`, we convert the times instead.

```{code-cell} python
# convert the times to h, then the energy comes out in kWh
t_h = t / 60
energy_np = np.trapezoid(power, t_h)
print(f'np.trapezoid(): {energy_np:.2f} kWh')
```

```{admonition} Caution: the unit of the result
:class: warning
`np.trapezoid()` knows nothing about units. The result has the unit of the
function values times the unit of the points. So convert the points to the
appropriate unit first, for example minutes to hours.
```

With the five-minute log, the trapezoidal rule came out $0.28\,\text{kWh}$
below the meter. The app can also export the log at one-minute intervals. At
$0, 5, 10, \dots, 30\,\text{min}$, it contains the same values as above.

```{code-cell} python
# log at one-minute intervals: times in min and charging power in kW
t_fine = np.linspace(0, 30, 31)
power_fine = np.array([
    150.0, 150.0, 150.0, 150.0, 150.0, 150.0, 150.0, 150.0, 150.0, 150.0,
    150.0, 150.0, 150.0, 135.0, 122.7, 112.5, 103.8, 96.4, 90.0, 84.4,
    79.4, 75.0, 71.1, 67.5, 64.3, 61.4, 58.7, 56.3, 54.0, 51.9,
    50.0,
])
```

For the fine log, we also convert the times to hours.

```{code-cell} python
# trapezoidal rule for the one-minute log
energy_fine = np.trapezoid(power_fine, t_fine / 60)
print(f'One-minute log: {energy_fine:.2f} kWh')
```

With the one-minute log, the trapezoidal rule gives $54.74\,\text{kWh}$, only
$0.02\,\text{kWh}$ more than the meter. A plot of both logs shows where the
larger error of the five-minute log comes from.

```{code-cell} python
# plot: one-minute log and five-minute log
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(t_fine, power_fine, marker='.', label='one-minute log')
ax.plot(t, power, marker='o', label='five-minute log')
ax.set_xlabel('Time in min')
ax.set_ylabel('Charging power in kW')
ax.set_title('Charging curve at two resolutions')
ax.legend()
ax.grid(True)
plt.show()
```

At $12\,\text{min}$, the battery reaches a 50 percent state of charge, and the
charging electronics begin to reduce the power. The charging curve has a kink
there. The five-minute log connects $150\,\text{kW}$ at $10\,\text{min}$
directly to $112.5\,\text{kW}$ at $15\,\text{min}$ and cuts off the corner. In
this interval alone, just over half a kilowatt-hour is lost. The
trapezoidal rule cannot see what happens between two measured values. As a
rule, the smaller the step size, the less this matters. In Chapter 9.3, we
investigate how fast the error decreases with the step size.

`np.trapezoid()` has one more advantage over our loop: the distances between
the points may differ. Each trapezoid then gets its own width.

```{admonition} Mini-exercise (✩)
:class: tip
1. Answer without code: what value does `np.trapezoid(power, t) / 60` return,
   and in which unit?
2. Use `np.trapezoid()` and the one-minute log to compute the energy charged
   in the first $12\,\text{min}$. `t_fine[:13]` returns the first 13 entries,
   that is, the times from $0$ to $12\,\text{min}$. What is the battery's
   state of charge after $12\,\text{min}$?
3. Answer without code: after $15\,\text{min}$, the line segments of the
   five-minute log run above the curve of the one-minute log. Do the
   trapezoids give too much or too little energy there?
```

```{code-cell} python
# code cell
```

````{admonition} Solution
:class: tip
:class: dropdown
1. `np.trapezoid(power, t)` returns $3266.5\,\text{kW} \cdot \text{min}$.
   Divided by 60, this gives $54.44\,\text{kWh}$, the same value as with the
   times in hours.
2. We pass in only the first 13 entries of both arrays:

   ```python
   # task 2: energy in the first 12 min
   energy_12 = np.trapezoid(power_fine[:13], t_fine[:13] / 60)

   # task 2: state of charge after 12 min, starting at 10 percent
   state_of_charge_12 = 10 + energy_12 / 75 * 100
   print(f'Energy after 12 min:          {energy_12:.1f} kWh')
   print(f'State of charge after 12 min: {state_of_charge_12:.0f}%')
   ```

   During the first $12\,\text{min}$, the battery charges at a constant
   $150\,\text{kW}$, so it takes up
   $150\,\text{kW} \cdot 0.2\,\text{h} = 30\,\text{kWh}$. That is 40 percent of
   $75\,\text{kWh}$. The battery then has a 50 percent state of charge, which
   is exactly where the charging electronics begin to reduce the power.
3. If the line segments run above the curve, the trapezoids are larger than
   the area under the curve. So the trapezoidal rule gives too much energy
   there. This makes up for part of the energy missing between $10$ and
   $15\,\text{min}$, which is why the overall result is only
   $0.28\,\text{kWh}$ below the meter.
````

## Summary and outlook

The energy is the integral of the power over time, that is, the area under
the charging curve. If the power is only available as a series of
measurements, we approximate this area. The left sum and the right sum use
rectangles. When the power is decreasing, the left sum gives too much energy
and the right sum too little. The trapezoidal rule connects the measured
points with line segments and is the mean of the two sums. If we add up the
trapezoids in a loop, we get the energy charged up to each point in time.
NumPy provides the trapezoidal rule as `np.trapezoid()`. The result has the
unit of the function values times the unit of the points, so we convert
minutes to hours first.

In Chapter 9.2, the electric car stays at the charger longer. Using the
cumulative energy, you will compute when the battery reaches 80 percent and
decide whether it is worth continuing to charge up to 95 percent.
