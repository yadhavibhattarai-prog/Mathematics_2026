# Exercise 13. Closest Point on a Plane

Find the point on the plane $x+2y+2z=4$ closest to $P=(3,0,0)$. Give the distance and check that the segment joining the two points is perpendicular to the plane.

## Solution

### 1. Use a normal vector

For $x+2y+2z=4$, the normal vector is

$$
n=(1,2,2),
$$

and

$$
\|n\|^2=1^2+2^2+2^2=9.
$$

At $P=(3,0,0)$,

$$
n\cdot P=3.
$$

### 2. Project $P$ onto the plane

Move from $P$ along the normal until the point satisfies $n\cdot Q=4$:

$$
Q=P-\frac{n\cdot P-4}{\|n\|^2}n
=(3,0,0)-\frac{-1}{9}(1,2,2)
=\left(\frac{28}{9},\frac29,\frac29\right).
$$

### 3. Check the point

Substitute $Q$ into the plane equation:

$$
\frac{28}{9}+2\left(\frac29\right)+2\left(\frac29\right)=4.
$$

Therefore $Q$ lies on the plane.

### 4. Find the distance

Use the point-to-plane formula:

$$
d(P,Q)=\frac{|n\cdot P-4|}{\|n\|}
=\frac{|3-4|}{3}
=\frac13.
$$

Finally,

$$
Q-P=\frac19(1,2,2)=\frac19n.
$$

The displacement is a scalar multiple of the plane normal, so $PQ$ is perpendicular to the plane.