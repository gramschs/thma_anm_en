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

## Project: Does the parcel need a parachute? (✩✩)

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

## Part 1: How fast does the box fall?

Write a function `acceleration(t, velocity)` that returns the right-hand side
of the ODE in m/s². To do this, divide both sides of the ODE by the mass.

Solve the ODE with `solve_ivp()` for the first $6\,\text{s}$. Output the
velocity every $0.01\,\text{s}$, that is, at the times
`times = np.linspace(0, 6, 601)`. Call the result `solution`. Print the
velocity after $6\,\text{s}$.

Answer without code: at what velocity does the box stop getting faster?

```{code-cell} python
# code cell
```

## Part 2: At what velocity does the box hit the ground?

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

```{code-cell} python
# code cell
```

## Part 3: Is the parachute sufficient?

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

```{code-cell} python
# code cell
```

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

## Closing question

1. A parachute twice as large ($1\,\text{m}^2$) would be more expensive and
   heavier. Does it halve the impact velocity? Explain using the terminal
   velocity from Part 1.
2. We only output the velocity every $0.01\,\text{s}$. Is that accurate enough
   for the decision?

## Bonus exercise: Drop from a lower height (✩✩✩)

Instead of using a parachute, the drone could descend before the drop. What
is the maximum height from which it can drop the box without a parachute?

1. You do not need a new computation for this. In `solution` from Part 1,
   find the first time at which the box is falling at $8\,\text{m/s}$ or
   faster. What distance has it fallen by then?
2. Answer without code: what are the practical drawbacks of having the drone
   hover so low above the yard?

```{code-cell} python
# code cell
```
