##Intro- Keywords
Lexies are built out of Lola keywords and domain tokens. They have a form of a tree, a `@Find` keyword is the source of the tree and is to be followed by domain tokens, `RegExp` keywords, `Generating Expressions` keywords and `Elaborator` keywords. Those keywords in their turn may have children which are tokens, regExps, generating expressions and elaborators.

* A RegExp (**RE**) is a keyword which is used for specifying the pattern. i.e. @Sequence, @Either, @OneOrMore, @Optional, ...

* A Generating Expression (**GE**) is a keyword used for specifying code that will be generated to the ouput. i.e. @ForEach, @If and the @ keyword.

* An Elaborator is a keyword which follows some specific keywords and is important for their activity. i.e. @else, @or, @exceptFor, @separator, ... and @Find elaborators - @replace, @append, @prepend, @example, @assert, @anchor, and more.

##How Lola works
Lola's activity has 2 main parts:

1. Recognize where in code a **Lexi** is defined and parse it.

2. Apply the lexies on the source code and transform it accordingly.

*Implementation for both parts are in the `Parser` class.
## 1. Parsing Lexies

The core algorithm for parsing lexies is the _directive_ algorithm, which can be found in [Iddo's thesis](https://github.com/orimarco/Lola/blob/master/thesis.pdf), page 73.

In this implementation every keyword in Lola is represented by a `Builder`, in a different class. All builders must reside in the `builders` package.

Every `Builder` has to implement the following methods:
1. `boolean accepts(Node b)` - does the keyword accept some token\keyword?
2. `void adopt(Node b)` - adopt this token (will be called only if the builder accepts the token).
3. `Node done()` - the building process of this keyword is done, returns the built node.
4. `boolean mature()` - did the builder mature into a valid keyword or must it consume more tokens\keywords?

The _directive_ algorithm builds the parsing tree according to these methods.

##2. Applying Lexies
The algorithm is as following, we read the source input code ad tokenize it using the `JFlexer` and the `Tokenizer`, resulting in a stream of tokens. Whenever a Lexi is discovered it is added to a list of discovered lexies.

At every point of parsing we create instances (`regexp`s, which are built recursively of course out of `regexp`s) of the lexies discovered so far and we try to apply them to token stream according to the following methods, which any `regexp` has to implement:
*all tokens, in this point of the parsing are called bunnies.
1. boolean eats(Bunny b) -can the regexp consume the token?
2. void feed(Bunny b) - consume this token.
3. boolean satiated() - is the regexp satisfied already?

Whenever a lexi changes the text we start the whole process again accordingly to the _FixedPoint_ algorithm which can be found in [Iddo's thesis](https://github.com/orimarco/Lola/blob/master/thesis.pdf), page 78. We repeat until we consume all tokens and no changes are done.
