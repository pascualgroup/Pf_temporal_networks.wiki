This page describes what each file is used for

|File |Usage|
|-|-|
|build_parameter_files_plosbio.R |Build the parameter files used in the ABM|
|Cutoff_pipeline_PLOS_biol_Midway.R |Analysis of cutoff values|
|Cutoff_pipeline_PLOS_biol_Midway.sbatch | Run analysis of cutoff on the HPC|
|empirical.R| Analysis of empirical data and comparison to simulated data|
|epidemiological_simulations_alleles.R |Simulate infections (Fig 4). Run via HPC |
|functions.R |Collection of most functions used across all the analysis |
|generalized_immunity_fitting_experiment.py <td rowspan=2> Files used to fit the curves of duration of infection for the generalized immunity neutral model  
| generalized_immunity_fitting.py  
|get_data_Midway.R <td rowspan=2>Analyze the ABM output, including running Infomap.
get_data_midway_plosbiol.sbatch|  |
|Infomap.zip |The version of [Infomap](http://www.mapequation.org/) we used here.|
|IRS_Ghana_total_IRS.csv|Values for mosquito numbers used by the ABM to imitate the IRS intervention.|
|job_file_ref.sbatch|A template to create sbatch files to run the ABM. called by function `generate_files` in `functions.R`|
|mosquito_population_plosbiol_4.csv|Daily values for biting rate to use in seasonal scenarios. Produced with `White2011_mosquito_model_PLOS.nb`|
|parameter_file_ref.py|A template file to create parameter files for the ABM. Called by several functions in `functions.R`|
|PLOS_Biol_design_col_types.csv|Types of variables. Used to import the experimental design. It is the first sheet in [this file](https://docs.google.com/spreadsheets/d/1OgWI-aBrAkT7gW2lbIBxsgRdyWgYO-9mNV6n3dtclTg/edit?usp=sharing).|
|PLOS_Biol_design.csv|experimental design. Extracted from [here](https://docs.google.com/spreadsheets/d/1OgWI-aBrAkT7gW2lbIBxsgRdyWgYO-9mNV6n3dtclTg/edit?usp=sharing).|
|Results_PLOS_biol.R|Parse output to create figures and analyze data.|
|Results_wrapper_Midway_plosbiol.R<td rowspan=2>Auxiliary files to obtain results from the HPC
|Results_wrapper_Midway_plosbiol.sbatch||
|usearch10.0.240_i86linux32|We use usearch for bioinformatics like clustering the var sequences to alleles.|
|White2011_mosquito_model_PLOS.nb|Implementation of the mosquito model by White et al. 2011 to produce the values for mosquito numbers for seasonality and the intervention we use in the ABM.

