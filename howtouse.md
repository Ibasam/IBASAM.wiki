# RUN IBASAM

IBASAM simulation can be run using default parameters (corresponding to [Scorff river](https://www6.inra.fr/diapfc/Dispositifs/Observatoires-in-natura/Scorff)) with the commands below :

1. Load Ibasam library in R:
``` R
library(Ibasam)
```

2. Run a simulation using the [demoIbasam](https://github.com/Ibasam/IBASAM/blob/master/IBASAM/R/demoIbasam.R) function:
``` R
demoIbasam(10)
```
with 10 being the number of years to simulate.

**Arguments**
``` R
demoIbasam(nYears, CC_Temp, CC_Amp, plotting = TRUE, window = FALSE, returning = FALSE, success = TRUE, empty = TRUE)
```
* nYears: number of years to simulate. 
* CC_Temp: increase of average water temperature (in degrees Celsius) over the simulation (ex: CC_Temp = 3). See [section](riverclimate) for more information.
* CC_Amp: increase of amplitude of water flow over the simulation (ex: CC_Amp = 1.25, i.e. +25%). See [section](riverclimate) for more information.

## Personalize
Note that, the [demoIbasam](https://github.com/Ibasam/IBASAM/blob/master/IBASAM/R/demoIbasam.R) function can be modified to adjust parameters values to your system.
1. Create a copy of [demoIbasam](https://github.com/Ibasam/IBASAM/blob/master/IBASAM/R/demoIbasam.R). For example, *myIbasam.R*
3. Rename the function and modify parameters values (see section below):
``` R
myIbasam <-
function (nYears, CC_Temp, CC_Amp, plotting = TRUE, window = FALSE, returning = FALSE, 
    success = TRUE, empty = TRUE) 
{
  ...
}
```
2. And then, load the new function in R:
``` R
source(myIbasam.R)
myIbasam(10)
```



## Initialization

At the beginning of each simulation (a 1st of April) a virtual population was created with individuals from each life stages to represent a standard population from the Scorff river (Caudal and Prévost, 2008): 1.2 emerging juvenile/m2 of riffle and rapid equivalent area (RA), 1.32 parr of 1 year/100 m2 RA, 3.61 smolt running to sea/100 m2 RA, 3.61 grilse/1000 m2 RA (1 sea-winter anadromous adult) and 0.6 multiple sea winter individuals/1000 m2 RA. Each individual’s state variable was initialized by drawing from probability distributions describing their variability (see Appendix A). The first simulation step was then a summer.



# OUTPUT

Simulated data are analysed at the end of each time step (using [observe()](https://github.com/Ibasam/IBASAM/blob/master/IBASAM/R/observe.R) function; inserted in [demoIbasam](https://github.com/Ibasam/IBASAM/blob/0a80e276155c90c66fe19db7ad2c315796ad6f08/IBASAM/R/demoIbasam.R#L21-L24)) to follow the population evolution at different life stages (smolt at the end of winter, parr and anadromous adult after summer,...). The time spent in river and at sea, the weight and size, the sexual maturity status, the smoltification status, the location, the genetic and phenotypic values of maturation thresholds are recorded for each individual at these observation times.

Results can be stocked in a data frame:
``` R
res <- demoIbasam(10)
```

The *res* object contains a list of variables corresponding to individuals characteristics over their life time.

| Parameters  | Description  | Values  |
|---|---|---|
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |