This describes the general workflow for an analysis that starts with an agent-based simulation. This workflow is repeated in different ways for different aspects of the study (e.g., cutoff, comparison to empirical data). These are mentioned in specific pages of the Wiki. Note that the analysis is complex, with multiple steps that depend on each other. It is mostly performed using HPC because it is computationally intensive. It is reproducible, though some adjustments for the local machine and HPC system one is using will be necessary.

All the `R` functions are concentrated in `functions.R`.

# How data are organized
Experiments are organized in 4 levels:

1. **Parameter space (PS)**: This is the set of parameters such as biting rates, interventions, etc that define a malaria transmission regime.
2. **Scenario**: Each parameter space can be run for the 3 scenarios. S, immune selection; G, Generalized Immunity; N, complete neutrality. See paper for details.
3. **Experiment (exp)**: Experiments are variations on the parameter space. By definition '000' denotes the basic parameter space that is used to reach a steady-state and create a checkpoint. '001' is control. It has the *exact same parameters* as '000'. It loads the checkpoint created by 000 and continues the simulation. Any other number (e.g., 002) denotes a variation from 000 and 001. Here, this is used to implement an IRS intervention.
4. **Runs**: Each combination of parameter space, scenario and experiment can be run multiple times. Importantly, the seed for the random number (`RANDOM_SEED` parameter) is consistent across all experiments for a given run in a given parameter space. For example, within parameter space PS03, any run *r* of experiments E000, E001, E002,... will have the same value for `RANDOM_SEED`. I did this because E001 (control), should be an exact continuation of E000 (checkpoint).


# 1. Run ABM
The design of the experiments (table with parameters) can be found [here](https://docs.google.com/spreadsheets/d/1OgWI-aBrAkT7gW2lbIBxsgRdyWgYO-9mNV6n3dtclTg/edit?usp=sharing). See [main readme file](https://github.com/shainova/malaria_interventions) to understand how simulations are managed. Here is an extract example:

|PS |exp|scenario| N_GENES_INITIAL | BITING_RATE_MEAN | N_LOCI | N_ALLELES_INITIAL|
|---|---|--------|-----------------|-----------------|--------|-------------------|
|04 |001|S       |   120           |      0.1        |   2    | 12                |
|05 |001|S       |   1200          |      0.2        |   2    | 120               |  
|06 |001|S       |  12000          |      0.5        |   2    | 1200              |

Code to create the `py` and `sbatch` files for each combination of PS,exp and scenario  is in `build_parameter_files_plosbio.R`. Each run of the ABM produces a sqlite file.

## File names
**Parameter file names** are denoted as: `PSxxx_y_Ezzz_Rw.py`, where *xxx* is the id of the parameter space, *y* is the scenario ('S', 'N', or 'G'), *zzz* is the id of the experiment and *w* is the id of the run. Note that *w* does not have a leading 0 as it is an integer, while *xxx* and *zzz* can have, as they are strings.

**job file names in the HPC** are similarly denoted: `PSxxxyEzzz.sbatch` (no underscores so the job name will be shorter). The job file name does not have the run because the runs are run as arrays in slurm. The runs to run are specified in the sbatch: e.g., `#SBATCH --array='1-10'`.

**sqlite file names** are `PSxxx_y_Ezzz.sqlite`. If an sqlite is a checkpoint it will be: `PSxxx_y_E000_CP.py` (000 is always the experiment name for creating a checkpoint).

## Typical ABM pipeline
The neutral scenarios are always counterpart to the immune selection scenario. Therefore, their paramter files can only be created AFTER the counterpart immune selection scenario has finished. Within each scenario, experiments depend on E000 because the system needs to reach a steady state. Therefore, E000 should be run first and when it finished the rest can be run. Hence, a typical ABM pipeline should look like this:

1. Generate parameter files for all experiments in a given paramter space (e.g., 06) in scenario S.
2. Run `PS06SE000.sbatch` for `PS06_S_E000.py`
3. Run the rest of the experiments that depend on E000.
4. Copy the resulting sqlite files to local computer.
5. Generate parameter files for the N and G scenarios based on `PS00_S_E001_Rw`. Note that only the control experiment (E001) acn be used for that because the N and G are created by matching duration of infection of the counterpart S experiment. In the R code, the neutral scenario is matched by averaging the duration of infection. This averaging is done across all available runs for E001 (i.e., PS06_S_E001_R1, PS06_S_E001_R2, ...). In contrast, the G scenario is matched by fitting a curve and this is done per run. Therefore, PS06_G_E001_R**1** will match PS06_S_E001_R**1**, PS06_G_E001_R**2** will match PS06_S_E001_R**2**, etc.
6. Run `PS06NE000.sbatch` for `PS06_N_E000_Rw.py` (and analogously for the G scenario).
7.  Run the rest of the experiments that depend on E000 (as in step 3) for N and G.


# 2. Make networks
The sqlite of each run is used to create a temporal network (file `get_data_Midway.R` with option: `make_networks`, run via `get_data_Midway_plosbiol.sbatch`). A cutoff is then applied to the network. This cutoff was determined in a sensitivity analysis (see relevant wiki page).

# 3. Run Infomap
This is done in file `get_data_Midway_plosbiol.sbatch`. Infomap is run for every run of the ABM. Infomap is run with option `--rawdir`, forcing it to use the interlayer edges explicitly and not use teleportation to move between layers.

# 4. Read Infomap results and cluster repertoires
This step is in file `get_data_Midway_plosbiol.sbatch` (option: read_infomap_results), run via `get_data_Midway_plosbiol.sbatch`.

* Read the `tree` file produced by Infomap for every run and produce data frames for the modules.
* Because the ABM does not keep track on the names of repertoires (that is, it does not compare repertoires to give them unique names), this should be done here, to make sure that the persistence of repertoires is calculated correctly. We do it using `usearch`.

# 5. Collect results from all runs and analyze
At this stage the following files have been created for each run of the ABM. Some of them have already been used:

|file | description|
|-----|----------------------------|
|.sqlite |Data base file of the ABM         |
|_summary_general.csv | A table from the sqlite with summary stats of the time points in the simulation|
|_sampled_infections.csv          |A table from the sqlite with summary stats of the infections|
|_Infomap_multilayer_expanded.tree|Results from Infomap|
|_Infomap_multilayer.txt|The file fed into Infomap. the ID of the nodes is in `_node_list.csv`|
|_layer_summary.csv|A summary of the layers in the temporal network|
|_network_info.csv |Basic information on the temporal network created, including the cutoff threshold and value used|
|_modules.csv|A list of modules resulting from Infomap, along with the repertoires in each module|
|_node_list.csv|A list of the repertoires and their ID as used in conjuction with Infomap|
|_sampled_alleles.csv | A table with the alleles in each gene. Used to build the allele composition of the repertoires|
|_strain_sequences.fasta|The allele sequences of the strains (used in usearch to find unique repertories)|
|_unique_repertoires.txt|A list of the unique repertories with references to their original strain_id, produced by usearch|
|_sampled_strains.csv|Repertoire composition + the unique cluster of the repertoire (resulting from usearch)|

With (some of) these files the final analysis is done:
* Basic properties of the system (diversity, prevalence, MOI, EIR etc.)
* Edge weight distributions
* Plot the modules
* Module & repertoire persistence, within-module diversity & mFst
* Modules per layer, repertoires per module
