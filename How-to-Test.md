1). On R, set the current working dir to the checked out repository. For example;

```r
setwd("/Users/kei/Documents/gitrepos/exploratory_func")
```

2). Run `devtools::test`

``` r
> devtools::test()
Loading exploratory
Loading required package: testthat
Testing exploratory
test broom wrappers: ...
test model builders: ......

DONE ===========================================================================================================================

```
