# Exercise 11. Plane Containing a Line and a Point

Find the equation of the plane containing

$$
(x,y,z)=(1,0,2)+t(1,1,-1)
$$

and the point $P=(0,2,1)$. Check that both the entire line and the point lie in the plane you obtain.

## Solution

### 1. Extract the line's base point and direction

From

$$
(x,y,z)=(1,0,2)+t(1,1,-1),
$$

we have:

- Base point: $A=(1,0,2)$
- Line direction: $v=(1,1,-1)$

### 2. Construct a second direction in the plane

The given point is $P=(0,2,1)$. A vector from $A$ to $P$ is

$$
w=P-A=(-1,2,-1).
$$

Since $P$ is outside the line description, $w$ gives the plane a second independent direction.

### 3. Find a normal vector

Take the cross product:

$$
n=v\times w=(1,1,-1)\times(-1,2,-1)=(1,2,3).
$$

Crossing two directions in the plane produces a vector perpendicular to the plane.

### 4. Write the plane equation

Using $n=(1,2,3)$ and $A=(1,0,2)$:

$$
1(x-1)+2(y-0)+3(z-2)=0.
$$

Expanding:

$$
x-1+2y+3z-6=0
\implies x+2y+3z=7.
$$

### 5. Verify

For a general point on the line,

$$
(1+t)+2(t)+3(2-t)
=1+t+2t+6-3t
=7.
$$

Thus every point on the line lies in the plane.

For $P=(0,2,1)$:

$$
0+2(2)+3(1)=7.
$$

Therefore $P$ is also on the plane.