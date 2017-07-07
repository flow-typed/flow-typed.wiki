## Questions

### How do I use a definition?

The wiki page on [Importing & Using Existing Definitions](https://github.com/flowtype/flow-typed/wiki/Importing-And-Using-Type-Definitions#existing-definitions) details how to use typedefs present in `flow-typed`.

### What if I want to write my own?

[Manual Definitions](https://github.com/flowtype/flow-typed/wiki/Importing-And-Using-Type-Definitions#manualcustom-definitions) has a short guide on writing custom definitions and including them in your project.

### Why do I need to commit the libdefs that `flow-typed` installs for my project?

Libdefs in flow-typed are tagged at both Flow and library version when they are
installed, but libdefs themselves can improve over time. For example, they may
have a bug or there may be an improvement to their accuracy or completeness.

When a libdef is improved or updated in flow-*typed*, there's some chance that
the change could introduce new Flow errors into your project. As good as it is
to find new issues, **we also want to make sure that Flow-errors in your project
are consistent and predictable over time**.

So if/when you wish to upgrade a libdef that you've already checked in to your
project's version control, you can do so explicitly with the
`flow-typed install --overwrite` command.

## Issues

### When I install the `flow-typed` CLI, I get an error that mentions `OpenSSL or Libgcrypt`

You may need to install Libgcrypt. Try setting up
[homebrew](http://brew.sh/index.html) and running `brew install libgcrypt`.

This issue was first reported here:
[#336](https://github.com/flowtype/flow-typed/issues/336)

### When I install the `flow-typed` CLI, I get an error immediately after `[configuring libssh2]`

You may need to install OpenSSL. Try setting up
[homebrew](http://brew.sh/index.html) and running `brew install openssl`.

This issue was first reported here:
[#331](https://github.com/flowtype/flow-typed/issues/331)