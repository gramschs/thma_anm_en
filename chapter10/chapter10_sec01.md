---
kernelspec:
  name: python3
  display_name: 'Python 3'
---

# 10.1 Predicting the State of Charge

In Chapter 9.2, the family used the fast charger's log to compute when their
electric car reached 80 percent. But the log was only available after
charging. On the next trip, the navigation system is supposed to show how
long it takes to charge to 80 percent before the car even arrives at the
charger. At that point, there is no log yet. The navigation system only knows
the car's charging curve: the power at which the battery charges at each state
of charge. *How can we use it to compute how the state of charge changes over
time?*

In Chapter 9, we integrated a known power over time. Now the power depends on
the state of charge, and that is exactly what we are looking for. This leads
to a differential equation. In this chapter, we solve it with the simplest
method, Euler's method. The idea already came up in the closing question of
Chapter 9.2.

## Learning objectives

```{admonition} Learning objectives
:class: attention
* [ ] You can set up a **first-order ordinary differential equation** with an
  **initial condition** from a rule that describes how a quantity changes.
* [ ] You can explain why we cannot integrate the charging power over time as
  in Chapter 9.
* [ ] You can derive **Euler's method** from the forward difference quotient
  and program it as a function `euler()`.
* [ ] You can explain why Euler's method gives a state of charge that is too
  high during charging.
* [ ] You can use a log-log plot to show that Euler's method has order of
  accuracy 1.
```

## How fast does the state of charge rise?

The electric car is the same as in Chapter 9. Its battery stores
$75\,\text{kWh}$, and it arrives at the charger with a 10 percent state of
charge. The charging electronics set the power based on the state of charge
$L$ in percent:

* Up to 50 percent, the battery charges at the full power of $150\,\text{kW}$.
* Above 50 percent, the charging electronics reduce the power to
  $P = 150\,\text{kW} \cdot e^{-(L - 50)/30}$.

The charger in Chapter 9 followed exactly this rule. At 80 percent, for
example, the formula gives $150\,\text{kW} \cdot e^{-1} = 55.2\,\text{kW}$.
We write the rule as a Python function. As in Chapter 9, we neglect charging
losses. In the code, `soc` is short for state of charge.

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt

# battery capacity in kWh
capacity = 75.0

def charging_power(soc):
    """Charging power in kW at the state of charge soc in percent."""
    if soc < 50:
        return 150.0
    else:
        return 150.0 * np.exp(-(soc - 50) / 30)
```

The power tells us how fast the state of charge rises. In one minute at
$150\,\text{kW}$, the battery takes in
$150\,\text{kW} \cdot 1/60\,\text{h} = 2.5\,\text{kWh}$ of energy. That is
3.33 percent of $75\,\text{kWh}$. So the state of charge rises by 3.33
percentage points per minute. We call this quantity the **charge rate**. In
general, we divide the power by the capacity, multiply by 100 to get percent
and divide by 60 to convert from per hour to per minute.

```{code-cell} python
def charge_rate(soc):
    """Charge rate in percentage points per minute, soc in percent."""
    return charging_power(soc) / capacity * 100 / 60

# charge rate at a few states of charge
for soc in [10, 50, 80, 95]:
    rate = charge_rate(soc)
    print(f'{soc}%: {rate:.2f} percentage points per minute')
