---
title: "Functors Gone Wild: A Playful Guide to the Yoneda Lemma"
date: 2024-09-15
lastmod: 2024-09-15
tags: ["Yoneda-Lemma", "Category-Theory"]
author: ["Emon Hossain"]
description: "A guide to the Yoneda lemma, from commutative diagrams and natural transformations to the Yoneda embedding."
summary: "A playful introduction to the Yoneda lemma and the correspondence between morphisms and natural transformations."
cover:
  image: "/blog/Yoneda_Lemma.jpg"
  alt: "Yoneda Lemma"
  relative: false
showToc: true
disableAnchoredHeadings: false
---

Ah, the Yoneda lemma! It’s like the Swiss Army knife of category theory. It can be hard to open at first, but once you figure it out, you’ll never leave home without it. Grab your favorite drink and let’s get started.

Let $\mathcal{C}$ be a locally small category. If $\alpha$ is a natural transformation from $\mathcal{C}(A,-)$ to $\mathcal{C}(B,-)$, then the following diagram commutes for every morphism $j:X\to Y$ in $\mathcal{C}$.

$$
\begin{CD}
\mathcal{C}(A,X) @>{\mathcal{C}(A,j)}>> \mathcal{C}(A,Y) \\
@V{\alpha_X}VV @VV{\alpha_Y}V \\
\mathcal{C}(B,X) @>>{\mathcal{C}(B,j)}> \mathcal{C}(B,Y)
\end{CD}
$$

![Illustration of the Yoneda lemma](/blog/Yoneda_Lemma.jpg)

![Commutative diagram for the Yoneda lemma](/blog/yoneda1.png)

Either route through the diagram gives the same result.

Now, if you really want to see how things act in this setup, let’s introduce an arrow $f: B \to A$. With $f$ in play, you get:

$$
\begin{CD}
g:A\to X @>{j\circ-}>> j\circ g:A\to Y \\
@V{-\circ f}VV @VV{-\circ f}V \\
g\circ f:B\to X @>>{j\circ-}> j\circ g\circ f:B\to Y
\end{CD}
$$

This gives a natural transformation $\mathcal{C}(f,-): \mathcal{C}(A,-) \Rightarrow \mathcal{C}(B,-)$. Its component at $X$ sends each arrow $g:A\to X$ to the composite $g\circ f:B\to X$.

But wait—can we go backward? If we start with a natural transformation $\alpha: \mathcal{C}(A,-) \Rightarrow \mathcal{C}(B,-)$, can we reverse engineer it to find an arrow $f: B \to A$? Spoiler alert: Yes, we can! The magic arrow is $f = \alpha_A(1_A)$.

Voilà! Let’s redraw the commutative diagrams, but now starting with the identity arrow $1_A$:

$$
\begin{CD}
1_A:A\to A @>{j\circ-}>> j:A\to Y \\
@V{\alpha_A}VV @VV{\alpha_Y}V \\
f:B\to A @>>{j\circ-}> j\circ f:B\to Y
\end{CD}
$$

For each object $Y$ and each arrow $j:A\to Y$, the square gives
$$\mathcal{C}(\alpha_A(1_A),-)_Y(j) = j\circ\alpha_A(1_A)=\alpha_Y(j).$$
The components of $\alpha$ and $\mathcal{C}(\alpha_A(1_A),-)$ agree, so $f=\alpha_A(1_A)$ gives the desired transformation.

But what is $\mathcal{C}(\alpha_A(1_A),-)$? Let’s recap:

### The Restricted Yoneda Lemma:

> **Theorem**: For any locally small category $\mathcal{C}$ and objects $A$ and $B$, there is a correspondence between arrows $f: B \to A$ and natural transformations $\mathcal{C}(f,-): \mathcal{C}(A,-) \Rightarrow \mathcal{C}(B,-)$.

You just saw the restricted version of the Yoneda Lemma. But we’re not done yet! Oh no, dear reader, we’ve barely scratched the surface. It’s time to bring out the big guns: **isomorphisms**!

> **Theorem**: For any locally small category $\mathcal{C}$ and objects $A, B$:
>
> $$
> \operatorname{Nat}(\mathcal{C}(A,-),\mathcal{C}(B,-)) \cong \mathcal{C}(B,A)
> $$

So, we have a function $\Psi_{AB}$ that takes an arrow $f: B \to A$ and gives us a natural transformation $\mathcal{C}(f,-)$. And in the reverse direction, we have a function $\tilde{\Psi}_{AB}$ that takes a natural transformation $\alpha$ and gives us an arrow $f = \alpha_A(1_A)$.

But wait, there’s more! This setup is so neat that the two functions, when composed, give us back what we started with. That’s right—$(\tilde{\Psi}_{AB} \circ \Psi_{AB})f = f$ and $(\Psi_{AB} \circ \tilde{\Psi}_{AB})\alpha = \alpha$.

### Yoneda embedding

> **Theorem**: For any locally small category $\mathcal{C}$, there is a contravariant functor $\Psi: \mathcal{C} \to \operatorname{Set}^{\mathcal{C}}$, which:
>
> 1. Sends objects $A$ to $\mathcal{C}(A,-)$,
> 2. Sends arrows $f: B \to A$ to $\mathcal{C}(f,-): \mathcal{C}(A,-) \Rightarrow \mathcal{C}(B,-)$.

What does this mean? Essentially, $\mathcal{C}$ is chilling inside the functor category $\operatorname{Set}^{\mathcal{C}}$, like some sort of mathematical Inception—it's a category, within a category, within a…well, you get the idea.

And if you’re still with me (which I hope you are), let’s take it up one more notch.

### Yoneda lemma (fully generalized)

For any functor $F: \mathcal{C} \to \operatorname{Set}$ and any object $A \in \mathcal{C}$, there is an isomorphism $\operatorname{Nat}(\mathcal{C}(A,-), F) \cong F(A)$, **natural in both $A$ and $F$**.

And there you have it! The Yoneda Lemma in all its glory. So next time someone asks, “What’s the big deal with this Yoneda guy?” you can calmly sip your coffee, adjust your glasses, and say, “Let me show you a commutative diagram...”

Ta-da! 🥳
