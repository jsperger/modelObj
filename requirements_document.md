# R Package Requirements and Technical Specification: modelObj

## 1. Introduction

This document provides a comprehensive technical specification and requirements analysis for the R package `modelObj`. The purpose of this document is to serve as a "living specification" that deconstructs the package into its core algorithmic components, data structures, and infers its intended scientific purpose. This analysis is intended to inform a major update of the package, ensuring that its mathematical integrity and core functionality are preserved or intentionally improved.

## 2. Package Structure and Dependencies

### 2.1. High-Level Organization

The `modelObj` package follows the standard structure for an R package:

*   **`R/`**: Contains the core R source code, defining the classes, methods, and functions of the package.
*   **`man/`**: Contains the documentation files in `.Rd` format, which are used to generate the user-facing help pages.
*   **`DESCRIPTION`**: Provides metadata about the package, including its name, version, author, and dependencies.
*   **`NAMESPACE`**: Manages the package's imports and exports, defining which functions are available to the user and which are internal.

### 2.2. External Dependencies

The package has the following dependencies:

*   **Depends:**
    *   `methods`: This is a base R package that provides the foundation for S4 classes and methods, which are used extensively throughout `modelObj`.
*   **Suggests:**
    *   `stats`: Used for common statistical models like `lm` and `glm`.
    *   `graphics`: Used for plotting and visualization.
    *   `knitr`, `rmarkdown`: Used for creating vignettes and documentation.

## 3. R/ Source Code Overview

The `R/` directory contains the following files, each with a specific role in the package's architecture:

*   **`buildModelObj.R`**: Implements the primary user-facing function, `buildModelObj()`, which acts as a factory for creating `modelObj` instances.
*   **`methodObj.R`**: Defines the base `methodObj` class, which serves as a container for a method (either a function or its name as a character string) and its corresponding arguments.
*   **`methodObjPredict.R`**: Defines the `methodObjPredict` class, which extends `methodObj` and is specifically for prediction methods.
*   **`methodObjSolver.R`**: Defines the `methodObjSolver` class, which extends `methodObj` and is specifically for model-fitting (solving) methods.
*   **`methodObjSolverFormula.R`**: Defines the `methodObjSolverFormula` class, which extends `methodObjSolver` for models specified using a formula interface.
*   **`methodObjSolverXY.R`**: Defines the `methodObjSolverXY` class, which extends `methodObjSolver` for models specified using a design matrix (X) and response vector (y).
*   **`modelObj.R`**: Defines the core `modelObj` S4 class, which encapsulates the model formula, solver, and predictor methods.
*   **`modelObjFit.R`**: Implements the `fit()` generic method for `modelObj` objects, which executes the model fitting process.
*   **`modelObjFormula.R`**: Defines the `modelObjFormula` class, which extends `modelObj` for formula-based models.
*   **`modelObjXY.R`**: Defines the `modelObjXY` class, which extends `modelObj` for X/y-based models.
*   **`warnMsg.R`**: Contains utility functions for issuing warnings.

## 4. Data Structures and S4 Classes

The `modelObj` package is built upon a hierarchy of S4 classes that encapsulate the different components of a statistical model. These classes provide a structured way to define and manage the model, solver, and predictor methods.

### 4.1. `methodObj` and its Subclasses

The `methodObj` class is the base class for representing a method (e.g., a solver or predictor) and its arguments.

*   **`methodObj`**:
    *   **Slots:**
        *   `method`: A character string or a function object representing the method to be called.
        *   `methodArgs`: A list of arguments to be passed to the method.
    *   **Purpose:** To encapsulate a function and its arguments into a single object.

*   **`methodObjSolver`**:
    *   **Inherits from:** `methodObj`
    *   **Purpose:** A specialized version of `methodObj` for model-fitting (solver) methods.

*   **`methodObjPredict`**:
    *   **Inherits from:** `methodObj`
    *   **Purpose:** A specialized version of `methodObj` for prediction methods.

