
## CHM get 

CHIMES can gather many elements and make them interact. Some are composed of others types! For example, a model is composed of fields, and a run can be saved as a file that you can reuse, and plot its results. 
By default, CHIMES give you the following objects: 
* **fields** Any quantity that can exist in the system: temperature, debt, size, efficiency... With all its attributes. You can use those (recommended) and add your own when relevant
* **functions** Logics that are often found in models to link some fields to others in term of values
* **models** The most important one ! Models are linking fields with logics (functions), explain why one would do so and the typical plots and values you should use with it. CHIMES is made for models. You can use the existing one, create your own and couple models. Once they are loaded in the Hub, you can modify all their values
* **model_documentation** As many information as you can need to understand a model
* **saves** files of saved run using a models, in which you changed values, made simulations...
* **config** an ensemble of parameters that change the behavior of the library itself (for advanced users only)
* **plots** homebrewed plots to display your simulations 
* **operators** pieces of functions useful when you create a multisectoral or multiregional models 

Depending on your level, we recommend you know how to use the following:

* **users** should know `get_available_models()`, `get_model_documentation(modelname)`
* **advanced user** should know `get_available_plot()`, `get_available_save()`
* **modeler** should know `get_available_functions()`, `get_available_fields()`
* **advanced modeler** should know `get_available_operators()`
* **power-user** should know `get_available_config()`

### Models

Models are the core of CHIMES. They are the dynamical systems that are simulated.
A model is a set of equations written in a Python file and read by the library. 
As a use, you do not have to write your model; you can load the existing one. 

At first glance, you can check `chm.get_available_models()` to see which models are available. This function gives you the data frame of a model with a short description you can put in the hub. 

You can also get the full description of the model with `chm.get_model_documentation(modelname)`

Once you know which model you want to explore, do `hub=chm.Hub(modelname)` to create a hub with this model, and continue the exploration.

If you want to include your own model files, you have to change the model private folder in `chm.config` (see below)

```python
chm.get_available_models() #You have a filter on the top-right to check keywords you like!
```

```python
chm.get_model_documentation('Goodwin_example') # more documentation
```

### Fields

Fields, such as temperature or price, can be used in models. 
Most are defined in the library, but some are defined in models: 
    You can use those in the library without adding details, and they will be automatically loaded (units, symbols, default values, etc.).
    If you use your own fields, you need to add their property in the model file (see the template)

Retrieves all fields in CHIMES along with their units, default values, and additional information.
This function loads the library of fields, and if exploreModels is True, all fields are defined inside each available model. 

```python
chm.get_available_fields(exploreModels=True) 
```

### Config

The config element contains customization elements for the library, allowing you to change its global behaviour, folders, verbosity, warnings, accepted entries, etc. It is not something you should modify first, but it should remain accessible.  
* To know more about the config variables, their current values, and their possible values, use `chm.get_available_config()` or `config.get()`
* To get one variable current value `chm.config.get_current(valuename)`
* To change a value, use `chm.config.set_value(key,value)` or  `chm.config.set_value(**{key:value, [...] })`
* To see what customization values are currently taken into account, use `chm.config.read_local_config()` 
* To reset customized values, use `chm.config.reset(key)` or  `chm.config.reset([list of keys, ...])` or `chm.config.reset('all')`

```python
chm.get_available_config()
```

### Plots

CHIMES contains an ensemble of plots based on matplotlib or plotly, made for local formalism. 
Each has been developed to show specific aspects of your runs, some model properties, or to represent additional toolbox calculations. 

To know which plot is available, use `chm.get_available_plots()`

Once you know which plot you want to consider, use `chm.Plots.PLOTNAME(hub, **ARGUMENTS )` with the ARGUMENTS from the plot docstring. 

The structure of the arguments will always be : 
* Variables, keys, and filters that are considered
* indexes about region, parallel system, time 
* special properties of the plot activated through flags
* titles and decorators 

You can always do `chm.Plots.PLOTNAME?` to see more information, check the tutorial file on plots, or use `chm.get_plot_documentation(plotname)`

```python
chm.get_available_plots()
```
```python
chm.get_plot_documentation('Sankey')
```

### Functions

The function library contains a set of functions that can be used in the logic of the models. 
Models can contain other functions than those in the library, but they are not listed here.
To use one of those functions in your model, do `from chimes._models import Funcs` and then `key : Funcs.category.functionname`

```python
chm.get_available_functions()
```

### Operators

Operators are special operations that can be introduced in model creations that use the tensorial dimensions on the resolution. 
They are useful for multi-regional (PDE, Network) and multi-agent/multi-sectoral models. You can create your own or use those. 

```python
chm.get_available_operators()
```

## Hub 

The `Hub` class is a central object for the user, providing an interface to interact with a given model.
Given a model name, the `Hub` class loads the model file and retrieves its logics, presets, and associated values. 
It performs tasks such as :
* executing local models coupling operation in the `_model_MODELNAME.py` file, 
* identifying parameters, state variables, and differential variables, 
* finding their associated properties (definitions, units, values...), 
* determining an order of calculation.

