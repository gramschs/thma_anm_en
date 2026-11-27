---
kernelspec:
  name: python3
  display_name: 'Python 3'
---

# 9.5 Exercises

These exercises are meant for self-study at home and review the material of
Chapters 9.1 to 9.4. Allow about 90 minutes for them. A calculator is enough
for the calculations by hand. Before starting the exercises, run the following
cell. It loads NumPy and the functions `simpson()` and `quad()` from SciPy.
Several exercises use the same names, for example `power`. If you go back to
an earlier exercise, run its cells again in order.

The difficulty level is given in the title of each exercise:

* ✩ Comprehension: predict and explain code and outputs (approx. 5 min)
* ✩✩ Application: write your own code and interpret results (approx. 10 min)
* ✩✩✩ Mini-project: combine several concepts from this chapter (approx. 30 min)

These times only cover working on the exercises. Allow extra time for reading,
checking your results and debugging.

```{code-cell} python
import numpy as np
from scipy.integrate import simpson, quad
```

````{admonition} Exercise 9.1 (✩)
:class: tip
In Chapter 7.1, the AGV reported its position every half second, and we
computed its velocity from it. Now we go the other way and compute the
distance from the velocity. According to the fleet manager's plan, the AGV
accelerates uniformly at $0.4\,\text{m/s}^2$ for $2\,\text{s}$ and then
continues at $0.8\,\text{m/s}$. The following code is given:

```python
# planned velocity in m/s, every half second from 0 to 4 s
t = np.linspace(0, 4, 9)
v_plan = np.array([0.0, 0.2, 0.4, 0.6, 0.8, 0.8, 0.8, 0.8, 0.8])
dt = 0.5

# left sum and right sum of the distance in m
distance_left = 0.0
distance_right = 0.0
for k in range(len(v_plan) - 1):
    distance_left = distance_left + v_plan[k] * dt
    distance_right = distance_right + v_plan[k + 1] * dt

# trapezoidal rule, distance in m
distance_trapezoid = np.trapezoid(v_plan, t)
print(f'Left sum:         {distance_left:.2f} m')
print(f'Right sum:        {distance_right:.2f} m')
print(f'Trapezoidal rule: {distance_trapezoid:.2f} m')
```

Write down your guess in a Markdown cell before you run the code.

1. Which three distances does the code print? Compute them by hand.
2. According to Chapter 7.1, the AGV has traveled exactly $2.4\,\text{m}$
   after $4\,\text{s}$. Which of the three values is correct? Why is this
   method exact here, even though it otherwise only gives an approximation?
3. Suppose the planned velocity is only known every second, that is, at $0$,
   $1$, $2$, $3$ and $4\,\text{s}$. What distance do the left sum and the
   trapezoidal rule give then? Compute them by hand.
4. Run the code and check your predictions for tasks 1 and 2.
````

```{code-cell} python
# code cell
```

````{admonition} Solution
:class: tip
:class: dropdown
```python
# planned velocity in m/s, every half second from 0 to 4 s
t = np.linspace(0, 4, 9)
v_plan = np.array([0.0, 0.2, 0.4, 0.6, 0.8, 0.8, 0.8, 0.8, 0.8])
dt = 0.5

# left sum and right sum of the distance in m
distance_left = 0.0
distance_right = 0.0
for k in range(len(v_plan) - 1):
    distance_left = distance_left + v_plan[k] * dt
    distance_right = distance_right + v_plan[k + 1] * dt

# trapezoidal rule, distance in m
distance_trapezoid = np.trapezoid(v_plan, t)
print(f'Left sum:         {distance_left:.2f} m')
print(f'Right sum:        {distance_right:.2f} m')
print(f'Trapezoidal rule: {distance_trapezoid:.2f} m')
```
Output:

```text
Left sum:         2.20 m
Right sum:        2.60 m
Trapezoidal rule: 2.40 m
```

1. The left sum uses all values except the last one:
   $0.5 \cdot (0 + 0.2 + 0.4 + 0.6 + 0.8 + 0.8 + 0.8 + 0.8) = 0.5 \cdot 4.4
   = 2.2\,\text{m}$. The right sum uses all values except the first one:
   $0.5 \cdot 5.2 = 2.6\,\text{m}$. The trapezoidal rule is the mean of the
   two, that is, $2.4\,\text{m}$.
