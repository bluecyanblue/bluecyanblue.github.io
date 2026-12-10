The reader should be familiar with \[\[Basic notation and terminology|basic logic notation and terminology]].



Intuitively, a set is an (unordered, unstructured) collection of objects^\[We will refer to "objects" throughout this note, but in the usual system of formal set theory everything is a set. If we refer to something as an object, that simply means we do not care that it is a set in that context (e.g. we are not interested in what elements belong to it, etc.).]. Formally, it is some abstract thing that we can denote by symbols and make logical statements about. We will not worry too much about the formalism for now, and instead focus on the basic knowledge needed to begin engaging with sets in practice.

\### Set membership

Given an object $x$ and a set $S$, we can ask the question: does $x$ belong to $S$? If so, we write $x\\in S$ (usually read as "$x$ in $S$"). If not (that is, if $\\neg (x\\in S)$), we write $x\\notin S$ (usually read correspondingly as "$x$ not in $S$").

\### Set equality

We take it as an axiom that any set is uniquely identified by the elements which it contains. In other words, two sets $A$ and $B$ are equal if and only if they contain the exact same elements (i.e. they are equal if and only if $x\\in A\\iff x\\in B$).^\[In general, it is always true, even without any assumptions, that if $A=B$, they contain the same elements. However, to get the other direction (that sets with the same elements are equal), an axiomatic assumption must be made stating (or implying as a consequence) that this is the case. For further discussion, see the section on equality in the note on first-order logic and the section on the axiom of extensionality in the note on ZFC.] Observe that under this definition of set equality there may be multiple ways to define the same set (e.g., as we shall see later, $\\{1, 2, 3\\}=\\{3, 2, 1\\}=\\{3, 2, 1, 3\\}$).

\### Quantifying over sets

Given a set $S$, we often want to make statements of the type "all elements $x$ in $S$ satisfy a formula $\\Phi(x)$"\[^formulas]. To do this, we write $\\forall x\\in S.\\Phi(x)$. For example, the statement $\\forall x\\in S.x=x$ means "for all $x$ in $S$, $x$ equals $x$", (this statement is, of course, true for any set $S$).



We also often want to make statements of the type: "there exists an element $x$ of $S$ that satisfies $\\Phi(x)$". In this case, we write $\\exists x\\in S.\\Phi(x)$. For example, the statement $\\exists x\\in S.x=5$ means "there exists $x$ in $S$ such that $x$ equals $5$", (the truth of this statement, of course, depends on $S$).



We say that a statement of the form "$\\forall x\\in S.\\Phi(x)$" or "$\\exists x\\in S.\\Phi(x)$" quantifies over $S$.

\### Defining sets

One way to define a set is to specify one by one the elements that belong to it. We do this by listing the elements inside a pair of squiggly brackets. For example, by $\\{1,2,3\\}$ we mean the set such that $x\\in\\{1,2,3\\}$ if and only if $x=1$, or $x=2$, or $x=3$. To give another example, the set $\\{3,2,1,3\\}$ is the set such that $x\\in \\{3,2,1,3\\}$ if and only if $x=3$, or $x=2$, or $x=1$, or $x=3$. The reader might notice that the $x=3$ case is specified twice here. This is redundant; it is enough to specify each unique case once. Thus, $\\{3,2,1,3\\}$ might as well be written as $\\{3,2,1\\}$ or $\\{2,1,3\\}$. The order in which the elements are listed does not matter. For example, letting $S\_1=\\{1,2,3\\}$, $S\_2=\\{3,2,1\\}$, and $S\_3=\\{2,1,3\\}$, it is clear that $x\\in S\_1\\iff x\\in S\_2$, that $x\\in S\_2\\iff x\\in S\_3$, and that $x\\in S\_1\\iff x\\in S\_3$, implying that $S\_1=S\_2=S\_3$.



A set one sees very often in mathematics is that of the natural numbers, written $\\mathbb{N}$, and defined (informally) as $\\mathbb{N}=\\{1,2,3,4,5\\dots\\}$, i.e. the set of all numbers we use to count.^\[Some people include $0$ in $\\mathbb{N}$ as well. We shall avoid this convention, but the reader should keep it in mind since does crop up in some places.]



Given a set $S$, we can construct a new set by providing an appropriate logical formula $\\Phi(x)$ to specify which elements of $S$ we want to belong to the new set. Given a set $S$, we write $\\{x\\in S:\\Phi(x)\\}$^\[Or sometimes $\\{x\\in S\\ |\\ \\Phi(x)\\}$.] (read "the set of all $x$ in $S$ such that $\\Phi(x)$") to denote the set consisting of all elements $x$ in $S$ that satisfy $\\Phi(x)$\[^unrestricted-comprehension]. Of course, instead of $x$ we may use some other symbol. For instance, $\\{n\\in \\mathbb{N}:\\exists k\\in\\mathbb{N}.\[n=2k]\\}$ denotes the set of all elements $n$ in $\\mathbb{N}$ such that there exists a natural number $k$ such that $n=2k$. It is easy to see that this is the set of all even natural numbers.



