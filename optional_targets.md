Inside of nixpkgs it is ok to have multiple derivations in 1 package:
there are a few patterns that are preferred over others.

Common approaches:

1. Multiple derivations from one package expression

It's quite normal for a Nix file to define several derivations and expose them via passthru, recurseIntoAttrs, or a package set.

For example:

```
let
  main = stdenv.mkDerivation {
    pname = "foo";
    version = "1.0";
    # ...
  };

  docs = stdenv.mkDerivation {
    pname = "foo-docs";
    version = "1.0";

    nativeBuildInputs = [ texliveFull ];
    # ...
  };
in
{
  inherit main docs;
}
```


Many package sets do something similar when producing libraries, documentation, examples, plugins, etc.

2. Using outputs is often better for documentation

If the documentation is derived from the same build and naturally belongs to the package, a separate output may be preferred:

```
stdenv.mkDerivation {
  pname = "foo";

  outputs = [ "out" "doc" ];

  # install docs into $doc
}
```


This is quite common in nixpkgs because users who don't need docs don't have to realize the doc output.

3. Optional docs requiring huge dependencies

If documentation requires something enormous like texliveFull, maintainers often avoid building it by default, especially if:

it significantly increases evaluation/build time,
it brings in massive closure size,
docs are mostly useful for developers.

In those cases, having a separate foo-docs derivation can be preferable to making every build pull in LaTeX.

4. Check existing package patterns

You can find examples in nixpkgs of:

```
foo
foo.doc
foo.manual
foo-api-docs
packages exposing passthru.tests, passthru.docs, etc.
```

The specific choice usually depends on whether the docs are considered an integral output of the package or an optional extra build artifact.

A rough rule of thumb:

Docs generated during the normal build → use a doc output.
Docs requiring expensive extra tooling like TeXLive, Doxygen, Sphinx, etc. that isn't otherwise needed → a separate derivation is often cleaner.
Developer/reference manuals with substantial build costs → separate package/attribute is very common.

If you're contributing to nixpkgs, I'd also check whether similar packages in that ecosystem (Rust crate, C library, language runtime, etc.) already have an established convention and follow that style.