### 4.2. `modelObj` and its Subclasses

The `modelObj` class is the central data structure of the package, representing a complete statistical model.

*   **`modelObj`**:
    *   **Slots:**
        *   `model`: A `formula` object defining the model structure.
        *   `solver`: A `methodObjSolver` object for fitting the model.
        *   `predictor`: A `methodObjPredict` object for making predictions.
    *   **Purpose:** To provide a unified interface for fitting and predicting from a statistical model, regardless of the underlying implementation.

*   **`modelObjFormula`**:
    *   **Inherits from:** `modelObj`
    *   **Purpose:** A specialized `modelObj` for models that are specified using a `formula` and `data` frame.

*   **`modelObjXY`**:
    *   **Inherits from:** `modelObj`
    *   **Purpose:** A specialized `modelObj` for models that are specified using a design matrix (`X`) and a response vector (`y`).

### 4.3. The `buildModelObj` Factory Function

The `buildModelObj` function is the primary user-facing entry point for creating `modelObj` objects. It inspects the `solver.method` and its arguments to determine whether to create a `modelObjFormula` or a `modelObjXY` object. This function simplifies the process of creating a `modelObj`, abstracting away the details of the underlying class structure.

## 5. Core Algorithms and Mathematical Foundations

The core functionality of the `modelObj` package revolves around the `fit` and `predict` methods, which provide a generic interface for model fitting and prediction. The package is designed to be a flexible framework that can accommodate any regression model that follows standard R conventions.

### 5.1. The `fit` Method

The `fit` method is responsible for executing the model fitting process. It is a generic function that dispatches to the appropriate method based on the class of the `modelObj`.

**Step-by-Step Process:**

1.  **User Call:** The user calls `fit(object, data, response, ...)` where `object` is a `modelObj`.
2.  **Dispatch to `.fit`:** The `fit` method calls the internal `.fit` method, passing the `solver` object from the `modelObj`.
3.  **Formula vs. X/y:**
    *   If the solver is a `methodObjSolverFormula`, the `.fit` method updates the model formula, combines the response with the data, and calls the specified solver function (e.g., `lm`, `glm`).
    *   If the solver is a `methodObjSolverXY`, the `.fit` method creates a model matrix using `stats::model.matrix` and calls the solver function with the design matrix (`x`) and response vector (`y`).
4.  **Execution:** The core of the fitting process is a `do.call` to the solver function with the prepared arguments.
5.  **Return Value:** The `fit` method returns a `modelObjFit` object, which contains the fitted model object and the original `modelObj`.

### 5.2. The `predict` Method

The `predict` method is used to obtain predictions from a fitted model.

**Step-by-Step Process:**

1.  **User Call:** The user calls `predict(object, newdata, ...)` where `object` is a `modelObjFit` object.
2.  **Dispatch to `.predict`:** The `predict` method calls the internal `.predict` method, passing the `predictor` object from the `modelObj`.
3.  **Argument Preparation:** The `.predict` method prepares the arguments for the prediction function, including the fitted object and `newdata` (if provided).
4.  **Execution:** It uses `do.call` to execute the prediction function.
5.  **Return Value:** The method returns the predictions, ensuring they are in a matrix format.

### 5.3. Mathematical Foundations

The `modelObj` package itself does not implement any specific mathematical algorithms. Instead, it provides a framework for using existing R modeling functions. The mathematical foundations are therefore those of the user-specified solver. For example:

*   **Linear Regression (`lm`):** If the user specifies `solver.method = 'lm'`, the package will use the ordinary least squares (OLS) algorithm. The model is of the form:

    $Y = X\beta + \epsilon$

    where $Y$ is the response vector, $X$ is the design matrix, $\beta$ is the vector of coefficients, and $\epsilon$ is the error term. The OLS estimate of $\beta$ is:

    $\hat{\beta} = (X^T X)^{-1} X^T Y$

