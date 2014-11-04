## Proposed

- [ ] **Recursive nested types**

    Enable to define (recursively) nested types' nested types. 

    ```
    - foo (array[array[string]])
    ```

- [ ] `Description` **keyword**

    To allow descriptions between type sections, or to allow a description starting with a list item

    ```
    - foo (object)
        - Description
            - one
            - two
        - Properties
            - one
            - two
        - Description

            Lorem Ipsum
    ```

- [ ] **Referencing across documents**

    Uniquely identify an element (clarify, is it just a Named Type) in an MSON

- [ ] **Namespaces**

## Solved

- [x] **Referencing MSON within an MSON**
- [x] **Multiline Values** ([ref](https://github.com/apiaryio/api-blueprint/issues/75#issuecomment-40285153))