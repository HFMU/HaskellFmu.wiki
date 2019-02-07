# Create Cabal Package
https://begriffs.com/posts/2014-10-25-creating-package-hackage.html

# Use local-created Cabal package
Currently it is possible with a cabal.project file in the project depending on HaskellFmu:
```
packages: ./
          /Users/casperthule/source/haskell/HFMU/HaskellFmu

```
It should work with cabal new-install --lib HaskellFmu, but so far no luck.
https://www.haskell.org/cabal/users-guide/nix-local-build.html#local-versus-external-packages