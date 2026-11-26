# Exercise 7. A Line Relative to a Plane

For

$$
L:(x,y,z)=(1,1,0)+t(1,-1,0),\qquad \Pi:x+y+z=2,
$$

determine whether the line intersects the plane at one point, is parallel to it, or lies in it. Explain the role of the dot product of the direction vector and the normal vector.

## Solution

### 1. Find the relevant vectors

For $\Pi:x+y+z=2$, the normal vector is

$$
n=(1,1,1).
$$

For

$$
L:(1,1,0)+t(1,-1,0),
$$

the direction vector is

$$
v=(1,-1,0).
$$

### 2. Test whether the direction is parallel to the plane

Compute the dot product:

$$
n\cdot v=1(1)+1(-1)+1(0)=0.
$$

A direction vector parallel to the plane is perpendicular to the plane's normal, so $n\cdot v=0$ shows that the line is parallel to the plane or lies inside it.

### 3. Decide between parallel and contained

Check the line's base point $(1,1,0)$ in the plane:

$$
1+1+0=2.
$$

The base point is on the plane. Because the line's direction is parallel to the plane and one point is in the plane, **every point** on the line is in the plane.

Therefore the line is contained in the plane.