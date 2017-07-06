A list of available commands for the flow-typed cli tool, and their flags. The `--help` flag is available for all commands.

# create-stub

Create a libdef stub for an untyped npm package.

### Examples

```
flow-typed create-stub foo@^1.2.0
flow-typed create-stub foo bar baz
```

### Flags

|Shorthand|Longhand|Description|Type|
|---------|--------|-----------|----|
|-o|-overwrite|Overwrite an existing stub if it is already present in the`flow-typed` directory and has been modified|boolean|

# install

Installs libdefs into the ./flow-typed directory.

### Examples

```
flow-typed install
flow-typed install axios@0.11.x
```

### Flags

||Shorthand|Longhand|Description|Type|
|-|---------|--------|-----------|----|
||-f|--flowVersion|The Flow version that fetched libdefs must be compatible with|string|
||-o|-overwrite|Overwrite an existing stub if it is already present in the`flow-typed` directory and has been modified|boolean|
|||--verbose|Print additional, verbose info while installing libdefs|boolean|
|*|-s|--skip|Do not generate stubs for missing libdefs|boolean|
|*|-p|--packageDir|The relative path of package.json where flow-bin is installed|string|

\* Not yet available on the latest release of `flow-typed`on npm

# run-tests

### Examples

```

```

### Flags

|Shorthand|Longhand|Description|Type|Default|
|---------|--------|-----------|----|-------|
||||||

# search

### Examples

```

```

### Flags

|Shorthand|Longhand|Description|Type|Default|
|---------|--------|-----------|----|-------|
||||||

# update

### Examples

```

```

### Flags

|Shorthand|Longhand|Description|Type|Default|
|---------|--------|-----------|----|-------|
||||||

# update-cache

### Examples

```

```

### Flags

|Shorthand|Longhand|Description|Type|Default|
|---------|--------|-----------|----|-------|
||||||

# validate-defs

### Examples

```

```

### Flags

|Shorthand|Longhand|Description|Type|Default|
|---------|--------|-----------|----|-------|
||||||

# version

### Examples

```

```

### Flags

|Shorthand|Longhand|Description|Type|Default|
|---------|--------|-----------|----|-------|
||||||