# Exercise 12. Intersection Line of Two Planes

Find a parametric equation of the line that is the intersection of

$$
x+y+z=3,\qquad x-y+z=1.
$$

Find its direction vector in two ways: from the system of equations and from the cross product of the normal vectors. Compare the results.

## Solution

### Method 1: Solve the equations

The two plane equations are

$$
x+y+z=3,\qquad x-y+z=1.
$$

Subtract the second equation from the first:

$$
2y=2\implies y=1.
$$

Substitute $y=1$ into either plane:

$$
x+1+z=3\implies x+z=2.
$$

Choose $z=t$. Then $x=2-t$, so

$$
(x,y,z)=(2-t,1,t)
=(2,1,0)+t(-1,0,1).
$$

This is the parametric equation of the intersection line.

### Method 2: Use the plane normals

The normal vectors are

$$
n_1=(1,1,1),\qquad n_2=(1,-1,1).
$$

A direction vector for the intersection line is perpendicular to both normals, so use the cross product:

$$
n_1\times n_2=(2,0,-2).
$$

This is a scalar multiple of $(-1,0,1)$:

$$
(2,0,-2)=-2(-1,0,1).
$$

Both methods give the same direction. Opposite scalar multiples merely describe motion in opposite directions along the same line.