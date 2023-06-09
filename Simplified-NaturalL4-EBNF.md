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

    # What to do if regulation followed @AGENDA: ambiguity
    ["IF_FULFILLED" (rule_label | regulative_rule)] 
    # What to do if regulation violated @AGENDA: ambiguity
    ["IF_NOT_FULFILLED" (rule_label | regulative_rule)]

    @TODO: Support WHERE clause?

regulative_constraint := 
    subject_constraint 
    | attribute_constraint
    | conditional_constraint

subject_constraint := "WHO" bool_struct

attribute_constraint := "WHOSE" bool_struct

conditional_constraint := 
    "IF" relational_predicate
    ["UNLESS" relational_predicate]

deontic_temporal_action :=
    # Dyadic deontic logic
    # MUST x -> Ox
    # MAY x -> Px
    ("MUST" | "MAY") ["NOT"] 
    action_expression @AGENDA
    [temporal_constraint]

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

# Examples

@TODO