---
kernelspec:
  name: python3
  display_name: 'Python 3'
---

# 9.3 Volume of a Wine Barrel

In Chapter 9.1, we approximated the area under the charging curve with
trapezoids. The trapezoidal rule connects neighboring measured points with
line segments. If the curve is bent in between, this causes an error that
only becomes small for small step sizes. *Can we do better with the same
measured values?*

Johannes Kepler asked this question more than 400 years ago. When he bought
wine for his wedding in 1613, the merchant measured each barrel with a single
rod pushed through the bunghole. Kepler doubted this method and studied the
volume of wine barrels. **Kepler's barrel rule** is named after him, and in
this chapter we develop Simpson's rule from it.

## How much wine fits into the barrel?

A winery has bought a new oak barrel. The barrel stands upright, and its
interior is $90\,\text{cm}$ high. The inner radius is $25.2\,\text{cm}$ at the
bottom and the top, and $30\,\text{cm}$ in the middle, at the belly of the
barrel. Before delivery, the cooperage **gauged** the barrel: it filled it with
water and measured the amount of water with a flow meter. The result is
$228.6\,\text{L}$. We check how close we can get to this value with measured
radii.

To do this, we imagine the barrel cut into thin horizontal slices. A slice at
height $z$ with thickness $\Delta z$ is almost a flat cylinder. Its
volume is $A(z)\,\Delta z$, where $A(z) = \pi\,r(z)^2$ is the
**cross-sectional area** at this height. If we add up all the slices and let
their thickness go to zero, we get the volume as an integral:

$$V = \int_0^H A(z)\,\mathrm{d}z = \int_0^H \pi\,r(z)^2\,\mathrm{d}z.$$

This is the same calculation as in Chapter 9.1, only with different
quantities: instead of the charging power over time, we integrate the
cross-sectional area over the height. Area times length gives a volume.

The cooperage's data sheet lists the inner radius at nine equally spaced
points, from the bottom at $z = 0$ to the top at $z = 0.9\,\text{m}$.
`np.linspace(0, 0.9, 9)` generates these nine heights.

```{code-cell} python
import numpy as np
import matplotlib.pyplot as plt

# heights of the measuring points in m, from the bottom to the top
height = np.linspace(0, 0.9, 9)
# inner radius in m according to the cooperage's data sheet
radius = np.array([0.252, 0.273, 0.288, 0.297, 0.300,
                   0.297, 0.288, 0.273, 0.252])
# cross-sectional area in m²
area = np.pi * radius**2
```

Kepler's barrel rule needs only three radii: at the bottom, the belly and the
top. These are the first, the middle and the last entry. `height[::4]` takes
every fourth entry, that is, exactly these three. With `np.trapezoid()`, we
compute the volume once from three and once from all nine radii. Area in
square meters times height in meters gives cubic meters. One cubic meter is
1000 liters.

```{code-cell} python
# only bottom, belly and top: every fourth entry
height_3 = height[::4]
area_3 = area[::4]

# trapezoidal rule, volume converted from m³ to L
volume_3 = np.trapezoid(area_3, height_3) * 1000
volume_9 = np.trapezoid(area, height) * 1000
print(f'Trapezoidal rule with three radii: {volume_3:.2f} L')
print(f'Trapezoidal rule with nine radii:  {volume_9:.2f} L')
```

With three radii, the result is $11.6\,\text{L}$ short of the gauged value,
and with nine radii, $0.7\,\text{L}$ short. Both results are too small. *Why
does the trapezoidal rule underestimate the volume?* A plot of the
cross-sectional area over the height shows why.

```{code-cell} python
# plot: cross-sectional area from nine and from three radii
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(height, area, marker='o', label='nine radii')
ax.plot(height_3, area_3, marker='s', label='three radii')
ax.set_xlabel('Height in m')
ax.set_ylabel('Cross-sectional area in m²')
ax.set_title('Cross-sectional area of the barrel')
ax.legend()
ax.grid(True)
plt.show()
```

