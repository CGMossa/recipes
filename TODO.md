# TODO: missing recipes

Candidate system libraries that CRAN packages need but we have no recipe for.
Demand numbers = count of current CRAN packages naming the library in their
`SystemRequirements`, from the
[cran-analysis](https://github.com/CGMossa/cran-analysis/releases) snapshot
(`003_recipe_demand.tsv` / `003_system_requirements.tsv`).

Only genuine C/C++ libraries are listed. Interpreters and tools (pandoc 94,
python 70, rustc 60, jags 57, cmake, tensorflow, julia, quarto, …) are out of
scope, and Apple-provided libraries are deliberately **not** packaged (see
below).

## Transitive deps come first

Adding a recipe means adding recipes for everything it `Depends:` on that we
don't already have. Each candidate below lists its delegates/deps split into
**have** (✓, reuse) and **need** (new recipes required first). Build the
leaves before the library that needs them. Priority is roughly value ÷ effort.

| Priority | Recipe | Demand | New transitive recipes needed first |
|---|---|---|---|
| 1 | **tbb** (oneTBB) | 4 | none — standalone CMake build, leaf |
| 2 | **arpack** (arpack-ng) | 4 | none — BLAS/LAPACK = Apple Accelerate |
| 3 | **imagemagick** (Magick++) | 6 (+`imagemagick++` 3, `libmagick++-dev` 4) | `lcms2`; optional `liblqr` |
| 4 | **armadillo** | 6 (`libarmadillo`) | none required (Accelerate); optional `arpack`, `superlu`. Usually consumed via the RcppArmadillo R package, so lower value |
| 5 | **ffmpeg** | 7 | `libvpx`, `x264`, `x265`, `lame`, `libvorbis`, `theora` (AV1 `dav1d`/`aom` optional) — large effort |

Delegates already available and reusable: `libpng`, `jpeg`, `tiff`, `libwebp`,
`freetype`, `fontconfig`, `openjpeg` (imagemagick); `opus`, `libogg`, `flac`,
`mpg123` (ffmpeg).

### Notes per candidate

- **tbb** / **arpack** — small, no new deps; do these first.
- **imagemagick** — the `magick` package. All image delegates exist except
  colour management (`lcms2`); `liblqr` only needed for liquid-rescale.
- **ffmpeg** — drags in 6+ codec recipes. Only tackle if a high-value package
  actually requires it on the CRAN builder; otherwise defer.
- **armadillo** — verify real demand vs. RcppArmadillo (which vendors the
  headers) before investing.

## Deliberately NOT recipes (Apple-provided)

Per the README policy ("Do not write recipes for libraries or tools provided by
Apple"), these show high demand but ship with macOS / the SDK and must not be
packaged:

- `libcurl` / `curl` (13) — system libcurl
- `libxml2` (5, +`libxml2-dev` 3) — system libxml2
- `blas` / `lapack` / `openblas` (4 each) — Apple Accelerate framework
- `tcl` / `tk`, `tktable`, `bwidget` (4/3/3) — Tcl/Tk via X11 (see `other/tcltk`)

## Method / refresh

Regenerate the demand data with `dev/003_system_requirements.R` and
`dev/004_transitive_system_deps.R` in the cran-analysis repo, then re-rank.
`004_demand_with_closure.tsv` shows, for each demanded library we *do* package,
the full install closure (e.g. gdal → 26 libs).
