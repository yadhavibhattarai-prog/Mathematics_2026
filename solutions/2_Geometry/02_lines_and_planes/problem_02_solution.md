# Exercise 2. A Line in Space

Given

$$
L:(x,y,z)=(2,-1,3)+t(1,2,-2).
$$

State a point on the line and its direction vector, check whether $P=(4,3,-1)$ lies on $L$, and find the point corresponding to $t=-1$.

## Solution

### 1. Read the line's basic information

In

$$
(x,y,z)=p+tv,
$$

$p$ is a point on the line and $v$ is its direction vector.

- Base point: $p=(2,-1,3)$
- Direction vector: $v=(1,2,-2)$

The coordinate equations are

$$
x=2+t,\qquad y=-1+2t,\qquad z=3-2t.
$$

### 2. Check whether $P=(4,3,-1)$ is on the line

Choose one coordinate to find the required value of $t$. From $x=2+t$:

$$
4=2+t\implies t=2.
$$

Now check that this same $t$ gives the other coordinates:

$$
y=-1+2(2)=3,\qquad z=3-2(2)=-1.
$$

All three coordinates match $P$, so $P$ lies on $L$ at $t=2$.

### 3. Find the point at $t=-1$

$$
(2,-1,3)+(-1)(1,2,-2)
=(2,-1,3)+(-1,-2,2)
=(1,-3,5).
$$

The required point is $(1,-3,5)$.