```

Up to 50 percent, the state of charge rises by 3.33 percentage points per
minute; at 80 percent, it rises by only 1.23, and at 95 percent by only 0.74.
The fuller the battery, the more slowly it charges.

The charge rate is the derivative of the state of charge with respect to
time. This lets us write the charging curve as an equation. With $r(L)$ for
the charge rate, we have

$$\dot{L}(t) = r\bigl(L(t)\bigr), \qquad L(0) = 10.$$

We are looking for the function $L(t)$. The equation links this unknown
function to its derivative. Such an equation is called an **ordinary
differential equation**, or ODE for short. Because only the first derivative
appears, it is a **first-order** ODE. On its own, the ODE does not determine
the solution. It holds just as well for a car that arrives with 30 percent.
It takes the value at the start to make the solution unique. This value is
called the **initial condition**.

*Why don't we just integrate the power as in Chapter 9?* For the integral, we
would need the power as a function of time. But the power depends on the
state of charge, and the state of charge at a later time is exactly what we
are looking for. In Chapter 9, the power was in the log. Now we have to
compute it ourselves along the way.

For the charging time alone, however, there is a workaround. At 3.33
percentage points per minute, one percentage point takes $0.3\,\text{min}$; in
general, it takes $1/r(L)$ minutes. If we add up these times from 10 to 80
percent, we get the charging time. This is an integral like those in
Chapter 9, except that it runs over the state of charge instead of time. The
workaround works because the right-hand side of the ODE depends only on the
state of charge and not on time itself. Such ODEs are called **autonomous**.
Real charging electronics, however, also set the power based on the battery
temperature, and this changes during charging. In that case, we are looking
for two quantities, and the workaround no longer works. Euler's method handles
this case as well. We introduce it with the simple case because there we can
still check the result.

```{admonition} Mini-exercise (✩)
:class: tip
1. Use `charge_rate()` to compute the charge rate at 60 and at 90 percent.
2. Answer without code: how many minutes does it take to charge from 10 to 50
   percent?
3. Answer without code: estimate the charging time from 50 to 80 percent
   twice: first with the charge rate at 50 percent, then with the charge rate
   at 80 percent. Which estimate is too short, and which is too long? Explain
   in one sentence.
```

```{code-cell} python
# code cell
```

````{admonition} Solution
:class: tip
:class: dropdown
1. We call the function with both states of charge:

   ```python
   # task 1: charge rate at 60 and 90 percent
   rate_60 = charge_rate(60)
   rate_90 = charge_rate(90)
   print(f'60%: {rate_60:.2f} percentage points per minute')
   print(f'90%: {rate_90:.2f} percentage points per minute')
   ```

   At 60 percent, the state of charge rises by 2.39 percentage points per
   minute, at 90 percent, by only 0.88.
2. Up to 50 percent, the charge rate is a constant 3.33 percentage points per
   minute. For 40 percentage points, the battery needs
   $40 / 3.33 \approx 12\,\text{min}$.
3. With the charge rate at 50 percent, we get
   $30 / 3.33 \approx 9\,\text{min}$, and with the charge rate at 80 percent,
   $30 / 1.23 \approx 24.4\,\text{min}$. The first estimate is too short and
   the second too long, because the charge rate drops from 3.33 to 1.23
   percentage points per minute during charging. The actual charging time
   lies in between. Both estimates apply the workaround with a single
   rectangle: one as a left sum, the other as a right sum, as in Chapter 9.1.
````

## How do we compute step by step?

At the start, we know the state of charge: 10 percent. So we also know the
charge rate. If we assume that it stays the same for a short time
$\Delta t$, we can compute the state of charge after this time. This gives us
the new charge rate, which in turn gives the next state of charge, and so on.

Formally, this is based on the forward difference quotient from Chapter 7.1.
With the times $t_k = k\,\Delta t$ and the states of charge $L_k$, we replace
the derivative with

$$\frac{L_{k+1} - L_k}{\Delta t} \approx r(L_k).$$

Solving for $L_{k+1}$ gives a rule for computing the next state of charge:

$$L_{k+1} = L_k + \Delta t \cdot r(L_k).$$

This method is called the **explicit Euler method**, after the mathematician
Leonhard Euler. Explicit means that only known values appear on the
right-hand side. In implicit methods, the new value we are looking for
appears there as well. Each step corresponds to one rectangle of the left sum
from Chapter 9.1: the charge rate at the start of the step applies to the
whole step.

We compute the first step with $\Delta t = 5\,\text{min}$ by hand. The charge
rate of 3.33 percentage points per minute is rounded. The exact value is
$10/3$:

$$L_1 = 10 + 5 \cdot \frac{10}{3} \approx 26.67.$$

So after $5\,\text{min}$, the battery is at 26.67 percent. For the remaining
steps, we set up the times and an array for the states of charge as in
Chapter 9.1. The number of steps is the charging time divided by the step
size. `round()` turns it into an integer. For the computation to really end
after $45\,\text{min}$, the step size must divide the charging time evenly.

```{code-cell} python
# step size and charging time in min
dt = 5.0
t_end = 45.0

