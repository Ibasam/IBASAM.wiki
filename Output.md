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


TO DO
* link to R script to analyse data