# Exercise 14. Contrast: Intersection and Parallelism

From the point $P=(0,0,1)$, two lines are drawn with direction vectors

$$
v_1=(2,1,-1),\qquad v_2=(2,1,0).
$$

For each line, analyze its position relative to the plane $z=0$.

For the line that intersects the plane, find the intersection point. For the other line, explain how you can recognize parallelism without solving an equation.

## Solution

### 1. Identify the normal vector

The plane $z=0$ has normal vector

$$
n=(0,0,1).
$$

The dot product $n\cdot v$ tells us how the line direction relates to the normal.

### 2. Analyze $v_1=(2,1,-1)$

Compute

$$
n\cdot v_1=(0,0,1)\cdot(2,1,-1)=-1\ne0.
$$

Since the direction is not perpendicular to the normal, the line crosses the plane.

Points on this line are

$$
(x,y,z)=(0,0,1)+t(2,1,-1)=(2t,t,1-t).
$$

Set $z=0$:

$$
1-t=0\implies t=1.
$$

The intersection point is $(2,1,0)$.

### 3. Analyze $v_2=(2,1,0)$

Compute

$$
n\cdot v_2=(0,0,1)\cdot(2,1,0)=0.
$$

This means the direction is parallel to the plane.

Its base point is $(0,0,1)$, and $z=1\ne0$. Therefore the line is outside the plane and is parallel to it rather than contained in it.

The zero dot product detects parallel direction; checking the base point shows the line is not contained in the plane.