---
title: "What is a spinor?"
date: 2024-09-15
lastmod: 2024-09-15
tags: ["Spinor", "Mathematical-Physics"]
author: ["Emon Hossain"]
description: "An introduction to spin geometry through spinors, Pauli matrices, and rotations in three dimensions."
summary: "Explore how Pauli matrices and two-sided transformations connect vectors, rotations, and spinors."
cover:
  image: "/blog/spinor.png"
  alt: "Illustration for What is a spinor?"
  relative: false
showToc: true
disableAnchoredHeadings: false
---

This note introduces spinors through a basic question in spin geometry. How do Pauli matrices describe rotations in three dimensions? A basic understanding of linear algebra is enough to get started.

We can represent a three-dimensional vector as a $2\times 2$ matrix using the Pauli matrices as a basis. The standard basis vectors $\vec e_1$, $\vec e_2$, and $\vec e_3$ correspond to $\sigma_x$, $\sigma_y$, and $\sigma_z$, respectively. The components stay the same when we write $V^ie_i$ as $V^i\sigma_i$.

$$
\begin{aligned}
\sigma_x &= \begin{bmatrix}
0&1\\1&0
\end{bmatrix}\\
\sigma_y &= \begin{bmatrix}
0&-i\\
i&0
\end{bmatrix}\\
\sigma_z &= \begin{bmatrix}
1&0\\
0&-1
\end{bmatrix}
\end{aligned}
$$

Each Pauli matrix is traceless and has determinant $-1$.

- The trace vanishes, $\operatorname{tr}(\sigma_i)=0$.
- Each matrix is Hermitian, $(\sigma_i)^\dagger=\sigma_i$.
- Each matrix squares to the identity, $(\sigma_i)^2=I_2$.
- Distinct Pauli matrices anticommute, $\sigma_i\sigma_j=-\sigma_j\sigma_i$ for $i\neq j$.

The last two properties combine into the anticommutation relation $\sigma_i\sigma_j+\sigma_j\sigma_i=\{\sigma_i,\sigma_j\}=2\delta_{ij}I_2$.

Using this basis, we can write the vector as a matrix.

$$
\begin{bmatrix}
    x\\y\\z
\end{bmatrix}\rightarrow \begin{bmatrix}
    z&x-yi\\x+yi&-z
\end{bmatrix}\rightarrow \underbrace{\begin{bmatrix}
    \xi_1\\ \xi_2
\end{bmatrix}\begin{bmatrix}
    -\xi_2&\xi_1
\end{bmatrix}}_{\text{Spinors}}
$$

$$
\begin{bmatrix}
    ct\\x\\y\\z
\end{bmatrix}\rightarrow \begin{bmatrix}
    ct+z&x-yi\\x+yi&ct-z
\end{bmatrix}\rightarrow \underbrace{\begin{bmatrix}
    \psi_1\\ \psi_2
\end{bmatrix}\begin{bmatrix}
    -\psi_2^*&\psi_1^*
\end{bmatrix}}_{\text{Weyl Spinors}}
$$

We’ll look at when such a factorization is possible after studying reflections and rotations.

Let $V=x\sigma_x+y\sigma_y+z\sigma_z$ be the Pauli matrix representation of the vector. This basis makes it easier to describe reflections and rotations.

Let’s conjugate $V$ by $\sigma_z$.

$$
\begin{aligned}
V&\rightarrow \sigma_z^{-1} V\sigma_z\\
&=\sigma_z (x\sigma_x+y\sigma_y+z\sigma_z)\sigma_z\\
&=(x\sigma_z\sigma_x\sigma_z+y\sigma_z\sigma_y\sigma_z+z\sigma_z\sigma_z\sigma_z)\\
&=-x\sigma_x-y\sigma_y+z\sigma_z\\
\end{aligned}
$$

It seems like we can represent reflection if we use negative conjugation.

