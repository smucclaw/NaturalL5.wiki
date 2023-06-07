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

### Must Sing More

```
$ Must you sing?
EVERY Person
WHO qualifies
MUST sing

qualifies MEANS walks AND (drinks OR eats)
drinks MEANS `consuming {`an alcoholic` OR `a non-alcoholic`} beverage`
```

```
Pet {
  `is dead`: bool
}

Person {
  walk: bool
  `consuming an alcoholic beverage`: bool
  `consuming a non-alcoholic beverage`: bool
  eat: bool
  pet: Maybe<Pet>
}

sing: Action<Person>
`give up pet`: Action<Person>

qualifies<T> (t) {
    t.walk && (drink(t) || t.eat)
} 

drink<T> (t) {
  t.`consuming an alcoholic beverage` || t.`consuming a non-alcoholic beverage`
}

$ `Must you sing?` :: Person ? qualifies => sing(this)

$ `Must give up pet?` :: Person ? (??) => `give up pet`(this)
```


### German Tax Law