# Create Cabal Package
https://begriffs.com/posts/2014-10-25-creating-package-hackage.html

# Create and Install local Cabal Package
To create and Install a local cabal package containing only a library the following command should be executed:
```
cabal new-install --lib HaskellFmu -j1 -v3
```
`j1` is there for debug information.
`v3` is there for additinoal debug information.

# Use local-created Cabal package
## Cabal project file
It is possible to create a `cabal.project` file in the project depending on HaskellFmu.
It should contain a path to the package project, i.e.:
```
packages: ./
          /Users/casperthule/source/haskell/HFMU/HaskellFmu

```

## Local install
If the package has been locally installed, as described above, it can just be added to build-depends as usual.
It should work with cabal new-install --lib HaskellFmu, but so far no luck.
https://www.haskell.org/cabal/users-guide/nix-local-build.html#local-versus-external-packages