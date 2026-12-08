# Classification Generalized Random Forest Learner

Probability forest for classification. Calls
\[grf::probability_forest()\] from package
[grf](https://CRAN.R-project.org/package=grf) for training and its
\`predict()\` method for prediction. This learner follows the
conventions of the
\[mlr3extralearners\](https://github.com/mlr-org/mlr3extralearners)
package.

## Dictionary

This \[mlr3::Learner\] can be instantiated via \[mlr3::lrn()\]: “\`
lrn("classif.grf") “\`

## Meta Information

\* Task type: “classif” \* Predict Types: “response”, “prob” \* Feature
Types: “integer”, “numeric” \* Required Packages:
[mlr3](https://CRAN.R-project.org/package=mlr3),
[grf](https://CRAN.R-project.org/package=grf)

## Parameters

All parameters are passed to \[grf::probability_forest()\], see its
documentation for details. \`num.threads\` is also used for prediction.

## Regularization

A forest overfits when its trees fit the training data too closely.
These hyper-parameters control how much each tree, and so the forest, is
regularized: \* \`min.node.size\` (default 5): target minimum number of
observations in each leaf. Larger values give shallower trees and
smoother probabilities: more regularization. \* \`sample.fraction\`
(default 0.5): fraction of the training data used to grow each tree.
Smaller values give more diverse trees and more regularization. With the
default \`ci.group.size = 2\`, it must be at most 0.5; set
\`ci.group.size = 1\` to tune it above 0.5. \* \`mtry\`: number of
variables tried for each split. Smaller values give more random, less
correlated trees. \* \`honesty\` (default \`TRUE\`),
\`honesty.fraction\` (default 0.5) and \`honesty.prune.leaves\` (default
\`TRUE\`): with honest splitting, one part of the sample of each tree is
used to choose the splits, and the other part to estimate the class
probabilities in the leaves. This reduces overfitting, but each part has
fewer observations, so on small data sets \`honesty = FALSE\` can give a
smaller error. \* \`alpha\` (default 0.05) and \`imbalance.penalty\`
(default 0): control the maximum imbalance of a split, and how much
imbalanced splits are penalized. Larger values give more balanced
splits.

\`num.trees\` is not a regularization parameter: more trees reduce the
variance of the predictions without increasing overfitting, at the cost
of computation time.

The best values depend on the data, so they can be chosen by
cross-validation with \[mlr3tuning::auto_tuner()\], see the examples.

## References

Athey S, Tibshirani J, Wager S (2019). “Generalized random forests.”
\*The Annals of Statistics\*, \*\*47\*\*(2), 1148–1178.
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

Creates a new instance of this \[R6\]\[R6::R6Class\] class.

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
