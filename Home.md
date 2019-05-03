# Welcome!
This GitHub repository accompanies the publication _Pilosof S, He Q, Tiedje KE, Ruybal-Pesántez S, Day KP, Pascual M. Competition for hosts modulates vast antigenic diversity to generate persistent strain structure in Plasmodium falciparum. PLOS Biology; doi:  **If you are here we assume you have read the paper and we therefore use the terminology we use in the paper.**

# Analysis
The analysis is perfectly reproducible, yet it is rather complex, with multiple steps that depend on each other. It is performed mainly using High Performance Computing, also known as "cluster" because it is computationally intensive. We ran ours on University of Chicago's RCC Midway. There is no way to do all of it on a local machine. Some adjustments for the specific local machine and HPC system will be necessary.

Start by reading the [[General workflow pipeline|General workflow pipeline]]. Then you can read about each of the phases of the analysis, which are performed in the following order:

## Benchmark scenarios
Low, medium and high diversity, 3 scenarios each.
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

## Empirical data

# Data, Results & Figures
We have put all the data that underlies the figures that are published in the paper and in the supplementary info in a dedicated repository. These data were produced using the workflow described above. The figures for the simulated data in the main text and the SI can be reproduced using these data in file `Results_PLOS_biol.R`. The figure for the empirical data (Fig. 3) can be reproduced with file `empirical.R`.