
<!-- README.md is generated from README.Rmd. Please edit that file -->

# espolcalc

<!-- badges: start -->

[![R-CMD-check](https://github.com/chedgala/espolcalc/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/chedgala/espolcalc/actions/workflows/R-CMD-check.yaml)
[![License: GPL
v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Version](https://img.shields.io/badge/version-0.1.0-informational.svg)](https://github.com/chedgala/espolcalc)
[![R \>=
4.1.0](https://img.shields.io/badge/R-%3E%3D%204.1.0-276DC3?logo=r&logoColor=white)](https://www.r-project.org/)
[![Imports:
stats](https://img.shields.io/badge/Imports-stats-276DC3?logo=r&logoColor=white)](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/00Index.html)
[![testthat](https://img.shields.io/badge/Tested%20with-testthat%20%3E%3D%203.0.0-orange)](https://testthat.r-lib.org/)
[![roxygen2](https://img.shields.io/badge/Docs-roxygen2%207.3.3-brightgreen)](https://roxygen2.r-lib.org/)
<!-- badges: end -->

## Welcome!

Welcome to **`espolcalc`** — a friendly teaching R package from
**ESPOL** (*Escuela Superior Politécnica del Litoral*). Whether you are
a student building your very first R package, an instructor
demonstrating software engineering best practices in statistics, or a
developer exploring the R package ecosystem, we are glad you are here!

`espolcalc` is a minimal teaching package used to practice the full
release workflow of an R package, from documentation and testing to
checks on several platforms and submission. It provides the four basic
arithmetic operations with input validation, a small S3 class for
descriptive summaries of a numeric vector, grouped summaries, and a
*t*-based confidence interval for the mean.

### Libraries & Tools Used

| Library / Tool | Relationship | Purpose in `espolcalc` |
|:---|:---|:---|
| **R** (`>= 4.1.0`) | `Depends` | Core language runtime and base environment |
| **stats** | `Imports` | Standard deviation (`stats::sd()`), median (`stats::median()`), and Student’s *t* quantiles (`stats::qt()`) |
| **testthat** (`>= 3.0.0`) | `Suggests` (Edition 3) | Automated unit testing under `tests/testthat/` |
| **roxygen2** (`7.3.3`) | Documentation | Generates `NAMESPACE` and `man/*.Rd` help pages from inline roxygen comments |

### Package Contents at a Glance

| Object | Type | Description |
|:---|:---|:---|
| `add()`, `subtract()`, `multiply()`, `divide()` | Functions | Vectorized basic arithmetic with numeric input validation and division-by-zero checks |
| `describe()`, `print.describe()` | Function & S3 Method | Descriptive summary statistics returned as an S3 `"describe"` object |
| `describe_by()` | Function | Group-wise descriptive summaries returned as a data frame |
| `ci_mean()` | Function | Two-sided Student’s *t* confidence interval for the population mean |
| `grades` | Dataset | Simulated course dataset of 40 student scores across sections `"A"` and `"B"` |

------------------------------------------------------------------------

## Installation

You can install the development version of `espolcalc` directly from
[GitHub](https://github.com/chedgala/espolcalc) using `remotes` (or
`devtools`):

``` r
# install.packages("remotes")
remotes::install_github("chedgala/espolcalc")

# Or with devtools:
# devtools::install_github("chedgala/espolcalc")
```

Once installed, load the package:

``` r
library(espolcalc)
```

------------------------------------------------------------------------

## Built-in Dataset: `grades`

`espolcalc` ships with a small simulated dataset `grades` containing 40
final scores on a 0 to 10 scale across two course sections (`"A"` and
`"B"`), with columns `id`, `group`, and `score`.

``` r
head(grades)
#>    id group score
#> 1 S01     A   7.8
#> 2 S02     A   5.4
#> 3 S03     A   7.2
#> 4 S04     A   6.9
#> 5 S05     A   6.0
#> 6 S06     A   3.2
str(grades)
#> 'data.frame':    40 obs. of  3 variables:
#>  $ id   : chr  "S01" "S02" "S03" "S04" ...
#>  $ group: chr  "A" "A" "A" "A" ...
#>  $ score: num  7.8 5.4 7.2 6.9 6 3.2 5.9 5.5 7.2 6.3 ...
```

------------------------------------------------------------------------

## Mathematical Functions & Tutorial

In this section, every exported function in `espolcalc` is presented
with its **mathematical definition in LaTeX**, its **actual R
implementation**, and **live-executed examples**.

### 1. Basic Arithmetic: `add()`, `subtract()`, `multiply()`, `divide()`

All four arithmetic functions operate element-wise on numeric vectors
$x = (x_1, \dots, x_m)$ and $y = (y_1, \dots, y_m)$ (following standard
R vector recycling) and validate that both inputs are numeric via the
internal helper `check_numeric()`. Additionally, `divide()` rejects
divisors containing `0`.

#### Mathematical Formulations

For element-wise operands $x_i$ and $y_i$:

$$
f_{\text{add}}(x, y) = x + y, \qquad f_{\text{sub}}(x, y) = x - y, \qquad f_{\text{mul}}(x, y) = x \cdot y
$$

$$
f_{\text{div}}(x, y) = \frac{x}{y}, \qquad y_i \neq 0 \;\;\forall\, i
$$

#### Function Implementations (`R/arithmetic.R`)

``` r
add <- function(x, y) {
  check_numeric(x, y)
  x + y
}

subtract <- function(x, y) {
  check_numeric(x, y)
  x - y
}

multiply <- function(x, y) {
  check_numeric(x, y)
  x * y
}

divide <- function(x, y) {
  check_numeric(x, y)
  if (any(y == 0, na.rm = TRUE)) {
    stop("Division by zero: `y` must not contain zeros.", call. = FALSE)
  }
  x / y
}

# Internal helper, not exported
check_numeric <- function(x, y) {
  if (!is.numeric(x) || !is.numeric(y)) {
    stop("`x` and `y` must be numeric.", call. = FALSE)
  }
  invisible(TRUE)
}
```

#### Examples

``` r
add(1, 2)
#> [1] 3
subtract(10, 4)
#> [1] 6
multiply(3, 5)
#> [1] 15
divide(10, 4)
#> [1] 2.5
divide(c(2, 4, 6), 2)
#> [1] 1 2 3
```

Input validation prevents silent `Inf` results on division by zero:

``` r
divide(10, 0)
#> Error: Division by zero: `y` must not contain zeros.
```

------------------------------------------------------------------------

### 2. Descriptive Statistics & S3 Class `"describe"`: `describe()` and `print.describe()`

Given a numeric vector $x$, `describe()` optionally removes missing
values (`na.rm = TRUE` by default) and computes six summary statistics
packaged into an S3 object of class `"describe"`, formatted cleanly by
`print.describe()`.

#### Mathematical Formulations

Let $x = (x_1, x_2, \dots, x_n)$ denote the $n$ (non-missing)
observations and $x_{(1)} \le x_{(2)} \le \dots \le x_{(n)}$ denote the
corresponding order statistics.

- **Sample mean:**

$$
\bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_i
$$

- **Sample standard deviation** (Bessel-corrected, computed via
  `stats::sd()`):

$$
s = \sqrt{\frac{1}{n - 1} \sum_{i=1}^{n} (x_i - \bar{x})^2}
$$

- **Minimum and maximum:**

$$
x_{(1)} = \min_{1 \le i \le n} x_i, \qquad x_{(n)} = \max_{1 \le i \le n} x_i
$$

- **Sample median:**

$$
\tilde{x} = \begin{cases} x_{((n+1)/2)} & \text{if } n \text{ is odd} \\ \dfrac{x_{(n/2)} + x_{(n/2 + 1)}}{2} & \text{if } n \text{ is even} \end{cases}
$$

#### Function Implementations (`R/describe.R`)

``` r
describe <- function(x, na.rm = TRUE) {
  if (!is.numeric(x)) {
    stop("`x` must be a numeric vector.", call. = FALSE)
  }
  if (na.rm) x <- x[!is.na(x)]
  out <- list(
    n      = length(x),
    mean   = mean(x),
    sd     = stats::sd(x),
    min    = min(x),
    median = stats::median(x),
    max    = max(x)
  )
  class(out) <- "describe"
  return(out)
}

print.describe <- function(x, digits = 3, ...) {
  cat("Descriptive summary\n")
  cat("  n      :", x$n, "\n")
  cat("  mean   :", format(x$mean, digits = digits), "\n")
  cat("  sd     :", format(x$sd, digits = digits), "\n")
  cat("  min    :", format(x$min, digits = digits), "\n")
  cat("  median :", format(x$median, digits = digits), "\n")
  cat("  max    :", format(x$max, digits = digits), "\n")
  invisible(x)
}
```

#### Examples

``` r
d <- describe(grades$score)
d
#> Descriptive summary
#>   n      : 40 
#>   mean   : 6.95 
#>   sd     : 1.5 
#>   min    : 3.2 
#>   median : 7 
#>   max    : 9.9
print(d, digits = 4)
#> Descriptive summary
#>   n      : 40 
#>   mean   : 6.945 
#>   sd     : 1.497 
#>   min    : 3.2 
#>   median : 7 
#>   max    : 9.9
d$mean
#> [1] 6.945
class(d)
#> [1] "describe"
```

------------------------------------------------------------------------

### 3. Grouped Descriptive Statistics: `describe_by()`

`describe_by()` partitions a numeric vector `x` according to a grouping
vector `group` (of equal length, without missing values), applies
`describe()` to each subgroup, and binds the results into a single
`data.frame` with one row per group.

#### Mathematical Formulations

Let the observations be partitioned into $K$ disjoint groups
$G_1, \dots, G_K$ defined by `group`, with group sample sizes
$n_k = |G_k|$ (after removing missing values in $x$ when
`na.rm = TRUE`). For each group $k = 1, \dots, K$:

$$
\bar{x}_k = \frac{1}{n_k} \sum_{i \in G_k} x_i, \qquad s_k = \sqrt{\frac{1}{n_k - 1} \sum_{i \in G_k} (x_i - \bar{x}_k)^2}
$$

alongside the group-specific minimum $\min_{i \in G_k} x_i$, median
$\tilde{x}_k$, and maximum $\max_{i \in G_k} x_i$.

#### Function Implementation (`R/describe_by.R`)

``` r
describe_by <- function(x, group, na.rm = TRUE) {
  if (!is.numeric(x)) {
    stop("`x` must be a numeric vector.", call. = FALSE)
  }
  if (length(group) != length(x)) {
    stop("`x` and `group` must have the same length.", call. = FALSE)
  }
  if (anyNA(group)) {
    stop("`group` must not contain missing values.", call. = FALSE)
  }
  pieces <- split(x, group, drop = TRUE)
  rows <- lapply(pieces, function(xi) {
    as.data.frame(unclass(describe(xi, na.rm = na.rm)))
  })
  data.frame(group = names(pieces), do.call(rbind, rows), row.names = NULL)
}
```

#### Examples

``` r
describe_by(grades$score, grades$group)
#>   group  n  mean       sd min median max
#> 1     A 20 6.415 1.439399 3.2   6.55 9.0
#> 2     B 20 7.475 1.391657 4.9   7.25 9.9
```

------------------------------------------------------------------------

### 4. Student’s *t* Confidence Interval for the Mean: `ci_mean()`

`ci_mean()` computes a two-sided $(1 - \alpha) \times 100\%$ confidence
interval for the population mean $\mu$ from a numeric vector with at
least $n \ge 2$ non-missing values. Its endpoints match
`stats::t.test(x, conf.level = level)$conf.int`.

#### Mathematical Formulation

For confidence level `level` $= 1 - \alpha \in (0, 1)$ and $n \ge 2$:

$$
\text{CI}_{1-\alpha}(\mu) = \bar{x} \pm t_{1 - \alpha/2,\, n - 1} \cdot \frac{s}{\sqrt{n}}
$$

where:

- $\bar{x}$ is the sample mean,
- $s$ is the sample standard deviation,
- $t_{1 - \alpha/2,\, n - 1}$ is the $(1 - \alpha/2)$ quantile of
  Student’s $t$-distribution with $\nu = n - 1$ degrees of freedom,
  evaluated via `stats::qt(1 - (1 - level) / 2, df = n - 1)`.

#### Function Implementation (`R/ci_mean.R`)

``` r
ci_mean <- function(x, level = 0.95, na.rm = TRUE) {
  if (!is.numeric(x)) {
    stop("`x` must be a numeric vector.", call. = FALSE)
  }
  if (!is.numeric(level) || length(level) != 1 || is.na(level) ||
      level <= 0 || level >= 1) {
    stop("`level` must be a single number between 0 and 1.", call. = FALSE)
  }
  if (na.rm) x <- x[!is.na(x)]
  n <- length(x)
  if (n < 2) {
    stop("`x` must have at least two values.", call. = FALSE)
  }
  m <- mean(x)
  margin <- stats::qt(1 - (1 - level) / 2, df = n - 1) * stats::sd(x) / sqrt(n)
  c(mean = m, lower = m - margin, upper = m + margin)
}
```

#### Examples

``` r
ci_mean(grades$score)
#>     mean    lower    upper 
#> 6.945000 6.466237 7.423763
ci_mean(grades$score, level = 0.99)
#>     mean    lower    upper 
#> 6.945000 6.304048 7.585952

# Verify agreement with stats::t.test()
as.numeric(stats::t.test(grades$score, conf.level = 0.95)$conf.int)
#> [1] 6.466237 7.423763
```

------------------------------------------------------------------------

## How to Cite

If you use `espolcalc` in a course, workshop, or publication, please
cite it as reported by `citation("espolcalc")`:

``` r
citation("espolcalc")
#> To cite package 'espolcalc' in publications use:
#> 
#>   Galarza, C. E. (2026). espolcalc: Basic Arithmetic and Descriptive
#>   Statistics for Teaching. R package version 0.1.0.
#>   https://github.com/chedgala/espolcalc
#> 
#> A BibTeX entry for LaTeX users is
#> 
#>   @Manual{,
#>     title = {espolcalc: Basic Arithmetic and Descriptive Statistics for Teaching},
#>     author = {Christian E. Galarza},
#>     year = {2026},
#>     note = {R package version 0.1.0},
#>     url = {https://github.com/chedgala/espolcalc},
#>   }
```

------------------------------------------------------------------------

## Bug Reports & Contributing

Found a bug or have a suggestion for improving the teaching examples?
Please open an issue on the GitHub issue tracker:

- **Bug Reports & Issues:**
  <https://github.com/chedgala/espolcalc/issues>
- **Repository:** <https://github.com/chedgala/espolcalc>

------------------------------------------------------------------------

## License & Author

- **License:** GPL-3
- **Author & Maintainer:** Christian E. Galarza
  (<chedgala@espol.edu.ec>, ORCID:
  [0000-0002-4818-6006](https://orcid.org/0000-0002-4818-6006))