$$
\begin{aligned}
V&\rightarrow -\sigma_z^{-1} V\sigma_z\\
&=-\sigma_z (x\sigma_x+y\sigma_y+z\sigma_z)\sigma_z\\
&= -(x\sigma_z\sigma_x\sigma_z+y\sigma_z\sigma_y\sigma_z+z\sigma_z\sigma_z\sigma_z)\\
&=x\sigma_x+y\sigma_y-z\sigma_z\\
&=\text{reflection across the }xy\text{-plane}
\end{aligned}
$$

More generally, let $U$ represent the unit normal to the plane of reflection. The map $V\mapsto-UVU$ reverses the component parallel to the normal and preserves the perpendicular component.

$$
\begin{aligned}
V&\rightarrow -UVU\\
 &= - U(V_{\|}+V_{\perp})U\\
 &= -UV_{\|}U-UV_{\perp}U\\
 &= -UkUU+UUV_{\perp}\\
 &= -Uk+V_{\perp}=-V_{\|}+V_{\perp}
\end{aligned}
$$

A rotation is the composition of two reflections in planes that meet at half the rotation angle. To rotate by $\theta$ in the $xy$-plane, first reflect across the plane with normal $\sigma_x$. Then reflect across the plane with normal $\tau=\cos\frac{\theta}{2}\sigma_x+\sin\frac{\theta}{2}\sigma_y$.

$$
\begin{aligned}
\begin{aligned}
 V&\rightarrow -\tau(-\sigma_x V\sigma_x)\tau\\
 &= \left(\cos\frac{\theta}{2}\sigma_x\sigma_x+\sin\frac{\theta}{2}\sigma_y\sigma_x\right) V \left(\cos\frac{\theta}{2}\sigma_x\sigma_x+\sin\frac{\theta}{2}\sigma_x\sigma_y\right)\\
 &= \underbrace{\left(\cos\frac{\theta}{2}I-\sin\frac{\theta}{2}\sigma_x\sigma_y\right)}_{(I)} V \underbrace{\left(\cos\frac{\theta}{2}I-\sin\frac{\theta}{2}\sigma_x\sigma_y\right)^\dagger}_{(II)}
\end{aligned}
\end{aligned}
$$

Writing the first factor in matrix form gives

$$
\begin{aligned}
&\cos\frac{\theta}{2}I-\sin\frac{\theta}{2}\sigma_x\sigma_y\\
 &= \cos\frac{\theta}{2}\begin{bmatrix}
1&0\\0&1
\end{bmatrix}-\sin\frac{\theta}{2}\begin{bmatrix}
0&1\\1&0
\end{bmatrix}\begin{bmatrix}
0&-i\\+i&0
\end{bmatrix}\\
 &= \begin{bmatrix}
\cos\frac{\theta}{2}-\sin\frac{\theta}{2}&0\\
 0&\cos\frac{\theta}{2}+\sin\frac{\theta}{2}
\end{bmatrix}\\
 &= \begin{bmatrix}
e^{-i\frac{\theta}{2}}&0\\0&e^{i\frac{\theta}{2}}
\end{bmatrix}
\end{aligned}
$$

Writing the right factor in matrix form and combining the factors gives

$$
\begin{aligned}
&\left(\cos\frac{\theta}{2}I-\sin\frac{\theta}{2}\sigma_x\sigma_y\right)V\left(\cos\frac{\theta}{2}I-\sin\frac{\theta}{2}\sigma_x\sigma_y\right)^\dagger\\
 &=\begin{bmatrix}
e^{-i\frac{\theta}{2}}&0\\0&e^{i\frac{\theta}{2}}
\end{bmatrix} \begin{bmatrix}
z&(x-iy)\\ (x+iy)&-z
\end{bmatrix} \begin{bmatrix}
e^{-i\frac{\theta}{2}}&0\\0&e^{i\frac{\theta}{2}}
\end{bmatrix}^\dagger\\
 &= \begin{bmatrix}
z&e^{-i\theta}(x-iy)\\e^{i\theta}(x+iy)&-z
\end{bmatrix}
\end{aligned}
$$

Here,

$$
\begin{aligned}
e^{i\theta}(x+iy)&=(\cos\theta+i\sin\theta)(x+iy)\\
 &= (x\cos\theta-y\sin\theta)+i(x\sin\theta+y\cos\theta)
