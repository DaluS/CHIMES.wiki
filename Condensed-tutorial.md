You can check [this file](https://github.com/DaluS/CHIMES/blob/devel/docs/Tutorials/00_Condensed_Tutorial.ipynb), which is the `.ipynb` version of it! 
It will have a much better output format with interactive tables and graphs. 

**The rendered output in this document is an example of what you can have. It will depend on the library content when you load it. 

## get methods

Chimes (chm) has multiple methods to explore what is available. Typically with `get_available` methods (use tab or ? to have more information)


```python
chm.get_available_models() # List of available models
```

|                          | Folder                   | Short Documentation                                                          | Keywords                                                                              | Preset                                                         | Local file   |
|:-------------------------|:-------------------------|:-----------------------------------------------------------------------------|:--------------------------------------------------------------------------------------|:---------------------------------------------------------------|:-------------|
| CHI                      | Core                     | Human-Capital Instability: Causal core                                       | []                                                                                    | ['default']                                                    | False        |
| Climate_3Layers          | Core                     | This is a 3-Layer CLimate model, that gives temperature anomaly.             | ['Climate', 'Module', 'Emission', 'Temperature']                                      | ['default', 'dirac']                                           | False        |
| GK                       | Core                     | Goodwin-Keen model: savings-investment dynamics with                         | ['Goodwin', 'Toy-model', 'Debt', 'Crises']                                            | ['default', 'debtcrisis', 'debtstabilisation']                 | False        |
| E-CHIMES                 | ECHIMES                  | Economic Core for multisectoral models                                       | []                                                                                    | ['Goodwin', '2Goodwin', '5Goodwin', 'SimpleBi', 'SimpleTri']   | False        |
| E-CHIMES0                | ECHIMES\NotIncorporated  | Economic Core for multisectoral models                                       | []                                                                                    | ['Goodwin', '2Goodwin', '5Goodwin', 'SimpleBi', 'SimpleTri']   | False        |
| _CESprod                 | ECHIMES\NotIncorporated  | Transform production function to a CES                                       | []                                                                                    | ['preset0']                                                    | False        |
| Attractor1D              | EXAMPLES                 | Stochastic movement in a two-relative equilibrium potential                  | ['stochastic', 'Documentation', '']                                                   | []                                                             | False        |
| Goodwin_example          | EXAMPLES                 | A Goodwin model of an economy. Independant model file                        | ['Tutorial', 'Documentation', 'Goodwin', 'Economics', 'Oscillations', 'Monosectoral'] | ['startatequilibrium', 'Farfromequilibrium', 'Parrallel runs'] | False        |
| Goodwin_example_short    | EXAMPLES                 | Goodwin model with minimal formalism                                         | []                                                                                    | []                                                             | False        |
| Lorenz_Attractor         | EXAMPLES                 | Lorenz Chaotic Attractor: Butterfly effect!                                  | ['stochastic', 'Documentation', 'chaos', 'attractor']                                 | ['Canonical example', 'BeginEQ1']                              | False        |
| PDE-Diffusion            | EXAMPLES                 | Spatial Diffusion Dynamics using Partial differential equations              | ['PDE', 'Phyics', 'Tutorial']                                                         | ['Basic']                                                      | False        |
| TUTORIAL                 | EXAMPLES                 | Highly commented Template to write your model. This is the short description | ['a list of relevant elements for classification', 'Documentation', 'Tutorial']       | ['preset0']                                                    | False        |
| _EXTERNALCOUPLING        | Extension                | Homemade API for external coupling, on a dummy model                         | []                                                                                    | ['preset0']                                                    | False        |
| GEMMES_Coping2018        | Gemmes                   | GEMMES 2018 : GK + Climate                                                   | []                                                                                    | ['BAU', 'BAU_DAM', 'TRANSITION']                               | False        |
| 3Capital                 | ICED                     | Energy (Green-Brown) + Output (Grey) Capital model with market allocation    | ['module', 'capital', 'investment', 'decarbonation']                                  | ['default']                                                    | False        |
| ICED                     | ICED                     | Inequality-Carbon-Energy-Dynamics                                            | ['module', 'capital', 'investment', 'decarbonation']                                  | ['default']                                                    | False        |
| Aizawa_Attractor         | Miscellaneous            | Aizawa Chaotic Attractor                                                     | ['stochastic', 'Documentation', 'chaos', 'attractor']                                 | ['plots']                                                      | False        |
| Halvorsen_Attractor      | Miscellaneous            | Halvorsen Chaotic Attractor                                                  | ['stochastic', 'Documentation', 'chaos', 'attractor']                                 | ['plots']                                                      | False        |
| Rossler_Attractor        | Miscellaneous            | Rossler Chaotic Attractor                                                    | ['stochastic', 'Documentation', 'chaos', 'attractor']                                 | ['plots']                                                      | False        |
| stochastic               | Miscellaneous            | Stochastic dynamics                                                          | []                                                                                    | ['Onevar', '10']                                               | False        |
| _EXTERNALCOUPLING_Matter | Miscellaneous            | Template to write your model. This is the short description                  | []                                                                                    | ['preset0']                                                    | False        |
| Agents_Vicsek            | Miscellaneous\Agents     | Movement synchronization                                                     | []                                                                                    | ['synchronisation', 'TooNoisy', 'LowSync']                     | False        |
| DoublePendulum           | Miscellaneous\Attractors | Double Uniform Pendulum Chaotic Dynamics                                     | []                                                                                    | ['default']                                                    | False        |
| PDE-Waves                | Spatial                  | Wave propagation with convection and diffusion in 1D                         | []                                                                                    | ['Basic']                                                      | False        |


```python
chm.get_model_documentation('Lorenz_Attractor') # more documentation
```



## Hub to load a model

The Hub is the object to manipulate a model (equations, presets, plots associated to it...)


```python
hub=chm.Hub('Lorenz_Attractor',verb=True) # Load a model
```


```python
hub.get_summary() # All informations about a model
```


```python
hub.run() # Do a simulation on 100 years
```


```python
hub.plot(tini=200,tend=400) # Plot the results between two iterations number
```


```python
hub.set_fields(dt=0.01,Tsim=40) # Change the time step a the simulation duration
hub.run()
chm.Plots.XYZ(hub,'x','y','z',color='distance2') # Plot the 3D trajectory with the plots in `chm.Plots`
```


```python
chm.get_available_plots()
```


```python
chm.get_plot_documentation('XYZ')
```


```python
hub.set_fields(sigma=10,rho=28,beta=8/3,x=0,y=10,z=0.01) # Change the parameters
hub.run()
```


```python
hub.plot()
```


```python
hub.get_Network(params=True,auxilliary=True)
```


```python
hub.get_presets() # List of available presets
```


```python
hub.get_supplements() # List of available supplements
```


```python
hub=chm.Hub('Lorenz_Attractor','BeginEQ1') # Load a model with a preset
hub.run()
hub.plot_preset() # Plot the results with the preset
```


```python
hub=chm.Hub('Lorenz_Attractor','BeginEQ1') # Load a model with a preset
hub.run_uncertainty(1,N=10) # Do 10 system in parrallel with each value taken 1% around the original
hub.plot_preset()
```


```python
chm.Plots.Var(hub,'x',mode='sensitivity')
```


```python
hub=chm.Hub('Lorenz_Attractor','BeginEQ1') 
hub.supplements['OneTenthPercentUncertainty'](hub) # Execute the supplementary function. See the docu1mentation for more informations
```



```python
# Will find all presets, run them and show their difference
hub=chm.Hub('GK')
hub.compare_presets(['K','employment','omega','d','kappa'])
```













































