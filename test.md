The following note makes use of [[Basic notation and terminology|basic logic notation and terminology]].

Naive set theory is an informal system of set theory where we make certain intuitive assumptions about how sets work. As we shall see, some of these assumptions lead to problems.

One could interpret currently accepted the ZFC formulation of set theory as an attempt to preserve as much of naive set theory as possible while steering clear of the pathological bits.

Since a set is nothing more than an unstructured collection of objects, one should expect that any set is defined completely by the elements that make it up. If two sets $A$ and $B$ contain exactly the same elements, then intuitively there should no feature that distinguishes $A$ from $B$, i.e. they should have the exact same structure. Therefore, it is a natural assertion to make that two sets are the same if and only if they have the same elements.^[This turns out to be (\*as far as we know) a non-pathological assumption, and as such it is fully preserved as the axiom of extensionality in ZFC.]

Then, if $S$ is a set such that its elements may be described by some logical formula $\Phi(x)$ (that is, if it is the case that $x\in S\iff \Phi(x)$). Indeed, one may note that any set can be described by a logical formula: given $S$, let $\Phi(x)$ be the formula "$x\in S$".^[Again, this part is fine.]

Another intuitive assumption to make is that, conversely, given any logical formula $\Phi(x)$ depending on $x$, we can talk about the set of all objects $x$ that satisfy $\Phi(x)$. Let us denote this set $\{x:\Phi(x)\}$. It is this assumption, known as unrestricted comprehension, that leads to issues:

Assume unrestricted comprehension. Then we can construct the set $A=\{X:X\notin X\}$ ("the set of all sets that do not contain themselves"). Consider whether $A\in A$. There are two options: either $A\in A$ or $A\notin A$. Suppose $A\in A$. Then, by the definition of $A$, $A$ must satisfy $\Phi(A)$, where $\Phi(X)$ is "$X\notin X$". Thus, $A\in A\implies \notin A$. Now suppose $A\notin A$. Then $\Phi(A)$ is true, and since $A$ is the set of all sets that satisfy $\Phi$, $A$ must be in $A$. Thus, $A\notin A\implies A\in A$. Putting the two directions together, we get $A\in A\iff A\notin A$. This is of course a contradiction. 

The above argument is known as Russell's paradox, and it shows that, if we want a theory of sets that does not contradict itself, which we certainly do, then we must discard unrestricted comprehension.
### Sources
- Jech, T. (2003). Set Theory (The Third Millenium Edition, revised and expanded).
- Weiss, W. (2014). Set theory. https://www.math.toronto.edu/weiss/set_theory.html