\end{aligned}
$$
These components match the usual three-dimensional rotation through an angle $\theta$ in the $xy$-plane.
$$
\begin{aligned}
\begin{bmatrix}
x\\y\\z
\end{bmatrix}\rightarrow\begin{pmatrix}
\cos\theta&-\sin\theta&0\\
 \sin\theta&\cos\theta&0\\
 0&0&1
\end{pmatrix}\begin{bmatrix}
x\\y\\z
\end{bmatrix}
\end{aligned}
$$

The same construction gives rotations through $\theta$ in the $yz$- and $zx$-planes.

$$
\begin{aligned}
V&\rightarrow\left(\cos\frac{\theta}{2}I-\sin\frac{\theta}{2}\sigma_y\sigma_z\right)V\left(\cos\frac{\theta}{2}I-\sin\frac{\theta}{2}\sigma_y\sigma_z\right)^\dagger\\
 V&\rightarrow\left(\cos\frac{\theta}{2}I-\sin\frac{\theta}{2}\sigma_z\sigma_x\right)V\left(\cos\frac{\theta}{2}I-\sin\frac{\theta}{2}\sigma_z\sigma_x\right)^\dagger
\end{aligned}
$$

The corresponding matrices are

$$
\begin{aligned}
\left(\cos\frac{\theta}{2}I-\sin\frac{\theta}{2}\sigma_x\sigma_y\right)&\rightarrow
\begin{bmatrix}
e^{-i\frac{\theta}{2}}&0\\0&e^{i\frac{\theta}{2}}
\end{bmatrix} \\
 \left(\cos\frac{\theta}{2}I-\sin\frac{\theta}{2}\sigma_z\sigma_x\right)&\rightarrow\begin{bmatrix}
\cos\frac{\theta}{2}&-\sin\frac{\theta}{2}\\ \sin\frac{\theta}{2}&\cos\frac{\theta}{2}
\end{bmatrix}\\
 \left(\cos\frac{\theta}{2}I-\sin\frac{\theta}{2}\sigma_y\sigma_z\right)&\rightarrow\begin{bmatrix}
\cos\frac{\theta}{2}&-i\sin\frac{\theta}{2}\\ i\sin\frac{\theta}{2}&\cos\frac{\theta}{2}
\end{bmatrix}
\end{aligned}
$$

The matrices that act on either side of $V$ are special unitary $2\times2$ matrices. Here is the unitarity check for one of them.

$$
\begin{aligned}
\begin{pmatrix}
e^{-i\frac{\theta}{2}}&0\\
 0&e^{i\frac{\theta}{2}}
\end{pmatrix}\begin{pmatrix}
e^{-i\frac{\theta}{2}}&0\\
 0&e^{i\frac{\theta}{2}}
\end{pmatrix}^\dagger&=\begin{pmatrix}
e^{-i\frac{\theta}{2}}&0\\
 0&e^{i\frac{\theta}{2}}
\end{pmatrix}\begin{pmatrix}
e^{i\frac{\theta}{2}}&0\\
 0&e^{-i\frac{\theta}{2}}
\end{pmatrix}\\
 &=\begin{pmatrix}
1&0\\
 0&1
\end{pmatrix}
\end{aligned}
$$

And $\det \begin{pmatrix}
    e^{-i\frac{\theta}{2}}&0\\
        0&e^{i\frac{\theta}{2}}
\end{pmatrix}=+1$.

> **Spoiler:** they are $SU(2)$ matrices. Let's try to justify it.

Suppose a rotation acts on the Pauli vector by $V\rightarrow AVB$. We can use the properties of $V$ to find conditions on $A$ and $B$. In particular, the transformed matrix must still be Hermitian, so $AVB=(AVB)^\dagger$.

$$
\begin{aligned}
AVB&=(AVB)^\dagger\\
 &= B^\dagger V^\dagger A^\dagger\\
 &= B^\dagger V A^\dagger\\
\end{aligned}
$$

This suggests choosing $B=A^\dagger$, which gives $V\rightarrow AVA^\dagger$. The determinant $\det V=-\|\vec v\|^2$ should stay the same under a rotation.

