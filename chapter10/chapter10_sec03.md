---
kernelspec:
  name: python3
  display_name: 'Python 3'
---

# 10.3 Heating Up an Electric Motor

An electric motor drives a conveyor belt. A small part of the power it draws
is lost in the motor and turns into heat. According to the data sheet, the
winding must not get hotter than $130\,°\text{C}$; otherwise, its insulation
ages quickly. On the test bench, a heat run takes several hours. *Can we
compute in advance how hot the motor gets and how long it can withstand an
overload?*

The temperature of the motor follows a differential equation, and in Chapter
10.1 we solved such ODEs with Euler's method. But Euler's method only has
order of accuracy 1 and needs a great many steps for accurate results. In this
chapter, we introduce `solve_ivp()`, a tool from SciPy. It uses a
higher-order method and chooses its own step size.

## Learning objectives

```{admonition} Learning objectives
:class: attention
* [ ] You can write the right-hand side of an ODE as a function `f(t, y)` and
  solve the ODE with `solve_ivp()`.
* [ ] You can set the output times with `t_eval` and read the solution from
  `solution.t` and `solution.y`.
* [ ] You can explain the idea of the **Runge-Kutta method** and of the
  **adaptive step size**.
* [ ] You can solve a **non-autonomous** ODE and explain why `max_step` may be
  necessary for this.
```

## How hot does the motor get in continuous operation?

At rated load, the motor produces a power loss of $600\,\text{W}$. At first,
the heat remains stored in the iron and copper. The **heat capacity** tells
us how much energy it takes to warm the motor by one kelvin. For our motor,
that is $12{,}000\,\text{J/K}$. Through its housing, the motor gives off heat
to the air, and the warmer it is, the more heat it gives off. As with the
multilayer wall in Chapter 3.3, this is described by a **thermal
resistance**. It is $0.15\,\text{K/W}$: for every $0.15\,\text{K}$ of
temperature difference from the surroundings, $1\,\text{W}$ flows out. The
surroundings are at $25\,°\text{C}$.

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# motor data
loss_rated = 600.0           # power loss at rated load in W
thermal_resistance = 0.15    # thermal resistance in K/W
heat_capacity = 12000.0      # heat capacity in J/K
ambient = 25.0               # ambient temperature in °C
```

To keep things simple, we assume that the whole motor has the same
temperature as the winding. The motor produces heat at the rate $P_L$ and
loses heat at the rate $(T - T_A)/R_\text{th}$. The difference heats the
motor. With the heat capacity $C$, we get the ODE

$$C\,\dot{T}(t) = P_L - \frac{T(t) - T_A}{R_\text{th}}, \qquad
T(0) = 25\,°\text{C}.$$

The motor starts cold, that is, at ambient temperature. In the long run, it
does not get arbitrarily hot. It stops heating up when exactly as much heat
flows out as is produced. At that point, $\dot{T} = 0$, which gives
$T = T_A + P_L R_\text{th} = 25 + 600 \cdot 0.15 = 115\,°\text{C}$. This is
below the limit of $130\,°\text{C}$. To find out how fast the motor
approaches this temperature, we need to solve the ODE.

For `solve_ivp()`, we write the right-hand side as a Python function. There is
one difference from `euler()` in Chapter 10.1. `solve_ivp()` always calls the
right-hand side with two arguments: first the time `t`, then the quantity we
are looking for. The function must accept `t`, even if, as here, it does not
need it at all. The temperature is passed in as an array with one entry.
Because we only do arithmetic with it, the function also returns an array
with one entry,
and that is exactly what `solve_ivp()` expects.

```{code-cell} python
def heating(t, temperature):
    """Temperature change of the motor in K/s at time t in s.

    Order of the arguments for solve_ivp(): first t, then the temperature.
    """
    outflow = (temperature - ambient) / thermal_resistance
    return (loss_rated - outflow) / heat_capacity
```

`solve_ivp()` receives the right-hand side without parentheses, the time
interval as a tuple `(start, end)` and the initial value as a list. We work in
seconds and simulate two hours, that is, $7200\,\text{s}$. The result is an
object with several attributes. `solution.t` contains the times and
`solution.y` the temperatures.

```{code-cell} python
# simulate the motor for two hours, time in s
solution = solve_ivp(heating, (0, 7200), [25.0])

# solution.success is True if the computation worked
print('Computation successful:', solution.success)
for k in range(len(solution.t)):
    print(f'{solution.t[k] / 60:6.1f} min  {solution.y[0, k]:6.1f} °C')
