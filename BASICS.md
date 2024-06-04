You can check [this file](https://github.com/DaluS/CHIMES/blob/devel/docs/Tutorials/00_Condensed_Tutorial.ipynb), which is the `.ipynb` version of it! 
You will thus be able to see the output.


## Finding an existing model

Chimes (chm) has multiple methods to explore what is available. Typically with `get_available` methods (use tab or ? to have more information, each method has typically additional methods for more precise queries)


```python
chm.get_available_models() # Display all the available models, with where they are, short documentation, their keywords, preset values
```

```python
chm.get_model_documentation(MODELNAME) # Give you the full documentation of a model that is available.
```

## Interacting with a model

The Hub is the object to manipulate a model (equations, presets, plots associated to it...), 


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













