To give another example, for any set $S$, we may consider $S\_= =\\{x\\in S:x=x\\}$ and $S\_\\neq=\\{x\\in S:x\\neq x\\}$. Of course, everything is equal to itself, so \*all\* elements $x\\in S$ must satisfy $x=x$, implying $S\_= =S$. On the other hand, $x\\neq x$ is never true, so $S\_\\neq$ cannot have \*any\* element of $S$ inside it. $S\_\\neq$ is thus a set without any elements. Since sets are uniquely defined by their elements, there exists only one such set. We call this set the "empty set" and denote it by the symbol $\\emptyset$ (or occasionally by $\\{\\}$)^\[A peculiar property of $\\emptyset$ is that, \*any\* sentence of the form $\\forall x\\in\\emptyset.\\Phi(x)$, where $\\Phi(x)$ is some logical formula, is true: if the sentence were false, there would have to exist an element $x$ of $\\emptyset$ that violates $\\Phi(x)$. But $\\emptyset$ has no elements, so that cannot be the case, and therefore the sentence is true. When a statement is true due to this kind of technicality, we call it "vacuously true".<br>One may also observe that any sentence of the form $\\exists x\\in\\emptyset.\\Phi(x)$ is false, the reason again being the fact that $\\emptyset$ contains no elements.].



There is another way to construct new sets out of old ones. Given a set $S$, we may transform the elements of $x$ and take the resulting set. That is, we may take a function $f$\[^functions-in-replacement] which takes in elements of $S$ and outputs objects of some kind (we will give a precise definition for the word "function" later; for now, we assume the reader is has some intuitive familiarity with the concept). We write $\\{f(x):x\\in S\\}$ to denote the set of all outputted objects. For example, if $f$  is the function that takes each element $x$ of $S$ to $\\{x\\}$, then we can construct $\\{\\{x\\}:x\\in S\\}$.

\### Subsets, the power set

Given two sets $A$ and $B$, we call $A$ a subset of $B$, written $A\\subseteq B$\[^subset-notation], if for any element $x\\in A$, $x$ also belongs to $B$. For example, $\\{1,3\\}\\subseteq\\{1,2,3\\}$. Generally one may note that any set of the form $\\{x\\in S:\\Phi(x)\\}$ is a subset of $S$. In particular, for any set $S$, $\\emptyset$ and $S$ are subsets of $S$.



If $A$ is not a subset of $B$, we write $A\\nsubseteq B$. For example, $\\{1,4\\}\\nsubseteq\\{1,2,3\\}$.



Observe: if $A\\subseteq B$ and $B\\subseteq A$, then $x\\in A\\iff x\\in B$, so $A=B$. When one wants to show that two sets are equal, a common proof technique is to "show inclusions in both directions," i.e. to show that either set includes the other.



If $A\\subseteq B$ but $A\\neq B$ (equivalently $A\\subseteq B$ but $B\\nsubseteq A$), we say that $A$ is a strict subset of $B$, and we write $A\\subsetneq B$. For example, $\\{1\\}\\subsetneq\\{1,2,3\\}$, but $\\{1,2,3\\}$ is not a strict subset of $\\{1,2,3\\}$. To give another example, if $S$ is any nonempty set, then $\\emptyset\\subsetneq S$.



Given a set $S$, it is useful to be able to talk about the set of all subsets of $S$. This set is called the power set of $S$ and is usually denoted $\\mathcal{P}(S)$. For example $\\mathcal{P}(\\{1,2,3\\})=\\{\\emptyset,\\{1\\},\\{2\\},\\{3\\},\\{1,2\\},\\{1,3\\},\\{2,3\\},\\{1,2,3\\}\\}$. As before, we can construct new sets by picking out elements of $\\mathcal{P}(S)$ satisfying certain properties. For instance, we could consider the set $\\{X\\in\\mathcal{P}(\\{1,2,3\\}):1\\in X\\}=\\{\\{1\\},\\{1,2\\},\\{1,3\\},\\{1,2,3\\}\\}$. Instead of writing $X\\in\\mathcal{P}(S)$, we may also write $X\\subseteq S$ (so e.g. $\\{X\\subseteq \\{1,2,3\\}:1\\in X\\}$).^\[When talking about a set consisting of sets, it is customary to refer to it as a "collection" of sets or a "family" of sets to avoid confusion. Thus, for example, $\\{X\\subseteq\\{1,2,3\\}:1\\in X\\}$ is the family of all subsets of $\\{1,2,3\\}$ that contain $1$.]



