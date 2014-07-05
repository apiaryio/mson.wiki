## Value Data Types
MSON recognize following primitive data types:

- array
- boolean
- number
- null (undefined)
- object
- string

## Property Names

Property names with reserved characters MUST to be back tick - escaped (`` ` ``).

#### Reserved Characters

`:`, `(`,`)`, `<`, `>`, `[`, `]`, `_`, `*`, `-`, `` ` `` 


## Arrays and Example values

```
- tags (array)
    - 1
    - 2
    - 3
    - 4
```

Abbreviated syntax:

```
- tags: 1, 2, 3, 4 (array)
```

## Arrays and Element types

```
- tags (array)
    - (number)
```

**Possible future** abbreviated syntax:

```
- tags (array: number)
```