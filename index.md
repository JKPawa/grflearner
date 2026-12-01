# grflearner

[![R-CMD-check](https://github.com/JKPawa/grflearner/actions/workflows/check.yaml/badge.svg)](https://github.com/JKPawa/grflearner/actions/workflows/check.yaml)

`grflearner` defines `LearnerClassifGrf` (`classif.grf`), a
classification learner written for
[mlr3extralearners](https://github.com/mlr-org/mlr3extralearners), which
uses `probability_forest()` from the
[grf](https://cran.r-project.org/package=grf) package.

## Installation

``` r

remotes::install_github("JKPawa/grflearner")
```

## Usage

``` r

task = mlr3::tsk("iris")
learner = grflearner::LearnerClassifGrf$new()
learner$param_set$set_values(num.trees = 500)
learner$predict_type = "prob"
ids = mlr3::partition(task, ratio = 0.7)
learner$train(task, row_ids = ids$train)
pred = learner$predict(task, row_ids = ids$test)
pred$score(mlr3::msr("classif.acc"))
```

## Demo

The vignette
[vignettes/benchmark.Rmd](https://grflearner.netlify.app/vignettes/benchmark.Rmd)
(also on the
[website](https://grflearner.netlify.app/articles/benchmark.html))
establishes a benchmark of `LearnerClassifGrf` against a linear
classifier and nearest neighbors, with a featureless baseline as
reference. The four learners are compared in a
[`mlr3::benchmark()`](https://mlr3.mlr-org.com/reference/benchmark.html)
with 5-fold cross-validation, on three classification data sets from
mlr3 (`sonar`, `spam`, `wine`):

- `grf`: `LearnerClassifGrf`, the learner of this package,
- `featureless`: baseline which always predicts the most frequent class,
- `cv_glmnet`: linear model,
  [`mlr3learners::LearnerClassifCVGlmnet`](https://mlr3learners.mlr-org.com/reference/mlr_learners_classif.cv_glmnet.html),
- `kknn.tuned`: nearest neighbors, with the number of neighbors chosen
  between 1 and 30 by
  [`mlr3tuning::auto_tuner()`](https://mlr3tuning.mlr-org.com/reference/auto_tuner.html).

The demo needs these additional packages:

``` r

install.packages(c("mlr3learners", "mlr3tuning", "glmnet", "kknn",
                   "data.table", "ggplot2"))
```

### Results

Test error rate of each learner, one point per fold of the
cross-validation, one panel per data set:

![Benchmark results](articles/benchmark.png)

Benchmark results

On all three data sets, `grf` has a much smaller error rate than
`featureless`, and an error rate similar to `cv_glmnet`. On `sonar`,
`kknn.tuned` has the smallest error rate.

## Related work

- Course wiki:
  <https://github.com/tdhock/2026-01-aa-grande-echelle/wiki/projets>
- [grf](https://cran.r-project.org/package=grf): package whose
  `probability_forest()` and
  [`predict()`](https://rdrr.io/r/stats/predict.html) functions are used
  for training and prediction. <https://github.com/grf-labs/grf>
