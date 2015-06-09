Follow the installation instructions below to load the HIVBackCalc R package. The package includes [a vignette](https://docs.google.com/viewer?a=v&pid=sites&srcid=ZGVmYXVsdGRvbWFpbnxoaXZiYWNrY2FsY3xneDo3MGFjZDEzODExM2ZhYTlj) that guides new users through the package features. 

## Installing the package

#### On Windows

Download hivbackcalc_1.02.zip into a directory.

Open R in that directory and type

    install.packages('HIVBackCalc_1.02.zip', repos=NULL)

#### On Mac OS X or Linux

Download hivbackcalc_1.02.tar.gz into a directory.

Open R in that directory and type

    install.packages('HIVBackCalc_1.02.tar.gz', repos=NULL)

On Mac OS X, you may need to include the argument type='source', e.g.

    install.packages('HIVBackCalc_1.02.tar.gz', repos=NULL, type='source')

## Loading the package

To load the package, type the following in R:

    library(HIVBackCalc)

## Vignette

The vignette guides you through a sample analysis. You may view it using the Vignette tab in this Wiki or from the loaded package by typing

    vignette('Introduction', package='HIVBackCalc')