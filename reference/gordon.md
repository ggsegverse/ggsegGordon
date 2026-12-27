# Gordon Resting-State Cortical Parcellation

Brain atlas for the Gordon cortical parcellation with 329 regions based
on resting-state functional connectivity boundaries. Contains 2D polygon
geometry for
[`ggseg::geom_brain()`](https://ggsegverse.github.io/ggseg/reference/ggbrain.html).

## Usage

``` r
gordon()
```

## Value

A
[ggseg.formats::ggseg_atlas](https://ggsegverse.github.io/ggseg.formats/reference/ggseg_atlas.html)
object (cortical).

## References

Gordon EM, Laumann TO, Adeyemo B, Huckins JF, Kelley WM, Petersen SE
(2016). Generation and Evaluation of a Cortical Area Parcellation from
Resting-State Correlations. *Cerebral Cortex*, 26(1):288-303.
[doi:10.1093/cercor/bhu239](https://doi.org/10.1093/cercor/bhu239)

## Examples

``` r
gordon()
#> 
#> ── gordon ggseg atlas ──────────────────────────────────────────────────────────
#> Type: cortical
#> Regions: 332
#> Hemispheres: left, right
#> Views: inferior, lateral, medial, superior
#> Palette: ✔
#> Rendering: ✔ ggseg
#> ✔ ggseg3d (vertices)
#> ────────────────────────────────────────────────────────────────────────────────
#>    hemi  region        label   display
#> 1  left  none 1  lh_L_None_1  L_None_1
#> 2  left  none 2  lh_L_None_2  L_None_2
#> 3  left  none 3  lh_L_None_3  L_None_3
#> 4  left  none 4  lh_L_None_4  L_None_4
#> 5  left  none 5  lh_L_None_5  L_None_5
#> 6  left  none 6  lh_L_None_6  L_None_6
#> 7  left  none 7  lh_L_None_7  L_None_7
#> 8  left  none 8  lh_L_None_8  L_None_8
#> 9  left  none 9  lh_L_None_9  L_None_9
#> 10 left none 10 lh_L_None_10 L_None_10
#> ... with 322 more rows
plot(gordon())
```
