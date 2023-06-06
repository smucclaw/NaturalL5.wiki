## End Product

1. Simplified Language (L5) that can represent a subset of L4 that can encode boolean and arithmetic operations.
    - Language Front-end
		- Parser -> Intermediate Representation (JSON)
	- Sample Back-end
		- Intermediate Representation (JSON) -> Web app
		- Integrate SMT solver
			- Z3-Wasm
    - Setup testing infrastructure for the language
    - Setup infrastructure for the standard lib
 
2. Give a denotational semantics of L5. "Represent everything"
	- General enough to encode "any" law.

# Milestone 1

## Immediate Goals

1. Denotational semantics & syntax of simplified L5
2. 


## Tooling

- Typescript: Parser -> JSON
    

## Use Case

1. Run on browser
2. Get JSON internally
3. POST Request with JSON as body to (Anything computationally heavy, that can't be on the web)