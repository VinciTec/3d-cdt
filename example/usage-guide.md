# Usage guide
This is a guide written by an end user (Jesse van der Duin) trying to reverse engineer
the meaning of parameters, functions, etc. This means there could be mistakes.

## Compiling and running
The simulation is compiled by running `make` in the parent directory, which creates the `3dcdt.x`
executable. To run a simulation create a configuration file and run `./3dcdt.x config.dat`

## Input configuration
The configuration is a `.dat` file containing the following entries:
```
k0				5.0
k3				1.703
genus			0
targetvolume	3000 
target2volume	1000
volfixswitch	0
seed			1
outputdir		out
fileid			k5.0-T3-V4k-g0-s3
thermalsweeps	1000
measuresweeps	1000
ksteps			1000
strictness		3
v1				1
v2				1
v3				1
infile			geometries/sample-g0-T3.cdt
outfile 		geometries/conf-k5.0-T3-V4k-g0-s3.cdt
```
- `k0`: $k_0$ parameter of the lattice action
- `k3`: starting $k_3$ parameter of the lattice action, which is tuned to criticality
- `genus`: the genus of the spatial slices (I thought this would be fixed by the initial geometry)
- `targetvolume`: target 3-volume (or 31-volume) used for volume fixing
- `target2volume`: volume used to measure spatial slice observables on
- `volfixswitch`: used to select volume fixing for N_31 (=0) or all N_3 (=1)
- `seed`: seed for the simulation (at the moment not for observable randomness I believe)
- `outputdir`: directory path to output measurement results
- `fileid`: fileid to use in output files
- `thermalsweeps`: number of sweeps for thermalization (while the system is tuning)
- `measuresweeps`: number of sweeps for measurements
- `ksteps`: The number of 1k=1000 steps that are taken per sweep
- `strictness`: flags for the degree of degeneracy that is allowed
    - 0 allows all types of degeneracies (also tadpoles)
    - >= 3 is the strictest, so combinatorial ensemble
    - Intermediates allow different types of degeneracies,
      which are not completely clear to me.
- `v1`: ratio of add/remove (26/62) moves
- `v2`: ratio of flip (44) moves
- `v3`: ratio of shift/ishift (23/32) moves
- `infile`: The starting input geometry file
- `outfile`: Output geometry that is updated throughout the simulation

## Input file
There is a python script to create an initial triangulation to start the simulation from.
Run as
```
python3 3dcdt_gen_init.py <g> <T> <outfile>
```
Where `g` refers to the genus, `T` the number of timeslices,
and `outfile` is the file to store this in.

## Export format
```
1  # Indicates well-orderedness (i.e. vertices are opposite neighbours and increasing time ordering)
N0
t(v_0)
t(v_1)
|
t(v_N0)
N0
N3
v_0(s_0)
v_1(s_0)
v_2(s_0)
v_3(s_0)
nbr_0(s_0)
nbr_1(s_0)
nbr_2(s_0)
nbr_3(s_0)
v_0(s_1)
v_1(s_1)
|
nbr_2(s_N0)
nbr_3(s_N0)
N3
```