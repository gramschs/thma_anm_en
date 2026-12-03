---
kernelspec:
  name: python3
  display_name: 'Python 3'
---

# 10.4 Parcel Drop from a Drone

In Chapter 10.3, we used `solve_ivp()` to compute how a motor heats up and
found the time at which it exceeds a limit. Now you will use the same tools
for a new ODE: a box falling from a drone. Work through the parts in pairs if
possible, and in order.

````{admonition} Project: Does the parcel need a parachute? (✩✩)
:class: tip
An online retailer is testing delivery by drone. The drone hovers above the
customer's yard and drops the parcel. The parcel is a cube-shaped cardboard
box.

| Quantity | Value |
| --- | --- |
| Mass of the box | $2\,\text{kg}$ |
| Edge length of the box | $30\,\text{cm}$ |
| Drag coefficient of the box | $1.05$ |
| Drop height | $30\,\text{m}$ |
| Maximum impact velocity the packaging can withstand | $8\,\text{m/s}$ |
| Area of the parachute | $0.5\,\text{m}^2$ |
| Drag coefficient of the parachute | $1.3$ |

The questions are whether the box survives the impact without a parachute and
whether the parachute is sufficient.
````

Two forces act on the falling box. Its weight $m g$ pulls it down. **Air
resistance**, or drag, slows it down. It grows with the square of the
velocity $v$:

$$F_D = \frac{1}{2}\,\rho\,c_D\,A\,v^2.$$

Here, $\rho = 1.2\,\text{kg/m}^3$ is the air density and $A$ is the
area that the box presents to the airflow, here
$0.3 \cdot 0.3 = 0.09\,\text{m}^2$. The **drag coefficient** $c_D$ describes
the shape. A cube has a large coefficient, a streamlined car a small one. We
take downward velocity as positive. Newton's second law then gives

$$m\,\dot{v}(t) = m g - \frac{1}{2}\,\rho\,c_D\,A\,v(t)^2, \qquad v(0) = 0.$$

The drone is hovering, so the box starts from rest.

First run the following cell. It contains the project data.

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp, cumulative_trapezoid

# gravitational acceleration in m/s^2 and density of the air in kg/m^3
g = 9.81
air_density = 1.2

# box: mass in kg, drag coefficient, area in m^2
mass = 2.0
cd_box = 1.05
area_box = 0.3 * 0.3

# parachute: drag coefficient, area in m^2
cd_chute = 1.3
area_chute = 0.5

# drop height in m and maximum permissible impact velocity in m/s
drop_height = 30.0
limit = 8.0
```

````{admonition} Part 1: How fast does the box fall?
:class: tip
Write a function `acceleration(t, velocity)` that returns the right-hand side
of the ODE in m/s². To do this, divide both sides of the ODE by the mass.

Solve the ODE with `solve_ivp()` for the first $6\,\text{s}$. Output the
velocity every $0.01\,\text{s}$, that is, at the times
`times = np.linspace(0, 6, 601)`. Call the result `solution`. Print the
velocity after $6\,\text{s}$.

Answer without code: at what velocity does the box stop getting faster?
````

```{code-cell} python
# code cell
```

````{admonition} Hint Part 1
:class: tip
:class: dropdown
Proceed as with `heating()` and `solution_fine` in Chapter 10.3: first the
right-hand side with the time as the first argument, then `solve_ivp()` with
`t_eval`. You get the last value at index `-1`. For the question without
code, set the right-hand side to zero, as for the final temperature of the
motor.
```python
def acceleration(t, velocity):
    """Acceleration of the box in m/s^2.

    t in s, velocity in m/s.
    """
    cd_times_area = ___ * ___
    drag = 0.5 * air_density * cd_times_area * velocity**2
    return g - ___ / mass

# fall over 6 s, output every 0.01 s
times = np.linspace(0, 6, 601)
solution = solve_ivp(___, (___, ___), [___], t_eval=___)

