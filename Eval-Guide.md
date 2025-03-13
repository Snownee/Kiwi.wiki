## Usage

`/kalc <expression>` to evaluate an expression on the client.

`/kiwi eval <expression>` to evaluate an expression on the server.(requires OP)

## [Basic References](https://ezylang.github.io/EvalEx/references/references.html)

## Special Operators

### `=` - Assignment Operator

The assignment operator `=` is used to assign a value to a variable. The variable name is case-sensitive and must not be defined before the
assignment.

```
>>> a = 1
1
>>> b = a + 1
2
```

### `??` - Null Coalescing Operator

The null coalescing operator `??` is a binary operator that returns its right-hand operand when its left-hand operand is `null`.

```
>>> 1 ?? null
1
>>> null ?? 2
2
```

## Special Functions

### `string reset()` - Clear all variables

### `bool has(string id)` - Check if a mod exists

### `int[3] ver(string id)` - Get the version of a mod

## Special Constants

### `int[3] MC` - Minecraft version

### `string modloader` - "NeoForge"/"Fabric"/"Forge"

### `bool devEnv` - True if in development environment

### `bool isClient` - True if the mod running on client

Extra constants can be defined in `vars` in `config/kiwi-common.yaml`.