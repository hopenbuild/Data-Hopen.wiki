Example use cases for build systems.  "Type" is my own name for each category.  I would like hopen to be able to cover all of these use cases if that can be done in a coherent way.

| Type | Examples | Notes |
|------|----------|-------|
| Updater | make, ninja, Visual Studio project builder | Run external programs to update some files based on changes to other files |
| Packer | brunch, webpack | Like an updater, but coordinates its own internal functions with (possibly) external programs |
| Generator | cmake, autoconf | Generates control files for an Updater or Packer |
| Looper | {TeX,LaTeX}+BibTeX | Generates output from input, but --- notably --- requires iteration to converge at a fixed point |

Other: generating Travis and Appveyor YML files for different matrices &c.!  Less cargo-culting!