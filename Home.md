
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
conda activate eat
bash ./install
```

If you do not use Anaconda, you can skip the two `conda` commands in the above - and do:

```
git pull --recurse-submodules
git submodule update --init --recursive
bash ./install
```