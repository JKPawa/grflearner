# Benchmark of LearnerClassifGrf

This vignette establishes a benchmark of `LearnerClassifGrf` against a
linear classifier and nearest neighbors, with a featureless baseline as
reference, in a
[`mlr3::benchmark()`](https://mlr3.mlr-org.com/reference/benchmark.html)
using 5-fold cross-validation.

## Packages

To run this demo, install the package and the additional packages used
below (not run when the vignette is built):

``` r

remotes::install_github("JKPawa/grflearner")
install.packages(c("mlr3learners", "mlr3tuning", "glmnet", "kknn",
                   "data.table", "ggplot2"))
```

``` r

library(mlr3)
library(mlr3learners)
library(mlr3tuning)
library(grflearner)
library(data.table)
library(ggplot2)

set.seed(1)
```

## Data sets

Three classification tasks from `mlr3`, which have numeric features
only.

``` r

task_list = list(
  tsk("sonar"),
  tsk("spam"),
  tsk("wine"))
```

## Learners

- `LearnerClassifGrf`, the learner of this package,
- `featureless`, which always predicts the most frequent class
  (baseline),
- `cv_glmnet`, a linear model with L1 regularization,
- `kknn.tuned`, nearest neighbors, with the number of neighbors chosen
  between 1 and 30 by an internal 3-fold cross-validation.

``` r

knn_learner = auto_tuner(
  tuner = tnr("grid_search", resolution = 30),
  learner = lrn("classif.kknn", k = to_tune(1, 30)),
  resampling = rsmp("cv", folds = 3),
  measure = msr("classif.ce"))
knn_learner$id = "classif.kknn.tuned"

learner_list = list(
  LearnerClassifGrf$new(),
  lrn("classif.featureless"),
  lrn("classif.cv_glmnet"),
  knn_learner)
```

## Benchmark with 5-fold cross-validation

``` r

design = benchmark_grid(
  tasks = task_list,
  learners = learner_list,
  resamplings = rsmp("cv", folds = 5))
bench_result = benchmark(design)
```

## Prediction error rates

Error rate (percent) of each learner, for each fold of the
cross-validation.

``` r

score_dt = bench_result$score(msr("classif.ce"))
error_dt = score_dt[, .(
  task_id,
  learner_id = sub("^classif[.]", "", learner_id),
  iteration,
  percent_error = 100 * classif.ce)]
head(error_dt)
#>    task_id  learner_id iteration percent_error
#>     <char>      <char>     <int>         <num>
#> 1:   sonar         grf         1      16.66667
#> 2:   sonar         grf         2      23.80952
#> 3:   sonar         grf         3      21.42857
#> 4:   sonar         grf         4      31.70732
#> 5:   sonar         grf         5      31.70732
#> 6:   sonar featureless         1      45.23810
```

Mean and standard deviation of the error rate over the 5 folds, one row
per data set and one column per learner.

``` r

summary_dt = error_dt[, .(
  mean_percent_error = mean(percent_error),
  sd_percent_error = sd(percent_error)
), by = .(task_id, learner_id)]
summary_dt[, result := sprintf(
  "%.1f (%.1f)", mean_percent_error, sd_percent_error)]
wide_dt = dcast(summary_dt, task_id ~ learner_id, value.var = "result")
knitr::kable(wide_dt, caption = "Mean (standard deviation) of the test error rate, in percent.")
```

| task_id | cv_glmnet  | featureless | grf        | kknn.tuned |
|:--------|:-----------|:------------|:-----------|:-----------|
| sonar   | 26.5 (6.1) | 46.7 (7.6)  | 25.1 (6.6) | 14.0 (7.1) |
| spam    | 7.8 (1.2)  | 39.4 (1.0)  | 6.9 (0.5)  | 7.9 (0.8)  |
| wine    | 2.3 (3.7)  | 60.1 (4.7)  | 2.8 (2.0)  | 4.5 (3.8)  |

Mean (standard deviation) of the test error rate, in percent. {.table}

## Plot

One point for each fold of the cross-validation, one panel for each data
set. See results in ‘`vignettes/benchmark.png`’ in the package source.

``` r

ggplot(error_dt, aes(x = percent_error, y = learner_id)) +
  geom_point(shape = 1) +
  facet_grid(task_id ~ .)
```

![](benchmark_files/figure-html/plot-1.png)

## Summary of results

The table below was obtained by running with `set.seed(1)`, so that the
results can be read without running the code. Each cell is the mean test
error (%) ± standard deviation over the 5 folds.

| Learner     | sonar      | spam       | wine       |
|:------------|:-----------|:-----------|:-----------|
| grf         | 25.1 ± 6.6 | 6.9 ± 0.5  | 2.8 ± 2.0  |
| featureless | 46.7 ± 7.6 | 39.4 ± 1.0 | 60.1 ± 4.7 |
| cv_glmnet   | 26.5 ± 6.1 | 7.8 ± 1.2  | 2.3 ± 3.7  |
| kknn.tuned  | 14.0 ± 7.1 | 7.9 ± 0.8  | 4.5 ± 3.8  |

- On all three data sets, `grf` has a much smaller error rate than
  `featureless`, so it learns something non-trivial.
- `grf` has the smallest error rate on `spam`, and is close to
  `cv_glmnet` on `sonar` and `wine`.
- On `sonar`, `kknn.tuned` has the smallest error rate.
