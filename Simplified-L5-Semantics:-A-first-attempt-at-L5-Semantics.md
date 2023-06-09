## Features to support

1. First Order Logic (without quantifiers)
2. _Concrete Invocation_ (See Section on usage flow)

## Cheesy Motto

@TODO - pick one
1. L5galese
2. Enpowering Justice with Precise Precision!
3. Parsing Justice, Byte to Byte
4. Where VerbsRule and Ambiguity Drools
5. Formalize the Law, Errors Withdraw

## Usage Flow

1. User writes in syntactic sugar that resembles L4 (but requires more annotating information). Call this _Natural L5_.
    - The code written consists of two components (support separate files?)
        1. Declarative Rules
            - Declarative Rules involve a static declaration of constraints. Some backends should be built upon this. E.g., backends that look for contradictions should rely on the types declared in the Declarative Rules to look for contradictions
        2. Concrete Invocation
            - Concrete Invocation involves declaring explicitly instances of the types and applying the declarative rules upon these declared instances. Some backends should be built upon this. E.g., the current Vue-pdpa form.
2. _Natural L5_ gets compiled into an extremely explicit language _L5_
    - The L5 output can be used as an intermediate representation for development and debugging, and the explicit types automatically declared in L5 can be helpful as debugging info for the user
    - The AST of _L5_ can be transpiled to JSON, which different backends can use.
    - A higher level API over the AST of _L5_ can also be written to simplify backend implementations.

## EBNF

```ebnf
# Declare type
type_definition := 
    "type" type_label "{" 
        (type_attribute_label type_label)...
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

### Deontic Actions

```
$ Report abuse
Every friend:Person, petowner:Person
WHERE `{friend} abuses {petowner.pet}`
WHEN petowner.pet.`is dead`
MAY `{petowner} report {friend}`
IF RULE FULFILLED AND ACTION PERFORMED
	* Goes to jail (friend)
	* Pays fine (friend)
IF RULE FULFILLED AND ACTION NOT PERFORMED
	* `{petowner} gets sympathy`
IF RULE NOT FULFILLED AND ACTION PERFORMED -- Possible
	-- it is unambiguous to remove one of the above conditions
	-- it will mean the same thing with just
	-- (IF RULE NOT FULFILLED) || (IF ACTION NOT PERFORMED)
	* `{petowner} go to jail`
-- IF RULE NOT FULFILLED AND ACTION NOT PERFORMED -- Type error
--	{petowner} go to jail`

* Goes to jail
PARTY person:Person
MUST `{person} go to jail`
WITHIN `1 DAY`

* Pays fine
PARTY person:Person
MUST `{person} pay fine`
WITHIN `1 DAY`

-- (Note):
--     * `{petowner} goes to jail`
-- In equivalent to:
--     PARTY petowner:Person
--     MUST `{petowner} goes to jail`
-- `petowner` gets type checked for this compilation
```

```
Pet {
    `is dead`: bool
}

Person {
    pet: Maybe<Pet>
}

`{Person} report {Person}` :: Action<Person, Person>
`{Person} go to jail` :: Action<Person>
`{Person} pays fine` :: Action<Person>
`{Person} gets sympathy` :: Action<Person>

* `Goes to jail` :: person:Person
    MUST `{person} go to jail`

* `Pays fine` :: person:Person
    MUST `{person} pays fine`

* auto_generated_0 :: petowner:Person
    MUST `{petowner} gets sympathy`

$ `Report abuse` :: friend:Person, petowner:Person
    WHEN `{friend} abuses {petowner.pet}` && petowner.pet.`is dead`
    MAY `{petowner} reports {friend}`
    IF FULFILLED && PERFORMED
        * `Goes to jail`(friend)
        * `Pays fine`(friend)
    IF FULFILLED && !PERFORMED
        * auto_generated_0(petowner)
    IF !FULFILLED
        -- Note that regulative rule gets autogenerated, but
        -- it matches a user defined regulative rule,
        -- so we use that instead of generating a new one.
        * `Goes to jail`(friend)
```

### Impossible conclusion from deontic actions
```
PARTY animal_hater:Person
WHERE `{animal_hater} killed worm`
MUST `{animal_hater} go to jail`
IF RULE FULFILLED AND ACTION NOT TAKEN -- Type error (impossible)
	...
```

### German Tax Law

### Legend
```
$ = Regulative Rule
* = Regulative Rule as a consequence
```