velocity_6s = solution.y[0, ___]
print(f'Velocity after 6 s: {velocity_6s:.1f} m/s')
```
````

````{admonition} Solution Part 1
:class: tip
:class: dropdown
```python
def acceleration(t, velocity):
    """Acceleration of the box in m/s^2.

    t in s, velocity in m/s.
    """
    cd_times_area = cd_box * area_box
    drag = 0.5 * air_density * cd_times_area * velocity**2
    return g - drag / mass

# fall over 6 s, output every 0.01 s
times = np.linspace(0, 6, 601)
solution = solve_ivp(acceleration, (0, 6), [0.0], t_eval=times)

velocity_6s = solution.y[0, -1]
print(f'Velocity after 6 s: {velocity_6s:.1f} m/s')
```
Output:

```text
Velocity after 6 s: 18.5 m/s
```
If the box could fall that long, it would reach $18.5\,\text{m/s}$ after
$6\,\text{s}$, which is about $67\,\text{km/h}$. It stops getting faster when
the drag equals its weight. At that point, the right-hand side is zero, and
solving $m g = \frac{1}{2}\,\rho\,c_D\,A\,v^2$ for $v$ gives

$$v = \sqrt{\frac{2 m g}{\rho\,c_D\,A}}
= \sqrt{\frac{2 \cdot 2 \cdot 9.81}{1.2 \cdot 1.05 \cdot 0.09}}
= 18.6\,\text{m/s}.$$

This velocity is called the **terminal velocity**. The box approaches it like
the motor in Chapter 10.3 approaches its final temperature, but never quite
reaches it.
````

````{admonition} Part 2: At what velocity does the box hit the ground?
:class: tip
The box hits the ground as soon as the distance it has fallen reaches the
drop height. We get the distance fallen by integrating the velocity over
time. In Chapter 9.1, `np.trapezoid()` computed an integral with the
trapezoidal rule, but only a single value for the whole interval. We need the
distance fallen at every time. `cumulative_trapezoid()` from SciPy provides
exactly this. The entry `distance[k]` is the trapezoidal-rule integral from
$0$ to `times[k]`. With `initial=0`, the array starts with a distance of zero
and is exactly as long as `times`. Copy this line:

```python
distance = cumulative_trapezoid(solution.y[0], x=times, initial=0)
```

Then find the first time at which the distance fallen is at least the drop
height. Store it as `t_impact` and the velocity at this time as `v_impact`.
Does the packaging survive the impact?
````

```{code-cell} python
# code cell
```

````{admonition} Hint Part 2
:class: tip
:class: dropdown
Proceed as with the temperature limit of the motor in Chapter 10.3: `for`,
`if` and `break`. This time, you check the distance fallen, but you also
store the velocity at the same index.
```python
# distance fallen in m at every time
distance = cumulative_trapezoid(solution.y[0], x=times, initial=0)

# first time at which the box reaches the ground
for k in range(len(distance)):
    if ___ >= ___:
        t_impact = ___
        v_impact = ___
        break

print(f'Impact after {t_impact:.2f} s at {v_impact:.1f} m/s')
```
````

````{admonition} Solution Part 2
:class: tip
:class: dropdown
```python
# distance fallen in m at every time
distance = cumulative_trapezoid(solution.y[0], x=times, initial=0)

# first time at which the box reaches the ground
for k in range(len(distance)):
    if distance[k] >= drop_height:
        t_impact = times[k]
        v_impact = solution.y[0, k]
        break

