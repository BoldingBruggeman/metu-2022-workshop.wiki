
# Installing

## Using conda

You will need the [Anaconda Python distribution](https://www.anaconda.com/products/individual). On many systems that is already installed: try running `conda --version`.
If that fails, you may need to load an anaconda module first: try `module load anaconda` or `module load anaconda3`. If that still does not give you a working `conda` command,
you may want to install [Miniconda](https://docs.conda.io/en/latest/miniconda.html).

Now make sure your conda environment is initialized:

```
conda init bash
```

This needs to be done just once, as it modifies your `.bashrc` that is sourced every time you login.
After this, restart your shell by logging out and back in.

Now obtain the repository with setups and scripts:

```
git clone --recursive https://github.com/BoldingBruggeman/metu-2022-workshop.git
cd metu-2022-workshop
conda env create -f environment.yml
conda activate metu-bb
bash ./install
```

## or manually

If you are not using Anaconda, you manually need to ensure you have all required software installed:

* [CMake](https://cmake.org) 3.0 or higher
* a Fortran compiler, for instance [gfortran](https://gcc.gnu.org/wiki/GFortran) or [Intel Fortran](https://www.intel.com/content/www/us/en/developer/tools/oneapi/fortran-compiler.html)
* [Python](https://www.python.org) 3.8 or higher with [NumPy](https://numpy.org), [netCDF4](https://unidata.github.io/netcdf4-python/)

Non-standard Python packages required are:
* [SALib](https://salib.readthedocs.io/en/latest/): pip install salib
* [PyNcView](https://github.com/BoldingBruggeman/pyncview): pip install pyncview
* [ParSAC](https://github.com/BoldingBruggeman/parsac): pip install -e extern/parsac
* [ParallelPython](https://www.parallelpython.com/): pip install https://www.parallelpython.com/downloads/pp/pp-1.6.4.4.zip

Now obtain the repository with setups and scripts:

```
git clone --recursive https://github.com/BoldingBruggeman/metu-2022-workshop.git
cd metu-2022-workshop
bash ./install
``` 

## Testing

If the installation completes successfully, you can verify that GOTM-FABM works by executing the following:

```
cd setups/northsea
~/.local/bin/gotm
```

This should perform a GOTM-FABM-ERSEM simulation for a North Sea site.

View the results using PyNcView:

```
pyncview results.nc
```

## Staying up to date

To update this repository *including its submodules (GOTM, FABM, parsac)*, make sure you are in the `metu-2022-workshop` directory and execute:

```
git pull --recurse-submodules
git submodule update --init --recursive
conda env update -f environment.yml
conda activate metu-bb
bash ./install
```

If you do not use Anaconda, you can skip the two `conda` commands in the above - and do:

```
git pull --recurse-submodules
git submodule update --init --recursive
bash ./install
```

## From iGOTM to GOTM

* Modify `gotm.yaml`:
  * Reduce time step: `time/dt` = 600
  * Activate fabm: `fabm/use` = `true`
  * Additional output: under output/result/variables, remove all items and then add `-source: /*`
  * You may also need to set `fabm/repair_state` to `true` to clip out-of-bound (negative) variable values. But we advise to do this only if necessary: if the biogeochemical model crashed with a variable that is only a little ouyt of bounds, and either you have a reasonably idea why that happened, or you've found that reducing the time step prevents or delays this problem.
* Add `fabm.yaml` by copying one of:
  * `<REPODIR>/extern/ersem/testcases/fabm-ersem-15.06-L4-ben-docdyn-iop.yaml`
  * `<REPODIR>/extern/fabm/testcases/fabm-msi-ergom1.yaml`
* To prescribe additional forcing variables (ERSEM only)
  * in `gotm.yaml`, under `fabm/input`, add:
    ```
    mole_fraction_of_carbon_dioxide_in_air: 414.
    absorption_of_silt: 0.05
    ```
* To prescribe depth-varying initial profiles for pelagic biogeochecical variables:
  * Link BGC variables to data files in `gotm.yaml`, under `fabm/input`. For each variable, add:
    ```
    <VARIABLENAME>:
      method: file
      file: <PATH>
      scale_factor: 1.  # optional
      relax_tau: 1.e15  # optional
    ```
    For ERSEM, you can use the World Ocean Atlas and GLODAP profiles that iGOTM provides. Specifically: phosphate (variable name `N1/p`, file `phosphate.dat`, nitrate (variable name `N3/n`, file `nitrate.dat`), silicate (variable name `N5/s`, file `silicate.dat`), oxygen (variable name `O2/o`, file `oxygen.dat`), total dissolved inorganic carbon (variable name `O3/c`, file `TCO2.dat`).