From the bottom to the belly, the cross-sectional area grows quickly at first
and then more and more slowly. The plot only connects the measured points with
line segments. But the wall of the barrel keeps bulging outward between the
measuring points as well. So the cross-sectional area follows a curve that
bulges upward, like the belly of the barrel. Every line segment between two
measured points runs below this curve, so every trapezoid is too small. With
three radii, the two line segments cut off the entire belly. With nine radii,
only narrow strips are missing.

## How does the barrel rule get by with three radii?

The trapezoidal rule connects the three measured points with two line
segments and cuts off the belly in the process. Instead, we fit a
**parabola** through the three points. It is curved and follows the shape of
the barrel much better. The figure shows both approximations of the
cross-sectional area. The area that the line segments cut off and the parabola
captures is marked in yellow.

![Cross-sectional area of the barrel over the height with three points at the bottom, belly and top. Two orange line segments connect the points, and the area below them is light blue. A dark blue parabola through the same three points runs above them, and the area between the line segments and the parabola is yellow.](pics/chap09_fassregel_EN.svg)

Trapezoidal rule and Kepler's barrel rule with three cross-sectional areas.
(Source: figure by the author; license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))

The area under the parabola can be computed exactly. This gives Kepler's
barrel rule:

$$V \approx \frac{H}{6}\bigl(A_\text{bottom} + 4\,A_\text{belly} +
A_\text{top}\bigr).$$

The value in the middle counts four times as much as each of the two end
values.

## Math refresher: a parabola through three points

There is exactly one parabola through any three points with different
$x$-values. Its integral reduces to the three function values, weighted 1, 4
and 1. That is why the barrel rule is exact for every parabola, and even for
every polynomial of degree three.

We apply the barrel rule to the three cross-sectional areas from the previous
section. The height of the barrel is $H = 0.9\,\text{m}$.

```{code-cell} python
# Kepler's barrel rule with bottom, belly and top, volume in L
# TODO: ???   apply Kepler's barrel rule to the three cross-sectional areas, convert the volume to liters and store it in volume_kepler
print(f"Kepler's barrel rule: {volume_kepler:.2f} L")
```

With the same three radii as the trapezoidal rule, the barrel rule is only
$0.9\,\text{L}$ above the gauged value instead of $11.6\,\text{L}$ below it.

With nine radii, we can do even better. We group each pair of neighboring
intervals into a **double interval** of width $2\,\Delta z$ with three points.
We apply the barrel rule to each double interval, with
$2\,\Delta z / 6 = \Delta z / 3$ instead of $H/6$. The points at the boundaries
between two double intervals belong to both and therefore count twice. With
$n$ intervals and the areas $A_0, A_1, \dots, A_n$, this gives
**Simpson's rule**:

$$V \approx \frac{\Delta z}{3}\bigl(A_0 + 4A_1 + 2A_2 + 4A_3 + \dots +
2A_{n-2} + 4A_{n-1} + A_n\bigr).$$

The formula assumes equal spacing and needs an even number of intervals, that
is, an odd number of values. The figure shows this for the nine radii: four
double intervals with one parabola each, and the weight of each point above
it.

![Cross-sectional area of the barrel over the height with nine points. Dashed lines divide the height into four double intervals, filled alternately in light blue and yellow, each containing a parabola through three points. Above the points are the weights 1, 4, 2, 4, 2, 4, 2, 4, 1.](pics/chap09_simpson_EN.svg)

Simpson's rule with nine cross-sectional areas.
(Source: figure by the author; license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0))

We do not program Simpson's rule ourselves. The library **SciPy** builds on
NumPy and provides many numerical methods, including `simpson()` from the
module `scipy.integrate`. As with `np.trapezoid()`, we pass in the function
values as the first argument, but we pass the points by name, as `x=`. For an
even number of values, `simpson()` handles the extra interval separately, and
unequal spacing is allowed as well.

```{code-cell} python
from scipy.integrate import simpson

# Simpson's rule with three and with nine radii, volume in L
volume_simpson_3 = simpson(area_3, x=height_3) * 1000
# TODO: ???   compute the volume from all nine cross-sectional areas with Simpson's rule, convert it to liters and store it in volume_simpson_9
print(f"Simpson's rule with three radii: {volume_simpson_3:.2f} L")
print(f"Simpson's rule with nine radii:  {volume_simpson_9:.2f} L")
```

