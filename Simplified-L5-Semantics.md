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
variable_definition := 
    "DEFINE" variable_label "IS" type_label
    ["HAS" variable_label "IS" type_attribute_label]...

# Label format
label := @desc: "`" wrapped and escaped 
```

## Data model