2. The trapezoidal rule gives exactly $2.4\,\text{m}$. It connects the values
   with line segments. The planned velocity rises uniformly up to
   $2\,\text{s}$ and then stays constant, so it is itself made up of line
   segments. Its kink at $2\,\text{s}$ falls exactly on one of the given
   times. The trapezoids therefore fill exactly the area under the velocity.
   The left sum gives too little, because the velocity rises while the AGV
   accelerates and the value at the left end is the smallest in the interval.
   For the same reason, the right sum gives too much.
3. With the velocities $0$, $0.4$, $0.8$, $0.8$ and $0.8\,\text{m/s}$ and the
   step size $1\,\text{s}$, the left sum gives
   $1 \cdot (0 + 0.4 + 0.8 + 0.8) = 2.0\,\text{m}$. It is now off by
   $0.4\,\text{m}$ instead of $0.2\,\text{m}$. The trapezoidal rule gives
   $1 \cdot (0/2 + 0.4 + 0.8 + 0.8 + 0.8/2) = 2.4\,\text{m}$ and remains
   exact, because the kink at $2\,\text{s}$ is still one of the given times.
````

````{admonition} Exercise 9.2 (✩)
:class: tip
An electric van is charging at the company's wallbox. The wallbox logs the
charging power every $30\,\text{min}$: $11$, $11$, $7$ and $3\,\text{kW}$. A
classmate has typed in the loop from Chapter 9.1 that adds up the energy
trapezoid by trapezoid, adapted for this log:

```python
# charging power of the wallbox in kW, every 30 min, and step size in h
power = np.array([11.0, 11.0, 7.0, 3.0])
dt = 0.5

# cumulative energy in kWh
energy = np.zeros(len(power))
for k in range(len(power)):
    trapezoid = (power[k] + power[k + 1]) / 2 * dt
    energy[k + 1] = energy[k] + trapezoid
print('Cumulative energy in kWh:', energy)
```

Write down your guess in a Markdown cell before you run the code.

1. The code stops with an error message. For which value of `k` does this
   happen, and why?
2. In the first line of the loop, the classmate replaces `range(len(power))`
   with `range(len(power) - 2)`. Now the code runs without an error message.
   What does it print? Go through the loop by hand.
3. How many trapezoids do four measured values give? What is the correct
   loop, and how much energy was charged in $90\,\text{min}$?
4. Run the code and check your predictions.
````

```{code-cell} python
# code cell
```

````{admonition} Solution
:class: tip
:class: dropdown
```python
# charging power of the wallbox in kW, every 30 min, and step size in h
power = np.array([11.0, 11.0, 7.0, 3.0])
dt = 0.5

# cumulative energy in kWh: four values, so three trapezoids
energy = np.zeros(len(power))
for k in range(len(power) - 1):
    trapezoid = (power[k] + power[k + 1]) / 2 * dt
    energy[k + 1] = energy[k] + trapezoid
print('Cumulative energy in kWh:', energy)
```
Output:

```text
Cumulative energy in kWh: [ 0.   5.5 10.  12.5]
```

1. With `range(len(power))`, `k` runs from 0 to 3. For `k = 3`,
   `power[k + 1]` accesses `power[4]`. But the array has only four entries
   with the indices 0 to 3. So Python stops with this message:

   ```text
   IndexError: index 4 is out of bounds for axis 0 with size 4
   ```

   At this point, the three trapezoids have already been added up. But there
   is no interval to the right of the last measured value.
2. With `range(len(power) - 2)`, `k` only runs from 0 to 1. For `k = 0`, the
   trapezoid is $(11 + 11)/2 \cdot 0.5 = 5.5\,\text{kWh}$, and for `k = 1`,
   $(11 + 7)/2 \cdot 0.5 = 4.5\,\text{kWh}$ are added. The last entry stays
   zero, as `np.zeros()` created it. The code prints:

   ```text
   Cumulative energy in kWh: [ 0.   5.5 10.   0. ]
   ```

   The trapezoid from $60$ to $90\,\text{min}$ is missing. This error is
   trickier than the first one, because no error message appears. Anyone who
   only prints `energy[-1]` reads off $0\,\text{kWh}$.
