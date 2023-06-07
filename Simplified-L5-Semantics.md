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
PARTY Person
WHO qualifies
MUST sing

qualifies MEANS walks AND (drinks OR eats)
drinks MEANS `consuming {`an alcoholic` OR `a non-alcoholic`} beverage`
```

```
Person {
  walk: bool
  `consuming an alcoholic beverage`: bool
  `consuming a non-alcoholic beverage`: bool
  eat: bool
}

sing: Action<Person>

qualifies<T> (t) => t.walk && (drink(t) || t.eat)
drink<T> (t) => t.`consuming an alcoholic beverage` || t.`consuming a non-alcoholic beverage`

$ `Must you sing?` :: p:Person ? qualifies(p) => sing(p)
```

### Abuses pet contradiction

L5 encoding must detect the contradiction

```
PARTY petowner:Person
WHO abuses[petowner.pet]
WHEN NOT petowner.pet.dead
MUST `give up`[petowner.pet]

PARTY petowner:Person
WHO NOT petowner.pet.dead
MUST NOT `give up`[petowner.pet]
```

```
Pet {
    dead: bool
}

Person {
    pet: Maybe<Pet>
}

`give up`[Pet] :: Action<Person>

$ `1: Must give up pet?` :: petowner:Person 
    ? abuses[petowner.pet] && !petowner.pet.dead
    => `give up`[petowner.pet]

$ `2: Must give up pet?` :: petowner:Person
    ? !petowner.pet.dead
    => !`give up`[petowner.pet]
```

### Abuses Pet Two Parties

```
$ Report abuse
Every friend:Person, petowner:Person
WHERE `{friend} abuses {petowner's pet}`
WHEN petowner's pet `is dead`
MUST `{petowner} report {friend}`
```
Or
```
$ Report abuse
Every friend:Person, petowner:Person
WHERE `{friend} abuses {petowner.pet}`
WHEN petowner.pet.`is dead`
MUST `{petowner} report {friend}`
```

```
Pet {
    `is dead`: bool
}

Person {
    pet: Maybe<Pet>
}

`{Person} report {Person}` :: Action<Person, Person>

$`Report abuse` :: friend:Person, petowner:Person
    ? `{friend} abuses {petowner.pet}` && petowner.pet.`is dead`
    => `{petowner} report {friend}`
```

### German Tax Law