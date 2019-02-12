Cutoff is the threshold we apply to edge weights, which vary between 0 and 1. The idea is to not include weak interactions that are basically noise, but on the other hand, not set the cutoff too high, which will fragment the network and will result in loss of information. We vary the threshold between 0.25 and 0.95 in steps of 0.05. We calculate cutoff separately for low, medium and high diversity regimes (PS 04, 05 and 06) without seasonality. Cutoff is based on 10 runs of the ABM in each PS. **It is decided for the selection scenario and the same cutoff is applied in the counterpart neutral scenarios**.

The cutoff _value_ is calculated in function `createTemporalNetwork` by gathering all the edge weight in the network (both intra and inter) and applying a _quantile_ to their distribution. For example, a 0.85 quantile in PS06_S_E001 results in a cutoff value of about 0.03. That means that we retain any edges with a value of 0.03 or more.

We use the [[General workflow pipeline|General workflow pipeline]] to apply different cutoffs to the same sqlite file as follows. 

## Run analysis
* generate sbatch files (e.g., `PS04_N_0.55_get_data_midway.sbatch`) using section `Experiments for cutoff` in file `build_parameter_files_plosbiol.R`
* Run on Midway (using `run_cutoff_experiments.sh`)

## Collect data
* Use `Cutoff_pipeline_PLOS_biol_Midway.R`  and `Cutoff_pipeline_PLOS_biol_Midway.sbatch` to summarize all the cutoff data.
* Copy summarized data to local computer.

## Select the cutoff
* See cutoff results using `Results_PLOS_biol.R` and select the cutoff.