$$
\begin{aligned}
\det V &= \det (AVA^\dagger)\\
 1&= \det A \det A^*\\
 1 &= |\det A|^2
\end{aligned}
$$

This means that the determinant of $A$ can be any complex number with magnitude $1$ which implies $\det A=e^{i\theta}$. Let's replace our $A$ with $Ae^{i\phi}$:

$$
\begin{aligned}
V&\rightarrow AVA^\dagger\\
 &= (Ae^{i\phi})V(Ae^{i\phi})^\dagger\\
 &= A e^{i\phi} V e^{-i\phi} A^\dagger\\
 &= AVA^\dagger
\end{aligned}
$$

Multiplying $A$ by a scalar phase leaves the two-sided transformation unchanged. We can use that freedom to make its determinant equal to $1$.

$$
\text{If }\det \begin{bmatrix}
    a&b\\c&d
\end{bmatrix}=ad-bc=e^{i\theta}\text{ then }\det \left(e^{-i\frac{\theta}{2}} \begin{bmatrix}
    a&b\\c&d
\end{bmatrix}\right)=+1
$$

The phase cancels in the product.
$$(Ae^{-i\frac{\theta}{2}})V(Ae^{-i\frac{\theta}{2}})^\dagger=AVA^\dagger$$
The transformed Pauli vector must also remain traceless.

$$
\begin{aligned}
\begin{aligned}
\operatorname{tr}(AVA^\dagger)&=0\\
\operatorname{tr}(A^\dagger AV)&=0
\end{aligned}
\end{aligned}
$$

But $A^\dagger A = kI$. We can show that by assuming $A^\dagger A=\begin{bmatrix}
    a&b\\c&d
\end{bmatrix}$ and solving the system of equations $0=\operatorname{tr}(Q\sigma_x)=\operatorname{tr}(Q\sigma_y)=\operatorname{tr}(Q\sigma_z)$ using the Pauli matrices.

$$
\begin{aligned}
\det(A^\dagger A)&= kI\\
 \det A^\dagger \det A &= k^2\\
 \implies k&= \pm 1
\end{aligned}
$$

But, $$A^\dagger A=\begin{bmatrix}
    \alpha^*&\beta^*\\
    \gamma^*&\delta^*
\end{bmatrix}\begin{bmatrix}
    \alpha&\gamma\\
    \beta&\delta
\end{bmatrix}=\begin{bmatrix}
    \underbrace{\alpha^*\alpha+\beta^*\beta}_{\geq 0}&-\-&-
    \end{bmatrix}\implies A^\dagger A=I$$

This gives $A^\dagger=A^{-1}$. Together with $\det A=1$, it means $A\in SU(2)$. The rotation acts on the Pauli vector by conjugation.

$$
[SU(2)]\begin{bmatrix}
    z&x-yi\\
    x+yi&-z
\end{bmatrix}[SU(2)]^\dagger
$$

That was a lot of computation!

Every $SU(2)$ matrix has the form $$A=\begin{bmatrix}
    \alpha&-\beta^*\\ \beta&\alpha^*
\end{bmatrix},\quad \det(A)=+1\implies |\alpha|^2+|\beta|^2=1.$$

The two complex numbers $\alpha$ and $\beta$ give four real parameters. The normalization imposes one real constraint, leaving three degrees of freedom. Replacing $A$ by $-A$ gives the same rotation.

$$
\begin{aligned}
V&\rightarrow(-A)V(-A)^\dagger\\
 &=AVA^\dagger
\end{aligned}
$$

This means that for every $3\times3$ rotation matrix in the group $SO(3)$, there are $2$ corresponding rotation matrices $\pm A$ in $SU(2)$ that do the same rotation.

Instead of rotating a $3$D vector with a $3\times3$ rotation matrix, we can rotate it using a double-sided transformation.

$$
\begin{aligned}
\begin{bmatrix}
\cos\theta&-\sin\theta&0\\
 \sin\theta&\cos\theta&0\\
 0&0&1
\end{bmatrix}\begin{bmatrix}
x\\y\\z
\end{bmatrix}&\longleftrightarrow \begin{bmatrix}
e^{-i\frac{\theta}{2}}&0\\
 0&e^{i\frac{\theta}{2}}