Users can: 
* access fields for value modification, 
* the structure and properties in the model, 
* perform simulations, 
* Create plots
* conduct deeper analysis
* save the model


A `hub` has many introspection methods that return formatted data that can be called as `hub.get_[...]`


Here is the resume of everything in this tutorial

In most situations, the `get_summary()` method should cover your needs. 
It covers the flags of the system, their preset names, and fields by category with their attributes. As we will see after, get_summary displays the last value of the simulation when a run has been done.
```
hub=chm.Hub('modelname')      # CHIMES object that you can use to interact with a model
hub.get_summary()             # Basic General informations
hub.get_fieldsproperties()    # dataframe description of fields
hub.get_Network()             # network visualisation of the model
hub.get_presets()             # display a table of the presets
hub.get_supplements()         # display a table of the supplements
hub.get_dfields()             # dictionnary of all fields properties
hub.dfields_as_reverse_dict() # classified by eqtypes
hub.get_dvalues()             # dictionnary of time evolving values after a run
hub.dataframe()               # fields values as multi-index dataframe
hub.get_dimensions()          # return the fields that change tensor dimensions  
hub.get_multisectoral()       # return fields classed by their tensor dimensions 
hub.dflags                    # status of the model
hub.dfunc_order               # order of the functions resolution
hub.dmisc                     # miscelaneous information
hub.dmodel                    # What is read from the model file
```


Depending on your level, we recommend the following: 

* **users** should know `hub=chm.Hub('modelname')`, `hub.get_summary()`, `hub.plot()`, `hub.set_fields()` (basic use), `hub.dvalues()`
* **advanced user** should know `hub.get_Network() `, `hub.get_fieldsproperties()`, `hub.get_preset()`, `hub.set_fields()` (advanced use), `hub.dfields()`
* **modeller** should know `hub.get_supplements`, `hub.dflags`, `hub.dfunc_order`, 
* **power-user** should know `hub.dmodel`

#### Method by method

##### Summary

```python
hub.get_summary()
```

Gives you a text version of everything in the model. Here is an example of the model ["Lorenz Attractor"](https://github.com/DaluS/CHIMES/blob/devel/models/EXAMPLES/_model_Lorenz_Attractor.py)

```
############################################################
####################      SUMMARY       ####################
############################################################
Model       : Lorenz_Attractor
Lorenz Chaotic Attractor: Butterfly effect!
File        : c:\Users\Paul Valcke\Documents\GitHub\CHIMES\tests\..\models\EXAMPLES\_model_Lorenz_Attractor.py
#################### Fields ####################
statevar        002 ['distance1', 'distance2']
differential    004 ['x', 'y', 'z', 'time']
parameters      004 ['lor_sigma', 'lor_rho', 'lor_beta', 'Nprod']
#################### Presets ####################
     Canonical example  : Chaotic attractor around two equilibrium, for those parameter values
          BeginEQ1      : Begins at the first equilibrium
#################### Flags ####################
run            : [0, 0]
cycles         : False
sensitivity    : False
derivative     : False
convergence    : False
multisectoral  : False
multiregional  : False
Parrallel      : False
reinterpolated : False
#################### Time vector ####################
Tsim                100                 Total simulated time
Tini                0                   Initial time for simulations
dt                  0.1                 solver timestep
nt                  1000                Number of timestep
#################### Dimensions ####################
nx                  1                   Number of system in parrallel
nr                  1                   Number of regions interconnected
Nprod               1                   Name of productive sectors


############################################################
####################       fields       ####################
############################################################
 
Model param.   sector         value          units          group          definition     
-------------  -------------  -------------  -------------  -------------  -------------  
lor_sigma                     10.000                                       Prandtl number 
lor_rho                       28.000                                       Rayleigh number
lor_beta                      2.667                                        Geometric factor

differential  sector  source                  initial    units  definition                        comment                Auxilliary
------------  ------  ----------------------  -------    -----  --------------------------------  ---------------------  ----------
x                     lor_sigma * (y - x),    0.200             rate of convection                reduced-form dynamics  False     
y                     x * (lor_rho - z) - y,  0.130             horizontal temperature variation  reduced-form dynamics  False     
z                     x * y - lor_beta * z,   0.210             vertical temperature variation    reduced-form dynamics  False     
time                  1.,                     0.000      y      Time vector                       dt/dt=1, time as ODE   True      

statevar   sector  source                                                                                                      initial    units      definition  comment                        Auxilliary
---------  ------  ----------------------------------------------------------------------------------------------------------  -------    ---------  ----------  -----------------------------  ----------
distance1          np.sqrt((x-np.sqrt(lor_beta*(lor_rho-1)))**2 + (y-np.sqrt(lor_beta*(lor_rho-1)))**2 + (z-(lor_rho-1))**2),  29.260     undefined              distance to the equilibrium 1  True      
distance2          np.sqrt((x+np.sqrt(lor_beta*(lor_rho-1)))**2 + (y+np.sqrt(lor_beta*(lor_rho-1)))**2 + (z-(lor_rho-1))**2),  29.451     undefined              distance to the equilibrium 2  True      
==============================
```
