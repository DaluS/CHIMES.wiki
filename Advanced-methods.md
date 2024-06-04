# Sensitivity analysis

## CHIMES distribution generation

With CHIMES, running not one but many systems in parallel with distributions of values instead of one is easy. CHIMES integrates distribution generation practically with `chm.generate_dic_distribution`. 

```python
Tests = {'log': {'mu': .5,
                'sigma': .7,
                'type': 'log'},
        'lognormal': {'mu': .2,
                    'sigma': .12,
                    'type': 'lognormal'},
        'log-normal': {'mu': .7,
                    'sigma': .25,
                    'type': 'log-normal'},
        'normal': {'mu': .2,
                'sigma': .12,
                'type': 'normal'},
        'gaussian': {'mu': .2,
                    'sigma': .12,
                    'type': 'gaussian'},
        'uniform': {'mu': .2,
                    'sigma': .25,
                    'type': 'uniform'}, }
data = chm.generate_dic_distribution(Tests, N=1000)
```
Those distributions are:
![image](https://github.com/DaluS/CHIMES/assets/11523050/c33818c6-7f9c-4a50-873e-91d159f487e7)

Those values can easily be used as input for CHIMES

```python
hub=chm.Hub('GK')

### Replace values by distributions of mean "mu", standard deviation "sigma" and type of distribution "lognormal"
input = dict(alpha={'mu': 0.02,
                'sigma': .005,
                'type': 'log'},
         n={'mu': 0.025,
                'sigma': .01,
                'type': 'log'},
         nu={'mu':3,
                'sigma': .05,
                'type': 'log'},
       )
distribs = chm.generate_dic_distribution(input,N=100) # Create the distributions on 100 points
hub.set_fields(**distribs) # Set the distributions into the model 
hub.run() # Run the system with the distributions

chm.Plots.Var(hub,'omega',mode='sensitivity') # display the different simulations of the variable omega (wage share)
chm.Plots.Var(hub,'d',mode='sensitivity') # display the different simulations of the variable omega (debt ratio)

chm.Plots.nyaxis(hub,[['omega','employment'],['d']])
```
![image](https://github.com/DaluS/CHIMES/assets/11523050/7cff048c-bc87-47cc-867e-6b50995905c8)

## Uncertainty

When we run a model, we do so with specific parameters and initial conditions. Typically, those values are calibrated or deduced from a real situation. However, the evaluation can carry uncertainty of measure. How is this uncertainty of measure impacting the rest of the system? 
`run_uncertainty` will generate a distribution for each parameter and initial condition, with the mean value being the one in the system and a standard deviation of x% around this value. This, of course, only works if you have no parallel system already. 

It is a very good tool to verify if your simulation is convincing.

```python
hub=chm.Hub('Lorenz_Attractor')
hub.set_fields(Tsim=50)
hub.run_uncertainty(0.001,N=10) # Run with 1% of uncertainty and 10 simulations
chm.Plots.Var(hub,'x',mode='sensitivity') 
chm.Plots.nyaxis(hub,[['x'],['z']])
```
![image](https://github.com/DaluS/CHIMES/assets/11523050/4ebc15aa-b880-4450-8922-134afc0408be)


### Uncertainty and presets 

Such an approach also works with preset values; you have to run it with uncertainty rather than the traditional run

```python
hub=chm.Hub('GEMMES_Coping2018',preset='TRANSITION') # Preset of a transition dynamics for an economy-climate transition
hub.run_uncertainty(5,N=100)  # Run with 5% of uncertainty and 100 simulations
chm.Plots.Var(hub,'T',mode='sensitivity') # display the different simulations of the variable T (temperature)
chm.Plots.nyaxis(hub,[['omega'],['d']])
```
![image](https://github.com/DaluS/CHIMES/assets/11523050/c4121058-dfc6-4ff9-9684-3ffcd586f34b)

## Sensitivity
Suppose we know that the system is generally sensitive to the input values. In that case, it is important to know which values affect the dynamics to refine this area of the model (endogenization, substitution of logic).

Sensitivity analysis studies how the uncertainty in the output of a mathematical model or system (numerical or otherwise) can be divided and allocated to different sources of uncertainty in its inputs.
Typically, what happens to `Y` if we move `X` by a few per cent? When dealing with complex systems, everything can be connected to everything, making such tasks daunting. 

`hub.calculate_sensitivity` Will :
* Create one clone of your hub per field it's going to make vary (typically, one per parameter and one per differential variable + one for each at the same time)
* Replace the field value with a distribution for each clone $x \to x*(1+ \sigma)$
* Run each clone, then do statistical analyses on the trajectory

The output is a dictionary with each Hub. It is recommended to be used directly as the input of `chm.Plots.Showsensitivity`.

```python
hub=chm.Hub('GK',preset='debtstabilisation',verb=False)
hub.set_fields(eta=0.1)
hub.set_fields(Tsim=80)

# By default, run the sensitivity analysis with a standard deviation of 1% on all parameters
OUT = hub.calculate_sensitivity(
    std=0.01, # Sensitivity analysis with a standard deviation of 1% on all parameters
)
```
![image](https://github.com/DaluS/CHIMES/assets/11523050/72ac78b2-0fa1-428e-a578-b91744793ead)
![image](https://github.com/DaluS/CHIMES/assets/11523050/030f5dc8-67d6-427c-95b4-41a3b0cba4f8)

### Screening 

If you have a model which is too big, you can typically: 
* Reduce the number of keys by adding a list of the inputs that will be impacted. 
* Change the number of systems in parallel `N`
* add a specific standard deviation for each variable. to do set, key = { key1:std1,... } and put no std input in the function. Note that in this case, it is not a sensitivity analysis, specifically as the relative impact is weighted, but is more a quantitative measurement of individual uncertainty
* change distribution type. By default, it is using lognormal (conserve the sign, more logical in % of variation)
* only consider the impact of each element together (as an uncertainty run) or separately, using `combined_run = 'independant'` ,`'additive'` or `True` (for both)
* Reduce the output size if it's taking too much memory through `Noutput`

```python
hub=chm.Hub('GK',preset='debtstabilisation',verb=False)
hub.set_fields(eta=0.1)
# Only look at the sensitivity of the parameters alpha, n, nu and k0, with different variation
OUT = hub.calculate_sensitivity(
    keys = {'alpha':0.01, 'n':0.03, 'nu':0.05,'k1':0.01, 'k2':0.05}, 
    combined_run='independant',
    N = 50,
    Noutput=100 
)
chm.Plots.Showsensitivity(OUT,['omega','employment','d']) # Show the output of the sensitivity analysis for the variables omega, d, Y
```
![image](https://github.com/DaluS/CHIMES/assets/11523050/7f6a28d9-57ab-4304-96f1-8cc814b4bcf1)

# Fragmented runs

It is possible to start a run with certain parameters, then change the values and continue the simulation. 
This method is practical to: 
* Simulate shocks, random or not
* Place the user as a politician who can choose politics based on the system's state every N years and see the outcome.

To do so: 
* Do a run with an explicit number of steps
* Change the value using `set_fields` with `noreset=True`
* Continue your run; if you do not precise the number of steps, it will go until the end

```python
hub=chm.Hub('GK')
hub.run(steps=500,verb=False)
R=hub.get_dfields()
delta=R['delta']['value'][0,0,0,0]
hub.set_fields(**{'delta':delta*10},noreset=True)
hub.run()
hub.plot(filters_units=['','Units','y'],separate_variables={'':['pi','kappa']},title='depreciation shock')
chm.Plots.XYZ(hub,'employment','omega','d')
```
![image](https://github.com/DaluS/CHIMES/assets/11523050/acf5982c-e494-4783-a003-9e64125b710f)
![image](https://github.com/DaluS/CHIMES/assets/11523050/de57f154-a77e-496e-a66f-25bbd181e81f)

```python
### Multiples random shocks

import numpy as np
hub=chm.Hub('Goodwin_example',verb=False)

################################
currentvalues = {
    'delta':0.05,
    'nu':3,
    'alpha':0.02,
    'n':0.025,
}

stepmaxsize = 10
stepminsizse = 1

relativevariation = 0.1

################################

itot=0
while 1:
    morestep = np.random.randint(stepminsizse,stepmaxsize)
    itot+=morestep
    if itot > 998:
        break
    else:
        hub.run(steps=morestep,verb=False)

    for k,v in currentvalues.items():
        currentvalues[k]*= np.random.normal(1,relativevariation)

    hub.set_fields(**currentvalues,
                   noreset=True,verb=False)

hub.run()
hub.plot(filters_units=['','Units','y'],
         title='Chocs')
chm.Plots.XY(hub,'omega','employment',title='Chocs')
```
![image](https://github.com/DaluS/CHIMES/assets/11523050/c3dcef97-63a3-428e-988f-ea8df1de02c2)
