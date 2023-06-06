# Draft

This page attempts to redefine the L4 language from scratch. This modified language will be referred to as L5.

## Principles

NaturalL4 suffers from several shortcomings. These include but are not limited to
1. Language bloat
    - New keywords and keyword aliases are constantly added with little documentation
2. Vague semantics
    - The language is intended to be a spreadsheet language, leading to massive difficulties in describing the syntax
    - Lack of denotational semantics. There is no canonical interpretation of each keyword/statement and no glossary on how each term is interpreted in each backend. This is further complicated by the proliferation of aliases, where what seems like aliases might have different meanings in the backend.
    - The lack of a canonical interpretation also leads to backends potentially interpreting the language differently
    - The lack of a type system adds to the vague-ness of the language
3. Implementation bloat
    - The backend is in need of a refactor/rewrite due to the sheer amount of unmaintained code.

This repository attempts to create a basis for a rewrite of L4. Hence
1. L5 is to be minimal. E.g.,
    - Keywords have unique semantics. No aliases
2. L5 is to be explicit.
    - Each keyword/statement has a well-defined meaning and syntax
    - Minimal natural language: Do not import the vagueness of natural language into the semantics
3. L5 is to be a text-based language rather than a spreadsheet based language
    - Allows easier local development of the language by leveraging existing tooling
    - Allows greater usability via existing tooling

# Execution Model

Note: This is a proposed execution model to aid in formulating the type system.

@TODO

L5 can be thought of as a specification of 

1. A state space of symbolic variables (potentially containing an infinite number of symbolic variables)
2. Constraints on the state space (on the symbolic variables)

L5 has the following types (is inductive types a good type system for L5?):


# Simplified NaturalL4 EBNF

This EBNF represents a hypothetical text-based version of NaturalL4 and serves as a comparison for the features NaturalL5 should support.

- [EBNF](https://github.com/JuliaPoo/NaturalL5/wiki/Simplified-NaturalL4-EBNF)