```

`solve_ivp()` returns values at only nine times. After two hours, the motor is
at $113.3\,°\text{C}$ and slowly approaches $115\,°\text{C}$. The next section
explains why the times are so unevenly spaced.

`solution.y` is a two-dimensional array. It has one row for each quantity we
are looking for and one column for each time. Here, we are only looking for
the temperature, so there is only one row, `solution.y[0]`. We will need several
rows in Chapter 11, when we look for several quantities at once.

Nine points are too few for a smooth plot. With the argument **`t_eval`**, we
specify the times at which `solve_ivp()` should output the temperature, here
once per minute. The computation steps stay the same. `solve_ivp()` computes
the values between the steps with an interpolation that matches the method.

```{code-cell} python
# output once per minute, time in s
times = np.linspace(0, 7200, 121)
solution_fine = solve_ivp(heating, (0, 7200), [25.0], t_eval=times)
```

The plot shows both computations, the final temperature of $115\,°\text{C}$
and the limit of $130\,°\text{C}$.

```{code-cell} python
# plot: temperature over time
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(solution.t / 60, solution.y[0], marker='o', label='without t_eval')
ax.plot(solution_fine.t / 60, solution_fine.y[0], label='with t_eval')
ax.plot([0, 120], [115, 115], color='gray', linestyle='--',
        label='final temperature')
ax.plot([0, 120], [130, 130], color='red', linestyle='--', label='limit')
ax.set_xlabel('Time in min')
ax.set_ylabel('Temperature in °C')
ax.set_title('Heating at rated load')
ax.legend()
ax.grid(True)
plt.show()
```

The lines connecting the nine points are jagged, while the curve with
`t_eval` is smooth. The motor heats up quickly at first, then more and more
slowly. After half an hour, it is at just under $82\,°\text{C}$. In continuous
operation at rated load, it stays safely below the limit.

```{admonition} Mini-exercise (✩)
:class: tip
1. Answer without code: what temperature does the motor reach in the long
   run if its power loss is $800\,\text{W}$?
2. Answer without code: what is the shape of `solution_fine.y`? Which index
   do you use to access the temperature after one hour?
3. Print the temperature after one hour with `print()`.
```

```{code-cell} python
# code cell
```

````{admonition} Solution
:class: tip
:class: dropdown
1. The motor stops heating up when exactly as much heat flows out as is
   produced. Then
   $T = 25 + 800 \cdot 0.15 = 145\,°\text{C}$. This is above the limit of
   $130\,°\text{C}$.
2. `solution_fine.y` has the shape `(1, 121)`: one row for the temperature and
   121 columns for the minutes 0 to 120. The temperature after one hour is in
   column 60, that is, in `solution_fine.y[0, 60]`.
3. We print the entry from task 2:

   ```python
   # task 3: temperature after one hour
   temperature_1h = solution_fine.y[0, 60]
   print(f'Temperature after 1 h: {temperature_1h:.1f} °C')
   ```

   After one hour, the motor is at $102.8\,°\text{C}$.
````

## How accurate is solve_ivp()?

To measure the error, we need an exact reference value, as in Chapter 10.1.
For this ODE, it is available as a formula.

```{admonition} Math refresher: exact solution
:class: note
The temperature approaches the final temperature
$T_A + P_L R_\text{th} = 115\,°\text{C}$ exponentially:

$$T(t) = T_A + P_L R_\text{th}\,\bigl(1 - e^{-t/(R_\text{th} C)}\bigr).$$

The product $R_\text{th} C = 0.15 \cdot 12{,}000 = 1800\,\text{s}$ is called
the **time constant**. After one time constant, that is, after
$30\,\text{min}$, the motor has covered just under two-thirds of its total
temperature rise.
```

We write the exact solution as a function. Because `np.exp()` also works with
arrays, we can evaluate it at all the times in `solution.t` at once. The
attribute `solution.nfev` counts how often `solve_ivp()` called the
right-hand side. The abbreviation stands for *number of function
evaluations*.

```{code-cell} python
def temperature_exact(t):
    """Exact temperature of the motor in °C at time t in s."""
    time_constant = thermal_resistance * heat_capacity
    rise = loss_rated * thermal_resistance
    return ambient + rise * (1 - np.exp(-t / time_constant))

# largest error at the nine times
error_ivp = np.max(np.abs(solution.y[0] - temperature_exact(solution.t)))
print(f'Largest error: {error_ivp:.3f} K')
print(f'Calls to the right-hand side: {solution.nfev}')
```

With 50 calls to the right-hand side, `solve_ivp()` is off by at most
$0.015\,\text{K}$ at the nine times. For comparison, we use Euler's method
from Chapter 10.1 with a step size of one minute. `euler()` expects a
right-hand side with only one argument. We therefore wrap `heating()` in a
function that leaves out the time. Because our ODE is autonomous, time plays
no role, so we simply pass 0.

```{code-cell} python
# Euler's method from Chapter 10.1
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

