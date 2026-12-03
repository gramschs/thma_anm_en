---
kernelspec:
  name: python3
  display_name: 'Python 3'
---

# 10.5 Exercises

These exercises are meant for self-study at home and review the material of
Chapters 10.1 to 10.4. Allow about 90 minutes for them. A calculator is enough
for the calculations by hand. Before starting the exercises, run the following
cell. It loads NumPy and `solve_ivp()` from SciPy and contains the function
`euler()` from Chapter 10.1 as well as the motor model from Chapter 10.3.
Several exercises use the same names, for example `times`. If you go back to
an earlier exercise, run its cells again in order.

The difficulty level is given in the title of each exercise:

* ✩ Comprehension: predict and explain code and outputs (approx. 5 min)
* ✩✩ Application: write your own code and interpret results (approx. 10 min)
* ✩✩✩ Mini-project: combine several concepts from this chapter (approx. 30 min)

These times only cover working on the exercises. Allow extra time for reading,
checking your results and debugging.

```{code-cell} python
import numpy as np
from scipy.integrate import solve_ivp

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

# motor data from Chapter 10.3
loss_rated = 600.0           # power loss at rated load in W
thermal_resistance = 0.15    # thermal resistance in K/W
heat_capacity = 12000.0      # heat capacity in J/K
ambient = 25.0               # ambient temperature in °C

def heating(t, temperature):
    """Temperature change of the motor in K/s at time t in s."""
    outflow = (temperature - ambient) / thermal_resistance
    return (loss_rated - outflow) / heat_capacity
```

````{admonition} Exercise 10.1 (✩)
:class: tip
In Chapter 10.3, `solve_ivp()` computed how the motor heats up at rated load.
A fellow student wants to check the result with Euler's method. They write
the loop themselves instead of calling `euler()` and use the function
`heating()` from the setup cell:

```python
# step size and simulation time in s
dt = 60.0
t_end = 7200.0

# times and array for the temperatures in °C
n_steps = round(t_end / dt)
t = np.linspace(0, t_end, n_steps + 1)
temperature = np.zeros(n_steps + 1)
temperature[0] = 25.0

# Euler's method
for k in range(n_steps):
    temperature[k + 1] = temperature[k] + heating(t[k], temperature[k])

print(f'After 1 min: {temperature[1]:.2f} °C')
print(f'After 2 min: {temperature[2]:.2f} °C')
print(f'After 2 h:   {temperature[-1]:.2f} °C')
```

Write down your guess in a Markdown cell before you run the code.

1. Compute the first two Euler steps with a step size of $60\,\text{s}$ by
   hand. What is the temperature of the motor after $1$ and after
   $2\,\text{min}$?
2. The code does not compute what you computed by hand. Which line is wrong?
   What values does the code print after $1$ and after $2\,\text{min}$?
3. Without further computation, estimate what temperature the code prints
   after $2\,\text{h}$. To do this, think about what step size the faulty line
   effectively uses and what time span the 120 steps then cover.
4. Run the code and check your predictions.
````

```{code-cell} python
# code cell
```

````{admonition} Solution
:class: tip
:class: dropdown
Output of the code:

```text
After 1 min: 25.05 °C
After 2 min: 25.10 °C
After 2 h:   30.81 °C
```

1. At the start, the motor is at ambient temperature. No heat flows out yet,
   and the temperature rises at $600 / 12{,}000 = 0.05\,\text{K/s}$. In
   $60\,\text{s}$, that adds up to $3\,\text{K}$, giving $28.0\,°\text{C}$. At
   $28\,°\text{C}$, $3 / 0.15 = 20\,\text{W}$ flows out. The temperature then
   rises at $580 / 12{,}000 = 0.0483\,\text{K/s}$, so it rises by
   $2.9\,\text{K}$ to $30.9\,°\text{C}$ in $60\,\text{s}$.
