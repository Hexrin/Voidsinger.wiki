# Coding Standards

## Functions

[mabel suggestions: mention OutParam]

## Variables

## Objects

### Classes

A class name comment should appear before and after the class definition (in the .h) and before and after the definitions of the class's functions (in the .cpp). 

```
/* \/ ============ \/ *\
|  \/ [Class Name] \/  |
\* \/ ============ \/ */

[Code]

/* /\ ============ /\ *\
|  /\ [Class Name] /\  |
\* /\ ============ /\ */

```

A class comment should appear before the class definition.

```
/*
 * [Class description - Should explain what this class is used for/does]
 */
```

Category comments should appear before and after functions and variables that belong in that category. Use categories to organize functions and variables that work together to complete a certain task. An example could be Voidsong input management. If in the .h, a new access specifier should always be placed after a new category starts.

```
/* ------------------- *\     
\* \/ Category Name \/ */  

[Access Specifier (if in .h)]:
[Code]                 

/* /\ Category Name /\ *\     
\* ------------------- */
```

#### Blueprint

#### C++

### Structures

#### Blueprint

#### C++

### Enumes

#### Blueprint

#### C++

## Commenting

### Blueprints
### C++

#### Functions
A function comment should appear before the declaration and the definition of a function. Use Javadoc formatting for all function comments. Add another @param for each parameter. Add @return if a value is returned.

```
/*
 * [Function description - Say what the function does, not when this function is called]
 *
 * @param [Parameter Name] - [Parameter description - Describe what this parameter is used for]
 * @param [Parameter 2 Name] - [Parameter 2 description]
 *
 * @return - [Return description - Describe what is returned]
 */
```

#### Variables
Variable comments should appear where the variable is defined. Local variables should also have comments. 

```
// [Variable description - Should describe what the variable stores, not what it does (in general)]
```

#### Structs
A struct comment should appear before the struct definition.
```
/*
 * [Struct description - should describe what information is stored in it and any special functionality it has]
 */
```

#### Enums
An enum comment should appear before the enum definition.

## Best Practices

### Encapulation

### Hard Coding

### Blueprint or C++