3. Four measured values bound three intervals, that is, three trapezoids. In
   general, $n$ measured values have $n - 1$ intervals. So the correct loop
   uses `range(len(power) - 1)` as in Chapter 9.1. According to the
   trapezoidal rule, the van took in about $12.5\,\text{kWh}$ in
   $90\,\text{min}$.
````

````{admonition} Exercise 9.3 (✩)
:class: tip
A spherical tank has an inner diameter of $1\,\text{m}$, that is, a radius of
$R = 0.5\,\text{m}$. As with the wine barrel in Chapter 9.3, we cut it into
horizontal slices. At height $z$ above the lowest point, the cross section is
a circle whose area is

$$A(z) = \pi\,\bigl(R^2 - (z - R)^2\bigr).$$

The following code is given:

```python
# radius of the tank in m
radius = 0.5

# cross-sectional area in m² at three and at five heights in m
height_3 = np.linspace(0, 1, 3)
area_3 = np.pi * (radius**2 - (height_3 - radius)**2)
height_5 = np.linspace(0, 1, 5)
area_5 = np.pi * (radius**2 - (height_5 - radius)**2)

# volume in L with the trapezoidal rule and Simpson's rule
trapezoid_3 = np.trapezoid(area_3, height_3) * 1000
trapezoid_5 = np.trapezoid(area_5, height_5) * 1000
simpson_3 = simpson(area_3, x=height_3) * 1000
print(f'Trapezoidal rule, three heights: {trapezoid_3:.1f} L')
print(f'Trapezoidal rule, five heights:  {trapezoid_5:.1f} L')
print(f"Simpson's rule, three heights:   {simpson_3:.1f} L")
```

Write down your guess in a Markdown cell before you run the code.

1. Which three values are stored in `area_3`? Use them to compute the volume
   by hand with the trapezoidal rule and with Kepler's barrel rule.
2. A sphere has the volume $\frac{4}{3}\pi R^3$. Which of the two rules gives
   it exactly, and why? Think about how $A(z)$ depends on $z$.
3. Without any further calculation by hand, use the order of accuracy of the
   trapezoidal rule to estimate the value of `trapezoid_5`.
4. Run the code and check your predictions.
````

```{code-cell} python
# code cell
```

````{admonition} Solution
:class: tip
:class: dropdown
```python
# radius of the tank in m
radius = 0.5

# cross-sectional area in m² at three and at five heights in m
height_3 = np.linspace(0, 1, 3)
area_3 = np.pi * (radius**2 - (height_3 - radius)**2)
height_5 = np.linspace(0, 1, 5)
area_5 = np.pi * (radius**2 - (height_5 - radius)**2)

# volume in L with the trapezoidal rule and Simpson's rule
trapezoid_3 = np.trapezoid(area_3, height_3) * 1000
trapezoid_5 = np.trapezoid(area_5, height_5) * 1000
simpson_3 = simpson(area_3, x=height_3) * 1000
print(f'Trapezoidal rule, three heights: {trapezoid_3:.1f} L')
print(f'Trapezoidal rule, five heights:  {trapezoid_5:.1f} L')
print(f"Simpson's rule, three heights:   {simpson_3:.1f} L")
```
Output:

```text
Trapezoidal rule, three heights: 392.7 L
Trapezoidal rule, five heights:  490.9 L
Simpson's rule, three heights:   523.6 L
```

1. The three heights are $0$, $0.5$ and $1\,\text{m}$. At the very bottom and
   the very top, the cross section is only a point, and in the middle it is a
   circle of radius $0.5\,\text{m}$. So `area_3` contains $0$,
   $\pi \cdot 0.25 \approx 0.785$ and $0\,\text{m}^2$. The trapezoidal rule
   with a step size of $0.5\,\text{m}$ gives
   $0.5 \cdot \pi \cdot 0.25 = \pi/8 \approx 0.3927\,\text{m}^3$, that is,
   $392.7\,\text{L}$. The barrel rule gives
   $\frac{1}{6} \cdot 4 \cdot \pi \cdot 0.25 = \pi/6 \approx
   0.5236\,\text{m}^3$, that is, $523.6\,\text{L}$. With three values,
   `simpson()` computes exactly the barrel rule.
