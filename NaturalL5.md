# Draft

This page attempts to redefine the L4 language from scratch. This modified language will be referred to as L5.

## Principles

NaturalL4 suffers from several shortcomings. These include but not limited to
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
3. L5 is to be a text-based language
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

```ebnf
@TODO: Spec out section headers

valid_program := () | top_level...

top_level :=
    # Setting the state space
    constitutive_definition
    | type_definition
    | variable_definition
    | regulative_rule
    | horn_constraint
    | simple_scenario_rule

# Relational logic
# - Propositional Logic: &&, ||, -
# - First Order Logic: forall, exists
# - Relational: implies, iff
relational_predicate :=
    @AGENDA

boolean_expression := @TODO

regulative_rule := 
    # Who is affected?
    "PARTY" entity_label 
    [regulative_constraint...]

    # When is it in effect? 
    ["UPON" event_label] 
    deontic_temporal_action

    # What to do if regulation followed
    ["IF_FULFILLED" [rule_label | regulative_rule]] 
    # What to do if regulation violated
    ["IF_NOT_FULFILLED" [rule_label | regulative_rule]]

    @TODO: Support WHERE clause?

regulative_constraint := 
    subject_constraint 
    | attribute_constraint
    | conditional_constraint

subject_constraint := "WHO" relational_predicate 

attribute_constraint := "WHOSE" relational_predicate

conditional_constraint := 
    "WHEN" relational_predicate
    ["UNLESS" relational_predicate]

deontic_temporal_action :=
    # Standard deontic logic
    # MUST x -> Ox
    # MAY x -> Px
    ("MUST" | "MAY") ["NOT"] 
    action_expression @AGENDA
    temporal_constraint

temporal_constraint :=
    # BEFORE    ->  < 
    # AFTER     ->  >
    # AFTER_ON  ->  >=
    # BEFORE_ON ->  >=
    # ON        ->  =
    ("BEFORE" | "AFTER" | "AFTER_ON" | "BEFORE_ON" | "ON") 
    temporal_event @AGENDA

constitutive_definition := 
    constitutive_subject_label
    "MEANS" constitutive_condition

# Declare type
type_definition := 
    "DECLARE" type_label "IS" type_label
    ["HAS" type_attribute_label "IS" type_label]...

# Declare instance of type
variable_definition := 
    "DEFINE" variable_label "IS" type_label
    ["HAS" variable_label "IS" type_attribute_label]...

horn_constraint := 
    # The free variables of the next parts
    ["GIVEN" [horn_term]... ]
    # Conclusion
    "DECIDE" relational_predicate 
    # Conditions
    "IF" boolean_expression 

constitutive_condition := @TODO

# Labels that can be syntactically analysed
entity_label := @TODO
event_label := @TODO
rule_label := @TODO
type_label := @TODO
type_attribute_label := @TODO
variable_label := @TODO
constitutive_subject_label := @TODO

# Tests
simple_scenario_rule := 
    "SCENARIO" rule_name 
    ("GIVEN" relational_predicate)...
    ("EXPECT" relational_predicate)...
```