2. In the line inside the loop, the step size `dt *` is missing. The code only
   adds the slope, that is, $0.05\,\text{K}$ in the first step. It prints
   $25.05\,°\text{C}$ after $1\,\text{min}$ and $25.10\,°\text{C}$ after
   $2\,\text{min}$. The correct line is:

   ```python
   # task 2: Euler's method, slope times step size
   for k in range(n_steps):
       temperature[k + 1] = temperature[k] + dt * heating(t[k], temperature[k])
   print(f'After 2 h: {temperature[-1]:.2f} °C')
   ```

   Output:

   ```text
   After 2 h: 113.46 °C
   ```

   That is only about $0.1\,\text{K}$ above the $113.3\,°\text{C}$ from
   `solve_ivp()` in Chapter 10.3.
3. Without `dt *`, each step computes as if the step size were $1\,\text{s}$.
   The 120 steps then cover only $120\,\text{s}$, that is, $2\,\text{min}$
   instead of $2\,\text{h}$. The code therefore prints roughly the temperature
   after $2\,\text{min}$, just under $31\,°\text{C}$. The exact value is
   $30.81\,°\text{C}$. That is a little less than the $30.9\,°\text{C}$ from
   task 1. The slope decreases as the motor heats up, and Euler's method
   therefore gives temperatures that are too high, but less so with a small
   step size.
````

````{admonition} Exercise 10.2 (✩)
:class: tip
Another student tests how `solve_ivp()` responds to unusual arguments. They
use the function `heating()` from the setup cell and run two experiments:

```python
# experiment A: output at only three times in s
solution_a = solve_ivp(heating, (0, 7200), [25.0], t_eval=[0, 1800, 3600])
print('Shape of solution_a.y:', solution_a.y.shape)
print('Temperatures in °C:', np.round(solution_a.y[0], 1))
```

```python
# experiment B: right-hand side with swapped arguments
def heating_swapped(temperature, t):
    """Like heating(), but with the order of the arguments swapped."""
    outflow = (temperature - ambient) / thermal_resistance
    return (loss_rated - outflow) / heat_capacity

solution_b = solve_ivp(heating_swapped, (0, 7200), [25.0])
print('Computation successful:', solution_b.success)
print(f'Temperature after 2 h: {solution_b.y[0, -1]:.0f} °C')
```

Write down your guess in a Markdown cell before you run the code.

1. Experiment A: what is the shape of `solution_a.y`? What three
   temperatures do you roughly expect? Use the results from Chapter 10.3.
2. Experiment B: `solve_ivp()` always calls the right-hand side with the time
   first. What value therefore ends up in the argument `temperature`? Do you
   expect an error message, a plausible temperature or a nonsensical one?
   What does `solution_b.success` print?
3. Run the two experiments in separate cells and check your predictions.
````

```{code-cell} python
# code cell
```

````{admonition} Solution
:class: tip
:class: dropdown
Output of experiment A:

```text
Shape of solution_a.y: (1, 3)
Temperatures in °C: [ 25.   81.9 102.8]
```

Output of experiment B:

```text
Computation successful: True
Temperature after 2 h: -13915 °C
```

1. `solution_a.y` has one row for the temperature and one column for each of
   the three times, so the shape is `(1, 3)`. At the start, the motor is at
   $25\,°\text{C}$, after half an hour at just under $82\,°\text{C}$ and after
   one hour at $102.8\,°\text{C}$, as in Chapter 10.3. `solve_ivp()` still
   computes up to $7200\,\text{s}$, but only outputs the three requested
   values.
2. `solve_ivp()` passes the time first. It ends up in the argument
   `temperature`, and the temperature ends up in the argument `t`, which the
   function does not use at all. So the function treats the time in seconds
   as if it were the temperature. After $2\,\text{h}$, it thinks the motor is
   at $7200\,°\text{C}$ and lets about $48{,}000\,\text{W}$ flow out. The
   temperature therefore drops faster and faster and ends at
   $-13{,}915\,°\text{C}$, far below absolute zero. There is no error message
   because Python only sees two numbers. `solution_b.success` is `True` as
   well. It only says that the numerical computation worked, not that the
   model is right. It is up to us to check whether a result is plausible.