\end{bmatrix}\begin{bmatrix}
z&x-yi\\
 x+yi&-z
\end{bmatrix}\begin{bmatrix}
e^{-i\frac{\theta}{2}}&0\\
 0&e^{i\frac{\theta}{2}}
\end{bmatrix}^\dagger\\
\end{aligned}
$$

This resembles a quaternion rotation. Unit quaternions correspond to matrices in $SU(2)$. The products of Pauli matrices below correspond to the imaginary quaternion units.

$$
i\leftrightarrow-\sigma_y\sigma_z,\quad j\leftrightarrow-\sigma_z\sigma_x,\quad k\leftrightarrow-\sigma_x\sigma_y
$$

Then considering $ v=0+xi+yj+zk$ we get,

$$
\left(\cos\frac{\theta}{2}+\sin\frac{\theta}{2}[a^xi+a^yj+a^zk]\right) v\left(\cos\frac{\theta}{2}+\sin\frac{\theta}{2}[a^xi+a^yj+a^zk]\right)^*
$$

where $a^xi+a^yj+a^zk$ represents the axis of rotation.

**Definition**: A spin group $\operatorname{Spin}(n)$ is defined as a double cover of the special orthogonal group $SO(n)$ satisfying some more condition.
$$1\rightarrow\mathbb Z_2\rightarrow\operatorname{Spin}(n)\rightarrow SO(n)\rightarrow 1$$

When can a matrix representing a three-dimensional vector be factored into a column spinor and a row spinor?

When a Pauli matrix representation admits this factorization, each spinor factor transforms with a single $SU(2)$ matrix.

$$
\begin{aligned}
\begin{bmatrix}
z&x-iy\\x+iy&-z
\end{bmatrix}=\underbrace{\begin{bmatrix}
\epsilon^1\\ \epsilon^2
\end{bmatrix} \begin{bmatrix}
-\epsilon^2&\epsilon^1
\end{bmatrix}}_{\text{Pauli Spinors}}
\end{aligned}
$$

Where

$$
\begin{aligned}
[SU(2)]\begin{bmatrix}
z&x-iy\\x+iy&-z
\end{bmatrix}[SU(2)]^\dagger=\underbrace{[SU(2)]\begin{bmatrix}
\epsilon^1\\ \epsilon^2
\end{bmatrix}}_{\text{Half Rotation}} \underbrace{\begin{bmatrix}
-\epsilon^2&\epsilon^1
\end{bmatrix}[SU(2)]^\dagger}_{\text{Half Rotation}}
\end{aligned}
$$

The half-angle appears in each spinor’s transformation matrix. To find the two factors, match their product to the entries of $V$.

$$
\begin{bmatrix}
    a\\b
\end{bmatrix}\begin{bmatrix}
    c&d
\end{bmatrix}=\begin{bmatrix}
    z&x-iy\\x+iy&-z
\end{bmatrix}\implies \begin{cases}
    ac=z\\
    bc=x+iy\\
    ad=x-iy\\
    bd=-z
\end{cases}
$$

These equations require $\det V=-(x^2+y^2+z^2)=0$. For real coordinates, this forces the zero vector. The following nonzero example uses complex coordinates.

$$
\begin{aligned}
z&=i\sqrt{x^2+y^2}\\
 &=\left(\sqrt{x-iy}\right)\left(\sqrt{x+iy}\right)i\\
 &=\underbrace{\left(\sqrt{x-iy}\right)}_{a}\underbrace{\left(\sqrt{x+iy}\right)i}_{c}\\
 \\
 bc&=x+iy\\
 \implies b&=-c\quad\text{using }c\\
 \\
 ad&= x-iy\\
 \implies d&=a\quad\text{using }a
\end{aligned}
$$

Relabeling $a$ and $b$ as $\epsilon^1$ and $\epsilon^2$ gives

$$
\begin{bmatrix}
    \epsilon^1\\ \epsilon^2
\end{bmatrix}\begin{bmatrix}
    -\epsilon^2&\epsilon^1
