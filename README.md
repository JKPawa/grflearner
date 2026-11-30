# grflearner

[![R-CMD-check](https://github.com/JKPawa/grflearner/actions/workflows/check.yaml/badge.svg)](https://github.com/JKPawa/grflearner/actions/workflows/check.yaml)

`grflearner` defines `LearnerClassifGrf` (`classif.grf`), a classification
learner written for
[mlr3extralearners](https://github.com/mlr-org/mlr3extralearners), which uses
`probability_forest()` from the
[grf](https://cran.r-project.org/package=grf) package.

## Installation

```r
remotes::install_github("JKPawa/grflearner")
```

## Usage

```r
task = mlr3::tsk("iris")
learner = grflearner::LearnerClassifGrf$new()
learner$param_set$set_values(num.trees = 500)
learner$predict_type = "prob"
ids = mlr3::partition(task, ratio = 0.7)
learner$train(task, row_ids = ids$train)
pred = learner$predict(task, row_ids = ids$test)
pred$score(mlr3::msr("classif.acc"))
```

## Related work

* Course wiki: https://github.com/tdhock/2026-01-aa-grande-echelle/wiki/projets
* [grf](https://cran.r-project.org/web/packages/grf/index.html): package whose
  `probability_forest()` and `predict()` functions are used for
  training and prediction.