````

````{admonition} Exercise 10.3 (✩)
:class: tip
Here are three right-hand sides. You know the first two from Chapters 10.1
and 10.3. The third describes the motor from Chapter 10.3 in a factory whose
temperature changes slowly over the course of a day. A day has
$86{,}400\,\text{s}$.

```python
# charging the electric car from Chapter 10.1, state of charge in percent
# (needs charging_power() and capacity from Chapter 10.1)
def charge_rate(soc):
    return charging_power(soc) / capacity * 100 / 60

# motor with overload from Chapter 10.3, time in s
def heating_peak(t, temperature):
    outflow = (temperature - ambient) / thermal_resistance
    return (power_loss(t) - outflow) / heat_capacity

# motor in a factory, time in s
def heating_hall(t, temperature):
    hall_temperature = 22.0 + 6.0 * np.sin(2 * np.pi * t / 86400)
    outflow = (temperature - hall_temperature) / thermal_resistance
    return (loss_rated - outflow) / heat_capacity
```

A fellow student wants to simulate the motor from the setup cell with Euler's
method and writes:

```python
# Euler's method for the motor, step size 60 s
t_euler, temperature_euler = euler(heating, 25.0, 60.0, 7200.0)
```

Write down your guess in a Markdown cell before you run the code.

1. Which of the three ODEs are autonomous, and which are non-autonomous?
   Explain each in one sentence. Is the ODE for `heating()` from the setup
   cell autonomous, even though the function has an argument `t`?
2. Which of the three functions can you pass directly to `euler()`? So what
   happens when your fellow student runs this call?
3. For which of the three ODEs do you need to limit the step size in
   `solve_ivp()` with `max_step`? Explain why this is not necessary for the
   others.
4. Run your fellow student's call and check your prediction for task 2.
````

```{code-cell} python
# code cell
```

````{admonition} Solution
:class: tip
:class: dropdown
```python
# Euler's method for the motor, step size 60 s
t_euler, temperature_euler = euler(heating, 25.0, 60.0, 7200.0)
```

Output:

```text
TypeError: heating() missing 1 required positional argument: 'temperature'
```

1. The ODE for `charge_rate()` is autonomous because the right-hand side
   depends only on the state of charge. The ODEs for `heating_peak()` and
   `heating_hall()` are non-autonomous. The time `t` appears in the power loss
   or in the factory temperature and changes the right-hand side even when the
   temperature stays the same. The ODE for `heating()` is autonomous. The
   function only accepts `t` because `solve_ivp()` requires it, but does not
   use it. What matters is whether the time appears in the formula, not
   whether it is in the list of arguments.
2. Only `charge_rate()`. `euler()` calls the right-hand side with exactly one
   argument, the current value. The other two functions expect two
   arguments, and so does `heating()`. In your fellow student's call, the
   temperature ends up in the argument `t`, and there is no value for
   `temperature`. Python stops with a `TypeError`. Because the ODE for
   `heating()` is autonomous, the function `heating_euler()` from Chapter
   10.3, which simply passes 0 as the time, solves the problem.
3. Only for `heating_peak()`. There, the power loss jumps at the start and the
   end of the overload. If a jump falls in the middle of a large step, the
   error estimate does not notice it. With an autonomous ODE, the right-hand
   side only changes when the quantity we are looking for changes, and the
   error estimate detects that. The factory temperature does depend on time,
   but it changes smoothly over the course of a day, without jumps. The error
   estimate captures this change as well. Over one day, the results with and
   without `max_step=60` differ by only about $0.1\,\text{K}$.
````

````{admonition} Exercise 10.4 (✩✩)
:class: tip
A manufacturer advertises that its smartphone charges from 0 to 50 percent in
30 minutes. Up to 80 percent, the charger charges with a constant current, so
the state of charge rises linearly. Above 80 percent, the charger keeps the
voltage constant, and the current decreases. In this phase, the charge rate is
proportional to the difference between 100 percent and the current state of
charge. With $L$ in percent and $t$ in minutes, the ODE for this phase is

