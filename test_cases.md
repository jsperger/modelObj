# Test Cases for the modelObj R Package

This document outlines the test cases for the `modelObj` package, designed to ensure its functionality, robustness, and correctness.

## 1. `buildModelObj` Function Tests

These tests verify that the `buildModelObj` function correctly creates `modelObj` objects for different types of models and arguments.

*   **Test Case 1.1: Formula-based Solver (`lm`)**
    *   **Objective:** Ensure a `modelObjFormula` is created for a standard `lm` model.
    *   **Inputs:**
        *   `model`: `Y ~ X1 + X2`
        *   `solver.method`: `'lm'`
    *   **Expected Outcome:** A `modelObjFormula` object is created with the correct slots.

*   **Test Case 1.2: X/y-based Solver (`glmnet`)**
    *   **Objective:** Ensure a `modelObjXY` is created for a solver that uses `x` and `y` arguments.
    *   **Inputs:**
        *   `model`: `Y ~ X1 + X2`
        *   `solver.method`: `'glmnet'` (assuming it's installed)
    *   **Expected Outcome:** A `modelObjXY` object is created.

*   **Test Case 1.3: Custom Solver and Predictor Arguments**
    *   **Objective:** Verify that custom arguments are correctly passed to the `solver` and `predictor`.
    *   **Inputs:**
        *   `model`: `Y ~ X1`
        *   `solver.method`: `'glm'`
        *   `solver.args`: `list(family = binomial)`
        *   `predict.method`: `'predict.glm'`
        *   `predict.args`: `list(type = 'response')`
    *   **Expected Outcome:** The `modelObj` contains the specified arguments in the `solver` and `predictor` slots.

*   **Test Case 1.4: Error on Missing `solver.method`**
    *   **Objective:** Ensure the function throws an error if `solver.method` is `NULL`.
    *   **Inputs:**
        *   `model`: `Y ~ X1`
        *   `solver.method`: `NULL`
    *   **Expected Outcome:** The function stops with an informative error message.

## 2. `fit` Method Tests

These tests ensure that the `fit` method correctly executes the model fitting process.

*   **Test Case 2.1: Fit a `modelObjFormula`**
    *   **Objective:** Successfully fit a model created with a formula interface.
    *   **Setup:** Create a `modelObj` using `lm`.
    *   **Inputs:** A `data.frame` with `Y`, `X1`, and `X2`.
    *   **Expected Outcome:** The `fit` method returns a `modelObjFit` object containing a fitted `lm` object.

*   **Test Case 2.2: Fit a `modelObjXY`**
    *   **Objective:** Successfully fit a model created with an X/y interface.
    *   **Setup:** Create a `modelObj` using a mock solver that takes `x` and `y`.
    *   **Inputs:** A `data.frame` for `data` and a vector for `response`.
    *   **Expected Outcome:** The `fit` method returns a `modelObjFit` object.

## 3. `predict` Method Tests

These tests verify the functionality of the `predict` method on a `modelObjFit` object.

*   **Test Case 3.1: Prediction with `newdata`**
    *   **Objective:** Obtain predictions on a new dataset.
    *   **Setup:** Fit a model using `lm`.
    *   **Inputs:** A `modelObjFit` object and a `newdata` data frame with the required columns.
    *   **Expected Outcome:** A matrix of predictions is returned with the correct dimensions.

*   **Test Case 3.2: Prediction without `newdata`**
    *   **Objective:** Obtain predictions on the training data.
    *   **Setup:** Fit a model using `lm`.
    *   **Inputs:** A `modelObjFit` object.
    *   **Expected Outcome:** A matrix of predictions corresponding to the training data is returned.

## 4. Edge Case and Error Handling Tests

These tests check the package's robustness in non-standard situations.

*   **Test Case 4.1: Solver Function Not Found**
    *   **Objective:** Ensure an error is thrown if the `solver.method` does not exist.
    *   **Inputs:** `solver.method = 'nonExistentFunction'`
    *   **Expected Outcome:** `buildModelObj` stops with an error.

*   **Test Case 4.2: Fitting Fails**
    *   **Objective:** Ensure the `fit` method handles errors from the underlying solver gracefully.
    *   **Setup:** Use a mock solver that is designed to always fail.
    *   **Inputs:** A `modelObj` with the failing solver.
    *   **Expected Outcome:** The `fit` method stops with an informative error message (e.g., "unable to fit model").