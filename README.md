> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

# jwdid.R

Staggered difference-in-differences for trade gravity models. This package estimates Wooldridge's (2023) extended two-way fixed effects model by Poisson pseudo-maximum likelihood, allowing treatment effects to vary across cohorts and periods. Specifications can include the country-pair, exporter-time, and importer-time fixed effects used in structural gravity.

It provides an independent R implementation of the PPML estimator from Stata's [jwdid](https://github.com/friosavila/stpackages/tree/738defceb5413face7051754b259c82798c67e52/jwdid), fitted with [fixest](https://lrberge.github.io/fixest/); its tests compare estimates and standard errors against Stata's.

## Install

```r
install.packages("jwdid", repos = c("https://yutarokimata.r-universe.dev", "https://cloud.r-project.org"))
```

Development version from GitHub:

```r
# install.packages("remotes")
remotes::install_github("YutaroKimata/jwdid.R")
```

## Gravity example

```r
library(jwdid)

fit <- jwdid(
  yvar = trade,
  ivar = exporter^importer,
  tvar = year,
  gvar = first_year,
  fevar = ~ exporter^year + importer^year,
  never = TRUE,
  data = gravity
)
```

`jwdid()` fits the model with one coefficient per cohort-period cell. This example uses the simulated `gravity` panel, with never-treated country pairs as controls and country-pair, exporter-year, and importer-year fixed effects.

## Aggregated effects

```r
att <- estat(fit, "simple")
print(att)

es <- estat(fit, "event")
plot(es)
```

`estat()` averages effects over treated observations—overall, by cohort, period, event time, or cohort-period—on the log scale, using clustered delta-method standard errors. The example reports the overall average treatment effect and plots the event study.

See `?jwdid` and `?estat` for additional options.

## Reference

Wooldridge, J. M. (2023). Simple approaches to nonlinear
difference-in-differences with panel data. *The Econometrics Journal*,
26(3), C31–C66. <https://doi.org/10.1093/ectj/utad016>

[MIT license](LICENSE.md).

---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