# times and array for the states of charge in percent
n_steps = round(t_end / dt)
t = np.linspace(0, t_end, n_steps + 1)
soc = np.zeros(n_steps + 1)

# initial condition
soc[0] = 10.0
```

In the loop, each step computes the next state of charge from the current
one.

```{code-cell} python
# Euler's method: the charge rate at the start of the step applies to the
# whole step
for k in range(n_steps):
    soc[k + 1] = soc[k] + dt * charge_rate(soc[k])

print('State of charge in percent:', np.round(soc, 1))
```

After $45\,\text{min}$, Euler's method gives 99.0 percent. In Chapter 9.2,
however, the car's display showed only 96 percent after $45\,\text{min}$. *Is
Euler's method wrong?* It computes exactly what we told it to: the charge rate
at the start of a step applies to the whole step. Above 50 percent, however,
the charge rate drops with every percentage point. The value at the start of a
step is therefore the largest one in that step, so the state of charge
increases too much. We made the same observation for the left sum in
Chapter 9.1, which overestimates the energy when the power decreases.

Smaller steps should improve this. To avoid rewriting the loop for every step
size, we put it into a function. Like `central()` in Chapter 7.2, `euler()`
takes a function as an argument: the right-hand side of the ODE. Everything
that has to do with charging is in this right-hand side. That is why `euler()`
works for any ODE of the form $\dot{y} = f(y)$.

```{code-cell} python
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

When calling it, we pass `charge_rate` without parentheses, because `euler()`
needs the function itself so it can call it in every step. Now we use a step
size of one minute.

```{code-cell} python
# Euler's method with a step size of 1 min
t_fine, soc_fine = euler(charge_rate, 10.0, 1.0, 45.0)
print(f'State of charge after 45 min: {soc_fine[-1]:.1f}%')
```

With $\Delta t = 1\,\text{min}$, the result after $45\,\text{min}$ is 96.8
percent, still slightly too high. The plot shows both computations and the
car's display from Chapter 9.2.

```{code-cell} python
# plot: Euler's method with two step sizes and the car's display
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(t, soc, marker='o', label='Euler, $\\Delta t = 5$ min')
ax.plot(t_fine, soc_fine, marker='.', label='Euler, $\\Delta t = 1$ min')
ax.plot(45, 96, marker='D', color='gray', label='display (Chapter 9.2)')
ax.plot([0, 45], [80, 80], color='gray', linestyle='--', label='80%')
ax.set_xlabel('Time in min')
ax.set_ylabel('State of charge in %')
ax.set_title("State of charge with Euler's method")
ax.legend()
ax.grid(True)
plt.show()
```

Up to $10\,\text{min}$, both computations lie exactly on top of each other,
because the charge rate is constant there. After that, the points for
$\Delta t = 5\,\text{min}$ are visibly higher. The curve for
$\Delta t = 1\,\text{min}$ already comes close to the display. To determine
when the battery reaches 80 percent, $\Delta t = 5\,\text{min}$ is too coarse:
the values are too high, and there is only one every five minutes.

```{admonition} Mini-exercise (✩)
:class: tip
1. In the computation with $\Delta t = 1\,\text{min}$, find the first time at
   which the state of charge is at least 80 percent. As in Chapter 9.2, use a
   loop with `if` and `break`.
2. Answer without code: what is the value of `soc[3]` in the computation with
   $\Delta t = 5\,\text{min}$, and what time does it correspond to?
3. Answer without code: the first two Euler steps with
   $\Delta t = 5\,\text{min}$ are exact, but the third is not. Why?
```

```{code-cell} python
# code cell
```

