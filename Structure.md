```abap
CLASS lcl_test DEFINITION.
  PUBLIC SECTION.
    DATA mv_test TYPE i.
  PROTECTED SECTION.
    DATA: mv_1 TYPE string,
          mv_2 TYPE abap_bool.
ENDCLASS.
```
### Structure
- Class definition
  - Start `CLASS lcl_test DEFINITION`
    - Identifier: `lcl_test`
    - Constructor visibility: public
    - IsLocal: true
  - Content
    - Class public section
      - Content
        - Declaration statement `DATA mv_test TYPE i`
          - Identifier: `mv_test`
          - Type: `i`
    - Class protected section
      - Content
        - Chained statement
          - Type: declaration statement
          - Children
            - Declaration statement `DATA mv_1 TYPE string`
               - Identifier: `mv_1`
               - Type: `string`
            - Declaration statement `DATA mv_2 TYPE abap_bool`
              - Identifier: `mv_2`
              - Type: `abap_bool`
  - End `ENDCLASS`.

### Inheritance
- Source Code Element
  - Statement
    - IF
    - WHILE
    - Assignment / MOVE
    - ...
  - ...
  - OO Definition
    - Class Defintion
    - Interface Definition
  - Class Implementation