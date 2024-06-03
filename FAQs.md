## When will 1.0 be available ? 

When the following steps has been accomplished
* astropy units incorporated
* New plots documented
* Config files improved 
* Fields library management



## What should I look at to master the library? 
There are four levels of users; each new level empowers you with more tools: 
1. **Interface user**: explore models and their straightforward use. No coding expertise is required. Execute `import chimes as chm; chm.Interface()` in a new `.ipynb` file or explore `tutorials/01_Interface.ipynb` _currently removed_
2. **Code user**: those who use the library through code and manipulate existing models without changing their logic. We recommend going through the `doc/tutorial` folder. You can also go to `docs/notebooks` and find inspiration in other users' notebooks. Once you feel confident, create your own notebooks!
3. **Modeler**: you write your own models and modify existing ones. You can look in the folder `tutorials` at the `write_models.md` and explore all models in the `models` file. Once you feel confident, you can do a copy of [models/__TEMPLATE__.py](https://github.com/DaluS/CHIMES/blob/devel/models/EXAMPLES/_model___TEMPLATE__.py) or [minitemplate](models/__MINITEMPLATE__.py)[https://github.com/DaluS/CHIMES/blob/devel/models/EXAMPLES/_model___MINITEMPLATE__.py], then modify it. We recommend you get inspiration from existing models. We recommend [Goodwin_short](https://github.com/DaluS/CHIMES/blob/devel/models/EXAMPLES/_model_Goodwin_example_short.py) for extremely short models, [Goodwin_Example](https://github.com/DaluS/CHIMES/blob/devel/models/EXAMPLES/_model_Goodwin_example.py) and [Lorenz_Attractor](https://github.com/DaluS/CHIMES/blob/devel/models/EXAMPLES/_model_Lorenz_Attractor.py) for well-documented models, [ECHIMES](https://github.com/DaluS/CHIMES/blob/devel/models/ECHIMES/_model_E-CHIMES.py) for multisectoral models with supplements, and [GEMMES_2018](https://github.com/DaluS/CHIMES/blob/devel/models/Gemmes/_model_GEMMES_Coping2018.py) for webbing models together. 
4. **Developer**: first, thank you! You can explore the `chimes` folder and modify its content. You can explore the [Issues](https://github.com/DaluS/CHIMES/issues), transform model supplements into general methods. 

## Another dynamical system library? 

Many libraries of model simulations exist already. CHIMES architecture brings new elements that facilitate the creation and exploration of complex models
* Models files are extremely flexible, can be very short for prototyping, and include external models coupling or intermediate calculations in their creation. 
* Model files interact with each other if needed to structure easily complex models or insist on one modification. They find undefined information for their field in a shared library 
* The structure is made to solve tensors for each field: it is easy to distribute parameter values, multiple regions, and multiple agent dynamics at low computational costs. 
* Multiple analysis toolboxes and plots are made specifically for the architecture, making the contributions scaling easily
* Simulations are highly interactive allowing "user endogenisation" and gamification of models. 
* The library is fully open-source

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




# The rest will be uploaded later ! 