# optimal2050.r-universe.dev

Registry for the [optimal2050](https://github.com/optimal2050) R-universe.

`packages.json` lists the git repositories that R-universe builds and serves as a CRAN-like repository at <https://optimal2050.r-universe.dev>. Binaries are provided, so installation needs no compiler:

```r
install.packages("geoscales", repos = "https://optimal2050.r-universe.dev")
```

To keep the universe as a permanent source alongside CRAN:

```r
options(repos = c(
  optimal2050 = "https://optimal2050.r-universe.dev",
  CRAN        = "https://cloud.r-project.org"
))
```

Build status is shown at <https://optimal2050.r-universe.dev/builds>.

## Registry format

A flat array. `package` is the package name, `url` the git repository. Optional keys: `branch` (the default branch otherwise) and `subdir` when the package is not at the repository root.

```json
{ "package": "geoscales", "url": "https://github.com/optimal2050/geoscales" }
```

Only the packages listed in `packages.json` are built; a package on CRAN that is missing from the list is not served.

## Notes

- `timeslices` is the predecessor of `timescales` and is kept while anything still depends on it.
