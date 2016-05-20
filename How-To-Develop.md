# Setup

## Install required R packages
You need following packages before starting development.
* roxygen2
* devtools
* testthat

```R
> install.packages(c("roxygen2", "devtools", "testthat"))
> library("roxygen2")
> library("devtools")
> library("testthat")
```

## Clone repository
```shell
$ git clone git@github.com:exploratory-io/exploratory_func.git
```

# Development

Here is a set of great documents about R packages from Hadley Wickham http://r-pkgs.had.co.nz/ . We recommend you to read through it. Especially if you are not familiar with creating R packages (not just R scripts), the namespace chapter (http://r-pkgs.had.co.nz/namespace.html) is a must read.   

## Test

1. On R, set the current working dir to the checked out repository.

```r
setwd("/Users/kei/Documents/gitrepos/exploratory_func")
```

2. Run `devtools::test`

``` r
> devtools::test()
Loading exploratory
Loading required package: testthat
Testing exploratory
test broom wrappers: ...
test model builders: ......

DONE ===========================================================================================================================

```


## Build Package for Exploratory

1. Open Exploratory, go `[Tools]` -> `[Diagnostics]` -> `[Run Diagnostics]` and open `diagnostics.txt`. 

![image](https://cloud.githubusercontent.com/assets/68080/15442538/b36787fc-1e96-11e6-8e0e-c42b71a235ea.png)

2. Find the exploratory package version under `"other attached packages:"` section. In following exmaple, it is `0.1.4`. 

![image](https://cloud.githubusercontent.com/assets/68080/15442518/91cca910-1e96-11e6-9512-1ccca9f7802e.png)

3. Open `DESCRIPTION` file and update `Version` to match with the version we found above in step #2.

```
Package: exploratory
Type: Package
Title: R package for Exploratory
Version: 0.1.4
Date: 2016-05-13
```

4. On R, set the current working dir to the checked out repository.

```r
setwd("/Users/kei/Documents/gitrepos/exploratory_func")
```

5. Run `build` command.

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
packaged installation of ‘exploratory’ as ‘exploratory_0.1.4.tgz’
* DONE (exploratory)
[1] "/Users/kei/Documents/gitrepos/exploratory_0.1.4.tgz"
```


## Install your exploratory package into Exploratory

1. On R, set the Exploratory library folder to .libPaths. Usually it is under `[your home directory]/R/[R version]`. For example.  
```r
> .libPaths("/Users/kei/.exploratory/R/3.3")
```

2. Call `install.packages` with the package tgz file created in the build step above.  
```r
> install.packages("../exploratory_0.1.4.tgz", repos = NULL, type="source")
```

3. Restart Exploratory and your change will be available on Exploratory.



