## First, we need Java itself, check if it's installed

Write in Terminal: `java -version`

If it returns `The program java can be found in the following packages`, then Java hasn't been installed yet, so execute the following command: `sudo apt-get install default-jre`. This will install the Java Runtime Environment (JRE).

## Then install JDK

Write in Terminal: `sudo apt-get install default-jdk`

## Then assotiate the JDK installed with R

Run in Terminal: `sudo R CMD javareconf`

## Install RJava and Rgdal

Execute: `sudo apt-get install r-cran-rjava`

Then: `sudo apt-get install libgdal1-dev libproj-dev`

## Install package in RStudio
Run in RStudio:
`install.packages("rJava")`

Done!

There might be some errors displayed during package installation - just don't look at it (I did and all was fine).