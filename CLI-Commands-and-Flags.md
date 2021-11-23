A list of available commands for the flow-typed cli tool, and their flags. The `--help` flag is available for all commands.

* [create-stub](#create-stub)
* [install](#install)
* [run-tests](#run-tests)
* [search](#search)
* [update](#update)
* [update-cache](#update-cache)
* [validate-defs](#validate-defs)
* [version](#version)

# create-stub

Create a libdef stub for an untyped npm package.

#### Examples

```
flow-typed create-stub foo@^1.2.0
flow-typed create-stub foo bar baz
```

### Flags

|Shorthand|Longhand|Description|Type|
|---------|--------|-----------|----|
|-o|--overwrite|Overwrite an existing stub if it is already present in the`flow-typed` directory and has been modified|boolean|
|-l|--libdefDir|Use a custom directory to install libdefs (instead of the default, `./flow-typed`)|string|
|-r|--rootDir|Directory of .flowconfig relative to node_modules|string|

# install

Installs libdefs into the ./flow-typed directory.

### Examples

```
flow-typed install
flow-typed install webpack // Not specifying version only works when listed in package.json
flow-typed install react-redux@7
flow-typed install axios@0.11.x
flow-typed install --ignoreDeps peer bundle
```

### Flags

|Shorthand|Longhand|Description|Type|
|---------|--------|-----------|----|
|-f|--flowVersion|The Flow version that fetched libdefs must be compatible with|string|
|-o|--overwrite|Overwrite an existing libdef, of the same version, if it is already present in the`flow-typed` directory and has been modified|boolean|
||--verbose|Print additional, verbose info while installing libdefs|boolean|
|-s|--skip|Do not generate stubs for missing libdefs|boolean|
|-p|--packageDir|The relative path of package.json where flow-bin is installed|string|
|-l|--libdefDir|Use a custom directory to install libdefs (instead of the default, `./flow-typed`)|string|
|-i|--ignoreDeps|Dependency categories to ignore when installing definitions. Available options are `dev`, `bundle`, and `peer`.|array|
|-r|--rootDir|Directory of .flowconfig relative to node_modules|string|

### Ignoring dependencies

Sometimes you will come across dependencies that you both don't use in code and aren't defined in `flow-typed`, `@babel/core` is a good example and you don't want it polluting your codebase or causing unnecessarily large diffs during updates. Alternatively you may have some specific libdef version different to what is referenced in package.json and you don't want that swapped out.

The `.ignore` file which you can place in `./flow-typed` can solve this by referencing scopes or packages you'd like to explicitly exclude when `flow-typed` tries to install/update libdefs for you.

```
# in `./flow-typed/.ignore`
# libraries are excluded on an exact match basis
@babel/
@testing-library/react
eslint
eslint-config-airbnb
```

# run-tests

Run definition tests for library definitions in the flow-typed project.

### Examples

```
flow-typed run-tests
flow-typed run-tests axios
flow-typed run-tests axios_v0.16.x
```

### Flags

|Shorthand|Longhand|Description|Type|
|---------|--------|-----------|----|
||--onlyChanged|Only runs tests on changed definitions|boolean||
||--path|Override default path for libdef root (Mainly for testing purposes)|string||


# search

Perform a simple search (by name) of available libdefs.

### Examples

```
flow-typed search axios
```

### Flags

|Shorthand|Longhand|Description|Type|
|---------|--------|-----------|----|
|-f|--flowVersion|The Flow version that fetched libdefs must be compatible with|string|


# update

Download updates for any installed libdefs. Note: This is just an alias of `flow-typed install --overwrite`.

### Examples

```
flow-typed update
flow-typed update underscore
```

### Flags

N/A


# update-cache

Update the flow-typed definitions cache.

### Examples

```
flow-typed update-cache
```

### Flags

|Shorthand|Longhand|Description|Type|
|---------|--------|-----------|----|
|-d|--debug|Enable verbose messages for the update procedure|boolean|


# validate-defs

Validate the structure of the `/definitions` directory.

### Examples

```
flow-typed validate-defs
```

## Flags

N/A


# version

Print the CLI version.

### Examples

```
flow-typed version
```

### Flags

|Shorthand|Longhand|Description|Type|
|---------|--------|-----------|----|
|-g|--showDelegatorVersion|Include info about the globally-installed CLI package if it has delegated to a locally-installed one|boolean|