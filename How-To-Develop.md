# Setup

## Install required R packages
You need following packages before starting development.
* roxygen2
* devtools
* testthat

```R
> install.packages(c("roxygen2", "devtools", "testthat"))
```

## Clone repository
```shell
$ git clone git@github.com:exploratory-io/exploratory_func.git
```

# Development

* Here is a set of great documents about R packages from Hadley Wickham http://r-pkgs.had.co.nz/ . We recommend you to read through it. Especially if you are not familiar with creating R packages (not just R scripts), the namespace chapter (http://r-pkgs.had.co.nz/namespace.html) is a must read.   


## Build
Set the current working dir
```r
setwd("/Users/kei/Documents/gitrepos/exploratory_func")
```

In the package directory
``` r
> devtools::build(binary=TRUE)
'/Library/Frameworks/R.framework/Resources/bin/R' --no-site-file --no-environ --no-save --no-restore --quiet CMD INSTALL  \
  '/Users/kei/Documents/gitrepos/exploratory_func' --build 

* installing to library ‘/private/var/folders/nb/q827tn_966q2vftg10kz89gr0000gp/T/RtmpSlWK1Q/temp_libpath48991c1fb118’
* installing *source* package ‘exploratory’ ...
** R
** preparing package for lazy loading
** help
No man pages found in package  ‘exploratory’ 
*** installing help indices
** building package indices
** testing if installed package can be loaded
* creating tarball
packaged installation of ‘exploratory’ as ‘exploratory_0.1.3.tgz’
* DONE (exploratory)
[1] "/Users/kei/Documents/gitrepos/exploratory_0.1.3.tgz"
```
Then, you can get tgz file in the parent directory   
If binary=FALSE, it becomes a tar.gz file


## Test
In the package directory

``` r
> devtools::test()
Loading exploratory
Loading required package: testthat
Testing exploratory
test broom wrappers: ...
test model builders: ......

DONE ===========================================================================================================================

```

If you want to try what you build/test, just do `library` after that.
```r
> library(exploratory)
```