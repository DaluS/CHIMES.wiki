**Table of contents**<a id='toc0_'></a>    
- [Introduction: Networks](#toc1_1_)    
  - [What plots are accessible in the system ?](#toc1_2_)    
  - [Implict plot access: hub.plot, hub.plot_preset, hub.supplements...](#toc1_3_)    
  - [Illustration plot by plot](#toc1_4_)    
    - [Var](#toc1_4_1_)    
    - [Byunits](#toc1_4_2_)    
    - [nyaxis](#toc1_4_3_)    
    - [XY](#toc1_4_4_)    
    - [XYZ](#toc1_4_5_)    
    - [Sankey](#toc1_4_6_)    
    - [Repartition](#toc1_4_7_)    
  - [Write your own plots !](#toc1_5_)    
    - [Recommendation](#toc1_5_1_)    
    - [Insert your plot in the structure](#toc1_5_2_)    

## <a id='toc1_2_'></a>[What plots are accessible in the system ?](#toc0_)

CHIMES comes with an ensemble of plots that you can use directly through the hub, with minimal manipulation. You can get the figure as an object to later improve it, or simply display it. 
Some plots are linked or will adapt to special types of runs (uncertainty, cycles analysis...), often automatically doing the additional analysis when required. 

```python
chm.get_available_plots()
```

use chm.get_plot_documentation(plotname) for full docstring
|                        | short description                                                                                                                                    | signature                                                                                                                                                                                                                                                                |
|:-----------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| PhaseSpace             | Given that X and Y are differential variable, show a vector map of the plane X,Y showing the direction of the trajectory`                            | (hub, x: str = 'omega', y: str = 'employment', width: str = '_speed', color: Union[str, bool] = 'g', xlim: list[int, int] = [0, 0.99], ylim: list[int, int] = [0, 0.99], title: bool = 'Test', idx=0, Region=0, returnFig=False)                                         |
| Sankey                 | Represent the evolution of flows in the system with a scale and time slider.                                                                         | (nodes: dict, Links0: list, time: numpy.ndarray, Units: str = '', title: str = '', Scale: numpy.ndarray = False, returnFig: bool = False) -> plotly.graph_objs._figure.Figure                                                                                            |
| Showsensitivity        | Plot part of a sensitivity analysis in CHIMES from `hub.run_sensitivity()`                                                                           | (OUT: dict, vars: Union[list, str], titlevariation: str = '', returnFig: bool = False)                                                                                                                                                                                   |
| Var                    | Generate a plot for a single variable with optional cycles analysis and sensitivity.                                                                 | (hub, key: str, mode: str = False, log: bool = False, idx: Union[int, str] = 0, Region: Union[int, str] = 0, tini: int = False, tend: int = False, title: str = '', returnFig: bool = False)                                                                             |
| XY                     | 2D-phasespace plot (x,y), with the curve color being determined by the value of 'color'.                                                             | (hub, x: str, y: str, color='time', scaled=False, idx=0, Region=0, tini=False, tend=False, title='', returnFig=False)                                                                                                                                                    |
| XYZ                    | Plot a 3D curve, with a fourth field as the color of the curve.                                                                                      | (hub, x, y, z, color='time', idx=0, Region=0, tini=False, tend=False, title='', returnFig=False)                                                                                                                                                                         |
| byunits                | Show all variables, with each unit on a different axis.                                                                                              | (hub, filters_key=(), filters_units=(), filters_sector=(), separate_variables={}, lw=1, idx=0, Region=0, tini=False, tend=False, title='', returnFig=False)                                                                                                              |
| byunits_plotly         | Plotly version of plot_by_units. Wrap of Stephen's plotly code.                                                                                      | (hub, filters_key=(), filters_units=(), filters_sector=(), separate_variables={}, lw=1, idx=0, Region=0, tini=False, tend=False, title='', returnFig=False)                                                                                                              |
| compare_hubs           | Compare multiple Hubs, parrallel runs of a hub or different regions of a Hub                                                                         | (hubs, variables=(), x='time', idx=True, region=True, tini=0, tend=-1, lw=1, title='', returnFig=False)                                                                                                                                                                  |
| convergence            | Visualize the convergence of a simulation in a 3D phase space.                                                                                       | (hub, finalpoint: dict, showtrajectory=False, returnFig=False)                                                                                                                                                                                                           |
| cycles_characteristics | Plot the frequency and harmonicity characteristics for each cycle found in the system.                                                               | (hub, xaxis='omega', yaxis='employment', ref='employment', type1='frequency', normalize=False, Region=0, title='', returnFig=False)                                                                                                                                      |
| nyaxis                 | Create a Plotly figure with multiple y-axes for a CHIMES simulation. It is a practical way to display variables that have different units or scales. | (hub, y: List[List[str]] = [[]], x: str = 'time', log: Union[str, List[str]] = 'linear', idx: Union[str, int] = 0, Region: Union[str, int] = 0, tini: int = False, tend: int = False, title: str = '', lw: float = 2, sensitivity: bool = True, returnFig: bool = False) |
| repartition            | Temporal visualization of a composition, recommended for use on stock-flow consistency and budget repartition.                                       | (hub, keys: list, sector='', sign='+', ref='', stock=False, refsign='+', removetranspose=False, title='', idx=0, Region=0, tini=False, tend=False, returnFig=False)                                                                                                      |


## <a id='toc1_1_'></a>[Introduction: Networks](#toc0_)

Traditional in the dynamical systems, one can vizualise a model with a causal network. The color code is: 
* Blue: parameters
* Red: differential variables
* Yellow: State variables 

When you highlight a field, you will get all his properties aside. Explore a model with that !

Network are generated in html, you can find the files in `docs/Networks` as `MODELNAME.html`. It should automatically open in your browser

```python
hub=chm.Hub('Goodwin_example',verb=False)
help(hub.get_Network)
hub.get_Network() # Will display the network with all fields that are not auxilliary
# hub.get_Network(auxilliary=True) # Will in this example add the auxilliary fields, here `g` the growth rate
# hub.get_Network(filters=('p')) # Remove the price
# hub.get_Network(params=False) # Will remove the parameters
```