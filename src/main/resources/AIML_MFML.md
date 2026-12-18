<img width="726" height="571" alt="image" src="https://github.com/user-attachments/assets/d62a0032-ef11-47cb-915d-b39b4aae092a" />

# Solution: Multivariable Chain Rule \\(3 Marks\\)
\[
=2(x_1^2+x_2)+x_1
\]

**Given:**

\\[ a=x_1^2+x_2 \\]\\[ b=x_1x_2 \\]\\[ f=a^2+b \\]

We need to calculate the partial derivatives and then find the gradient at \\((x_1,x_2)=(1,2)\\).

## \\(a) Compute \\(\frac{\partial f}{\partial a}\\) and \\(\frac{\partial f}{\partial b}\\) \\(1 Mark\\)

Given:

\\[ f=a^2+b \\]

**Differentiating with respect to \\(a\\):**

Treat \\(b\\) as constant.

\\[ \boxed{\frac{\partial f}{\partial a}=2a} \\]

**Differentiating with respect to \\(b\\):**

Treat \\(a\\) as constant.

\\[ \boxed{\frac{\partial f}{\partial b}=1} \\]

## (b) Compute the partial derivatives of intermediate variables \\(1 Mark\\)

Given:

\\[ a=x_1^2+x_2 \\]\\[ b=x_1x_2 \\]

We differentiate each variable separately.

**1. Partial derivative of \\(a\\) with respect to \\(x_1\\):**

\\[ \boxed{\frac{\partial a}{\partial x_1}=2x_1} \\]

**2. Partial derivative of \\(a\\) with respect to \\(x_2\\):**

\\[ \boxed{\frac{\partial a}{\partial x_2}=1} \\]

**3. Partial derivative of \\(b\\) with respect to \\(x_1\\):**

\\[ \boxed{\frac{\partial b}{\partial x_1}=x_2} \\]

**4. Partial derivative of \\(b\\) with respect to \\(x_2\\):**

\\[ \boxed{\frac{\partial b}{\partial x_2}=x_1} \\]

Summary:

| Derivative                            | Answer     |
| ------------------------------------- | ---------- |
| \\(\frac{\partial a}{\partial x_1}\\) | \\(2x_1\\) |
| \\(\frac{\partial a}{\partial x_2}\\) | \\(1\\)    |
| \\(\frac{\partial b}{\partial x_1}\\) | \\(x_2\\)  |
| \\(\frac{\partial b}{\partial x_2}\\) | \\(x_1\\)  |

## (c) Using the chain rule, compute the gradient and evaluate at (1,2)

### Step 1: Write the chain rule

Since \\(f\\) depends on intermediate variables \\(a\\) and \\(b\\), which depend on \\(x_1\\) and \\(x_2\\):

\\[ \boxed{ \frac{\partial f}{\partial x_1} = \frac{\partial f}{\partial a} \frac{\partial a}{\partial x_1} + \frac{\partial f}{\partial b} \frac{\partial b}{\partial x_1} } \\]

Similarly,

\\[ \boxed{ \frac{\partial f}{\partial x_2} = \frac{\partial f}{\partial a} \frac{\partial a}{\partial x_2} + \frac{\partial f}{\partial b} \frac{\partial b}{\partial x_2} } \\]

### Step 2: Calculate \\(\frac{\partial f}{\partial x_1}\\)

Substitute the derivatives from parts (a) and (b):

\\[ =2a(2x_1)+1(x_2) \\]\\[ =4ax_1+x_2 \\]

Since \\(a=x_1^2+x_2\\):

\\[ =4x_1(x_1^2+x_2)+x_2 \\]

Therefore,

\\[ \boxed{ \frac{\partial f}{\partial x_1} =4x_1^3+4x_1x_2+x_2 } \\]

### Step 3: Calculate \\(\frac{\partial f}{\partial x_2}\\)

\\[ =2a(1)+1(x_1) \\]\\[ =2a+x_1 \\]

Substitute \\(a=x_1^2+x_2\\):

\\[ =2(x_1^2+x_2)+x_1 \\]

Therefore,

\\[ \boxed{ \frac{\partial f}{\partial x_2} =2x_1^2+2x_2+x_1 } \\]

### Step 4: Write the gradient

The gradient is a vector containing both partial derivatives.

\\[ \nabla f(x_1,x_2)= \begin{bmatrix} \frac{\partial f}{\partial x_1}\\\ \frac{\partial f}{\partial x_2} \end{bmatrix} \\]

Therefore,

\\[ \boxed{ \nabla f= \begin{bmatrix} 4x_1^3+4x_1x_2+x_2\\\ 2x_1^2+2x_2+x_1 \end{bmatrix} } \\]

### Step 5: Evaluate at \\((x_1,x_2)=(1,2)\\)

Put:

\\[ x_1=1,\quad x_2=2 \\]

First partial derivative:

\\[ \frac{\partial f}{\partial x_1} =4(1)^3+4(1)(2)+2 \\]\\[ =4+8+2=\boxed{14} \\]

Second partial derivative:

\\[ \frac{\partial f}{\partial x_2} =2(1)^2+2(2)+1 \\]\\[ =2+4+1=\boxed{7} \\]

(Final Answer)

\\[ \boxed{ \nabla f(1,2)= \begin{bmatrix} 14\\\ 7 \end{bmatrix} } \\]

---

## Final answers for quick revision

| Part | Final answer                                                                 |
| ---- | ---------------------------------------------------------------------------- |
| (a)  | \\(\frac{\partial f}{\partial a}=2a,\quad \frac{\partial f}{\partial b}=1\\) |
| (b)  | \\(2x_1,\ 1,\ x_2,\ x_1\\) respectively                                      |
| (c)  | \\(\nabla f(1,2)=\begin{bmatrix}14\\\7\end{bmatrix}\\)                       |

**Exam tip:** In chain rule questions, remember:

1. Differentiate the final function with respect to intermediate variables.
2. Differentiate intermediate variables with respect to original variables.
3. Multiply corresponding derivatives and add them.
4. Substitute the given point at the end.

