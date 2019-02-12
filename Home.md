This GitHub repository accompanies the publication _Pilosof S, He Q, Tiedje KE, Ruybal-Pesántez S, Day KP, Pascual M. Competition for hosts modulates vast antigenic diversity to generate persistent strain structure in Plasmodium falciparum [Internet]. BioRxiv. 2018. doi:10.1101/406546_

You should read the paper before reading this Wiki. Though the analysis is perfectly reproducible, it is rather complex, with multiple steps that depend on each other. It is performed mainly using High Performance Computing, also known as "cluster" (we ran ours on University of Chicago's Midway), because it is computationally intensive. There is no way to do all of it on a local machine. Some adjustments for the specific local machine and HPC system will be necessary.

Start by reading the [[General workflow pipeline|General workflow pipeline]]. Then you can read about each of the phases of the analysis, which are performed in the following order:

## Benchmark scenarios
Low, medium and high diversity, 3 scenarios.
1. Run ABM (50 runs per scenario per diversity regime)
2. [[Select a threshold edge weights|Selection of a threshold (cutoff) for edge weights]]
3. [[Obtain results for benchmark scenarios|Population structure in simulated data]] (using the selected cutoff values for each regime).
4. [[Sensitivity analysis|Population structure in simulated data]]

## Seasonality
High diversity, selection
1. Run ABM (50 runs)
2. [[Select a threshold edge weights|Selection of a threshold (cutoff) for edge weights]]
3. [[Obtain results for benchmark scenarios|Population structure in simulated data]]
4. [[Sensitivity analysis|Population structure in simulated data]]
