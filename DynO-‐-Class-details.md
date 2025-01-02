Class `DynO` has everything needed to add experimental data and suggest a new trajectory.

Import the class using:
`from DynOpt.dyno import DynO`

# Input
## Mandatory
- `var_names`: (d,) list of input parameters' names, being d the domain dimensionality
- `domain`: (d,2) numpy array of domain limits (min,max)
- `dtSampling`: sampling interval

## Optional
- `KXmax`: (d,) numpy array of maximum speed of variation parameter; default is 0.3 for all variables
- `IntegralSample`: [(d,) list] booleans, `True` to indicate that a variable should be integral-averaged; default is `False` for all variables
- `kernel`: expression for the GP kernel from SKLearn; deafult is anisotropic Matern + noise
- `repulsion`: initial repulsion factor; default is 0.1
- `repulsion0_decay`: speed of repulsion factor decrease; default is 1.05
- `SamplVratio`: volume between reactor inlet and sampling point divided by the volume of the reactor; default is 1 (sampling at the outlet of the reactor)
- `no_tau_to_SS`: for steady conditions, time to wait to reach steady state divided by residence time; default is 3



# Class methods
- `X0, delta, period, phase, texp, NS, tSampl, XSampl = DynO.SuggestInit(period_ratio=2, exploration=1)`: suggests an initilization Lissajous curve, exploring the whole design space (for smaller exploration one can set a value `exploration<1`); returns the trajectory parameters `X0, delta, period, phase` [(d,) numpy arrays], the dynamic experiment time `texp` (excluding the initila time to reach steady state), the number of samples `NS` sampled every `dtSampling` (provided in the `DODO` call), the sampled times `tSampl` and sampled variables `XSampl`, effectively **updating** the current theoretical trajectory parameters.

- `DynO.AddExp(X0, delta, period, phase, texp)`: **updates** the current theoretical trajectory parameters `X0, delta, period, phase` [(d,) numpy arrays] for the selected dynamic experiment time `texp`.

- `tSampl, XSampl, XInst, ObjSampl, SScompare = DynO.AddData(csv_path, is_eff=False)`: adds the effective (not instantaneous) dataset from the .csv file with path `csv_path` reporting time (first column in the file) and objective (last column in the file) of the last trajectory added; the file can also contain (second to penultimate columns in the file) the instantaneous values of the parameters or their effective value (set `is_eff=True` in this case); **returns** the sampled times `tSampl` [(Np,) numpy array], the effective and instantaneous variables `XSampl` and `XInst` [(Np,d) numpy arrays], the sampled objective `ObjSampl`, and the vector of comparison with steady-equivalent data `SScompare` [(4,) numpy array] which has values [dynamic experiment total time, steady-equivalent total experimental time, dynamic experiment reagents volume used divided by reactor volume, steady-equivalent reagents volume used divided by reactor volume]; this method automatically adds a unit to the iteration counter and updated the GP parameters.

- `DynO.RefitGP()`: refits the GP using all the data added, that is, **updates** the kernel hyperparameters.

- `X0, delta, period, phase, texp, NS = DynO.CalculateNewTrajectory(NS_guess=None, dtS_guess=None)`: computes the new trajectory in the design space based on the GP acquisition for fictitious `NS_guess` sample points having a sampling time of `dtS_guess` (if not provided, these are computed automatically); **returns** the new trajectory parameters `X0, delta, period, phase` [(d,) numpy arrays], the dynamic experiment time `texp` (excluding the initial time to reach steady state) and the number of samples `NS` sampled every `dtSampling` (provided in the `DynO` call).

- `DynO.PlotTrajectory(tSampl=[], XSampl=[], XInst=[], ObjSampl=[], PlotEI=False, PlotUCB=False, Verbose=True)`: creates the output **plots** for the last sampled trajectory. The effective trajectory `XSampl` [(Np,d) numpy array] at time `tSampl` [(Np,) numpy array] provided an objective value `ObjSampl` [(Np,) numpy array], while the instantaneous trajectory is `Xinst` [(Np,d) numpy array]. If called with no trajectory arguments, it plots the last theoretical trajectory. Plots the trajectory over time and the estimated objective and standard deviation. `PlotEI` and `PlotUCB` are booleans (default `False`) to plot the expected improvement and upper confidence bound, respectively, if d=2. `Verbose` is a boolean (default `True`) to write additional info about optima.

- `criteria = DynO.CheckConvergence(Verbose=True)`: **returns** the values of the four convergence criteria `criteria` [(4,) list] of booleans and possibly an estimate of regret if composite criteria are met.




# Useful class variables
- `X0`, `delta`, `period`, `phase`: current trajectory parameters [(d,) numpy arrays].
- `GP`: gaussian process [SKLearn `GaussianProcessRegressor`].
- `best_X_estim_hist`, `best_obj_estim_hist`, and `best_obj_std_estim_hist`: history of the GP-estimated optimum location [(d,) numpy array], value, and standard deviation, respectively.
- `best_X_hist` and `best_obj_hist`: history of measured best objective location [(d,) numpy array] and value, respectively.
- `SSCompare_hist`: history of the `SSCompare` values.
- `iter`: iteration counter.