2. The sphere has the volume $\frac{4}{3}\pi \cdot 0.5^3 = \pi/6 \approx
   0.5236\,\text{m}^3$. The barrel rule gives it exactly. If we multiply out
   $A(z)$, we get $A(z) = \pi\,(2Rz - z^2)$. So the cross-sectional area is a
   parabola in $z$. The barrel rule fits a parabola through the three points,
   and that is exactly $A(z)$ itself. The trapezoidal rule, on the other hand,
   cuts off the upward-bulging curve as with the wine barrel and gives
   $130.9\,\text{L}$ too little, a quarter of the volume.
3. With five heights, the step size is halved. With order of accuracy 2, the
   error drops to a quarter, that is, to $130.9 / 4 \approx 32.7\,\text{L}$.
   The estimate is $523.6 - 32.7 = 490.9\,\text{L}$. Here it is even exact,
   because for a parabola, the error of the trapezoidal rule is exactly
   proportional to the square of the step size.
````

````{admonition} Exercise 9.4 (✩✩)
:class: tip
Oil flows through a hydraulic line with an inner radius of
$R = 25\,\text{mm}$, and the flow is laminar. A measuring device has measured
the flow velocity at eleven distances from the pipe axis, from the axis to the
wall:

```python
# distance from the pipe axis in mm and flow velocity in m/s
distance = np.linspace(0, 25, 11)
velocity = np.array([2.00, 1.98, 1.92, 1.82, 1.68, 1.50,
                     1.28, 1.02, 0.72, 0.38, 0.00])
```

The oil flows fastest in the middle, and it sticks to the wall. We divide the
cross section into thin rings. If we cut open a ring with the radius $r$ and
the width $\Delta r$ and bend it straight, we get almost a rectangle with the
length $2\pi r$ and the width $\Delta r$. So per second, approximately the
volume $v(r) \cdot 2\pi r\,\Delta r$ flows through the ring. The
**volumetric flow rate** is therefore

$$Q = \int_0^R v(r) \cdot 2\pi r\,\mathrm{d}r.$$

1. Compute $Q$ in liters per minute with `np.trapezoid()` and with
   `simpson()`. Pay attention to the units.
2. A colleague takes a simpler approach: the mean of the eleven measured
   values times the cross-sectional area $\pi R^2$. What flow rate does this
   give? Why is the result too large?
3. For laminar flow in a long, straight pipe,
   $v(r) = v_\text{max}\,(1 - r^2/R^2)$ with $v_\text{max} = 2\,\text{m/s}$.
   Write the integrand $v(r) \cdot 2\pi r$ as a Python function and compute
   $Q$ with `quad()`. Which of the two rules from task 1 matches this value,
   and why?
````

```{code-cell} python
# code cell
```

````{admonition} Solution
:class: tip
:class: dropdown
1. We convert the distance to meters. Then the integrand has the unit
   $\text{m/s} \cdot \text{m} = \text{m}^2/\text{s}$, and the integral has the
   unit $\text{m}^3/\text{s}$. One cubic meter per second is
   $1000\,\text{L/s}$ or $60{,}000\,\text{L/min}$.

   ```python
   # distance from the pipe axis in mm and flow velocity in m/s
   distance = np.linspace(0, 25, 11)
   velocity = np.array([2.00, 1.98, 1.92, 1.82, 1.68, 1.50,
                        1.28, 1.02, 0.72, 0.38, 0.00])

   # task 1: distance in m and integrand v(r) times 2 pi r in m²/s
   r = distance / 1000
   integrand = velocity * 2 * np.pi * r

   # task 1: flow rate converted from m³/s to L/min
   q_trapezoid = np.trapezoid(integrand, r) * 1000 * 60
   q_simpson = simpson(integrand, x=r) * 1000 * 60
   print(f'Trapezoidal rule: {q_trapezoid:.2f} L/min')
   print(f"Simpson's rule:   {q_simpson:.2f} L/min")
   ```

   Output:

   ```text
   Trapezoidal rule: 116.63 L/min
   Simpson's rule:   117.81 L/min
   ```

   Just under $118\,\text{L}$ of oil flow through the line per minute. The two
   rules differ by about $1.2\,\text{L/min}$, that is, by about 1 percent.
