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
All assets should follow one of the following naming conventions:

* `[Prefix]_[Feature Name]`
* `[Prefix]_[Feature Name]_[Asset Name]`
* `[Prefix]_[Feature Name]_[Asset Name]_[Asset Number]`

Examples:

* `T_Cannon_Barrel`
* `T_Background_Star_1`
* `PDA_Cannon`
* `BP_EnemySpawner`
* `BB_Hawk`
* `BP_Task_LookAtPlayer`

|--------|--------|
| **Art Assets** |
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
|--------|--------|
| **Code Assets** |
| File Type | Prefix |
|--------|--------|
| Blueprint | BP |
| Widget Blueprint | WBP |
| Blueprint Function Library | BFL |
| Blueprint Macro Library | BML |
| Blueprint Interface | BI |
| Enum | E |
| Structure | F |
|--------|--------|
| Design Assets |
| File Type | Prefix |
|--------|--------|
| Data Asset | DA |
| Part Data Asset | PDA |
| Ship Data Asset | SDA |
| Data Table | DT |
| Curve Table | CT |
|--------|--------|
| **Sound Assets** |
| File Type | Prefix |
|--------|--------|
| Wave | W |
| Metasound | MS |
| Sound Class | SC |
| Sound Class Mix | SMX |
| Sound Attenuation | SA |
|--------|--------|

## Hierarchy

```
|-- Content
    |-- Core
    |-- Developer Tools
    |-- Galaxy Map
    |-- Parts
        |-- [Each Part]
    |-- Ships
    |-- Star Systems
        |-- [Each System Type]
    |-- UI
        |-- [Each UI Element]
    |-- Voidsongs
        |-- Motifs
            |-- Factions
                |-- [Each Motif]
            |-- Nouns
                |-- [Each Motif]
            |-- Verbs
                |-- [Each Motif]
|-- Source
    |-- Voidsinger
        |-- Core
        |-- UI
        |-- Voidgrids
            |-- Ships
            |-- Parts
        |-- Voidsongs
            |-- Motifs
                |-- Factions
                |-- Nouns
                |-- Verbs
        |-- Voidsongs
            |-- Motifs
                |-- Factions
                |-- Nouns
                |-- Verbs
    |-- VoidsingerEditorTools
        |-- Part Editor
```