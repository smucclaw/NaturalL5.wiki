## L4

Pros
- Natural Language
    - Don't need a technical background to write
- UI is familiar and colourful

Cons
- UI is clunky
    - Runs on spreadsheet, lack customisablility.
- Bad error messages
- No type checking
- Difficult to scale
- Vague semantics
    - Every use case requires a rewrite of the language


## Lean

Pros
- Type checking and parsing is given for free
- Fairly good error messages for parsing and type checking
- Toolchain is established
    - Datastructures supported (e.g., datetime, lists, etc)
    - FOL supported
    - SMT solvers integrated

Cons
- Reliant on Lean, difficult to integrate with other components
- No evaluation
- Language frontend is heavily dependent on Lean, difficult to build a more user friendly frontent
- Error messages are difficult to understand by default for non-technical users.
- Lean 4 currently can't be ran on a browser (full client side).

## L5

Pros
- Better Semantics
    - Type checking
    - Instancing
- Control over entire toolchain

Cons
- Insane amount of work `>:(`
- We do not have the knowledge to fully know if the semantics is ammendable to analysis.