With three radii, `simpson()` agrees with the barrel rule. With nine radii,
Simpson's rule gives $228.63\,\text{L}$, which, rounded to one decimal place,
is exactly the gauged value. With the same nine radii, the trapezoidal rule
was $0.7\,\text{L}$ too low. So Simpson's rule needs no additional
measurements, only different weights.

## How fast does the error decrease?

With three radii, the trapezoidal rule was $11.6\,\text{L}$ short, and with
nine only $0.7\,\text{L}$. To investigate how fast the error decreases, we
need the exact volume and radii at as many points as we like. The formula the
cooperage used to make the contour of the barrel provides both:

$$r(z) = 0.30\,\text{m} - 0.048\,\text{m} \cdot
\Bigl(\frac{2z - H}{H}\Bigr)^2.$$

The contour is a parabola. The cross-sectional area $\pi\,r(z)^2$ is therefore
a polynomial of degree four, for which even Simpson's rule is not exact.

```{code-cell} python
# contour of the barrel as a formula, height H = 0.9 m
def inner_radius(z):
    """Inner radius of the barrel in m at the height z in m."""
    return 0.30 - 0.048 * ((2 * z - 0.9) / 0.9)**2

def cross_section(z):
    """Cross-sectional area of the barrel in m² at the height z in m."""
    # TODO: ???   return the area of the circle whose radius is the inner radius at height z
```

If the integrand is available as a formula, we do not need any measured
values. For this case, the module `scipy.integrate` provides the function
`quad()`. It takes the integrand and the two limits. As in Chapter 7.2, we
pass in the integrand without parentheses, that is, the function itself. It
returns two numbers: the approximate value and an estimate of its error. As
with `fig, ax = plt.subplots()`, we store them in two variables.

```{code-cell} python
from scipy.integrate import quad

# quad() takes the function itself and the limits in m, result in m³
# TODO: ???   integrate the cross-sectional area from the bottom to the top of the barrel and store the value in volume and the error estimate in error_estimate

# conversion from m³ to L
volume_quad = volume * 1000
error_estimate_quad = error_estimate * 1000
print(f'quad():         {volume_quad:.4f} L')
print(f'Error estimate: {error_estimate_quad:.1e} L')
```

Rounded to one decimal place, `quad()` gives the gauged value
$228.6\,\text{L}$. The error estimate of $2.5 \cdot 10^{-12}\,\text{L}$ is
vanishingly small. So we use the value from `quad()` as the exact reference
value.

Now we measure the errors of both rules. We evaluate the formula with 2, 4, 8,
…, 128 intervals, halving the step size again and again. In a loop, we compute
the errors of both rules for each number of intervals and collect them in
arrays as in Chapter 7.2.

```{code-cell} python
# number of intervals, doubled each time, and step size in m
n_intervals = np.array([2, 4, 8, 16, 32, 64, 128])
step_size = 0.9 / n_intervals

# errors of both rules in L for each number of intervals
error_trapezoid = np.zeros(len(n_intervals))
error_simpson = np.zeros(len(n_intervals))
for k in range(len(n_intervals)):
    z = np.linspace(0, 0.9, n_intervals[k] + 1)
    volume_trapezoid = np.trapezoid(cross_section(z), z) * 1000
    volume_simpson = simpson(cross_section(z), x=z) * 1000
    error_trapezoid[k] = abs(volume_trapezoid - volume_quad)
    error_simpson[k] = abs(volume_simpson - volume_quad)
```

As in Chapter 7.2, we plot the errors against the step size in a log-log plot.

```{code-cell} python
# plot: error against step size, log-log
fig, ax = plt.subplots(figsize=(7, 5))
ax.loglog(step_size, error_trapezoid, marker='o', label='trapezoidal rule')
ax.loglog(step_size, error_simpson, marker='o', label="Simpson's rule")
ax.set_xlabel('Step size in m')
ax.set_ylabel('Error in L')
ax.set_title('Error in the volume of the barrel')
ax.legend()
ax.grid(True, which='both')
plt.show()
```

