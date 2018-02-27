# Genetic coding and transmission: SM3.


See [genes code](https://github.com/Ibasam/IBASAM/blob/master/IBASAM/src/Genes.cpp)

See [genes map code](https://github.com/Ibasam/IBASAM/blob/master/IBASAM/src/Genemap.cpp)


IBASAM included a bi-allelic (favourable-unfavourable) multilocus system for each individual trait that was considered to be genetically coded and transmissible (e.g. Gavrilets and Vose, 2006; Kopp and Gavrilets, 2006; Gavrilets et al., 2007). Thus, for each trait, 2 branches (branch1 and branch2) representing 2 chromosomes were attributed with a given number of loci (nloci). Each locus carried 0 (unfavourable) or 1 (favourable). A genetic value (gValTrait) could be computed as:

$$ gValTrait = $$