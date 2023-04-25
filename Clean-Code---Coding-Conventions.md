# Naming conventions

Thing | Case
----- | ----
Functions | snake_case
Function | snake_case   
Property | snake_case   
Node | PascalCase   
File | camelCase

# Clean Code

## Concepts
- Keep function and variable names readable and descriptive
- Wrap ambiguous conditionals inside nicely named variables
- Prefer calls to named functions over nested logic
- Reduce repetition -> cache values
- Add Blank lines between groups of relevant lines of code
- When commenting code avoid obvious comments

## Concrete rules
- 2 empty lines between functions

## script template
### Header
1. extends
2. class_name
3. export variables
4. other variables
5. signals
### functions
6. _ready/_init function
7. process functions
8. other functions
9. signal connecting functions