2. The colleague averages the measured values and multiplies by the area:

   ```python
   # task 2: mean of the measured values times cross-sectional area
   v_mean = np.mean(velocity)
   area_pipe = np.pi * 0.025**2
   q_mean = v_mean * area_pipe * 1000 * 60
   print(f'Mean of the measured values: {v_mean:.2f} m/s')
   print(f'Resulting flow rate:         {q_mean:.2f} L/min')
   ```

   Output:

   ```text
   Mean of the measured values: 1.30 m/s
   Resulting flow rate:         153.15 L/min
   ```

   That is 30 percent more than with Simpson's rule. The mean counts all
   eleven measuring points equally. But the rings get larger and larger toward
   the outside, because their circumference $2\pi r$ grows with the distance.
   On the outside, the oil flows slowly, but through large rings. On the
   inside, it flows quickly, but through small rings. So the simple mean gives
   too much weight to the fast middle. The factor $2\pi r$ in the integrand
   makes sure that each velocity counts with the area of its ring. If we
   divide the flow rate from task 1 by the cross-sectional area, the mean
   velocity is only $1.0\,\text{m/s}$, half the velocity in the middle.
3. The integrand becomes a function of the distance $r$ in meters:

   ```python
   # task 3: laminar profile as a function, r in m
   def integrand_laminar(r):
       """v(r) times 2 pi r in m²/s for the distance r in m."""
       v = 2.0 * (1 - r**2 / 0.025**2)
       return v * 2 * np.pi * r

   # task 3: flow rate with quad(), converted from m³/s to L/min
   result, error_estimate = quad(integrand_laminar, 0, 0.025)
   q_quad = result * 1000 * 60
   print(f'quad(): {q_quad:.2f} L/min')
   ```

   Output:

   ```text
   quad(): 117.81 L/min
   ```

   Simpson's rule matches the value from `quad()`, and the trapezoidal rule is
   1 percent too low. The integrand
   $v(r) \cdot 2\pi r = 2\pi v_\text{max}\,(r - r^3/R^2)$ is a polynomial of
   degree three. According to Chapter 9.3, the barrel rule is exact for every
   such polynomial, and so is Simpson's rule, which applies it to each of the
   five double intervals. Here, the measured values lie exactly on the laminar
   profile, which is why `simpson()` agrees with `quad()`.
````

````{admonition} Exercise 9.5 (✩✩✩) Mini-project: Is Simpson's rule worth it?
:class: tip
In Chapter 9.1, the trapezoidal rule computed $54.44\,\text{kWh}$ from the
fast charger's five-minute log. The charger's meter measured
$54.72\,\text{kWh}$. For the wine barrel in Chapter 9.3, Simpson's rule was
much more accurate than the trapezoidal rule with the same measured values. So
a classmate suggests evaluating the charger's log with Simpson's rule as well.
Check this suggestion.

**Part 1:** The five-minute log from Chapter 9.1 is:

```python
# five-minute log: times in min and charging power in kW
t_5 = np.linspace(0, 30, 7)
power_5 = np.array([150.0, 150.0, 150.0, 112.5, 79.4, 61.4, 50.0])
```

Compute the energy with `np.trapezoid()` and with `simpson()`. By how much do
the two deviate from the meter?

**Part 2:** The charging power follows a formula. Up to $12\,\text{min}$, it
is $150\,\text{kW}$, and after that, with $t$ in minutes,

$$P(t) = \frac{1350}{t - 3}\,\text{kW}.$$

The logs from Chapter 9.1 contain the values of this formula rounded to one
decimal place. The function `charging_power()` computes the formula for a
single time. The function `charging_log()` uses it to create a log with one
entry every `period` minutes. To do this, it calls `charging_power()` in a
loop for each time and, like `quad()`, returns two results: the times and the
charging powers.

```python
# charging curve as a formula
def charging_power(t):
    """Charging power in kW at the time t in min."""
    if t <= 12:
        return 150.0
    return 1350 / (t - 3)

def charging_log(period):
    """Log from 0 to 30 min, one entry every period minutes.

    period must divide 30 minutes without remainder. Returns the
    times in min and the charging power in kW.
    """
    n = round(30 / period)
    t = np.linspace(0, 30, n + 1)
    power = np.zeros(len(t))
    for k in range(len(t)):
        power[k] = charging_power(t[k])
    return t, power
```

Compute the energy from the formula with `quad()`. Does it match the meter?
Then use `charging_log(3)` to create a log with one entry every three minutes.
Compute how far the trapezoidal rule and Simpson's rule deviate from the value
from `quad()`.

**Part 3:** In a loop, compute the two deviations for the periods $5$, $2.5$
and $1.25\,\text{min}$ as well as $3$, $1.5$ and $0.75\,\text{min}$. By what
factor do the deviations decrease when the period is halved? Does this match
the orders of accuracy from Chapter 9.3?

**Closing question:** Why is Simpson's rule worse than the trapezoidal rule
with the five-minute log, but much better with the three-minute log? Think of
the kink at $12\,\text{min}$ and of the double intervals. What do you tell
your classmate?
````

```{code-cell} python
# code cell
```

````{admonition} Solution
:class: tip
:class: dropdown
**Part 1:** As in Chapter 9.1, we convert the times to hours:

```python
# five-minute log: times in min and charging power in kW
t_5 = np.linspace(0, 30, 7)
power_5 = np.array([150.0, 150.0, 150.0, 112.5, 79.4, 61.4, 50.0])

# part 1: energy in kWh, times converted to h
energy_trapezoid = np.trapezoid(power_5, t_5 / 60)
energy_simpson = simpson(power_5, x=t_5 / 60)

# part 1: deviations from the meter in kWh
deviation_trapezoid = energy_trapezoid - 54.72
deviation_simpson = energy_simpson - 54.72
print(f'Trapezoidal rule: {energy_trapezoid:.2f} kWh')
print(f"Simpson's rule:   {energy_simpson:.2f} kWh")
print(f'Deviation trapezoidal rule: {deviation_trapezoid:+.2f} kWh')
print(f"Deviation Simpson's rule:   {deviation_simpson:+.2f} kWh")
```

Output:

```text
Trapezoidal rule: 54.44 kWh
Simpson's rule:   54.29 kWh
Deviation trapezoidal rule: -0.28 kWh
Deviation Simpson's rule:   -0.43 kWh
```

Unlike with the wine barrel, Simpson's rule here is further from the meter
than the trapezoidal rule. For this log, the suggestion would therefore make
the result worse.

**Part 2:** We reuse the functions from the exercise. `quad()` receives the
times in minutes, and we divide the result in $\text{kW} \cdot \text{min}$ by
60:

```python
# charging curve as a formula
def charging_power(t):
    """Charging power in kW at the time t in min."""
    if t <= 12:
        return 150.0
    return 1350 / (t - 3)

def charging_log(period):
    """Log from 0 to 30 min, one entry every period minutes.

    period must divide 30 minutes without remainder. Returns the
    times in min and the charging power in kW.
    """
    n = round(30 / period)
    t = np.linspace(0, 30, n + 1)
    power = np.zeros(len(t))
    for k in range(len(t)):
        power[k] = charging_power(t[k])
    return t, power

# part 2: energy from the formula, converted from kW·min to kWh
result, error_estimate = quad(charging_power, 0, 30)
energy_quad = result / 60
print(f'quad():                     {energy_quad:.4f} kWh')

# part 2: three-minute log, deviations from the value from quad() in kWh
t_3, power_3 = charging_log(3)
deviation_trapezoid = np.trapezoid(power_3, t_3 / 60) - energy_quad
deviation_simpson = simpson(power_3, x=t_3 / 60) - energy_quad
print(f'Deviation trapezoidal rule: {deviation_trapezoid:+.4f} kWh')
print(f"Deviation Simpson's rule:   {deviation_simpson:+.4f} kWh")
```

Output:

```text
quad():                     54.7188 kWh
Deviation trapezoidal rule: +0.1830 kWh
Deviation Simpson's rule:   +0.0074 kWh
```

