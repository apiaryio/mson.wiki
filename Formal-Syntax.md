> **Note:** This document is Work in Progress


# MSON Language Reference
Markdown Syntax for Object Notation is a plain text syntax for describing and validation of data structures. 

In MSON, data structures are described as compound types. Elements of these compound types can be themselves instances of other types.

## How to Read the Grammar
- An arrow (→) is used to mark grammar productions and can be read as "can consist of".
- Syntactic categories are indicated by _italic_ text
- Literal words and punctuactions are indicated by a `code span`
- Alternative grammar productions are separated by vertical bars (|)
- Optional syntactic categories are marked by _[italic text in square brackets]_
- Grammar production can span several lines, grammar production ends at another grammar production and / or end of paragraph.

## Markdown Syntax
Note this reference is using ATX-style headers (#) and hyphens-style lists (-) exclusively. However you MAY use Setext-style headers and / or asterisk (*) or pluses (+) style list if you prefer.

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

_Element_ → _[Item Element]()_ | _[Property Element]()_ | _[Choice Element]()_ | _[Mixin Element]()_

_Item Element_ → _[Type Instance]()_

_Property Element_ → _[Property Name]()_ `:` _[Type Instance]()_ _[opt]_

_Choice Element_ → _[Type Instance]()_

### Type Instance
Define an instance of a type. 

A _Type Instance_ definition MUST include _Value_ or _Type Annotation_. A _Type Instances_ of the `Object` or `Choice` base type MUST NOT specify a value.  A _Value_ of an instance of unspecified type MAY imply the type of the instance.

_Type Instance_ → _[Value]()_ _[opt]_ _[Type Annotation]()_ _[opt]_ `-` _[Description]()_ _[opt]_

_[Additional Description]()_ _[opt]_

_[Instance Elements]()_ _[opt]_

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

### Instance Elements
Define elements of a compound type instance. If preceded by an _Additional Description_ the _Instance Elements_ MUST start with _Instance Elements Delimiter_. The _Instance Elements Delimiter_ MUST be nested one additional list level under the parent's _Named Type Definition_.

_Instance Elements_ → _[Instance Elements Delimiter]()_ _[opt]_ 

_[Elements List]()_

_Instance Elements Delimiter_ → `- Elements` | `Properties` | `Choices` _[opt]_  

_Elements List_ → 

`-` _[Element]()_

_[Elements List]()_ _[opt]_

### Mixin Element
Mixin Element is a special type of _Element_ that adds _Elements_ from another compound type to the parent's _Elements_. The source and destination MUST be of the same compound type.

_Mixin Element_ → `- Include` _[Type Name]()_

## Named Type Definition
Define a new named type based on an existing type.

_Named Type Definition_ → `#` _[New Type Name]()_ `(`_[Type Annotation]()_`)`

_[Description]()_ _[opt]_

_[Named Type Elements]()_ _[opt]_

_[Validations]()_ _[opt]_ _– to be decided_

_New Type Name_ → _[Type Name]()_

### Named Type Elements
Define elements of a compound type instance. If preceded by an _Description_ the _Named Type Elements_ MUST start with _Named Type Elements Delimiter_. The _Named Type Elements Delimiter_ SHOULD be nested one additional header level under the parent's _Type Instance_. _Elements_ MUST be nested one additional level under the _Named Type Elements Delimiter_ if present otherwise one additional level under the parent's _Type Instance_.

_Instance Elements_ → _[Named Type Elements Delimiter]()_ _[opt]_ 

_[Elements List]()_

_Named Type Elements Delimiter_ → `## Elements` | `Properties` | `Choices` _[opt]_

## Reserved Characters & Keywords
When using following characters or keywords in an _Instance Name_, _Literal Value_ or _Type Name_ the name or literal MUST be enclosed in backticks `` ` ``.

### Characters

`:`, `(`,`)`, `<`, `>`, `{`, `}`, `[`, `]`, `_`, `*`, `-`, `+`, `` ` `` 

### Keywords 

`Element`, `Elements`, `Property`, `Properties`, `Choice`, `Choices` `One of`, `Include`

Note keywords are case insensitive.

### Additional Keywords
Following keywords are reserved for future use:

`Trait`, `Traits`, `Parameter`, `Parameters`, `Attribute`, `Attributes`, `Filter`, `Validation`