def heating_euler(temperature):
    """Right-hand side for euler(): without the time as an argument."""
    return heating(0, temperature)
```

Each Euler step calls the right-hand side exactly once.

```{code-cell} python
# Euler's method with a step size of 60 s
t_euler, temperature_euler = euler(heating_euler, 25.0, 60.0, 7200.0)

error_euler = np.max(np.abs(temperature_euler - temperature_exact(t_euler)))
print(f'Largest error: {error_euler:.3f} K')
print(f'Calls to the right-hand side: {len(t_euler) - 1}')
```

Euler's method needs 120 calls and is still off by up to $0.56\,\text{K}$. To
match the accuracy of `solve_ivp()`, we would have to reduce the step size to
about $1.6\,\text{s}$, which would be 4500 calls.

*How does `solve_ivp()` manage this with only 50 calls?* Euler's method takes
the slope at the start of the step and keeps it fixed for the whole step,
like the left sum in Chapter 9.1. **Runge-Kutta methods** evaluate the
right-hand side several times in each step, for example at the start, in the
middle and at the end. Roughly speaking, they estimate the temperature in the
middle and at the end with preliminary Euler steps. They then take a weighted
average of the slopes. This is the same idea as in Simpson's rule from Chapter
9.3, which weights several function values. The method in `solve_ivp()` is
called **RK45**. It calls the right-hand side six times per step and in
return achieves a high order of accuracy: if we halve the step size, the error
drops to about one thirty-second.

In addition, `solve_ivp()` estimates the error of each step. If it is too
large, it repeats the step with a smaller step size. If it is small, the next
step may be larger. We call this an **adaptive step size**. The step sizes are
the gaps between the times in `solution.t`. `np.diff()` computes these gaps.

```{code-cell} python
# step sizes of solve_ivp() in min
step_sizes = np.diff(solution.t) / 60
print('Step sizes in min:', np.round(step_sizes, 1))
```

The first step is only $0.35\,\text{s}$ long and appears as 0.0 after
rounding. `solve_ivp()` starts cautiously and then increases the step size
from step to step by at most a factor of 10. Once the temperature changes
slowly, the steps grow to as long as $33\,\text{min}$. This explains the nine
unevenly spaced points in the plot.

```{admonition} Mini-exercise (✩)
:class: tip
1. Answer without code: with a step size of $60\,\text{s}$, Euler's method
   has an error of $0.56\,\text{K}$. What step size does it need for an error
   of about $0.056\,\text{K}$, and how many calls to the right-hand side is
   that in two hours?
2. Check your answer from task 1 with `euler()`. Print the largest error and
   the number of calls.
3. Answer without code: does the solution of `solve_ivp()` become more
   accurate if we use `t_eval` to output every second instead of every minute?
```

```{code-cell} python
# code cell
```

````{admonition} Solution
:class: tip
:class: dropdown
1. Euler's method has order of accuracy 1. For an error ten times smaller, we
   need a step size ten times smaller, that is, $6\,\text{s}$. In two hours,
   that is $7200 / 6 = 1200$ steps and thus 1200 calls to the right-hand side.
2. We call `euler()` with a step size of $6\,\text{s}$:

   ```python
   # task 2: Euler's method with a step size of 6 s
   t_euler_6, temperature_euler_6 = euler(heating_euler, 25.0, 6.0, 7200.0)

   error_euler_6 = np.max(np.abs(temperature_euler_6
                                 - temperature_exact(t_euler_6)))
   print(f'Largest error: {error_euler_6:.3f} K')
   print(f'Calls to the right-hand side: {len(t_euler_6) - 1}')
   ```

   The error is $0.055\,\text{K}$ with 1200 calls. So the estimate from task 1
   is correct. With 50 calls, `solve_ivp()` is still almost four times as
   accurate.
3. No. `t_eval` only determines when `solve_ivp()` outputs values. The
   computation steps, and thus the error, stay the same. We only get more
   values between the steps.
````

## Can the motor handle a brief overload?

The conveyor belt runs at rated load for one hour. Then a heavy load arrives,
and the motor has to draw 1.5 times the rated current for $8\,\text{min}$.
After that, it runs at rated load again. *Does the winding stay below
$130\,°\text{C}$?*

The losses occur mainly in the copper winding and grow with the square of the
current. To keep things simple, we assume that this applies to all losses. At
1.5 times the current, the power loss rises by a factor of $1.5^2 = 2.25$,
that is, to $2.25 \cdot 600 = 1350\,\text{W}$. If the overload continued, the
motor would reach $25 + 1350 \cdot 0.15 = 227.5\,°\text{C}$ in the long run.
So we need to know how hot it gets within the $8\,\text{min}$.

Now the power loss depends on time. We describe it with a separate function
`power_loss()`. The overload applies as long as `t` lies between the start and
the end of the overload. We store the start and the duration in variables so
that we can easily change them later.

```{code-cell} python
# power loss during overload in W
loss_overload = 1350.0

