##Intro
In this section we present some details on this implementation.

Lola's activity has 2 main parts:

1. Recognize where in code a **Lexi** is defined and parse it.

2. Apply the lexies on the source code and transform it accordingly.

## 1. Parsing Lexies
Lexies are built out of Lola keywords and domain tokens. They have a form of a tree, a `@Find` keyword is the source of the tree and is to be followed by domain tokens, `RegExp` keywords, `Generating Expressions` keywords and `Elaborator` keywords. Those keywords in their turn may have children which are tokens, regExps, generating expressions and elaborators.

* A RegExp (**RE**) is a keyword which is used for specifying the pattern. i.e. @Sequence, @Either, @OneOrMore, @Optional, ...

* A Generating Expression (**GE**) is a keyword used for specifying code that will be generated to the ouput. i.e. @ForEach, @If and the @ keyword.

* An Elaborator is a keyword which follows some specific keywords and is important for their activity. i.e. @else, @or, @exceptFor, @separator, ... and @Find elaborators - @replace, @append, @prepend, @example, @assert, @anchor, and more.


An important term 
Keywords can be followed by other keywords and 
The core algorithm for parsing lexies is the _directive_ algorithm, which can be found in [Iddo's thesis](https://github.com/orimarco/Lola/blob/master/thesis.pdf), page 73.

In this implementation every keyword in Lola is represented by a `Builder`, in a different class.
Every `Builder` has to implement the following methods:
1. `boolean accepts(Node b)` - does the builder accept