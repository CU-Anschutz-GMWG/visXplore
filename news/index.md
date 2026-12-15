# Changelog

## VisXplore (development version)

### Co-radar layout

- The archetype legend is now drawn in the top right by default: a band
  above the radar, right-aligned, so long archetype labels no longer
  squeeze the radar sideways or collide with the axis labels (#5). With
  4 or more archetypes the band uses two columns to keep it short; with
  2-3 it stays a single column. The new `legend_position` argument of
  [`plot.visx_coradar()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/plot.visx_coradar.md)
  picks `"top"` or `"bottom"` bands or a `"right"`/`"left"` legend; on
  whichever side the legend sits, room is left between it and the radar
  so axis labels never run into it
- New `rotate` argument to
  [`plot.visx_coradar()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/plot.visx_coradar.md):
  turns every axis by the same angle (which keeps the correlation-based
  spacing between axes), in degrees, or `"auto"` to pick the rotation
  whose labels stick out least past the sides of the radar. Default `0`
  keeps the stored orientation
- Axis labels now extend outward from the radar (left-aligned on the
  right side, right-aligned on the left), and the plot margins are sized
  to the longest label, so long variable names are no longer clipped at
  the figure edge

## VisXplore 2.4.0

### External correlation specifications

- New `reference` argument to
  [`coradar()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/coradar.md):
  supply an external cohort that defines the radial scale, so a given
  radius means the same thing across datasets and two co-radar plots of
  different samples are directly comparable. When `cor_matrix` is not
  also supplied, the axis layout is estimated from `reference` as well,
  which keeps the axis angles identical across those plots
- For `normalize = "minmax"` only the reference range matters, so a
  two-row data.frame of per-variable minima and maxima is a sufficient
  reference; `normalize = "rank"` uses the full reference distribution
- Data values outside the reference range are held at the axis bounds
  with a warning, matching the existing behavior for individual overlays
- Individual overlays (`plot(individuals = ...)`) are now scaled on the
  reference too, so overlaid people and archetypes share one scale
- `visx_coradar` objects gained `scale_ref` and `has_reference` fields,
  and [`print()`](https://rdrr.io/r/base/print.html) reports when an
  external reference is in use

### Multiply imputed individuals

- New `imputed` argument to
  [`plot.visx_coradar()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/plot.visx_coradar.md):
  pass a list of M completed data.frames — for example
  `mice::complete(imp, "all")` — to draw a person with missing values as
  a shaded envelope across the imputations with a dashed median shape.
  Because an observed value is identical in every imputation, the
  envelope pinches to a point on observed axes and opens into a region
  only where a value was imputed, so a single shape shows both what is
  known and how uncertain the rest is
- `imputed_rows` selects which individuals to draw, and defaults to just
  the rows that differ across the imputations — the people who were
  actually missing a plotted variable. Complete rows carry no
  uncertainty and would plot as bare outlines, so passing a full
  `mice::complete(imp, "all")` draws only the incomplete cases rather
  than every row. If more than 12 rows qualify,
  [`plot()`](https://rdrr.io/r/graphics/plot.default.html) asks for an
  explicit `imputed_rows` instead of overplotting
- `extent` chooses the full range of the draws (default) or a quantile
  interval set by `probs`
- Any list of completed data.frames works, so `mice` is not a
  dependency; passing a `mids` object directly gives an error pointing
  at `mice::complete(obj, "all")`
- Out-of-range imputed draws are clamped with a single warning rather
  than one per imputation

## VisXplore 2.3.0

### Co-radar improvements

- New `rounded` option in
  [`plot.visx_coradar()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/plot.visx_coradar.md):
  archetype shapes, variability bands, and individual overlays are drawn
  as rounded closed curves instead of straight-edged polygons. The
  radius changes monotonically between adjacent axes — equal values
  trace a perfect circular arc and the curve never moves opposite to the
  net direction within a segment — with slopes intentionally
  discontinuous at each axis
- Fixed the variability band not covering the sector between the last
  and first axes; bands are now drawn as true annuli (outer and inner
  boundaries as polygon subgroups with even-odd fill)
- Added a “Rounded shapes” checkbox to the Shiny co-radar tab

### Data

- New bundled `hers` dataset: baseline measurements from the Heart and
  Estrogen/Progestin Replacement Study (2763 women, 29 variables), used
  as the co-radar example in the README and
  [`coradar()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/coradar.md)
  documentation

### Bug fixes

- [`coradar()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/coradar.md)
  no longer errors on constant (zero-variance) numeric columns; they are
  treated as uncorrelated on the layout and reported in a message
- Individual overlays whose values fall outside the training range are
  now clamped to the axis bounds (with a warning) instead of mapping to
  a negative radius that reflected the vertex through the plot origin
- [`coradar()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/coradar.md)
  and the individuals overlay preserve non-syntactic column names
  (e.g. names with spaces), which previously broke the overlay
- [`coradar()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/coradar.md)
  accepts a `cor_matrix` with column names but no row names, and gives a
  clearer error when a plotted variable is missing from it
- [`coradar()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/coradar.md)
  errors early and informatively when more k-means clusters are
  requested than there are distinct observations
- [`print.visx_coradar()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/print.visx_coradar.md)
  now correctly reports the archetype source (column, supplied
  assignment, or k-means) instead of always saying k-means
- Shiny app: integer-typed columns are now offered on the numeric tabs
  (Numeric variables and Co-radar) instead of being silently dropped
- Shiny app: the Numeric variables tab no longer crashes on datasets
  with exactly one or zero numeric columns
- Shiny app: the Co-radar tab validates the requested archetype count
  and seeds k-means with
  [`withr::with_seed()`](https://withr.r-lib.org/reference/with_seed.html)
  so it no longer disturbs the session-global RNG

## VisXplore 2.2.0

### Co-radar plots

- New
  [`coradar()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/coradar.md)
  function creates correlation-based radar plots: axis angles are set by
  the association structure of the data (via a force-directed layout),
  so strongly correlated variables point in similar directions and the
  arbitrary axis ordering of traditional radar plots is resolved
- Returns a `visx_coradar` S3 object with
  [`print()`](https://rdrr.io/r/base/print.html) and
  [`plot()`](https://rdrr.io/r/graphics/plot.default.html) methods
- Archetype support: summarize the whole sample, groups defined by a
  column, or k-means clusters as mean shapes with a shaded variability
  band
- [`plot()`](https://rdrr.io/r/graphics/plot.default.html) options to
  overlay individual observations (`individuals`) and to emphasize
  model-selected axes (`highlight`)
- Normalization options: min-max (default), rank (robust to skew), or
  none
- New
  [`coradar_pos()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/coradar_pos.md)
  exposes the axis-placement algorithm directly; accepts a plain
  correlation matrix or a
  [`pairwise_cor()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/pairwise_cor.md)
  result, enforces a minimum angular separation between axes
- The layout algorithm anneals from equidistant and MDS-derived starting
  positions and refines with coordinate descent; it achieves lower
  layout stress than the original prototype at a fraction of the runtime
- New “Co-radar plot” tab in the Shiny app with variable selection,
  k-means archetypes, minimum axis separation, and variability band
  controls

### Code improvements

- Clearer matrix indexing in
  [`corstars()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/corstars.md),
  removed a redundant data copy in
  [`get_r2()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/get_r2.md),
  moved a constant alpha out of `aes()` in
  [`npc_mixed_cor()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/npc_mixed_cor.md)
- Fixed typos in the Shiny app Note tab

## VisXplore 2.1.0

### Shiny app improvements

- Variable checkboxes now filter the network plot, correlation matrix,
  and statistics tabs reactively
- Significance radio buttons now work correctly (fixed string-to-numeric
  conversion)
- Statistics tab handles both all-numeric (VIF) and mixed-type (GVIF)
  data
- Added variable checkbox panel to the Statistics tab for interactive
  feature selection
- Fixed crash on launch caused by lazy evaluation of the `data` argument
- Clear error message when calling
  [`VisXplore()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/VisXplore.md)
  without data
- Fixed `xtfrm` / “undefined columns selected” errors on the Categorical
  variables tab
- Suppressed `stat_bin()` warning by setting explicit bin count in
  histograms
- Fixed duplicate HTML element IDs between `uiOutput` containers and
  their inputs

### Code recipe tab

- New “Code” tab in the Shiny app accumulates a reproducible R pipeline
  as users apply transformations
- Recipe emits standard
  [`dplyr::mutate()`](https://dplyr.tidyverse.org/reference/mutate.html)
  calls (not package-specific wrappers), so the output is portable
- Includes a “Copy to clipboard” button

### API simplification

- Removed exported transform helpers: `visx_transform()`,
  `visx_ratio()`, `visx_mean_vars()`, `visx_collapse_levels()`
- Users should use
  [`dplyr::mutate()`](https://dplyr.tidyverse.org/reference/mutate.html)
  for preprocessing before passing data to
  [`pairwise_cor()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/pairwise_cor.md)
- The Shiny app’s Code tab generates the equivalent `dplyr` code
  automatically

### plot.visx_cor fix

- [`plot()`](https://rdrr.io/r/graphics/plot.default.html) on a
  `visx_cor` object now displays the plot (previously returned invisibly
  without rendering)

### Testing

- Added `testServer()` tests for Shiny reactive logic (transformations,
  code recipe, variable filtering, significance)
- Added `shinytest2` integration smoke test
- Added `shinytest2` to Suggests

## VisXplore 2.0.0

### Package renamed: VisX → VisXplore

- Package renamed to VisXplore and moved to CU-Anschutz-GMWG GitHub
  organization
- Main function renamed
  [`VisX()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/VisXplore.md)
  →
  [`VisXplore()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/VisXplore.md);
  [`VisX()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/VisXplore.md)
  still works but is deprecated
- Forked from yingljin/VisX with full git history preserved

### S3 class system

- [`pairwise_cor()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/pairwise_cor.md)
  now returns a `visx_cor` S3 object with
  [`print()`](https://rdrr.io/r/base/print.html),
  [`summary()`](https://rdrr.io/r/base/summary.html),
  [`plot()`](https://rdrr.io/r/graphics/plot.default.html), and
  [`as.data.frame()`](https://rdrr.io/r/base/as.data.frame.html) methods
- Users can now do
  `result <- pairwise_cor(df); plot(result); summary(result)` without
  launching Shiny
- [`data_check()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/data_check.md)
  now returns a `visx_check` S3 object with
  [`print()`](https://rdrr.io/r/base/print.html) method

### New exported functions

- [`get_r2()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/get_r2.md):
  R-squared / pseudo-R-squared per variable
- [`data_check()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/data_check.md):
  data validation utility
- `visx_transform()`: apply log/sqrt transformations to columns
- `visx_ratio()`: compute ratio of two columns
- `visx_mean_vars()`: row-wise mean of selected columns
- `visx_collapse_levels()`: collapse factor levels

### Bug fixes

- Fixed guard condition in
  [`pairwise_cor()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/pairwise_cor.md)
  that always evaluated to TRUE
- Fixed redundant computation of symmetric pairs in
  [`pairwise_cor()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/pairwise_cor.md)
- Handle single-numeric-variable case in
  [`pairwise_cor()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/pairwise_cor.md)

### Code improvements

- Replaced deprecated `mutate_all()`/`mutate_at()` with `across()`
- Vectorized edge-building loops in
  [`npc_mixed_cor()`](https://CU-Anschutz-GMWG.github.io/VisXplore/reference/npc_mixed_cor.md)
- Expanded test suite with edge cases and new test files