# start and duration of the overload in s
start = 3600.0
duration = 480.0

def power_loss(t):
    """Power loss of the motor in W at time t in s."""
    if t >= start and t < start + duration:
        return loss_overload
    else:
        return loss_rated
```

The right-hand side calls `power_loss()` with the current time. This is the
first time we actually need the argument `t`.

```{code-cell} python
def heating_peak(t, temperature):
    """Temperature change in K/s with temporary overload, t in s."""
    outflow = (temperature - ambient) / thermal_resistance
    return (power_loss(t) - outflow) / heat_capacity
```

So far, the right-hand side depended only on the temperature. Now it also
depends directly on time. Such an ODE is called **non-autonomous**. The
workaround from Chapter 10.1, integrating over the quantity we are looking
for, no longer works in this case, but `solve_ivp()` still does. We output
the temperature every second so that we don't miss the highest temperature.

```{code-cell} python
# two hours with overload, output every second
seconds = np.linspace(0, 7200, 7201)
solution_peak = solve_ivp(heating_peak, (0, 7200), [25.0], t_eval=seconds)

highest = np.max(solution_peak.y[0])
print(f'Highest temperature: {highest:.1f} °C')
print(f'Calls to the right-hand side: {solution_peak.nfev}')
```

The peak of $125.7\,°\text{C}$ is below the limit, so the overload would be
acceptable. *Is that right?* We print the times at which `solve_ivp()`
actually took a step. To do this, we run the computation again without
`t_eval`.

```{code-cell} python
# computation steps without t_eval, times in min
solution_steps = solve_ivp(heating_peak, (0, 7200), [25.0])
for time in solution_steps.t:
    print(f'{time / 60:6.1f} min')
```

One step goes from $57.6$ to $71.1\,\text{min}$ and thus covers the entire
overload from $60$ to $68\,\text{min}$. `solve_ivp()` only knows the
right-hand side at the six points where it calls it in this step. Its error
estimate is based on the same calls and does not notice that the overload is
only partly captured. With an autonomous ODE, this is unlikely to happen:
there, the right-hand side changes only when the quantity we are looking for
changes, and the error estimate detects that. With a non-autonomous ODE, on the
other hand, the right-hand side can jump suddenly, even though the
temperature was changing quite smoothly before.

The argument **`max_step`** helps here. It sets the largest allowed step
size. With `max_step=60`, `solve_ivp()` takes steps of at most one minute and
can no longer skip over the overload.

```{code-cell} python
# limit the step size to at most 60 s
solution_limited = solve_ivp(heating_peak, (0, 7200), [25.0],
                             t_eval=seconds, max_step=60)

highest_limited = np.max(solution_limited.y[0])
print(f'Highest temperature: {highest_limited:.1f} °C')
print(f'Calls to the right-hand side: {solution_limited.nfev}')
```

The plot shows both computations.

```{code-cell} python
# plot: temperature with overload, with and without max_step
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(seconds / 60, solution_peak.y[0], label='without max_step')
ax.plot(seconds / 60, solution_limited.y[0], label='max_step = 60 s')
ax.plot([0, 120], [130, 130], color='red', linestyle='--', label='limit')
ax.set_xlabel('Time in min')
ax.set_ylabel('Temperature in °C')
ax.set_title('Heating with 8 min of overload')
ax.legend()
ax.grid(True)
plt.show()
```

With a limited step size, the temperature rises steeply during the overload
and reaches $132.0\,°\text{C}$. So the overload is too long. Without
`max_step`, we would have come to the opposite conclusion. A warning sign is
visible in the plot: the curve without `max_step` already rises before minute
60, even though the overload does not start until then. The price is 740
calls to the right-hand side instead of 68, still trivial for a computer. As a
rule of thumb: if the right-hand side jumps at certain times, `max_step`
should be considerably shorter than the shortest phase. However, this does
not guarantee an accurate result, as we will see in a moment.

*When exactly does the winding get too hot?* As in Chapter 9.2, we loop
through the values and exit with `break` as soon as the temperature is at
least $130\,°\text{C}$. With `t_eval` every second, we search on a one-second
grid. The accuracy of the time we find, however, depends on the computation
itself, not on the output grid.

```{code-cell} python
# first time with at least 130 °C
for k in range(len(solution_limited.t)):
    if solution_limited.y[0, k] >= 130:
        t_limit = solution_limited.t[k]
        break

