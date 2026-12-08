# Classification Generalized Random Forest Learner

Probability forest for classification. Calls
[`grf::probability_forest()`](https://rdrr.io/pkg/grf/man/probability_forest.html)
from package [grf](https://CRAN.R-project.org/package=grf) for training
and its [`predict()`](https://rdrr.io/r/stats/predict.html) method for
prediction. This learner follows the conventions of the
[mlr3extralearners](https://github.com/mlr-org/mlr3extralearners)
package.

## Dictionary

This [mlr3::Learner](https://mlr3.mlr-org.com/reference/Learner.html)
can be instantiated via
[`mlr3::lrn()`](https://mlr3.mlr-org.com/reference/mlr_sugar.html):

    lrn("classif.grf")

## Meta Information

- Task type: “classif”

- Predict Types: “response”, “prob”

- Feature Types: “integer”, “numeric”

- Required Packages: [mlr3](https://CRAN.R-project.org/package=mlr3),
  [grf](https://CRAN.R-project.org/package=grf)

## Hyperparameters

All hyperparameters are passed to
[`grf::probability_forest()`](https://rdrr.io/pkg/grf/man/probability_forest.html).
"More regularization" means simpler trees: less overfitting, but
underfitting if too strong.

**Size and randomness of the trees**

- `min.node.size` (default 5): minimum number of observations in a leaf.
  Main regularization hyperparameter: small values give deep trees
  (overfitting), large values shallow trees (underfitting). *Good
  choices:* 1 to 10; up to 50 for noisy labels. Tune on a log scale.

- `sample.fraction` (default 0.5): fraction of the data used to grow
  each tree. Smaller values give more diverse trees (more
  regularization). Must be at most 0.5 if `ci.group.size = 2`. *Good
  choices:* 0.3 to 0.9 with `ci.group.size = 1`; larger values often
  help on small data sets.

- `mtry` (default `min(ceiling(sqrt(p) + 20), p)`, so all `p` features
  if `p` is at most about 25): number of variables tried for each split.
  Smaller values give more random trees (more regularization) and faster
  training. *Good choices:* between `sqrt(p)` and `p`.

- `num.trees` (default 2000): number of trees. Not a regularization
  hyperparameter: more trees give more stable predictions, without more
  overfitting, but take more time. *Good choices:* do not tune; 500 is
  often enough.

**Honesty**

- `honesty` (default `TRUE`): one part of the sample of each tree
  chooses the splits, the other estimates the leaf probabilities. Strong
  regularization, but each part has fewer observations. *Good choices:*
  `TRUE` for large data sets, often `FALSE` for small ones (a few
  hundred observations). Worth tuning.

- `honesty.fraction` (default 0.5): fraction of the sample used to
  choose the splits. *Good choices:* 0.5 to 0.8; larger values for small
  data sets.

- `honesty.prune.leaves` (default `TRUE`): prune the leaves which are
  empty in the estimation part. *Good choices:* `TRUE`; `FALSE` may help
  on small data sets, with more trees.

**Balance of the splits**

- `alpha` (default 0.05, between 0 and 0.25): each child node must
  contain at least a fraction `alpha` of its parent. Larger values give
  more balanced splits (more regularization). *Good choices:* default;
  tune between 0 and 0.25 if needed.

- `imbalance.penalty` (default 0): penalty for splits with a very small
  child. Larger values give more balanced splits. *Good choices:*
  default 0.

**Other hyperparameters**

- `ci.group.size` (default 2): trees per subsample, only used by grf for
  variance estimates, which this learner does not return. *Good
  choices:* 1, which also allows `sample.fraction > 0.5`.

- `num.threads`: number of threads (default: all cores), for training
  and prediction. Only changes the computation time.

- `seed`: seed of grf. If not set, it is drawn from the R random number
  generator, so [`set.seed()`](https://rdrr.io/r/base/Random.html) also
  gives reproducible results.

## Regularization and tuning

The most influential hyperparameters are `min.node.size`, `honesty`,
`sample.fraction` and `mtry`. Their best values depend on the data:
choose them by cross-validation with
[`mlr3tuning::auto_tuner()`](https://mlr3tuning.mlr-org.com/reference/auto_tuner.html)
(see the examples), for example with this search space:

    lrn("classif.grf", ci.group.size = 1,
      honesty = to_tune(),
      min.node.size = to_tune(1, 50, logscale = TRUE),
      sample.fraction = to_tune(0.3, 0.9))

plus `mtry` if there are many features. Keep `num.trees` fixed (100 to
500 trees to save time).

## References

Athey S, Tibshirani J, Wager S (2019). “Generalized random forests.”
*The Annals of Statistics*, **47**(2), 1148–1178.
[doi:10.1214/18-AOS1709](https://doi.org/10.1214/18-AOS1709)

## Author

Jordan Pawa

## Super classes

[`mlr3::Learner`](https://mlr3.mlr-org.com/reference/Learner.html) -\>
[`mlr3::LearnerClassif`](https://mlr3.mlr-org.com/reference/LearnerClassif.html)
-\> `LearnerClassifGrf`

## Methods

### Public methods

- [`LearnerClassifGrf$new()`](#method-LearnerClassifGrf-initialize)

- [`LearnerClassifGrf$clone()`](#method-LearnerClassifGrf-clone)

Inherited methods

- [`mlr3::Learner$base_learner()`](https://mlr3.mlr-org.com/reference/Learner.html#method-base_learner)
- [`mlr3::Learner$configure()`](https://mlr3.mlr-org.com/reference/Learner.html#method-configure)
- [`mlr3::Learner$encapsulate()`](https://mlr3.mlr-org.com/reference/Learner.html#method-encapsulate)
- [`mlr3::Learner$format()`](https://mlr3.mlr-org.com/reference/Learner.html#method-format)
- [`mlr3::Learner$help()`](https://mlr3.mlr-org.com/reference/Learner.html#method-help)
- [`mlr3::Learner$predict()`](https://mlr3.mlr-org.com/reference/Learner.html#method-predict)
- [`mlr3::Learner$predict_newdata()`](https://mlr3.mlr-org.com/reference/Learner.html#method-predict_newdata)
- [`mlr3::Learner$print()`](https://mlr3.mlr-org.com/reference/Learner.html#method-print)
- [`mlr3::Learner$reset()`](https://mlr3.mlr-org.com/reference/Learner.html#method-reset)
- [`mlr3::Learner$selected_features()`](https://mlr3.mlr-org.com/reference/Learner.html#method-selected_features)
- [`mlr3::Learner$train()`](https://mlr3.mlr-org.com/reference/Learner.html#method-train)
- [`mlr3::LearnerClassif$predict_newdata_fast()`](https://mlr3.mlr-org.com/reference/LearnerClassif.html#method-predict_newdata_fast)

------------------------------------------------------------------------

### `LearnerClassifGrf$new()`

Creates a new instance of this
[R6](https://r6.r-lib.org/reference/R6Class.html) class.

#### Usage

    LearnerClassifGrf$new()

------------------------------------------------------------------------

### `LearnerClassifGrf$clone()`

The objects of this class are cloneable with this method.

#### Usage

    LearnerClassifGrf$clone(deep = FALSE)

#### Arguments

- `deep`:

  Whether to make a deep clone.

## Examples

``` r
library(mlr3)
# Define the Learner
learner = lrn("classif.grf", num.trees = 100)
print(learner)
#> 
#> ── <LearnerClassifGrf> (classif.grf): Generalized Random Forest ────────────────
#> • Model: -
#> • Parameters: num.trees=100
#> • Packages: mlr3 and grf
#> • Predict Types: [response] and prob
#> • Feature Types: integer and numeric
#> • Encapsulation: none (fallback: -)
#> • Properties: multiclass and twoclass
#> • Other settings: use_weights = 'error', predict_raw = 'FALSE'

# Define a Task
task = tsk("iris")

# Create train and test set
ids = partition(task)

# Train the learner on the training ids
learner$train(task, row_ids = ids$train)
print(learner$model)
#> GRF forest object of type probability_forest 
#> Number of trees: 100 
#> Number of training samples: 100 
#> Variable importance: 
#>     1     2     3     4 
#> 0.378 0.414 0.145 0.063 

# Make predictions for the test rows
predictions = learner$predict(task, row_ids = ids$test)

# Score the predictions
predictions$score()
#> classif.ce 
#>       0.08 

# Tuning the regularization hyper-parameters with auto_tuner():
# the values are chosen by an internal 3-fold cross-validation on the
# train set, then the learner is compared with the default values.
library(mlr3tuning)
#> Loading required package: paradox
lgr::get_logger("bbotk")$set_threshold("warn")
task = tsk("sonar")
set.seed(1)
ids = partition(task, ratio = 0.7)

learner_default = lrn("classif.grf", num.trees = 100)
learner_tuned = auto_tuner(
  tuner = tnr("random_search"),
  learner = lrn("classif.grf", num.trees = 100, ci.group.size = 1,
    honesty = to_tune(),
    min.node.size = to_tune(1, 30),
    sample.fraction = to_tune(0.3, 0.9)),
  resampling = rsmp("cv", folds = 3),
  measure = msr("classif.ce"),
  term_evals = 10)

learner_default$train(task, row_ids = ids$train)
learner_tuned$train(task, row_ids = ids$train)

# Selected hyper-parameters
learner_tuned$tuning_result[, .(honesty, min.node.size, sample.fraction)]
#>    honesty min.node.size sample.fraction
#>     <lgcl>         <int>           <num>
#> 1:   FALSE             5        0.749893

# Test error rate: default vs tuned hyper-parameters
c(
  default = learner_default$predict(task, ids$test)$score(msr("classif.ce")),
  tuned = learner_tuned$predict(task, ids$test)$score(msr("classif.ce")))
#> default.classif.ce   tuned.classif.ce 
#>          0.2096774          0.1612903 
```
