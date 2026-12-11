# Benchmark of LearnerClassifGrf

This vignette establishes a benchmark of `LearnerClassifGrf`, with
default and with tuned hyper-parameters, against a linear classifier and
nearest neighbors, with a featureless baseline as reference, in a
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

- `grf`: `LearnerClassifGrf`, the learner of this package, with default
  hyper-parameters (except `num.trees = 500`, to reduce computation
  time),
- `grf.tuned`: the same learner, with the regularization
  hyper-parameters `honesty`, `min.node.size` and `sample.fraction`
  chosen by an internal 3-fold cross-validation (random search, 10
  evaluations), see the section Regularization of
  [`?mlr_learners_classif.grf`](https://grflearner.netlify.app/reference/mlr_learners_classif.grf.md),
- `featureless`, which always predicts the most frequent class
  (baseline),
- `cv_glmnet`, a linear model with L1 regularization,
- `kknn.tuned`, nearest neighbors, with the number of neighbors chosen
  between 1 and 30 by an internal 3-fold cross-validation.

``` r

grf_learner = lrn("classif.grf", num.trees = 500)

grf_tuned_learner = auto_tuner(
  tuner = tnr("random_search"),
  learner = lrn("classif.grf", num.trees = 500, ci.group.size = 1,
    honesty = to_tune(),
    min.node.size = to_tune(1, 30),
    sample.fraction = to_tune(0.3, 0.9)),
  resampling = rsmp("cv", folds = 3),
  measure = msr("classif.ce"),
  term_evals = 10)
grf_tuned_learner$id = "classif.grf.tuned"

knn_learner = auto_tuner(
  tuner = tnr("grid_search", resolution = 30),
  learner = lrn("classif.kknn", k = to_tune(1, 30)),
  resampling = rsmp("cv", folds = 3),
  measure = msr("classif.ce"))
knn_learner$id = "classif.kknn.tuned"

learner_list = list(
  grf_learner,
  grf_tuned_learner,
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
#>    task_id learner_id iteration percent_error
#>     <char>     <char>     <int>         <num>
#> 1:   sonar        grf         1      35.71429
#> 2:   sonar        grf         2      14.28571
#> 3:   sonar        grf         3      23.80952
#> 4:   sonar        grf         4      31.70732
#> 5:   sonar        grf         5      26.82927
#> 6:   sonar  grf.tuned         1      23.80952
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

| task_id | cv_glmnet  | featureless | grf        | grf.tuned  | kknn.tuned |
|:--------|:-----------|:------------|:-----------|:-----------|:-----------|
| sonar   | 26.5 (9.3) | 46.7 (4.3)  | 26.5 (8.2) | 19.8 (7.5) | 14.0 (7.7) |
| spam    | 8.0 (0.5)  | 39.4 (1.4)  | 7.0 (0.8)  | 5.7 (0.9)  | 8.5 (1.3)  |
| wine    | 2.8 (2.8)  | 67.4 (7.7)  | 3.3 (4.6)  | 3.9 (5.8)  | 3.4 (4.6)  |

Mean (standard deviation) of the test error rate, in percent. {.table}

## Plot

One point for each fold of the cross-validation, one panel for each data
set.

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
| grf         | 26.5 ± 8.2 | 7.0 ± 0.8  | 3.3 ± 4.6  |
| grf.tuned   | 19.8 ± 7.5 | 5.7 ± 0.9  | 3.9 ± 5.8  |
| featureless | 46.7 ± 4.3 | 39.4 ± 1.4 | 67.4 ± 7.7 |
| cv_glmnet   | 26.5 ± 9.3 | 8.0 ± 0.5  | 2.8 ± 2.8  |
| kknn.tuned  | 14.0 ± 7.7 | 8.5 ± 1.3  | 3.4 ± 4.6  |

- Tuning the regularization hyper-parameters of `grf` reduces its error
  rate on `sonar` (from 26.5% to 19.8%) and on `spam` (from 7.0% to
  5.7%, the smallest error rate of all learners). On `wine`, where the
  default values already give a small error rate, both versions are
  similar.
- Compared with the linear classifier `cv_glmnet`, `grf.tuned` is better
  on `sonar` and `spam`, and similar on `wine`.
- Compared with nearest neighbors, `grf.tuned` is better on `spam`,
  similar on `wine`, and worse on `sonar`, where `kknn.tuned` has the
  smallest error rate.
- All learners are much better than the `featureless` baseline.

## Hyperparameters

The hyperparameters of `LearnerClassifGrf` are passed to
[`grf::probability_forest()`](https://rdrr.io/pkg/grf/man/probability_forest.html);
see the sections Hyperparameters and Regularization of
[`?mlr_learners_classif.grf`](https://grflearner.netlify.app/reference/mlr_learners_classif.grf.md)
for details. The ones with the largest influence on overfitting are:

| Hyperparameter | Default | More regularization with | Effect |
|:---|:---|:---|:---|
| `min.node.size` | 5 | larger values | minimum number of observations in a leaf |
| `honesty` | `TRUE` | `TRUE` | separate samples to choose splits and to estimate leaves |
| `sample.fraction` | 0.5 | smaller values | fraction of the data used to grow each tree |
| `mtry` | see doc | smaller values | number of variables tried for each split |

`num.trees` is not a regularization hyperparameter: more trees give more
stable predictions, without more overfitting. In the benchmark above,
`grf.tuned` chooses `honesty`, `min.node.size` and `sample.fraction` by
an internal cross-validation, which reduces the error rate on `sonar`
and `spam`.

### Subtrain and validation error curves

To see how `min.node.size` controls overfitting, `grf` is trained with
several values of `min.node.size`, from 1 to 100, with
`honesty = FALSE`. In each fold of a 5-fold cross-validation, the
learner is trained on the subtrain set (4 folds), and the error rate is
computed on this subtrain set and on the validation set (the remaining
fold), using `predict_sets = c("train", "test")`.

``` r

min_node_size_values = c(1, 2, 3, 5, 7, 10, 15, 20, 30, 50, 70, 100)
curve_learner_list = lapply(min_node_size_values, function(min_node_size) {
  learner = lrn("classif.grf", num.trees = 200, honesty = FALSE,
    min.node.size = min_node_size, predict_sets = c("train", "test"))
  learner$id = paste0("grf.min.node.size.", min_node_size)
  learner
})
curve_design = benchmark_grid(
  tasks = task_list,
  learners = curve_learner_list,
  resamplings = rsmp("cv", folds = 5))
curve_result = benchmark(curve_design)

curve_score_dt = curve_result$score(list(
  msr("classif.ce", predict_sets = "train", id = "subtrain"),
  msr("classif.ce", predict_sets = "test", id = "validation")))
curve_dt = melt(
  curve_score_dt[, .(
    task_id,
    iteration,
    min.node.size = sapply(learner, function(l) l$param_set$values$min.node.size),
    subtrain,
    validation)],
  measure.vars = c("subtrain", "validation"),
  variable.name = "set",
  value.name = "error")
mean_curve_dt = curve_dt[, .(
  percent_error = 100 * mean(error)
), by = .(task_id, set, min.node.size)]
best_dt = mean_curve_dt[
  set == "validation", .SD[which.min(percent_error)], by = task_id]
best_dt
#>    task_id        set min.node.size percent_error
#>     <char>     <fctr>         <int>         <num>
#> 1:   sonar validation             7     19.767712
#> 2:    spam validation             1      5.172733
#> 3:    wine validation            10      2.253968
```

Mean error rate over the 5 folds, for the subtrain and validation sets.
The vertical black line shows the value of `min.node.size` with the
smallest validation error.

``` r

ggplot(mean_curve_dt, aes(x = min.node.size, y = percent_error, color = set)) +
  geom_line() +
  geom_point() +
  geom_vline(data = best_dt, aes(xintercept = min.node.size)) +
  scale_x_log10(breaks = c(1, 2, 5, 10, 20, 50, 100)) +
  facet_grid(task_id ~ ., scales = "free_y") +
  labs(x = "min.node.size (log scale)", y = "percent_error")
```

![](benchmark_files/figure-html/curve-plot-1.png)

- Small values of `min.node.size` give deep trees: the subtrain error is
  close to 0, much smaller than the validation error (overfitting).
- Large values give shallow trees: both errors increase (underfitting).
  With `min.node.size = 100`, the trees can hardly split, and the error
  is close to the `featureless` baseline.
- The smallest validation error is obtained between these two regimes,
  with a small value of `min.node.size` (7 on `sonar`, 1 on `spam`, 10
  on `wine`, with `set.seed(1)`). The validation curve is quite flat for
  values between 1 and 20, so the exact best value depends on the random
  split of the folds.
