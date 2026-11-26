# Exercise 5. Relative Position of Two Lines

Analyze the position of

$$
L_1:(x,y,z)=(1,1,0)+t(1,2,1),
$$

$$
L_2:(x,y,z)=(2,0,1)+s(0,1,-1).
$$

If they intersect, give the intersection point. If not, determine whether they are parallel or skew. Justify the classification.

## Solution

### 1. Check whether the lines are parallel

The direction vectors are

$$
v_1=(1,2,1),\qquad v_2=(0,1,-1).
$$

Two vectors are parallel if one is a scalar multiple of the other. Since $(1,2,1)$ is not a scalar multiple of $(0,1,-1)$, the lines are not parallel.

### 2. Test for an intersection

Write both parametrizations and equate corresponding coordinates:

$$
1+t=2,\qquad 1+2t=s,\qquad t=1-s.
$$

From the first equation,

$$
t=1.
$$

The third equation then gives

$$
1=1-s\implies s=0.
$$

However, the $y$-coordinates at these parameter values do not agree:

$$
1+2(1)=3,\qquad 0+(0)(1)=0.
$$

This contradiction means no point belongs to both lines.

### 3. Classify the lines

The lines are neither parallel nor intersecting. In three dimensions, such lines are called **skew**.