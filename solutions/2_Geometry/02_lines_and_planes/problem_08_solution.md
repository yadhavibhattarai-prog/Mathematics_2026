# Exercise 8. Intersection Point of a Line and a Plane

Find the intersection point of

$$
(x,y,z)=(1,0,2)+t(1,2,-1)
$$

with the plane $x+y+z=4$. Check the result by substituting it into both descriptions.

## Solution

### 1. Separate the line into coordinate equations

The line is

$$
(x,y,z)=(1,0,2)+t(1,2,-1).
$$

Thus

$$
x=1+t,\qquad y=2t,\qquad z=2-t.
$$

### 2. Substitute the coordinates into the plane

For a point to be on the plane $x+y+z=4$, its coordinates must satisfy the plane equation:

$$
(1+t)+2t+(2-t)=4
\implies 3+2t=4
\implies t=\frac12.
$$

### 3. Find the corresponding point

Substitute $t=\frac12$ into the line:

$$
\begin{aligned}
x&=1+\frac12=\frac32,\\
y&=2\left(\frac12\right)=1,\\
z&=2-\frac12=\frac32.
\end{aligned}
$$

Therefore the intersection point is

$$
\left(\frac32,1,\frac32\right).
$$

### 4. Verify the answer

- On the line: obtained by taking $t=\frac12$.
- On the plane:
  $$
  \frac32+1+\frac32=4.
  $$