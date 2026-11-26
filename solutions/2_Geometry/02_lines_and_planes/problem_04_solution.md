# Exercise 4. Plane Through Three Points

Find the equation of the plane through

$$
A=(1,0,0),\quad B=(0,1,0),\quad C=(0,0,1).
$$

First construct two vectors lying in the plane, and then use the cross product. Check the resulting equation on all three points.

## Solution

### 1. Construct two direction vectors in the plane

Subtract the position vector of $A$ from $B$ and $C$:

$$
\overrightarrow{AB}=(-1,1,0),\qquad
\overrightarrow{AC}=(-1,0,1).
$$

These vectors lie in the plane.

### 2. Find a normal vector

Take their cross product:

$$
\begin{aligned}
\overrightarrow{AB}\times\overrightarrow{AC}
&=
\begin{vmatrix}
\mathbf i&\mathbf j&\mathbf k\\
-1&1&0\\
-1&0&1
\end{vmatrix}\\
&=(1,1,1).
\end{aligned}
$$

The cross product is perpendicular to both directions in the plane.

### 3. Write the plane equation

Using normal $(1,1,1)$ and point $A=(1,0,0)$:

$$
1(x-1)+1(y-0)+1(z-0)=0.
$$

Therefore,

$$
x+y+z=1.
$$

### 4. Check all three points

- $A$: $1+0+0=1$
- $B$: $0+1+0=1$
- $C$: $0+0+1=1$

Thus all three given points lie on the plane.