print(f'Impact after {t_impact:.2f} s at {v_impact:.1f} m/s')
```
Output:

```text
Impact after 2.84 s at 16.8 m/s
```
The box hits the ground after $2.84\,\text{s}$ at $16.8\,\text{m/s}$. That is
more than twice as fast as the packaging can withstand. So dropping it without
a parachute does not work. Over the $30\,\text{m}$ drop, the box does not
quite reach its terminal velocity of $18.6\,\text{m/s}$. Without air
resistance, it would hit the ground considerably faster, at
$\sqrt{2 g h} = 24.3\,\text{m/s}$.
````

````{admonition} Part 3: Is the parachute sufficient?
:class: tip
To keep things simple, we assume that the parachute opens immediately when the
box is dropped. The drag forces of the box and the parachute add up: in the
formula for $F_D$, the product $c_D A$ is replaced with the sum of the
products $c_D A$ for the box and for the parachute.

Write a second function `acceleration_chute(t, velocity)`. Use it to repeat
Parts 1 and 2, but for the first $10\,\text{s}$, because the fall takes longer
with a parachute. Use new names: `times_chute`, `solution_chute`,
`distance_chute`, `t_impact_chute` and `v_impact_chute`. This way, the results
without a parachute are not overwritten.

At what velocity does the box hit the ground now, and how long does the fall
take?
````

```{code-cell} python
# code cell
```

````{admonition} Hint Part 3
:class: tip
:class: dropdown
Copy your code from Parts 1 and 2 and change the drag, the time span and the
names. If the time span ends before the box reaches the ground, the loop does
not find an impact, and `t_impact_chute` is never assigned a value.
```python
def acceleration_chute(t, velocity):
    """Acceleration with parachute in m/s^2.

    t in s, velocity in m/s.
    """
    cd_times_area = cd_box * area_box + ___ * ___
    drag = 0.5 * air_density * cd_times_area * velocity**2
    return g - drag / mass

# fall over 10 s, output every 0.01 s
times_chute = np.linspace(0, 10, ___)
solution_chute = solve_ivp(___, (___, ___), [___], t_eval=___)

# distance fallen in m at every time
distance_chute = cumulative_trapezoid(___, x=___, initial=0)

# first time at which the box reaches the ground
for k in range(len(distance_chute)):
    if ___ >= ___:
        t_impact_chute = ___
        v_impact_chute = ___
        break

print(f'Impact after {t_impact_chute:.2f} s '
      f'at {v_impact_chute:.1f} m/s')
```
````

````{admonition} Solution Part 3
:class: tip
:class: dropdown
```python
def acceleration_chute(t, velocity):
    """Acceleration with parachute in m/s^2.

    t in s, velocity in m/s.
    """
    cd_times_area = cd_box * area_box + cd_chute * area_chute
    drag = 0.5 * air_density * cd_times_area * velocity**2
    return g - drag / mass

# fall over 10 s, output every 0.01 s
times_chute = np.linspace(0, 10, 1001)
solution_chute = solve_ivp(acceleration_chute, (0, 10), [0.0],
                           t_eval=times_chute)

# distance fallen in m at every time
distance_chute = cumulative_trapezoid(solution_chute.y[0], x=times_chute,
                                      initial=0)

# first time at which the box reaches the ground
for k in range(len(distance_chute)):
    if distance_chute[k] >= drop_height:
        t_impact_chute = times_chute[k]
        v_impact_chute = solution_chute.y[0, k]
        break

print(f'Impact after {t_impact_chute:.2f} s '
      f'at {v_impact_chute:.1f} m/s')
```
Output:

```text
Impact after 5.00 s at 6.6 m/s
```
With a parachute, the box hits the ground after $5.00\,\text{s}$ at
$6.6\,\text{m/s}$. That is below the limit of $8\,\text{m/s}$, so the packaging
survives the impact. After just under two seconds, the box is falling at
almost its new terminal velocity of $6.6\,\text{m/s}$. It covers the rest of
the distance at a steady speed, which is why the fall takes almost twice as
long as without a parachute.
````

Run the following cell. It plots the velocity with and without a parachute
and marks each impact with a dot. To do this, it uses the variable names from
Parts 1 to 3. Of course, the computation is no longer valid after the impact.

```{code-cell} python
:tags: [skip-execution]
# plot: velocity with and without parachute, impact as a dot
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(times, solution.y[0], label='without parachute')
ax.plot(times_chute, solution_chute.y[0], label='with parachute')
ax.plot(t_impact, v_impact, marker='o', linestyle='', color='black')
ax.plot(t_impact_chute, v_impact_chute, marker='o', linestyle='',
        color='black', label='impact')
