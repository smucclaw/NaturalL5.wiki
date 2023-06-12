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



## Data model


## L5 Examples

### Must Sing More

```
$ Must you sing?
PARTY person:Person
WHO qualifies(person)
OBLIGATED `{person} sing`

-- constitutive rules specifies a function that applies to types with
-- a certain interface
qualifies(person) MEANS person.walks AND (drinks(person) OR person.eats)
drinks(person) MEANS person.`consuming an alcoholic beverage` OR person.`consuming an non-alcoholic beverage`
```

```
Person {
  walk: bool
  `consuming an alcoholic beverage`: bool
  `consuming a non-alcoholic beverage`: bool
  eat: bool
}

`{Person} sing`: Action<Person>

qualifies(t:Person) => t.walk && (drink(t) || t.eat)
drink(t:Person) => t.`consuming an alcoholic beverage` || t.`consuming a non-alcoholic beverage`

$ `Must you sing?` :: person:Person 
    WHEN qualifies<Person>(person) 
    OBLIGATED `{person} sing`
```

### Abuses pet contradiction

L5 encoding must detect the contradiction

```
PARTY petowner:Person
WHO abuses[petowner.pet]
WHEN NOT petowner.pet.dead
OBLIGATED `give up`[petowner.pet]

PARTY petowner:Person
WHO NOT petowner.pet.dead
OBLIGATED NOT `give up`[petowner.pet]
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
OBLIGATED `{petowner} report {friend}`
```
Or
```
$ Report abuse
Every friend:Person, petowner:Person
WHERE `{friend} abuses {petowner.pet}`
WHEN petowner.pet.`is dead`
OBLIGATED `{petowner} report {friend}`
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
PARTY friend:Person, petowner:Person
WHEN `{friend} abuses {petowner.pet}`
     AND petowner.pet.`is dead`
PERMITTED `{petowner} report {friend}`
WITHIN `3 DAYS`
IF FULFILLED AND PERFORMED
	* Goes to jail (friend)
	* Pays fine (friend)
IF FULFILLED AND NOT PERFORMED
	* PERMITTED `{petowner} gets sympathy`
IF NOT FULFILLED AND PERFORMED -- Possible
	-- it is unambiguous to remove one of the above conditions
	-- it will mean the same thing with just
	-- (IF NOT FULFILLED)
	* OBLIGATED `{petowner} go to jail`
-- TODO: This should be converted into a warning because
-- this can be written as a 'global' regulative rule
-- IF NOT FULFILLED AND NOT PERFORMED
-- 	* PERMITTED `{they breathe air}`

* Goes to jail
PARTY person:Person
OBLIGATED `{person} go to jail`
WITHIN `1 DAY`

* Pays fine
PARTY person:Person
OBLIGATED `{person} pay fine`
WITHIN `1 DAY`

-- (Note):
--     * OBLIGATED `{petowner} goes to jail`
-- In equivalent to:
--     PARTY petowner:Person
--     OBLIGATED `{petowner} goes to jail`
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
    OBLIGATED `{person} go to jail`

* `Pays fine` :: person:Person
    OBLIGATED `{person} pays fine`

* auto_generated_0 :: petowner:Person
    PERMITTED `{petowner} gets sympathy`

$ `Report abuse` :: friend:Person, petowner:Person
    WHEN `{friend} abuses {petowner.pet}` && petowner.pet.`is dead`
    PERMITTED `{petowner} reports {friend}`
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

### Arithmetic
```
PARTY person:Person
WHERE `demerit points`(person) < 10
MUST `revoke license`

`violate rule 1`(person) MEANS person.`ran red light`

`demerit points`(person) MEANS 100 - 
	`violate rule 1`(person) ? 10 : 0
 
`demerit points`(person) MEANS 100 - 
	IF `violate rule 1`(person)
		THEN 10
		ELSE 0
```

To determine what we need to ask
1. Look the immediate (first namespaced) regulative rule
2. Look at the constraints of said regulative rules, and figure out what attributes of the regulative rules are needed
	1. If the constraints of the regulative rules involve a constitutive rule, then it will recursively expand until we have hit the end

### Legend
```
$ = Regulative Rule
* = Regulative Rule as a consequence
```

### TODO
- Check that templated variables must be doubled quoted
- For all instances of backticks (`), determine whether to use backticks or quotes