$$\dot{L}(t) = \frac{100 - L(t)}{\tau}, \qquad \tau = 12\,\text{min}.$$

1. Write the right-hand side as a function `charge_rate(t, soc)` for
   `solve_ivp()`. It returns the charge rate in percentage points per minute.
   The charge rate up to 80 percent follows from the advertisement. Check your
   function at 50 and at 90 percent.
2. Use `solve_ivp()` to solve the ODE for $90\,\text{min}$, starting at 0
   percent. Use `t_eval` to output the state of charge every
   $0.1\,\text{min}$. As in Chapter 10.3, use a loop and `break` to find when
   the smartphone reaches 80 and when it reaches 95 percent.
3. Answer without code: compare the time for the 15 percentage points from 80
   to 95 percent with the time for the first 50 percentage points. Why do you
   think the manufacturer advertises 50 percent in 30 minutes?
````

```{code-cell} python
# code cell
```

````{admonition} Solution
:class: tip
:class: dropdown
1. Up to 80 percent, the state of charge rises linearly by 50 percentage
   points in $30\,\text{min}$, that is, by $50/30 = 1.67$ percentage points
   per minute. The function does not need the argument `t`, but `solve_ivp()`
   requires it:

   ```python
   # task 1: charge rate in percentage points per minute, time t in min
   def charge_rate(t, soc):
       """Charge rate of the smartphone in percentage points per minute."""
       if soc < 80:
           return 50 / 30
       else:
           return (100 - soc) / 12

   # task 1: charge rate at 50 and at 90 percent
   rate_50 = charge_rate(0, 50.0)
   rate_90 = charge_rate(0, 90.0)
   print(f'50%: {rate_50:.2f} percentage points per minute')
   print(f'90%: {rate_90:.2f} percentage points per minute')
   ```

   Output:

   ```text
   50%: 1.67 percentage points per minute
   90%: 0.83 percentage points per minute
   ```

   At 90 percent, 10 percentage points are still missing, and
   $10 / 12 = 0.83$. At that point, the smartphone charges only half as fast
   as at the start.
2. For $90\,\text{min}$ at intervals of $0.1\,\text{min}$, we need 901 time
   points.
   For each threshold, we loop through the values with a separate loop:

   ```python
   # task 2: charge for 90 min, output every 0.1 min
   times = np.linspace(0, 90, 901)
   solution = solve_ivp(charge_rate, (0, 90), [0.0], t_eval=times)

   # task 2: first time with at least 80 percent
   for k in range(len(solution.t)):
       if solution.y[0, k] >= 80:
           t_80 = solution.t[k]
           break

   # task 2: first time with at least 95 percent
   for k in range(len(solution.t)):
       if solution.y[0, k] >= 95:
           t_95 = solution.t[k]
           break

   print(f'80% after {t_80:.1f} min')
   print(f'95% after {t_95:.1f} min')
   ```

   Output:

   ```text
   80% after 48.1 min
   95% after 64.7 min
   ```

   The exact value is $80 / (50/30) = 48\,\text{min}$. At $48.0\,\text{min}$,
   however, `solve_ivp()` gives 79.999 percent, slightly too low. That is why
   the loop reports the next time point. The smartphone reaches 95 percent after
   just under $65\,\text{min}$.
3. The 15 percentage points from 80 to 95 percent take
   $64.7 - 48.1 = 16.6\,\text{min}$. That is more than half as long as the
   first 50 percentage points, although 15 is not even a third of 50. The
   fuller the battery, the more slowly it charges. The time up to 50 percent
   lies entirely in the fast phase and therefore sounds best in an
   advertisement. According to this model, the battery never quite reaches
   100 percent; it only approaches it more and more slowly.
````

