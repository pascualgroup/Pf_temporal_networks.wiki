# Benchmark data
The benchmark data are the ABM simulations without seasonality. They provide the simplest theoretical results of what the population structure is in the three transmission regimes (low, medium, high). Results are produced for 50 runs of the ABM following the exact pipeline descried in [[General workflow pipeline|General workflow pipeline]].

# Sensitivity analysis
To make sure that results of the benchmark data are not biased by the particular parameters we selected we produced 112 parameter spaces which encompass the regime (see file `build_parameter_files_plosbio.R`). These are PS 100-211. We produced 1 run of the ABM per each of these PS following the exact pipeline descried in [[General workflow pipeline|General workflow pipeline]]. We then compared results from these runs to the benchmark simulations. We only did that for high diversity (PS 06), which is the regime we are focusing on.

# Seasonality
Seasonality is implemented using an ODE model for the mosquito population, adapted from [White et al. 2011](https://paperpile.com/shared/BH0tw2), implemented in Mathematica (file `White2011_mosquito_model.nb`). The model assumes a seasonal carrying capacity for the first two stages of the mosquito (larvae and pupae). To obtain seasonal patterns in adult mosquitoes, the model is run with the baseline mortality rate for adult mosquitoes for 360 days (section *Mosquito population dynamics without IRS (only seasonality)* in the Mathematica file). The output is a vector of length 360 that contains daily numbers of adult mosquitoes, exported to the file `mosquito_population_plosbiol_4.csv`. The file name is specified in the experimental design Google worksheet (see [[General workflow pipeline|General workflow pipeline]]). This vector is the input to `DAILY_BITING_RATE_DISTRIBUTION` in the parameter files of the ABM. The daily biting rate is determined by multiplying `BITING_RATE_MEAN`*`DAILY_BITING_RATE_DISTRIBUTION`. We have matched the genetic pool and the daily biting rates to produce the EIR we observe in the field.

Seasonality is calculated for high diversity only. This is because it is specifically matched to the seasonality in the study area. Low and medium diversity have different patterns of mosquito biting rates and matching these is beyond the scope of this work. 

Results are produced for 50 runs of the ABM (PS 18) following the exact pipeline descried in [[General workflow pipeline|General workflow pipeline]].

