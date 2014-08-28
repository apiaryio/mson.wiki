> **Note:** This document is Work in Progress

---

# MSON 
Markdown Syntax for Object Notation is a plain text syntax for describing and validation of data structures. 

In MSON, data structures are described as compound types. Their elements can be instances of other types.

## Types

- Named Types

    - Built-in

        MSON provides following pre-defined named types:

        - Primitive Types

            - `Boolean` or `Boolean`
            - `String`
            - `Number`

        - Compound Types

            - `Array`
            - `Choice` (One of, Union, Enumeration, Variant)
            - `Object`
    
    - User-defined 

        See _[Named Type Definition]()_.

- Unnamed Types

    To be decided.

    - Compound Types
        
        - Tuple

## Element
Element of a compound type. 

_Element_ → _[Array Element]()_ | _[Property Element]()_ | _[Choice Element]()_ | _[Mixin]()_

_Array Element_ → _[Type Instance]()_

_Property Element_ → _[Property Name]()_ `:` _[Type Instance]()_ _[opt]_

_Choice Element_ → _[Type Instance]()_

### Type Instance
Define an instance of a type. 

A _Type Instance_ definition MUST include _Value_ or _Type Annotation_. A _Type Instances_ of the `Object` or `Choice` base types MUST NOT specify a value.  A _Value_ of an instance of unspecified type MAY imply the type of the instance.

_Type Instance_ → _[Value]()_ _[opt]_ _[Type Annotation]()_ _[opt]_ `-` _[Description]()_ _[opt]_

_[Additional Description]()_ _[opt]_

`- Elements` | `Properties` | `Choices` _[opt]_

`    -` _[Element 1]()_ _[opt]_

`    -` ...

`    -` _[Element N]()_ _[opt]_

_[Validations]()_ _[opt]_ _– to be decided_


### Value
Based on the _Type Instance_ the _Value_ syntax is:

_Value_ → _[Array Values List]()_ | _[Primitive Value]()_

_Array Values List_ → _[Value]()_ | _[Value]()_`,` _[Array Values List]()_

_Primitive Value_ → _[Literal Value]()_

### Type Annotation
Type annotation explicitly specifies the type of an MSON instance.

_Type Annotation_ → `(`_[Type Attributes List]()_ _[opt]_`,` _[Type Specifications List]()_`)`

_Type Attributes List_ → _[Type Attribute]()_ | _[Type Attribute]()_`,` _[Type Attributes List]()_

_Type Specifications List_ →  _[Type Specification]()_ | _[Type Specification]()_`,` _[Type Specifications List]()_

_Type Specification_ → _[Type Name]()_`:` _[Type Specifications List]()_ _[opt]_ 

### Type Attribute

- `required` - instance of this type is required
- `optional` - syntactic sugar for optional instance of this type

### Type Name
Name of a type including built-in named types. Some limitations apply (see [Reserved Characters & Keywords]()).

### Literal Value
Literal value of a type instance. Some limitations apply (see [Reserved Characters & Keywords]()).

### Property Name
Name of an object property type instance. The name itself MAY be a variable and as such instance of a type.

_Property Name_ → [Literal Value]() | _[Type Instance]()_

### Description
The description MAY contain any Markdown-formatted discussion.

### Additional Description
The additional description MAY contain any Markdown-formatted discussion.

If compoud type _Elements_ follow an additional description they MUST be nested further under:

- `Elements` list item for `Array` instance type
- `Choices` list item for `Choice` instance type
- `Properties` list item for `Object` instance type

### Mixin
Mixin is a special type of _Element_ that adds _Elements_ from another compound type to the parent's _Elements_. The source and destination MUST be of the same compound type.

_Mixin_ → `- Include` _[Type Name]()_


## Named Type Definition
Define a new named type based on an existing type.

_Named Type Definition_ → `#` _[Type Name]()_ `(`_[Type Annotation]()_`)`

_[Type Description]()_ _[opt]_

`## Elements` | `Properties` | `Choices` _[opt]_

`-` _[Element 1]()_ _[opt]_

`-` ...

`-` _[Element N]()_ _[opt]_

_[Validations]()_ _[opt]_ _– to be decided_

## Reserved Characters & Keywords
When using following characters or keywords in an _Instance Name_, _Literal Value_ or _Type Name_ the name or literal MUST be enclosed in backticks `` ` ``.

### Characters

`:`, `(`,`)`, `<`, `>`, `{`, `}`, `[`, `]`, `_`, `*`, `-`, `` ` `` 

### Keywords 

`Element`, `Elements`, `Property`, `Properties`, `Choice`, `Choices` `One of`, `Include`

Note keywords are case insensitive.

### Additional Keywords
Following keywords are reserved for future use:

`Trait`, `Traits`, `Parameter`, `Parameters`, `Attribute`, `Attributes`, `Filter`, `Validation`