````{admonition} Exercise 10.5 (✩✩✩) Mini-project: When can we measure?
:class: tip
An aluminum gearbox housing comes out of the parts washer at
$45\,°\text{C}$. After that, a coordinate measuring machine checks the
distances between the bores. It is located in an air-conditioned measuring
room at $20\,°\text{C}$. Aluminum expands by $23\,\mu\text{m}$ per meter per
kelvin. The $200\,\text{mm}$ housing therefore grows by $4.6\,\mu\text{m}$ per
kelvin. For the measurement to be accurate enough, the housing must not be
warmer than $20.5\,°\text{C}$.

Like the motor in Chapter 10.3, the housing gives off heat to the air, and
the warmer it is, the more heat it gives off. With the temperature $T$ in
$°\text{C}$, the room temperature $T_R$ and the time $t$ in minutes, we have

$$\dot{T}(t) = -\frac{T(t) - T_R}{\tau}, \qquad T(0) = 45\,°\text{C}.$$

The time constant $\tau$ depends on the airflow around the housing:

| Quantity | Value |
| --- | --- |
| Room temperature | $20\,°\text{C}$ |
| Time constant in still air | $20\,\text{min}$ |
| Time constant with compressed-air nozzle | $5\,\text{min}$ |
| Maximum temperature for the measurement | $20.5\,°\text{C}$ |

**Part 1:** The housing cools down in still air. Write the right-hand side as
a function `cooling_air(t, temperature)` and solve the ODE for
$120\,\text{min}$ with `solve_ivp()`. Use `t_eval` to output the temperature
every $0.1\,\text{min}$. Also write a function `waiting_time(solution)` that
returns the first time at which the temperature is at most $20.5\,°\text{C}$.
You will need it again in Parts 2 and 3. When can the housing go on the
measuring machine?

**Part 2:** To save time, a compressed-air nozzle blows on the housing for
the first $10\,\text{min}$. After that, the housing continues to cool in still
air. Store the duration in a variable `duration` and write the right-hand side
`cooling(t, temperature)`, which uses `if` to choose the right time constant.
Solve the ODE once without `max_step` and once with `max_step=0.1`. How long
do you have to wait in each case? Why do the results differ?

**Part 3:** According to Parts 1 and 2, how many minutes of waiting time does
each minute of compressed air save? Use this to predict how long you would
have to wait with $20\,\text{min}$ of compressed air. Then set
`duration = 20.0` and check with `max_step=0.1`. Because `cooling()` reads the
variable `duration` from outside the function, you do not need to rewrite the
function for this.

**Closing question:** Why is your prediction from Part 3 not correct?
Compressed air is produced by a compressor, as in Chapter 9.4, which uses a
lot of electrical energy. What would you recommend to the production
department?
````

```{code-cell} python
# code cell
```

````{admonition} Solution
:class: tip
:class: dropdown
**Part 1:** We define the data and write the right-hand side. The function
`waiting_time()` ends the loop with `return` as soon as it has found the first
suitable time:

```python
# room temperature in °C and time constants in min
room = 20.0
tau_air = 20.0
tau_compressed = 5.0

# Part 1: cooling in still air, time t in min
def cooling_air(t, temperature):
    """Temperature change of the housing in K/min in still air."""
    return -(temperature - room) / tau_air

def waiting_time(solution):
    """First time in min with at most 20.5 °C."""
    for k in range(len(solution.t)):
        if solution.y[0, k] <= 20.5:
            return solution.t[k]

# Part 1: simulate two hours, output every 0.1 min
times = np.linspace(0, 120, 1201)
solution_air = solve_ivp(cooling_air, (0, 120), [45.0], t_eval=times)

waiting_air = waiting_time(solution_air)
print(f'Still air: measurement after {waiting_air:.1f} min')
```

Output:

```text
Still air: measurement after 78.3 min
```

In still air, the wait is almost $80\,\text{min}$. The exact solution is
$T(t) = 20 + 25\,e^{-t/20}$, which has the same form as for the motor in
Chapter 10.3, except that it decreases. The difference from room temperature
has to drop from $25$ to $0.5\,\text{K}$. This takes exactly
$20 \cdot \ln(25 / 0.5) = 78.24\,\text{min}$.