The step size decreases from $0.45$ to $0.007\,\text{m}$, by a factor of 64,
which is almost two powers of ten. Meanwhile, the error of the trapezoidal
rule drops by almost four powers of ten, so the slope is 2. The error of
Simpson's rule drops by just over seven powers of ten, so the slope is 4. The
trapezoidal rule has order of accuracy 2, and Simpson's rule has order of
accuracy 4. So if we halve the step size, the error drops to about a quarter
or to about a sixteenth, respectively. As in Chapter 7.2, the fact that the
parabolas gain two orders at once follows from the Taylor expansion. Again,
the orders of accuracy assume that the integrand can be differentiated often
enough. This does not hold at the kink in the charging curve from
Chapter 9.1.

## Which tool when?

| Tool | Input | Idea |
| --- | --- | --- |
| `np.trapezoid(values, points)` | measured values | line segments, order of accuracy 2 |
| `simpson(values, x=points)` | measured values | parabolas, order of accuracy 4 |
| `quad(function, a, b)` | function | chooses the points itself |

If only measured values are available and the curve is smooth between them,
Simpson's rule is usually more accurate than the trapezoidal rule with the
same measured values. If the integrand is known as a formula, `quad()` is
usually the easiest way to get a very accurate value.

## Summary and outlook

The volume of a container is the integral of the cross-sectional area over
the height. The trapezoidal rule connects the measured points with line
segments. For a barrel with a bulging belly, the line segments cut off the
bulge, and the volume comes out too small. Kepler's barrel rule fits a parabola
through three points and gives the middle value four times the weight. If we
apply it to each double interval, we get Simpson's rule. It needs no additional
measurements, only different weights, and SciPy provides it as `simpson()`.
If we halve the step size, the error of the trapezoidal rule drops to about a
quarter and the error of Simpson's rule to about a sixteenth: the orders of
accuracy are 2 and 4. If the integrand is available as a formula, `quad()`
from SciPy integrates it directly and also estimates the error of the result.

In Chapter 9.4, you will use all three tools. From pressure measurements in
the cylinder of a piston compressor, you will compute how much work the piston
does when compressing the air and how much power the drive must provide for
this alone.

## Mini-exercises

### Mini-exercise 1

1. Answer without code: does the trapezoidal rule with five radii, that is,
   with every other entry, give more or less than $228.6\,\text{L}$? Explain
   in one sentence.
2. Compute the volume from the five radii `radius[::2]` at the heights
   `height[::2]`.
3. For three, five and nine radii, compute the deviation from the gauged
   value. By what factor does the deviation decrease each time the distance
   between the measuring points is halved?

```{code-cell} python
# code cell
```

### Mini-exercise 2

A bucket has a straight wall and is $30\,\text{cm}$ high on the inside. Its
inner radius grows uniformly from $12\,\text{cm}$ at the bottom through
$13.5\,\text{cm}$ at half height to $15\,\text{cm}$ at the rim. The bucket is
a truncated cone with the volume

$$V = \frac{\pi H}{3}\bigl(r_\text{bottom}^2 + r_\text{bottom}\,r_\text{top}
+ r_\text{top}^2\bigr).$$

1. Compute the volume in liters from the three radii with `simpson()` and with
   `np.trapezoid()`. Compare both with the formula for the truncated cone.
2. Answer without code: for the barrel, the trapezoidal rule gave too little,
   and for the bucket, it gives too much. Why? Think about how the
   cross-sectional area grows with the radius.
3. Back to the barrel: how many double intervals do the five cross-sectional
   areas `area[::2]` form, and what weights do they get in Simpson's
   rule? Compute the volume with these weights and check your result with
   `simpson()`.

```{code-cell} python
# code cell
```

### Mini-exercise 3

1. The barrel is filled with wine up to a height of $60\,\text{cm}$. Use
   `quad()` to compute how many liters of wine it contains.
2. Read off the plot: what step size does each of the two rules need for the
   error to stay below $0.1\,\text{L}$? How many intervals and how many radii
   is that? Check your reading with the arrays `error_trapezoid` and
   `error_simpson`.
3. Kepler's barrel rule, that is, Simpson's rule with two intervals, is off by
   $0.87\,\text{L}$. Without code, use the order of accuracy to estimate the
   error of Simpson's rule with 16 intervals. Then check your estimate with
   `error_simpson[3]`.

```{code-cell} python
# code cell
```
