## When will 1.0 be available? 

When the following steps have been accomplished
* Astropy units incorporated
* New plots documented
* Config files improved 
* Fields library management

## What a weird name!

There are some reasons behind this; [you can read them here!](https://github.com/DaluS/CHIMES/wiki/Why-this-name-%3F) 

## No readthedocs? 

For now, no, because Sphinx and the documentation generator do not work well with Chimes workflow. It will be improved later (if you want to help, please do!). Every function is well documented and named, and the library has multiple tutorials that you can find in the wiki or in `docs/tutorial`. 

## What should I look at to master the library? 
There are four levels of users; each new level empowers you with more tools: 
1. **Interface user**: explore models and their straightforward use. No coding expertise is required. Execute `import chimes as chm; chm.Interface()` in a new `.ipynb` file or explore `tutorials/01_Interface.ipynb` _currently removed_
2. **Code user**: those who use the library through code and manipulate existing models without changing their logic. We recommend going through the `doc/tutorial` folder. You can also go to `docs/notebooks` and find inspiration in other users' notebooks. Once you feel confident, create your own notebooks!
3. **Modeler**: you write your own models and modify existing ones. You can look in the folder `tutorials` at the `write_models.md` and explore all models in the `models` file. Once you feel confident, you can do a copy of [models/__TEMPLATE__.py](https://github.com/DaluS/CHIMES/blob/devel/models/EXAMPLES/_model___TEMPLATE__.py) or [models/__MINITEMPLATE__.py](https://github.com/DaluS/CHIMES/blob/devel/models/EXAMPLES/_model___MINITEMPLATE__.py), then modify it. We recommend you get inspiration from existing models. We recommend [Goodwin_short](https://github.com/DaluS/CHIMES/blob/devel/models/EXAMPLES/_model_Goodwin_example_short.py) for extremely short models, [Goodwin_Example](https://github.com/DaluS/CHIMES/blob/devel/models/EXAMPLES/_model_Goodwin_example.py) and [Lorenz_Attractor](https://github.com/DaluS/CHIMES/blob/devel/models/EXAMPLES/_model_Lorenz_Attractor.py) for well-documented models, [ECHIMES](https://github.com/DaluS/CHIMES/blob/devel/models/ECHIMES/_model_E-CHIMES.py) for multisectoral models with supplements, and [GEMMES_2018](https://github.com/DaluS/CHIMES/blob/devel/models/Gemmes/_model_GEMMES_Coping2018.py) for webbing models together. 
4. **Developer**: first, thank you! You can explore the `chimes` folder and modify its content. You can explore the [Issues](https://github.com/DaluS/CHIMES/issues), transform model supplements into general methods. 

## Another dynamical system library? 
The advantages of CHIMES over other architectures include:

* **Flexibility of Model Files:**
  CHIMES model files are exceptionally flexible, accommodating concise prototypes and more complex structures involving external model coupling or intermediate calculations. This adaptability allows for efficient and dynamic model creation.
* **Interactive Model Interaction:**
  Model files in CHIMES can interact with each other, facilitating the structuring of complex models or emphasizing specific modifications. They can also access undefined information from a shared library, fostering collaborative development.
* **Efficient Tensor Solving:**
  CHIMES is structured to solve tensors for each field, enabling easy distribution of parameter values, handling multiple regions, and managing multiple-agent dynamics at a low computational cost. Considerable efficiency is achieved through this approach.
* **Specialized Analysis Toolboxes:**
  CHIMES offers multiple analysis toolboxes and plots specifically tailored for the architecture. These tools contribute to scalable and effective model analysis.
* **Highly Interactive Simulations:**
  Simulations in CHIMES are highly interactive, allowing for "user endogenisation" and gamification of models. Users can actively participate in the simulation process, contributing to a more engaging and dynamic modeling experience.
* **Fully Open-Source:**
  CHIMES is fully open-source, emphasizing transparency, collaboration, and community contributions. This open nature encourages users to explore, modify, and contribute to the library's continuous development.

In summary, CHIMES is a versatile and interactive dynamical system library, offering unique features that simplify model creation, analysis, and user engagement.


## What is the library composed of? 

* A `Model` base of files that contains  description, the mathematical logical links they are composed of, preset values, and supplements
* A `Field` base (any quantity measurable in the real world) with its name, unit and default value
* A `Database that contains the value of the natural world related to models (WIP)
* A method to load models and interact with it
* A solver library for high-speed simulation with a C core using an RK4 method and a tensor architecture
* An analysis library for statistical elements on runs, sensitivity, and stability analysis
* A plot library to explore the output of the simulation
* An interface for a user-friendly experience

![image](https://github.com/georgetown-ejp/CHIMES/assets/11523050/22286361-1d5e-48c3-9d6c-d3179eb27515)

## What is the data format behind ? 


One of the big advantage of using CHIMES is its internal data structure which allow fast prototyping and computations, coupling, disaggregation, spatialisation, and parrallel run with low efforts. 
Under the hood of the `Hub`, CHIMES is allocating a numpy array to each field of the system. Those array are multidimensional:
* dimension 0 is time evolution, of size `nt`
* dimension 1 is parrallel system, of size `nx`
* dimension 2 is regional system, of size `nr`
* dimension 3 is fist multisectoral dimension, the size name given in the model file
* dimension 4 is the second multisectoral dimension (typically for sectoral coupling), the size name given in the model file
Parameters bypass the time evolution dimension. 

![image](https://github.com/DaluS/CHIMES/assets/11523050/1c4b7ae4-e0b8-4b77-b209-39c0b5ff8211)

## When does it outperform other libraries ?

There are two moments in which CHIMES makes your work much less tedious: 

1. Parallel calculations or tensor dynamics: running 1000 systems in parallel, just multiply by 4 the computation time 

```python
for nx in [1,10,100,1000,10000]:
    hub=chm.Hub('GK',verb=False)
    hub.set_fields(nx=nx,verb=False)
    t1=time.time()
    hub.run(verb=0)
    print(f'Time taken for {nx} systems in parallel: {(time.time()-t1):.4f} seconds')
```
```
Time taken for 1 system in parallel: 0.2905 seconds
Time taken for 10 systems in parallel: 0.2978 seconds
Time taken for 100 systems in parallel: 0.4072 seconds
Time taken for 1000 systems in parallel: 0.8249 seconds
Time taken for 10000 systems in parallel: 5.3870 seconds
```
## What license is used? 

The [MIT License](https://github.com/DaluS/CHIMEs?tab=MIT-1-ov-file) is a permissive open-source license widely used for software projects. It allows users to freely use, modify, distribute, and sublicense the software. Users must only include the original copyright notice and license disclaimer in their derivative works. The MIT License is highly compatible with other licenses, making it suitable for commercial and non-commercial projects. It provides developers with the flexibility to use the software in various ways while ensuring a level of legal protection and clarity for all parties involved.

# The rest will be uploaded later! 