````{admonition} Solution
:class: tip
:class: dropdown
1. We loop through the computation with $\Delta t = 1\,\text{min}$ and stop
   at the first match:

   ```python
   # task 1: first time with at least 80 percent
   for k in range(len(soc_fine)):
       if soc_fine[k] >= 80:
           t_80 = t_fine[k]
           break
   print(f'80% after {t_80:.0f} min')
   ```

   According to Euler's method, the battery reaches 80 percent after
   $27\,\text{min}$. After $26\,\text{min}$, it is only at 78.8 percent.
2. `soc[3]` is the state of charge after three steps, that is, at time
   `t[3]`, after $15\,\text{min}$. It is 60.0 percent.
3. In the first two steps, the state of charge stays below 50 percent, so the
   charge rate really is a constant 3.33 percentage points per minute. The
   third step starts at 43.3 percent and uses full power for all five
   minutes. In reality, however, the battery already reaches 50 percent after
   $12\,\text{min}$, and from then on the charging electronics reduce the
   power. The Euler step misses this and overestimates the state of charge.
````

## How accurate is Euler's method?

To measure the error of Euler's method, we need an exact reference value. For
this ODE, it is available as a formula.

```{admonition} Math refresher: exact solution
:class: note
Up to $12\,\text{min}$, the charge rate is constant, and the state of charge
rises linearly. After that, the workaround from the first section leads to
the solution: we integrate $1/r(L)$ over the state of charge and solve for $L$.
In mathematics, this method is called **separation of variables**. With $t$
in minutes and $L$ in percent, we get

$$L(t) = \begin{cases}
10 + \dfrac{10}{3}\,t & \text{for } t \leq 12, \\[2ex]
50 + 30 \ln\Bigl(1 + \dfrac{t - 12}{9}\Bigr) & \text{for } t > 12.
\end{cases}$$

We do not need the derivation here. For most ODEs in practice, there is no
such formula. In that case, only numerical methods are left.
```

We write the exact solution as a function and evaluate it after
$45\,\text{min}$.

```{code-cell} python
def soc_exact(t):
    """Exact state of charge in percent at time t in min."""
    if t <= 12:
        return 10 + 10 / 3 * t
    else:
        return 50 + 30 * np.log(1 + (t - 12) / 9)

value_exact = soc_exact(45.0)
print(f'Exact state of charge after 45 min: {value_exact:.2f}%')
```

The exact solution gives 96.21 percent. That matches the display of 96
percent and the trapezoidal rule from Chapter 9.2. The formula also gives the
exact time for 80 percent: $12 + 9\,(e - 1) = 27.46\,\text{min}$. Euler's
method with $\Delta t = 1\,\text{min}$, on the other hand, already gives a
state of charge of 80.1 percent after $27\,\text{min}$. So it reports reaching
80 percent a little too early. With $\Delta t = 5\,\text{min}$, the report
would not come until $30\,\text{min}$, even though these values are too high
as well: after $25\,\text{min}$, the state of charge is still just under 0.04
percentage points short, and the next value does not come until five minutes
later.

Now we measure the error after $45\,\text{min}$ for different step sizes. As
in Chapter 9.3, we repeatedly halve the step size, starting at
$5\,\text{min}$. In a loop, we call `euler()` for each step size and collect
the errors in an array. The state of charge after $45\,\text{min}$ is always
the last entry, at index `-1`.

```{code-cell} python
# step sizes in min, halved each time
step_sizes = np.array([5.0, 2.5, 1.25, 0.625, 0.3125, 0.15625])

# error after 45 min in percentage points for each step size
errors = np.zeros(len(step_sizes))
for k in range(len(step_sizes)):
    t_k, soc_k = euler(charge_rate, 10.0, step_sizes[k], 45.0)
    errors[k] = soc_k[-1] - value_exact

print('Errors in percentage points:', np.round(errors, 3))
```

All errors are positive, so Euler's method gives a state of charge that is too
high for every step size. From one value to the next, the error roughly
halves. As in Chapters 7.2 and 9.3, we plot it against the step size on a
log-log scale.

