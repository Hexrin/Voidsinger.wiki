# Github

## Committing
- Commit often. ***Don't*** wait until the end of the day to commit. Whenever you complete a sub-task, commit it. If you start work on different files, that is usually a sign that you should commit.
- Commit names should always be specific, meaningful, and include a past tense verb. Sentence case only.
  - Good Examples:
    - `Hawk AI aiming accuracy improved`
    - `Collision damage implemented`
    - `Ship duplication bug fixed`
  - Bad Examples:
    - `Better aiming`
    - `ships now go crash`
    - `Fixed`
- If the commit name does not fully explain the changes in a commit, then add a commit description. Descriptions should be complete sentences.
- If your code does not compile prefix your commit with [Does not compile] Ex: `[Does not compile]Started work on cannon module`

## Branching
- Create branches ***only*** when starting work on a new issue. Each issue should have an associated branch with the same name.
- Branch names should always be lower kebab case. Ex: `create-part-modules`
- Avoid merging with any branch other than master.
- Don't merge your branch into master without first creating a [pull request](https://github.com/Hexrin/Voidsinger/wiki/Developer's-Guide#pull-requests).

## Pull Requests
Pull requests are how your project manager is able to tell that your work has been completed and allows them to review your work and ensure it is up to standards.
**Rules**
- Always create a pull request when you want to merge your changes into master.
- Never approve and merge your own pull request.
- When you create a pull request, add it as a linked pull request to the issue you were working on.

***

# File System

## Naming Conventions

### Art Assets
| File Type | Prefix |
|--------|--------|
| Texture | T |
| Material | M |
| Material Instance | MI |
| Niagara Emitter | FXE |
| Niagara System | FXS |
| Niagara Function | FXF |
| Static Mesh | SM |
| Skeletal Mesh | SKM |

### Code Assets
| File Type | Prefix |
|--------|--------|
| Blueprint | BP |
| Widget Blueprint | WBP |
| Blueprint Function Library | BFL |
| Blueprint Macro Library | BML |
| Blueprint Interface | BI |
| Enum | E |
| Structure | F |

### Design Assets
| File Type | Prefix |
|--------|--------|
| Data Asset | DA |
| Part Data Asset | PDA |
| Ship Data Asset | SDA |
| Data Table | DT |
| Curve Table | CT |

### Sound Assets
| File Type | Prefix |
|--------|--------|
| Wave | W |
| Metasound | MS |
| Sound Class | SC |
| Sound Class Mix | SMX |
| Sound Attenuation | SA |

## Hierarchy


***

# Coding Standards

## Functions

[mabel suggestions: mention OutParam]

## Variables

## Objects

### Classes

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
#### Classes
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