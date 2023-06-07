## Features to support

1. First Order Logic (without quantifiers)

## EBNF

```ebnf
# Declare type
type_definition := 
    "type" type_label "{" 
        (type_attribute_label " " type_label)...
    "}"

# Declare instance of type
type_declaration := 
    type_label "(" variable_definition_args ")"

type_declaration_args := ( expr ) | "," type_declaration_args

# Variable declaration
variable_declaration :=
    variable_label "=" (
        type_declaration
        | @TODO
    )

# Concrete instance of a type
expr := variable_label | literal_types | @TODO

# Label format
label := @desc: "`" wrapped and escaped 
```

## Data model


## L5 Examples

### User Facing Plain Text - Must Party Like An Animal Example
```
PARTY Person
WHO   qualifies
MUST  `Party Like An Animal`

qualifies MEANS walks AND (eats OR drinks)
```

```
Person {
    walk: bool
    drink: bool
    eat: bool
}

`Party Like An Animal`: Action<Person>

qualifies<T> (t) {
    t.walk && (t.drink || t.eat)
} 

Person ? qualifies(this)
    => `Party Like An Animal`<Person>(p)
```

### German Tax Law

```
consuming: Action<Person, Beverage>

Beverage {
  is_alcoholic: bool
}

qualifies<T> (t) {
    t.walk && (drink(t) || t.eat)
} 

drink<T> (t) {
  consuming(t, Beverage(true)) || consuming(t, Beverage(false))
}

Person ? qualifies => sing
```