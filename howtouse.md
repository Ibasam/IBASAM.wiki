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


# INPUT

## Temporal series of environmental conditions

During simulations, three temporal series of environmental features influenced the life of the individuals: the river temperature, the river flow and the marine growth conditions (a variable synthesizing marine environment effects on growth, see [section](oceanclimate)). 

1. These series can be observed data for the parameterization of the model (see [section](riverclimate)). To do so, use the R functions called from the [demoIbasam](IBASAM/IBASAM/R/demoIbasam.R) file:



* Load your data:
``` R
mm <- data.frame(temperatures=your_temp_data, logrelflow=your_flow_data)
```
with *mm* being a data frame containing daily water temperatures (in Celsius) and water flow (log of m^3/s) over the period to be simulated (years*365).

* Comment the [line](https://github.com/Ibasam/IBASAM/blob/0a80e276155c90c66fe19db7ad2c315796ad6f08/IBASAM/R/demoIbasam.R#L7) corresponding to the river_climate_model function (which generates environmental values):
``` R
demoIbasam <-
function (nYears, CC_Temp, CC_Amp, plotting = TRUE, window = FALSE, returning = FALSE, 
    success = TRUE, empty = TRUE) 
{
    empty()
    def <- defaultParameters()
    #mm <- river_climate_model(nYears + 1, CC_Temp, CC_Amp)
    Reset_environment()
    Prepare_environment_vectors(mm$temperatures, mm$logrelflow)
    setup_environment_parameters(def$envParam)
...
```
See [code](https://github.com/Ibasam/IBASAM/blob/0a80e276155c90c66fe19db7ad2c315796ad6f08/IBASAM/R/demoIbasam.R#L22-L24)

* Load the modified demoIbasam function:
``` R
source(demoIbasam.R)
```

2. Alternatively, simulations utilize a set of the 3 series generated from stochastic climate models (see [river climate](riverclimate) and [ocean climate](oceanclimate) sections).

## Model parameterization

By default, Ibasam use the [default parameters](https://github.com/Ibasam/IBASAM/blob/master/IBASAM/src/defaultParameters.h).
Ibasam load the default parameters using the function [defaultParameters()](
https://github.com/Ibasam/IBASAM/blob/master/IBASAM/R/defaultParameters.R). One can change parameters by modifying values in [defaultParameters.h](https://github.com/Ibasam/IBASAM/blob/master/IBASAM/src/defaultParameters.h) and then compile a new package (see [installation](installation) section), or by modifying [demoIbasam](https://github.com/Ibasam/IBASAM/blob/master/IBASAM/R/demoIbasam.R) function as :

In R:

> source(demoIbasam.R)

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