ax.plot([0, 10], [limit, limit], color='red', linestyle='--',
        label='limit of the packaging')
ax.set_xlabel('Time in s')
ax.set_ylabel('Velocity in m/s')
ax.set_title('Fall from a height of 30 m')
ax.legend(loc='center right')
ax.grid(True)
plt.show()
```

```{admonition} Closing question
:class: tip
1. A parachute twice as large ($1\,\text{m}^2$) would be more expensive and
   heavier. Does it halve the impact velocity? Explain using the terminal
   velocity from Part 1.
2. We only output the velocity every $0.01\,\text{s}$. Is that accurate enough
   for the decision?
```

````{admonition} Solution closing question
:class: tip
:class: dropdown
1. No. With a parachute, the box reaches its terminal velocity long before it
   hits the ground. But the terminal velocity depends on the area only through
   the square root: $v = \sqrt{2 m g / (\rho\,c_D A)}$. Twice the area
   therefore gives only $1/\sqrt{2} \approx 0.71$ times the velocity. Because
   the box itself also contributes to the drag, the result here is about
   $4.8\,\text{m/s}$ instead of $6.6\,\text{m/s}$, that is, 0.73 times as
   fast. The $0.5\,\text{m}^2$ parachute already meets the limit. A larger
   parachute provides a safety margin but does not halve the velocity.
2. Yes. Shortly before impact, the velocity changes by less than
   $0.02\,\text{m/s}$ within $0.01\,\text{s}$ without a parachute and hardly at
   all with one. Moreover, the results of $16.8\,\text{m/s}$ and
   $6.6\,\text{m/s}$ are far from the limit of $8\,\text{m/s}$. As a check:
   for the fall without a parachute, there is an exact formula. It gives the
   impact after $2.834\,\text{s}$ at $16.82\,\text{m/s}$. The computation with `solve_ivp()` and
   `cumulative_trapezoid()` matches this to within $0.01\,\text{s}$ and
   $0.02\,\text{m/s}$.
````

````{admonition} Bonus exercise: Drop from a lower height (✩✩✩)
:class: tip
Instead of using a parachute, the drone could descend before the drop. What
is the maximum height from which it can drop the box without a parachute?

1. You do not need a new computation for this. In `solution` from Part 1,
   find the first time at which the box is falling at $8\,\text{m/s}$ or
   faster. What distance has it fallen by then?
2. Answer without code: what are the practical drawbacks of having the drone
   hover so low above the yard?
````

```{code-cell} python
# code cell
```

````{admonition} Solution bonus exercise
:class: tip
:class: dropdown
1. This time, we search the velocities and read the distance fallen at the
   same index:

   ```python
   # task 1: first time with at least 8 m/s
   for k in range(len(times)):
       if solution.y[0, k] >= limit:
           t_limit = times[k]
           distance_limit = distance[k]
           break

   print(f'8 m/s after {t_limit:.2f} s and {distance_limit:.1f} m fallen')
   ```

   Output:

   ```text
   8 m/s after 0.88 s and 3.7 m fallen
   ```

   The box reaches $8\,\text{m/s}$ between $0.87$ and $0.88\,\text{s}$, that
   is, after falling $3.6$ to $3.7\,\text{m}$. At $0.88\,\text{s}$, it is
   already a little faster. So the drone can drop it from a height of at most
   about $3.5\,\text{m}$, just below the limit. Over this short distance, air
   resistance barely slows the box down. Without air resistance, the height
   would be $v^2 / (2g) = 3.3\,\text{m}$.
2. At this height, the downwash of the rotors stirs up leaves, dust and small
   objects. People and animals in the yard come close to the rotors, and
   trees, clotheslines or play equipment become obstacles. Many delivery
   drones therefore stay at a greater height and use a parachute or lower the
   parcel on a tether.
````