*   **Generalized Linear Models (`glm`):** For a `glm`, the model is defined by a linear predictor $\eta = X\beta$ and a link function $g$ such that $E[Y] = \mu = g^{-1}(\eta)$. The coefficients are typically estimated using iteratively reweighted least squares (IRLS).

## 6. Internal Helper Functions and API

The `modelObj` package uses several internal (non-exported) functions to manage the creation and execution of model objects. These functions form an internal API that underpins the main user-facing functionality.

### 6.1. Object Creation Functions

*   **`.newMethodObj(method, args)`**: Creates a `methodObj`. It validates that the arguments in `args` are formal arguments of the `method`.
*   **`.newMethodObjSolver(args, method)`**: Creates a `methodObjSolver`. It's a simple wrapper around `.newMethodObj`.
*   **`.newMethodObjPredict(args, method)`**: Creates a `methodObjPredict`. It handles special arguments like `newdata` and `object`.
*   **`.newMethodObjSolverFormula(args, method)`**: Creates a `methodObjSolverFormula`. It identifies the names of the `formula` and `data` arguments for the solver.
*   **`.newMethodObjSolverXY(args, method)`**: Creates a `methodObjSolverXY`. It identifies the names of the `x` and `y` arguments for the solver.
*   **`.newModelObjFormula(...)` and `.newModelObjXY(...)`**: These functions (in `R/modelObjFormula.R` and `R/modelObjXY.R` respectively, though not explicitly shown in the file list) are responsible for creating the `modelObjFormula` and `modelObjXY` objects. They are called by `buildModelObj`.

### 6.2. Core Execution Functions

*   **`.fit(object, ...)`**: This is the internal generic function for fitting a model. The methods for `methodObjSolverFormula` and `methodObjSolverXY` handle the specifics of preparing the data and calling the solver.
*   **`.predict(object, ...)`**: This is the internal generic function for making predictions. The method for `methodObjPredict` prepares the arguments and calls the prediction function.

## 7. Inferred Scientific Goals and Use Cases

Based on the architecture and functionality of the `modelObj` package, its primary scientific goal is to **provide a unified, extensible framework for computational statistics and machine learning, with a focus on regression and prediction tasks.**

The package is not designed to be a standalone modeling tool, but rather a **meta-package** or a **developer's toolkit**. It allows developers to create high-level applications that can seamlessly switch between different underlying modeling engines without changing the user-facing API.

### Key Inferences:

*   **Abstraction of Model Fitting:** The core design of the package is centered on abstracting the details of model fitting and prediction. This allows users to focus on the model specification and interpretation, rather than the implementation details of different R functions.
*   **Flexibility and Extensibility:** The use of S4 classes and the `buildModelObj` factory function makes the package highly extensible. A developer can easily integrate a new regression or prediction method by simply providing the function name and its arguments.
*   **Support for Multiple Modeling Paradigms:** The package explicitly supports both `formula`-based and `X/y`-based modeling, which are the two dominant paradigms in R. This broadens its applicability to a wide range of statistical and machine learning models.
*   **Intended for Research and Development:** The package is likely intended for researchers and developers who are building new statistical methods or comparing existing ones. It provides a consistent framework for evaluating and benchmarking different models.

In summary, `modelObj` serves as a powerful abstraction layer for regression modeling in R, promoting code reuse, flexibility, and a clear separation of concerns between the user's modeling task and the underlying computational engine.

## 8. Test Cases

A comprehensive set of test cases has been developed to ensure the functionality, robustness, and correctness of the `modelObj` package. The tests cover the main user-facing functions (`buildModelObj`, `fit`, `predict`) as well as edge cases and error handling.

The detailed test cases are documented in the [`test_cases.md`](./test_cases.md) file. The test suite includes checks for:
*   Correct creation of `modelObjFormula` and `modelObjXY` objects.
*   Successful model fitting and prediction for different model types.
*   Proper handling of custom arguments for solver and predictor functions.
*   Graceful error handling for non-existent methods, failing solvers, and invalid inputs.