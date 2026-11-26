# Exercise 6. Angle Between Planes

Given

$$
\Pi_1:x+y+z=1,\qquad \Pi_2:x-y=2.
$$

First use the normal vectors to decide whether the planes are parallel. If not, compute the angle between them and explain why the normal vectors alone are enough for this calculation.

## Solution

### 1. Read the normal vectors

The coefficients of $x,y,z$ in each plane equation give a normal vector:

$$
n_1=(1,1,1),\qquad n_2=(1,-1,0).
$$

A normal vector is perpendicular to its plane.

### 2. Check whether the planes are parallel

If the normals are scalar multiples, the planes are parallel. Here, $(1,1,1)$ is not a scalar multiple of $(1,-1,0)$, so the planes are not parallel.

### 3. Compute the angle from the normals

The angle between two planes equals the angle between their normal vectors. First find the dot product:

$$
n_1\cdot n_2=1(1)+1(-1)+1(0)=0.
$$

Because the dot product is zero, the normals are perpendicular. Therefore the planes are perpendicular:

$$
\theta=90^\circ=\frac{\pi}{2}.
$$

Normal vectors are sufficient because they describe the orientation of each plane.