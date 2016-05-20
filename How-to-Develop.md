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

# Build and Deployment

## Build package 

1). Open Exploratory, go `[Tools]` -> `[Diagnostics]` -> `[Run Diagnostics]` and open `diagnostics.txt`. 

![image](https://cloud.githubusercontent.com/assets/68080/15442538/b36787fc-1e96-11e6-8e0e-c42b71a235ea.png)

2). Find the exploratory package version under `"other attached packages:"` section. In following exmaple, it is `0.1.4`. 

![image](https://cloud.githubusercontent.com/assets/68080/15442518/91cca910-1e96-11e6-9512-1ccca9f7802e.png)

3). Open `DESCRIPTION` file and update `Version` to match with the version we found above in step #2.

```
Package: exploratory
Type: Package
Title: R package for Exploratory
Version: 0.1.4
Date: 2016-05-13
```

4). On R, set the current working dir to the checked out repository.

```r
setwd("/Users/kei/Documents/gitrepos/exploratory_func")
```

5). Run `build` command.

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


## Deploy package into Exploratory

1) Start R console and set the Exploratory Desktop's library folder (`[your home directory]/.exploratory/R/[R version]`) to '.libPaths' like below. 
```r
> .libPaths("~/.exploratory/R/3.3")
```

2). Call `install.packages` with the package tgz file created in the build step above.  
```r
> install.packages("../exploratory_0.1.4.tgz", repos = NULL, type="source")
Installing package into ‘/Users/kei/.exploratory/R/3.3’
(as ‘lib’ is unspecified)
* installing *binary* package ‘exploratory’ ...
* DONE (exploratory)
```

3). Restart Exploratory and your change will be available on Exploratory.
