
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

```bash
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

```bash
git pull --recurse-submodules
git submodule update --init --recursive
conda env update -f environment.yml
conda activate metu-bb
bash ./install
```

If you do not use Anaconda, you can skip the two `conda` commands in the above - and do:

```bash
git pull --recurse-submodules
git submodule update --init --recursive
bash ./install
```

# From iGOTM to GOTM-FABM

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
    ```yaml
    mole_fraction_of_carbon_dioxide_in_air: 414.
    absorption_of_silt: 0.05
    ```
* To prescribe depth-varying initial profiles for pelagic biogeochecical variables:
  * Link BGC variables to data files in `gotm.yaml`, under `fabm/input`. For each variable, add:
    ```yaml
    <VARIABLENAME>:
      method: file
      file: <PATH>
      scale_factor: 1.  # optional
      relax_tau: 1.e15  # optional
    ```
    For ERSEM, you can use the World Ocean Atlas and GLODAP profiles that iGOTM provides. Specifically: phosphate (variable name `N1/p`, file `phosphate.dat`, nitrate (variable name `N3/n`, file `nitrate.dat`), silicate (variable name `N5/s`, file `silicate.dat`), oxygen (variable name `O2/o`, file `oxygen.dat`), total dissolved inorganic carbon (variable name `O3/c`, file `TCO2.dat`).

# A new phytoplankton model

```Fortran
#include "fabm_driver.h"

module jorn_phyto

   use fabm_types

   implicit none

   private

   type, extends(type_base_model), public :: type_jorn_phyto
      ! Add variable identifiers and parameters here.
      type (type_state_variable_id) :: id_n, id_p
      type (type_dependency_id) :: id_par
      real(rk) :: w, mu
   contains
      procedure :: initialize
      ! Reference model procedures here.
      procedure :: do
   end type

contains

   subroutine initialize(self, configunit)
      class (type_jorn_phyto), intent(inout), target :: self
      integer,                          intent(in)            :: configunit
 
      ! Register model parameters and variables here.
      call self%get_parameter(self%w, 'w', 'm d-1', 'vertical velocity', default=0._rk)
      call self%get_parameter(self%mu, 'mu', 'd-1', 'max growth rate', default=1._rk)
      call self%register_state_variable(self%id_n, 'n', 'mmol N m-3', 'nutrient')
      call self%register_state_variable(self%id_p, 'p', 'mmol N m-3', 'phytoplankton', vertical_movement=self%w/86400)
      call self%register_dependency(self%id_par, standard_variables%downwelling_photosynthetic_radiative_flux)
   end subroutine initialize

   subroutine do(self, _ARGUMENTS_DO_)
      class (type_jorn_phyto), intent(in) :: self
      _DECLARE_ARGUMENTS_DO_
      
      real(rk) :: n,p,r,par
      _LOOP_BEGIN_
         _GET_(self%id_n, n)
         _GET_(self%id_p, p)
         _GET_(self%id_par, par)
         r = self%mu/86400 * n/(n+2._rk) * par/(par+10._rk) * p - 0.05_rk/86400 * p
         _ADD_SOURCE_(self%id_p, r)
         _ADD_SOURCE_(self%id_n, -r)
      _LOOP_END_
   end subroutine do

end module
```

with `fabm.yaml`:

```yaml
instances:
  foo:
    model: jorn/phyto
    initialization:
      n: 5
      p: 0.01
    parameters:
      w: -1
      mu: 1
```

# Parsac on a cluster

## Without queuing system

You can use the following bash script to run on multiple nodes:

```bash
nodes="machine1 machine2"

export PYTHONUNBUFFERED=TRUE

# Generate secret for Parallel Python authentication between server and client
secret=`cat /dev/urandom | tr -cd 'a-f0-9' | head -c 32`

# Pick IP port for Parallel Python communication (IANA: use 49152 to 65535 for dynamic/private ports)
port=`python -c 'import random; print(random.randint(49152,65535))'`

echo Starting ppserver on $nodes
nodelist=""
for machine in $nodes
do
  nodelist="$nodelist,$node:$port"
  ssh machine conda activate metu-bb && nohup ppserver -t 3600 -s $secret -p $port -r > ./nohup.out 2> ./nohup.err &
done

# The syntax below assumes the system where this script runs is either (a) not meant to run jobs itself, or (b) already part of $nodes
parsac calibration run --ppservers $nodelist --ncpus 0 --secret=$secret <XML>
```

## With SLURM

```
#!/bin/bash
#SBATCH --account=tra21_seamless
#SBATCH --partition=g100_usr_prod
#SBATCH --nodes=4
#SBATCH --ntasks-per-node 1
#SBATCH --cpus-per-task 48
#SBATCH --time=01:00:00
#SBATCH --output=%j.out
#SBATCH --error=%j.err

conda activate seamless-bb
export PYTHONUNBUFFERED=TRUE

# Generate secret for Parallel Python authentication between server and client
secret=`cat /dev/urandom | tr -cd 'a-f0-9' | head -c 32`

# Pick IP port for Parallel Python communication (IANA: use 49152 to 65535 for dynamic/private ports)
port=`python -c 'import random; print(random.randint(49152,65535))'`

# run the servers
echo Starting ppserver on $SLURM_JOB_NODELIST:$port
srun --output %j-%3t.out --error %j-%3t.err ppserver -w $SLURM_CPUS_PER_TASK -t 3600 -s $secret -p $port -r &

hostnames=`scontrol show hostnames $SLURM_JOB_NODELIST | sed -z 's/\n/:'"$port"',/g'`
echo Host names provided to parsac: $hostnames

# launch the parsac job
echo Starting parsac
parsac sensitivity run --ppservers $hostnames --ncpus 0 --secret=$secret northsea_sa.pickle
echo Done
```