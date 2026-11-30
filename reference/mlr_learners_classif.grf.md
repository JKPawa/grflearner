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

## Parameters

All parameters are passed to
[`grf::probability_forest()`](https://rdrr.io/pkg/grf/man/probability_forest.html),
see its documentation for details. `num.threads` is also used for
prediction.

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
```