Rounded to two decimal places, `quad()` gives exactly the meter value. We use
the value from `quad()` as the exact reference value for the formula. With the
three-minute log, Simpson's rule is off by only $0.0074\,\text{kWh}$, and the
trapezoidal rule, at $0.18\,\text{kWh}$, by almost 25 times as much. The
trapezoidal rule now gives too much: after the kink, the charging curve sags
like the pressure curve of the compressor in Chapter 9.4, and the trapezoids
are too large.

**Part 3:** In the loop, we create a new log for each period:

```python
# part 3: deviations from the value from quad() in kWh for six periods
for period in [5.0, 2.5, 1.25, 3.0, 1.5, 0.75]:
    t, power = charging_log(period)
    deviation_trapezoid = np.trapezoid(power, t / 60) - energy_quad
    deviation_simpson = simpson(power, x=t / 60) - energy_quad
    print(f'Period {period:4.2f} min: '
          f'trapezoidal rule {deviation_trapezoid:+.1e}, '
          f"Simpson's rule {deviation_simpson:+.1e}")
```

Output:

```text
Period 5.00 min: trapezoidal rule -2.8e-01, Simpson's rule -4.3e-01
Period 2.50 min: trapezoidal rule -1.8e-02, Simpson's rule +6.9e-02
Period 1.25 min: trapezoidal rule -2.0e-02, Simpson's rule -2.1e-02
Period 3.00 min: trapezoidal rule +1.8e-01, Simpson's rule +7.4e-03
Period 1.50 min: trapezoidal rule +4.6e-02, Simpson's rule +5.4e-04
Period 0.75 min: trapezoidal rule +1.2e-02, Simpson's rule +3.5e-05
```

For the three-minute log and its halvings, the deviation of the trapezoidal
rule drops to about a quarter with each halving. The deviation of Simpson's
rule decreases by a factor of 14 and then 15. This matches the orders of
accuracy 2 and 4 from Chapter 9.3. The factor for Simpson's rule is still
slightly below 16 and approaches this value as the period gets smaller.

For the five-minute log and its halvings, there is no such pattern. From $5$
to $2.5\,\text{min}$, the deviation of the trapezoidal rule decreases by a
factor of 15, and from $2.5$ to $1.25\,\text{min}$, it even grows slightly.
Simpson's rule changes sign. At $1.25\,\text{min}$, both rules are equally
good, and Simpson's rule has lost its lead.

**Closing question:** With the five-minute log, the times $10$, $15$ and
$20\,\text{min}$ form a double interval, and the kink at $12\,\text{min}$ lies
right in the middle of it. The parabola through the three values is smooth
and cannot follow the corner. It cuts off the corner like the trapezoids do,
and in this double interval, Simpson's rule even misses slightly more energy
than the trapezoidal rule. In the double interval from $20$ to
$30\,\text{min}$, the curve is smooth. There, Simpson's rule is much more
accurate, while the trapezoidal rule gives too much. This excess makes up for
part of the energy missing at the corner. So the trapezoidal rule is closer to
the meter because its errors partly cancel each other out.

With the three-minute log, $12\,\text{min}$ is the time with index 4. The
double intervals run from $0$ to $6$, from $6$ to $12$, from $12$ to
$18\,\text{min}$ and so on. The kink lies exactly on the border between two
double intervals. In each double interval, the curve is smooth, and the
parabolas fit as well as for the wine barrel. The same holds for the periods
$1.5$ and $0.75\,\text{min}$, which is why the orders of accuracy show up
there. As in Chapter 9.3, they assume that the integrand can be differentiated
often enough in each double interval.

We tell the classmate: Simpson's rule keeps its lead here only if the kink
lies on the border between two double intervals. But when the charging
electronics start reducing the power depends on the car and on the state of
charge on arrival. The charger does not know this time in advance. With a kink
at an unknown position, Simpson's rule therefore offers no reliable advantage.
Logging more often helps more. With the one-minute log from Chapter 9.1, even
the trapezoidal rule was only $0.02\,\text{kWh}$ off the meter. For smooth
curves like the wine barrel's, Simpson's rule usually remains the better
choice.
````
