Simulated data are analysed at the end of each time step (using [observe()](https://github.com/Ibasam/IBASAM/blob/master/IBASAM/R/observe.R) function; inserted in [demoIbasam](https://github.com/Ibasam/IBASAM/blob/0a80e276155c90c66fe19db7ad2c315796ad6f08/IBASAM/R/demoIbasam.R#L21-L24)) to follow the population evolution at different life stages (smolt at the end of winter, parr and anadromous adult after summer,...). The time spent in river and at sea, the weight and size, the sexual maturity status, the smoltification status, the location, the genetic and phenotypic values of maturation thresholds are recorded for each individual at these observation times.

Results can be stocked in a data frame:
``` R
res <- demoIbasam(10)
```

The *res* object contains a list of variables corresponding to individuals characteristics over their life time.


| Parameters  | Description | Values | V3 |
|-------------|----|----|----|
| Lf          | Fork length (mm) | continuous | NA |
| W           | Weight (gr) | NA | NA |
| Fat         | NA | NA | NA |
| AgeRiver    | NA | NA | NA |
| AgeSea      | NA | NA | NA |
| Female      | NA | NA | NA |
| Parr        | NA | NA | NA |
| Mature      | NA | NA | NA |
| Atsea       | NA | NA | NA |
| Smolt       | NA | NA | NA |
| ID          | Individual id | NA | NA |
| DW          | NA | NA | NA |
| Returns     | Indicator of return to river | NA | NA |
| Psurvival   | NA | NA | NA |
| date        | NA | NA | NA |
| year        | NA | NA | NA |
| CollecID    | NA | NA | NA |
| Wini        | Initial weight | NA | NA |
| SpecificGR  | NA | NA | NA |
| motherID    | Id of mother | NA | NA |
| fatherID    | Id of father | NA | NA |
| gG          | genetic value for growth | NA | NA |
| gG_sea      | genetic value for growth at sea | NA | NA |
| gPercF      | NA | NA | NA |
| pG          | phenotypic value for growth | NA | NA |
| pG_sea      | phenotypic value for growth at sea | NA | NA |
| pPercF      | NA | NA | NA |
| gSLmid      | NA | NA | NA |
| galphaS     | NA | NA | NA |
| pSLmid      | NA | NA | NA |
| palphaS     | NA | NA | NA |
| gFmid1      | genetic value for threshold (male parr) | NA | NA |
| pFmid1      | phenotypic value for threshold (male parr) | NA | NA |
| gFmid2      | genetic value for threshold (female parr) | NA | NA |
| pFmid2      | phenotypic value for threshold (female parr) | NA | NA |
| gFmid3      | genetic value for threshold (male anadromous) | NA | NA |
| pFmid3      | phenotypic value for threshold (male anadromous) | NA | NA |
| gFmid4      | genetic value for threshold (female anadromous) | NA | NA |
| pFmid4      | phenotypic value for threshold (female anadromous) | NA | NA |
| gNeutral    | neutral genes | NA | NA |
| motherStrat | NA | NA | NA |
| fatherStrat | NA | NA | NA |
| NreproYear  | NA | NA | NA |
| Nrepro      | NA | NA | NA |


TO DO
* link to R script to analyse data