\end{bmatrix}=\begin{bmatrix}
    z&x-yi\\
    x+yi&-z
\end{bmatrix}
$$

Hence,

$$
\begin{bmatrix}
    \epsilon^1\\ \epsilon^2
\end{bmatrix}=\begin{bmatrix}
    \sqrt{x-iy}\\ -i\sqrt{x+iy}
\end{bmatrix}
$$

Multiplying the column by a nonzero complex scalar $Ae^{i\theta}$ and the row by its reciprocal leaves the product unchanged.

$$
\begin{bmatrix}
    \epsilon^1\\ \epsilon^2
\end{bmatrix}Ae^{i\theta}\frac{1}{Ae^{i\theta}}\begin{bmatrix}
    -\epsilon^2&\epsilon^1
\end{bmatrix}
$$

If $\epsilon^1\ne0$, we can normalize the first component of the column to $1$.

$$
\begin{bmatrix}
    \epsilon^1\\ \epsilon^2
\end{bmatrix}\frac{1}{\epsilon^1}\epsilon^1\begin{bmatrix}
    -\epsilon^2&\epsilon^1
\end{bmatrix}=\begin{bmatrix}
    1\\ \frac{\epsilon^2}{\epsilon^1}
\end{bmatrix}\epsilon^1\begin{bmatrix}
    -\epsilon^2&\epsilon^1
\end{bmatrix}
$$

The ratio $\frac{\epsilon^2}{\epsilon^1}$ describes a point in projective space. Spinors with the same component ratio differ by a scalar. The factorization of $V$ stays the same if we scale the row by the reciprocal. Now consider the norm of $\epsilon=\begin{bmatrix}
    \epsilon^1\\ \epsilon^2
\end{bmatrix}$. Its squared norm is $\|\epsilon\|^2=\epsilon^\dagger\epsilon$, which is preserved under multiplication by a matrix in $SU(2)$.

$$
\begin{aligned}
    \epsilon^\dagger\epsilon&\rightarrow (U\epsilon)^\dagger(U\epsilon)\\
    &=\epsilon^\dagger U^\dagger U \epsilon\\
    &= \epsilon^\dagger \epsilon
\end{aligned}
$$

If $\det V\neq 0$, a single column–row product cannot represent $V$. We can instead write it as a sum of such products.

$$
\begin{aligned}
    \begin{bmatrix}
        z&x-yi\\x+yi&-z
    \end{bmatrix}&=z\begin{bmatrix}
        1&0\\0&0
    \end{bmatrix}+(x+yi)\begin{bmatrix}
        0&0\\1&0
    \end{bmatrix}+(x-yi)\begin{bmatrix}
        0&1\\0&0
    \end{bmatrix}+(-z)\begin{bmatrix}
        0&0\\0&1
    \end{bmatrix}\\
    &=z\underbrace{\begin{bmatrix}
        1\\0
    \end{bmatrix}\begin{bmatrix}
        1&0
    \end{bmatrix}}_{\text{Spinor pair}}+(x+yi)\underbrace{\begin{bmatrix}
        0\\1
    \end{bmatrix}\begin{bmatrix}
        1&0
    \end{bmatrix}}_{\text{Spinor pair}}+(x-yi)\underbrace{\begin{bmatrix}
        1\\0
    \end{bmatrix}\begin{bmatrix}
        0&1
    \end{bmatrix}}_{\text{Spinor pair}}+(-z)\underbrace{\begin{bmatrix}
        0\\1
    \end{bmatrix}\begin{bmatrix}
        0&1
    \end{bmatrix}}_{\text{Spinor pair}}
\end{aligned}
$$

That’s it for today. In a future note, I’ll explore how Clifford algebras help us understand spinors.

Please [email me](mailto:emon.hossain@bracu.ac.bd) if you spot an error.

Some useful links:

- [Pauli matrices and spinors — discussion](https://math.stackexchange.com/a/37583)
- [Spinors and rotations — discussion](https://math.stackexchange.com/a/1725873)
- [Covering spaces and universal coverings](https://www.wikiwand.com/en/articles/Covering_space#Universal_covering)