# time since the start of the overload in min
time_in_overload = (t_limit - start) / 60
print(f'Limit exceeded after {t_limit / 60:.1f} min')
print(f'That is {time_in_overload:.1f} min after the start of the overload')
```

After $67.5\,\text{min}$, the winding exceeds the limit, that is,
$7.5\,\text{min}$ after the start of the overload. It stays above the limit
for a few more minutes, because the motor gives off the heat only slowly.

Even with the overload, the exact solution can be written as a piecewise
formula. According to it, the winding already reaches the limit after
$7.4\,\text{min}$ of overload. So `solve_ivp()` reports the time about
$10\,\text{s}$ too late. The step across the sudden change in load at
$60\,\text{min}$ remains inaccurate even with `max_step=60`, and after that
the computed temperature is about $0.5\,\text{K}$ too low. This accuracy is
sufficient to decide that $8\,\text{min}$ of overload is too long.

```{admonition} Mini-exercise (✩)
:class: tip
1. Answer without code: according to the result of the loop, how long can the
   overload last at most? Explain in one sentence why you do not need another
   computation to answer this.
2. Check your answer: change `duration` to $7\,\text{min}$ and rerun the
   computation with `max_step=60`. How hot does the motor get at most?
3. Answer without code: why is `max_step=600` not enough to reliably capture
   an overload of $8\,\text{min}$?
```

```{code-cell} python
# code cell
```

````{admonition} Solution
:class: tip
:class: dropdown
1. About $7.5\,\text{min}$. Up to the end of the overload, the temperature
   follows exactly the same curve, no matter how long the overload lasts. If
   it ends earlier, the winding has not yet reached the limit, and after that
   the motor cools down again. Because the simulation is not exact either, we
   allow for some margin, for example by planning for $7\,\text{min}$.
2. Because `duration` is a variable outside the function, `power_loss()` uses
   the new value the next time `solve_ivp()` is called:

   ```python
   # task 2: overload of 7 min
   duration = 420.0
   solution_7min = solve_ivp(heating_peak, (0, 7200), [25.0],
                             t_eval=seconds, max_step=60)
   highest_7min = np.max(solution_7min.y[0])
   print(f'Highest temperature: {highest_7min:.1f} °C')

   # reset the overload to 8 min
   duration = 480.0
   ```

   With $7\,\text{min}$ of overload, the motor reaches at most
   $128.8\,°\text{C}$ and stays below the limit. At the end, we set `duration`
   back to $8\,\text{min}$. Otherwise, `power_loss()` would also use
   $7\,\text{min}$ in later computations.
3. A step of $10\,\text{min}$ can contain the entire overload of
   $8\,\text{min}$. In that case, `solve_ivp()` again catches the overload
   with only some of its calls. In fact, `max_step=600` gives only
   $124.9\,°\text{C}$, which again leads to the wrong decision. Only steps
   that are considerably shorter than the overload resolve the rise. As a
   check, we can halve `max_step`: with `max_step=30`, the result changes by
   only $0.1\,\text{K}$.
````

## Summary and outlook

`solve_ivp()` from SciPy solves an ODE with an initial condition. We write the
right-hand side as a function `f(t, y)`, in which time always comes first. We
also pass the time interval and the initial value, the latter as a list. The
solution is in `solution.t` and `solution.y[0]`, and with `t_eval` we specify
when values are output. With `t_eval` every second and a loop with `break`,
we find the time at which a limit is exceeded. `solve_ivp()` works with the
Runge-Kutta method RK45. It evaluates the right-hand side several times in
each step and chooses the step size adaptively. For the motor, 50 calls are
enough to reach an accuracy for which Euler's method would need several
thousand steps. If the right-hand side depends directly on time, the ODE is
non-autonomous. If the right-hand side jumps, we limit the step size with
`max_step`; otherwise, `solve_ivp()` may skip over a short phase.

In Chapter 10.4, you will use `solve_ivp()` to solve a new ODE: a drone drops
a parcel, and you will compute how fast it hits the ground and whether the
packaging can withstand the impact.