**Part 2:** The right-hand side chooses the time constant based on the time:

```python
# Part 2: compressed air for the first 10 min
duration = 10.0

def cooling(t, temperature):
    """Temperature change in K/min, compressed air first, then still air."""
    if t < duration:
        time_constant = tau_compressed
    else:
        time_constant = tau_air
    return -(temperature - room) / time_constant

# Part 2: with and without a limited step size
solution_without = solve_ivp(cooling, (0, 120), [45.0], t_eval=times)
solution_with = solve_ivp(cooling, (0, 120), [45.0], t_eval=times,
                          max_step=0.1)

waiting_without = waiting_time(solution_without)
waiting_with = waiting_time(solution_with)
print(f'Without max_step: measurement after {waiting_without:.1f} min')
print(f'With max_step:    measurement after {waiting_with:.1f} min')
```

Output:

```text
Without max_step: measurement after 49.5 min
With max_step:    measurement after 48.3 min
```

With compressed air, the housing can go on the measuring machine after just
over $48\,\text{min}$, half an hour earlier than in still air. The exact value
is $48.24\,\text{min}$. The ODE is non-autonomous: after $10\,\text{min}$, the
right-hand side drops abruptly to a quarter of its value, even though the
temperature does not change abruptly at all. Without `max_step`, this jump
lies in the middle of a large step, and `solve_ivp()` misses it, just as it
missed the overload in Chapter 10.3. The result is more than a minute off.

Why such a small `max_step`? At $20.5\,°\text{C}$, the temperature drops by
only $0.5 / 20 = 0.025\,\text{K}$ per minute. So an error of just
$0.01\,\text{K}$ shifts the waiting time by almost half a minute. With
`max_step=1`, for example, `solve_ivp()` gives $47.2\,\text{min}$ here, which
is actually too early.

**Part 3:** Ten minutes of compressed air shortens the waiting time from
$78.3$ to $48.3\,\text{min}$, that is, by $30\,\text{min}$. So each minute of
compressed air saves $3\,\text{min}$. This follows from the time constants:
with compressed air, the housing cools down four times as fast. One minute of
compressed air therefore replaces four minutes in still air, minus the one
minute that it takes itself. For $20\,\text{min}$ of compressed air, we
therefore predict $78.3 - 20 \cdot 3 = 18.3\,\text{min}$.

```python
# Part 3: compressed air for the first 20 min
duration = 20.0
solution_20 = solve_ivp(cooling, (0, 120), [45.0], t_eval=times,
                        max_step=0.1)

waiting_20 = waiting_time(solution_20)
print(f'Compressed air 20 min: measurement after {waiting_20:.1f} min')
```

Output:

```text
Compressed air 20 min: measurement after 19.6 min
```

**Closing question:** The prediction of $18.3\,\text{min}$ assumes that the
housing needs the full $20\,\text{min}$ of compressed air. But after only
$19.6\,\text{min}$, the compressed air alone has cooled it to
$20.5\,°\text{C}$. It is ready for measurement before the nozzle turns off.
The waiting time cannot be shorter than $19.6\,\text{min}$ because that is
how long the cooling takes when the nozzle blows the whole time. Every
minute of compressed air beyond that is wasted.

The recommendation depends on what is scarce. If the measuring machine is
sitting idle waiting for the next housing, compressed air is worthwhile:
blowing for about $20\,\text{min}$ shortens the waiting time from almost $80$
to $20\,\text{min}$. If, on the other hand, the measuring machine is already
running at full capacity, it is cheaper to let the housings cool down in still
air on a shelf in the measuring room. If several housings are always waiting
there, one of them is always cold enough, and the compressor can stay off. A
short compressed-air phase is a compromise: just $10\,\text{min}$ of
compressed air shortens the waiting time by half an hour.
````
