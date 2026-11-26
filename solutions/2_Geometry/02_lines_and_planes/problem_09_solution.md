# Exercise 9. Distances

Compute:

1. the distance from $P=(2,3)$ to the line $3x+4y-10=0$,
2. the distance from $Q=(2,-1,3)$ to the plane $2x-2y+z-4=0$.

Compare the two formulas and explain their common connection with the normal direction.

## Solution

### 1. Formula for distance to a line

For

$$
ax+by+c=0,
$$

the perpendicular distance from $(x_0,y_0)$ is

$$
d=\frac{|ax_0+by_0+c|}{\sqrt{a^2+b^2}}.
$$

The numerator evaluates the line equation at the point. Its absolute value measures displacement, and the denominator is the length of the normal vector $(a,b)$.

### 2. Distance from $P=(2,3)$

Here $a=3$, $b=4$, $c=-10$:

$$
d(P,L)
=\frac{|3(2)+4(3)-10|}{\sqrt{3^2+4^2}}
=\frac{|6+12-10|}{5}
=\frac85.
$$

### 3. Formula for distance to a plane

For

$$
ax+by+cz+d=0,
$$

the perpendicular distance from $(x_0,y_0,z_0)$ is

$$
d=\frac{|ax_0+by_0+cz_0+d|}{\sqrt{a^2+b^2+c^2}}.
$$

### 4. Distance from $Q=(2,-1,3)$

For $2x-2y+z-4=0$:

$$
d(Q,\Pi)
=\frac{|2(2)-2(-1)+3-4|}{\sqrt{2^2+(-2)^2+1^2}}
=\frac{|4+2+3-4|}{3}
=\frac53.
$$

Both formulas use the same idea: divide the signed displacement from the surface by the length of the normal vector.