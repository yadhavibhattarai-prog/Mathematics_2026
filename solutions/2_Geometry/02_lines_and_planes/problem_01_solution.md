# Exercise 1. Line Through Two Points

Find the equation of the line through $A=(1,2)$ and $B=(4,-1)$ in parametric and general form. Identify a direction vector and an example of a normal vector. Check that both points satisfy the equation you obtain.

## Solution

### 1. Find a direction vector

The direction vector tells us how to move from $A$ to $B$. Subtract the coordinates of $A$ from those of $B$:

$$
v=B-A=(4-1,-1-2)=(3,-3).
$$

Thus, moving $1$ unit in the parameter $t$ changes $(x,y)$ by $(3,-3)$.

### 2. Write the parametric equation

Start at $A=(1,2)$ and add a multiple $t$ of the direction vector:

$$
(x,y)=(1,2)+t(3,-3),\qquad t\in\mathbb R,
$$

This gives the two coordinate equations

$$
x=1+3t,\qquad y=2-3t.
$$

- At $t=0$, we get $A=(1,2)$.
- At $t=1$, we get $B=(4,-1)$.

### 3. Find a normal vector

A normal vector is perpendicular to the direction vector. Check $(1,1)$:

$$
n\cdot v=(1,1)\cdot(3,-3)=1(3)+1(-3)=0.
$$

Therefore $n=(1,1)$ is a normal vector.

### 4. Convert to general form

For a normal vector $n=(a,b)$, a point $(x,y)$ on the line satisfies

$$
a(x-x_0)+b(y-y_0)=0.
$$

Using $n=(1,1)$ and the point $A=(1,2)$:

$$
1(x-1)+1(y-2)=0.
$$

Expanding,

$$
x-1+y-2=0,
$$

so the general form is

$$
x+y=3 \qquad\text{or}\qquad x+y-3=0.
$$

### 5. Check both points

Substitute $A=(1,2)$:

$$
1+2=3,
$$

so $A$ satisfies the equation.

Substitute $B=(4,-1)$:

$$
4+(-1)=3,
$$

so $B$ also satisfies the equation.