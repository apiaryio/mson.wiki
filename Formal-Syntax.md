> **Note:** This document is Work in Progress

---

# Types
- Named Types
    - `Boolean` or `Boolean`
    - `String`
    - `Number`
    - `Array`
    - `One of`
    - `Object`

- Compoud Types
    - Tuple (to be decided)

## Type Instance
Define an instance of a type.

Based on the **parent** _type_ the _Type Instance_ syntax is:

- Parent of `Object` type:

    _Type Instance_ → `-` _[Property Name]()_ `:` _[Value]()_ _[opt]_ _[Type Annotation]()_ _[opt]_ `-` _[Description]()_ _[opt]_

- Parent of `Array` or `One of` type:

    _Type Instance_ → `-` _[Value]()_ _[opt]_ _[Type Annotation]()_ _[opt]_ `-` _[Description]()_ _[opt]_

Based on the **instance type** the _Value_ syntax is:

- Instance of `Array` or `One of` type:

    _Value_ → [Literal Value]() | [Literal Value]()`,` _[Value]()_

- Instance of any other type:

    _Value_ → [Literal Value]()

### Additional Description
Type instance definition MAY be followed by addition descriptions. Standard rules for [Description]() apply. 

### Nested Type Instances 
Instances of the `Array`, `One of` and `Object` types MAY include one or more nested _[Type Instance]()_. Type instances can be "mixed-in" from another named type as a _[Nested Mixin Instance]()_.

If a nested type instances follows an additional description they MUST be nested further under:

- `Elements` list item for `Array` parent instance type
- `Choices` list item for `One of` parent instance type
- `Properties` list item for `Object` parent instance type

### Instance Validations
To be decided.

## Named Type Definition
Define a new named type based on an existing type.

_Type Definition_ → `#` _[Type Name]()_ `(`_[Base Type Annotation]()_`)`
_Base Type Annotation_ → _[Type Annotation]()_

### Additional Description
Type instance definition MAY be followed by addition descriptions. Standard rules for [Description]() apply. 

### Nested Type Instances 
Instances of the `Array`, `One of` and `Object` types MAY include one or more nested _[Type Instance]()_. Type instances can be "mixed-in" from another named type as a _[Nested Mixin Instance]()_.

If a nested type instances follows an additional description they MUST be nested further under:

- `Elements` header for `Array` parent instance type
- `Choices` header for `One of` parent instance type
- `Properties` header for `Object` parent instance type

### Instance Validations
To be decided.

## Type Name
Name of a type including built-in named types. Some limitations apply (see [Reserved Characters & Keywords]()).

## Literal Value
Literal value of a type instance. Some limitations apply (see [Reserved Characters & Keywords]()).

## Property Name
Name of an object property type instance. The name itself MAY be a variable and as such instance of a type.

_Property Name_ → [Literal Value]() | _[Type Instance]()_

## Description
Description of the type instance or the named type. The description MAY contain any Markdown-formatted discussion. It MUST not include another [Named Type Definition]().

## Type Annotation
Type annotation explicitly specifies the type of an MSON instance.

_Type Annotation_ → `(`_[Type Attributes List]()_ _[opt]_`,` _[Type Specifications List]()_`)`

_Type Specifications List_ →  _[Type Specification]()_ | _[Type Specification]()_`,` _[Type Specifications List]()_

_Type Specification_ → _[Type Name]()_`:` _[Type Specifications List]()_ _[opt]_ 

## Type Attributes List

_Type Attributes List_ → _[Type Attribute]()_ | _[Type Attribute]()_`,` _[Type Attributes List]()_

### Type Attribute

- `required` - denotes an instance of this type is required in parent's type
- `optional` - this is just a syntactic sugar for the default behavior

## Validations
To be decided.

## Nested Mixin Instance
Instances of the `Array`, `One of` and `Object` types MAY include nested type instances from another named type.

_Nested Mixin Instance_ → `- Include` _[Type Name]()_

# Reserved Characters & Keywords
When using following characters or keywords in an _Instance Name_, _Literal Value_ or _Type Name_ the name or literal MUST be enclosed in backticks `` ` ``.

## Characters

`:`, `(`,`)`, `<`, `>`, `{`, `}`, `[`, `]`, `_`, `*`, `-`, `` ` `` 

## Keywords 

`Element`, `Elements`, `Property`, `Properties`, `Choice`, `Choices` `One of`, `Include`

Note keywords are case insensitive.

## Additional Keywords
Following keywords are reserved for future use:

`Trait`, `Traits`, `Parameter`, `Parameters`, `Attribute`, `Attributes`, `Filter`, `Validation`



