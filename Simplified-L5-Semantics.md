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

EVERY Person
WHO abuses => this.pet @TODO
WHEN NOT this.pet.dead @TODO
MUST `give up pet`
```

```
Person {
  walk: bool
  `consuming an alcoholic beverage`: bool
  `consuming a non-alcoholic beverage`: bool
  eat: bool
}

sing: Action<Person>

qualifies<T> (t) {
    t.walk && (drink(t) || t.eat)
}

drink<T> (t) {
  t.`consuming an alcoholic beverage` || t.`consuming a non-alcoholic beverage`
}

$ `Must you sing?` :: Person ? qualifies => sing(this)
```

### Abuses pet contradiction

L5 encoding must detect the contradiction

```
EVERY Person
WHO abuses[this.pet]
WHEN NOT this.pet.dead
MUST `give up`[this.pet]

EVERY Person
WHO NOT this.pet.dead
MUST NOT `give up`[this.pet]
```

```
Pet {
    dead: bool
}

Person {
    pet: Maybe<Pet>
}

`give up`[Pet] :: Action<Person>

$ `1: Must give up pet?` :: Person 
    ? `abuses`[this.pet] && !this.pet.dead
    => `give up`[this.pet]

$ `2: Must give up pet?` :: Person
    ? !this.pet.dead
    => !`give up`[this.pet]
```

### German Tax Law