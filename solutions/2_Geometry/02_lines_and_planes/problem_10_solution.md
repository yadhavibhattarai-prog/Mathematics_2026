# Exercise 10. Projection of a Point onto a Plane

Find the orthogonal projection of $P=(2,1,3)$ onto the plane $x+y+z=3$, and then find the reflection of $P$ across this plane. Check that the midpoint of the segment joining the point and its reflection lies on the plane.

## Solution

### 1. Identify the normal and evaluate the point

For $x+y+z=3$, the normal vector is

$$
n=(1,1,1),
$$

and $\|n\|^2=1^2+1^2+1^2=3$.

At $P=(2,1,3)$:

$$
n\cdot P=2+1+3=6.
$$

### 2. Project $P$ onto the plane

Move $P$ in the direction opposite to $n$ until $n\cdot x=3$:

$$
P_{\mathrm{proj}}
=P-\frac{n\cdot P-3}{\|n\|^2}n
=(2,1,3)-\frac{6-3}{3}(1,1,1).
$$

Since $(6-3)/3=1$,

$$
P_{\mathrm{proj}}=(2,1,3)-(1,1,1)=(1,0,2).
$$

### 3. Reflect $P$ across the plane

The projection is halfway from $P$ to its reflection. Equivalently, move from $P$ by twice the normal displacement:

$$
P_{\mathrm{refl}}
=P-2\frac{n\cdot P-3}{\|n\|^2}n
=(2,1,3)-2(1,1,1)
=(0,-1,1).
$$

### 4. Check by using the midpoint

The midpoint of $P=(2,1,3)$ and $P_{\mathrm{refl}}=(0,-1,1)$ is

$$
\frac{P+P_{\mathrm{refl}}}{2}
=\left(\frac{2+0}{2},\frac{1-1}{2},\frac{3+1}{2}\right)
=(1,0,2).
$$

It satisfies $1+0+2=3$, so the midpoint lies on the plane and equals the orthogonal projection.