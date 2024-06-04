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