```{code-cell} python
# plot: error against step size, log-log
fig, ax = plt.subplots(figsize=(7, 5))
ax.loglog(step_sizes, errors, marker='o', label="Euler's method")
ax.set_xlabel('Step size in min')
ax.set_ylabel('Error in percentage points')
ax.set_title('Error of the state of charge after 45 min')
ax.legend()
ax.grid(True, which='both')
plt.show()
```

The step size decreases from $5$ to $0.16\,\text{min}$ by a factor of 32,
which is one and a half powers of ten. The error drops from 2.8 to 0.086
percentage points, also by one and a half powers of ten. The slope of the line
is 1. Euler's method has **order of accuracy 1**: if we halve the step size,
the error also roughly halves. This fits with the fact that it is based on
the forward difference quotient, which also had order of accuracy 1 in
Chapter 7.2.

Intuitively, we can understand this as follows: every step in which the
charge rate changes makes a small error, because the charge rate at the start
does not apply to the whole step. This error is the step size times the error
of the forward difference quotient. Both are proportional to the step size,
so the error per step is proportional to the square of the step size. If we
halve the step size, however, we need twice as many steps, and the errors
add up. The net result is an error proportional to the step size.

```{admonition} Caution: order of accuracy 1 is expensive
:class: warning
For a solution that is ten times as accurate, Euler's method needs ten times
as many steps. If the right-hand side of the ODE is expensive to compute or
the simulation time is long, this quickly costs too much computing time.
```

```{admonition} Mini-exercise (✩)
:class: tip
1. Use `euler()` to compute the error after $45\,\text{min}$ for the step
   size $\Delta t = 0.1\,\text{min}$. How many steps does Euler's method
   take?
2. Answer without code: the navigation system should predict the state of
   charge after $45\,\text{min}$ to within 0.01 percentage points. Using the
   result from task 1, estimate which step size Euler's method needs for this
   and how many steps that is.
3. Answer without code: the trapezoidal rule from Chapter 9.3 has order of
   accuracy 2. By what factor would the error of a method with order of
   accuracy 2 drop if we divided the step size by ten? And for Euler's method?
```

```{code-cell} python
# code cell
```

````{admonition} Solution
:class: tip
:class: dropdown
1. We call `euler()` with the new step size:

   ```python
   # task 1: error after 45 min for dt = 0.1 min
   t_01, soc_01 = euler(charge_rate, 10.0, 0.1, 45.0)
   error_01 = soc_01[-1] - value_exact
   print(f'Error: {error_01:.3f} percentage points')
   print(f'Number of steps: {len(t_01) - 1}')
   ```

   The error is 0.055 percentage points with 450 steps.
2. The error has to shrink by a factor of $0.055 / 0.01 = 5.5$. With order
   of accuracy 1, the step size has to shrink by a factor of 5.5 as well,
   that is, $0.1 / 5.5 \approx 0.018\,\text{min}$. That is about
   $450 \cdot 5.5 \approx 2500$ steps.
3. With order of accuracy 2, the error drops by a factor of $10^2 = 100$, but
   with Euler's method only by a factor of 10. So a higher-order method
   reaches the same accuracy with far fewer steps.
````

## Summary and outlook

A first-order ordinary differential equation links an unknown function to its
first derivative. During charging, the rate of change of the state of charge
depends on the state of charge itself. That is why we cannot integrate the
power over time as in Chapter 9. Because the ODE is autonomous, we can still
work around this by integrating over the state of charge. If the charge rate
also depends on the battery temperature, the workaround no longer works. For
our charge rate, the ODE and the initial condition determine the solution
uniquely. The explicit Euler method
replaces the derivative with the forward difference quotient and computes step
by step: $L_{k+1} = L_k + \Delta t \cdot r(L_k)$. Because the charge rate at
the start of each step applies to the whole step, the method gives a state of
charge that is too high when the charge rate is decreasing. Euler's method
has order of accuracy 1: if we halve the step size, the error roughly halves.

In Chapter 10.2, you will apply the function `euler()` to a draining tank.
All you need for this is a new right-hand side. In Chapter 10.3, we will
introduce `solve_ivp()`, a tool from SciPy that uses a higher-order method and
chooses its own step size.
