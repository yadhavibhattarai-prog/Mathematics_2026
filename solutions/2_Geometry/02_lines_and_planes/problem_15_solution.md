# Exercise 15. Complete Classification of a Line Relative to a Plane

Let

$$
L:p+tv,\qquad \Pi:n\cdot x=d.
$$

State the conditions distinguishing the three cases: one intersection point, parallel with no common points, and the line contained in the plane. Then illustrate each case with your own simple numerical example.

## Solution

### 1. Substitute the line into the plane

Let

$$
L:p+tv,\qquad \Pi:n\cdot x=d.
$$

Substitute $p+tv$ into the plane equation:

$$
n\cdot(p+tv)=d
\quad\Longleftrightarrow\quad
n\cdot p+t(n\cdot v)=d.
$$

### 2. One intersection point

If

$$
n\cdot v\ne0,
$$

there is exactly one solution:

$$
t=\frac{d-n\cdot p}{n\cdot v}.
$$

**Example:** In $z=0$, the line $(0,0,1)+t(1,0,-1)$ intersects at $(1,0,0)$.

### 3. Parallel with no common points

If

$$
n\cdot v=0\qquad\text{and}\qquad n\cdot p\ne d,
$$

the direction is parallel to the plane but the base point is outside it.

**Example:** $(0,0,1)+t(1,0,0)$ is parallel to $z=0$ and has no intersection.

### 4. Line contained in the plane

If

$$
n\cdot v=0\qquad\text{and}\qquad n\cdot p=d,
$$

both the direction and the base point satisfy the plane condition. Every point on the line lies in the plane.

**Example:** $(0,0,0)+t(1,0,0)$ lies entirely in $z=0$.