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

<html>
<body>
<!--StartFragment--><div class="lm-Widget p-Widget lm-Panel p-Panel jp-OutputArea-child" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"><div class="lm-Widget p-Widget jp-RenderedHTMLCommon jp-RenderedMarkdown jp-mod-trusted jp-OutputArea-output" data-mime-type="text/markdown" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"><h2 id="Model:-Lorenz_Attractor">Model: Lorenz_Attractor<a target="_self" href="https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Paul%20Valcke/Documents/GitHub/CHIMES-DaluS/docs/Tutorials/#Model:-Lorenz_Attractor" class="jp-InternalAnchorLink" style="color: var(--vscode-textLink-foreground); outline: -webkit-focus-ring-color solid 1px; outline-offset: -1px;">¶</a></h2></div></div><div class="lm-Widget p-Widget lm-Panel p-Panel jp-OutputArea-child" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"><div class="lm-Widget p-Widget jp-OutputPrompt jp-OutputArea-prompt" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"></div><div class="lm-Widget p-Widget jp-RenderedHTMLCommon jp-RenderedMarkdown jp-mod-trusted jp-OutputArea-output" data-mime-type="text/markdown" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"><ul><li><strong>Creation</strong><span> </span>: 2023/08/21</li><li><strong>Coder</strong><span> </span>: Paul Valcke</li><li><strong>Article</strong><span> </span>:<span> </span><a href="https://en.wikipedia.org/wiki/Lorenz_system" target="_blank" rel="noopener" style="color: var(--vscode-textLink-foreground);">https://en.wikipedia.org/wiki/Lorenz_system</a></li><li><strong>Keywords</strong><span> </span>: ['stochastic', 'Documentation', 'chaos', 'attractor']</li></ul></div></div><div class="lm-Widget p-Widget lm-Panel p-Panel jp-OutputArea-child" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"><div class="lm-Widget p-Widget jp-OutputPrompt jp-OutputArea-prompt" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"></div><div class="lm-Widget p-Widget jp-RenderedHTMLCommon jp-RenderedMarkdown jp-mod-trusted jp-OutputArea-output" data-mime-type="text/markdown" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"><p>Solving the famous 3-coupled ordinary differential system. Canonical case has the two equilibrium with the strange attraction</p><h2 id="What-is-this-model-?">What is this model ?<a target="_self" href="https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Paul%20Valcke/Documents/GitHub/CHIMES-DaluS/docs/Tutorials/#What-is-this-model-?" class="jp-InternalAnchorLink" style="color: var(--vscode-textLink-foreground);">¶</a></h2><p>Developed to study properties of a simplified model of atmospheric convection. The model is a system of three ordinary differential equations. Parameters are linked to hydrodynamics properties of the atmosphere.</p><h2 id="Why-is-it-interesting-?">Why is it interesting ?<a target="_self" href="https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Paul%20Valcke/Documents/GitHub/CHIMES-DaluS/docs/Tutorials/#Why-is-it-interesting-?" class="jp-InternalAnchorLink" style="color: var(--vscode-textLink-foreground);">¶</a></h2><p>Chaos ! The system when solved numerically around certain values is highly sensitive to initial conditions. This is the butterfly effect. The system is also a canonical example of a strange attractor: two equilibrium, both unstable. The system will oscillate around one, then switch to the other one, staying in a bounded area of the phase space.</p><p>The condition to jump from one to the other are very peculiar, in consequence each bifurcation is an event difficult to predict and that impacts deeplt the system.</p><p>As written on the wikipedia page: The Lorenz equations can arise in simplified models for:</p><ul><li>lasers</li><li>dynamos</li><li>thermosyphons</li><li>brushless DC motors</li><li>electric circuits</li><li>chemical reactions</li><li>forward osmosis</li><li>The Lorenz equations also arise in simplified models for the behaviour of convection rolls</li></ul><h2 id="what-is-the-purpose-of-your-model">what is the purpose of your model<a target="_self" href="https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Paul%20Valcke/Documents/GitHub/CHIMES-DaluS/docs/Tutorials/#what-is-the-purpose-of-your-model" class="jp-InternalAnchorLink" style="color: var(--vscode-textLink-foreground);">¶</a></h2><p>It is a good illustration of a complex system, unexpected behavior and emergent properties.</p></div></div><div class="lm-Widget p-Widget lm-Panel p-Panel jp-OutputArea-child" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"><div class="lm-Widget p-Widget jp-OutputPrompt jp-OutputArea-prompt" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"></div><div class="lm-Widget p-Widget jp-RenderedHTMLCommon jp-RenderedMarkdown jp-mod-trusted jp-OutputArea-output" data-mime-type="text/markdown" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"><h3 id="Presets">Presets<a target="_self" href="https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Paul%20Valcke/Documents/GitHub/CHIMES-DaluS/docs/Tutorials/#Presets" class="jp-InternalAnchorLink" style="color: var(--vscode-textLink-foreground);">¶</a></h3></div></div><div class="lm-Widget p-Widget lm-Panel p-Panel jp-OutputArea-child" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"><div class="lm-Widget p-Widget jp-OutputPrompt jp-OutputArea-prompt" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"></div><div class="lm-Widget p-Widget jp-RenderedHTMLCommon jp-RenderedHTML jp-mod-trusted jp-OutputArea-output" data-mime-type="text/html" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;">
  | Description
-- | --
Chaotic attractor around two equilibrium, for those parameter values
Begins at the first equilibrium

</div></div><div class="lm-Widget p-Widget lm-Panel p-Panel jp-OutputArea-child" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"><div class="lm-Widget p-Widget jp-OutputPrompt jp-OutputArea-prompt" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"></div><div class="lm-Widget p-Widget jp-RenderedHTMLCommon jp-RenderedMarkdown jp-mod-trusted jp-OutputArea-output" data-mime-type="text/markdown" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"><h3 id="Todo">Todo<a target="_self" href="https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Paul%20Valcke/Documents/GitHub/CHIMES-DaluS/docs/Tutorials/#Todo" class="jp-InternalAnchorLink" style="color: var(--vscode-textLink-foreground);">¶</a></h3></div></div><div class="lm-Widget p-Widget lm-Panel p-Panel jp-OutputArea-child" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"><div class="lm-Widget p-Widget jp-OutputPrompt jp-OutputArea-prompt" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"></div><div class="lm-Widget p-Widget jp-RenderedHTMLCommon jp-RenderedMarkdown jp-mod-trusted jp-OutputArea-output" data-mime-type="text/markdown" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"></div></div><div class="lm-Widget p-Widget lm-Panel p-Panel jp-OutputArea-child" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"><div class="lm-Widget p-Widget jp-OutputPrompt jp-OutputArea-prompt" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"></div><div class="lm-Widget p-Widget jp-RenderedHTMLCommon jp-RenderedMarkdown jp-mod-trusted jp-OutputArea-output" data-mime-type="text/markdown" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"><h3 id="Equations">Equations<a target="_self" href="https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Paul%20Valcke/Documents/GitHub/CHIMES-DaluS/docs/Tutorials/#Equations" class="jp-InternalAnchorLink" style="color: var(--vscode-textLink-foreground);">¶</a></h3></div></div><div class="lm-Widget p-Widget lm-Panel p-Panel jp-OutputArea-child" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"><div class="lm-Widget p-Widget jp-OutputPrompt jp-OutputArea-prompt" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"></div><div class="lm-Widget p-Widget jp-RenderedHTMLCommon jp-RenderedHTML jp-mod-trusted jp-OutputArea-output" data-mime-type="text/html" style="box-sizing: border-box; position: relative; overflow: hidden; cursor: default;"><table id="T_2973b" style="border-spacing: 0px; border-collapse: collapse; border: none !important; vertical-align: middle; text-align: right;"><thead style="border-spacing: 0px; border-collapse: collapse; border: none !important; font-weight: bold; background-color: rgba(130, 130, 130, 0.16);"><tr style="border-spacing: 0px; border-collapse: collapse; border: none !important; vertical-align: middle; text-align: right;"><th class="blank level0" style="border-spacing: 0px; border-collapse: collapse; border: none !important; vertical-align: middle; text-align: right; padding: 4px 8px;"> </th><th id="T_2973b_level0_col0" class="col_heading level0 col0" style="border-spacing: 0px; border-collapse: collapse; border: none !important; vertical-align: middle; text-align: right; padding: 4px 8px;">eqtype</th><th id="T_2973b_level0_col1" class="col_heading level0 col1" style="border-spacing: 0px; border-collapse: collapse; border: none !important; vertical-align: middle; text-align: right; padding: 4px 8px;">definition</th><th id="T_2973b_level0_col2" class="col_heading level0 col2" style="border-spacing: 0px; border-collapse: collapse; border: none !important; vertical-align: middle; text-align: right; padding: 4px 8px;">source_exp</th><th id="T_2973b_level0_col3" class="col_heading level0 col3" style="border-spacing: 0px; border-collapse: collapse; border: none !important; vertical-align: middle; text-align: right; padding: 4px 8px;">com</th></tr></thead><tbody style="border-spacing: 0px; border-collapse: collapse; border: none !important;"><tr style="border-spacing: 0px; border-collapse: collapse; border: none !important; vertical-align: middle; text-align: right;"><th id="T_2973b_level0_row0" class="row_heading level0 row0" style="border-spacing: 0px; border-collapse: collapse; border: none !important; vertical-align: middle; text-align: right; padding: 4px 8px; font-weight: normal;">x</th><td id="T_2973b_row0_col0" class="data row0 col0" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;">differential</td><td id="T_2973b_row0_col1" class="data row0 col1" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;">rate of convection</td><td id="T_2973b_row0_col2" class="data row0 col2" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;">dx/dt=lor_sigma * (y - x),</td><td id="T_2973b_row0_col3" class="data row0 col3" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;">reduced-form dynamics</td></tr><tr style="border-spacing: 0px; border-collapse: collapse; border: none !important; vertical-align: middle; text-align: right; background-color: rgba(130, 130, 130, 0.08);"><th id="T_2973b_level0_row1" class="row_heading level0 row1" style="border-spacing: 0px; border-collapse: collapse; border: none !important; vertical-align: middle; text-align: right; padding: 4px 8px; font-weight: normal;">y</th><td id="T_2973b_row1_col0" class="data row1 col0" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;">differential</td><td id="T_2973b_row1_col1" class="data row1 col1" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;">horizontal temperature variation</td><td id="T_2973b_row1_col2" class="data row1 col2" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;">dy/dt=x * (lor_rho - z) - y,</td><td id="T_2973b_row1_col3" class="data row1 col3" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;">reduced-form dynamics</td></tr><tr style="border-spacing: 0px; border-collapse: collapse; border: none !important; vertical-align: middle; text-align: right;"><th id="T_2973b_level0_row2" class="row_heading level0 row2" style="border-spacing: 0px; border-collapse: collapse; border: none !important; vertical-align: middle; text-align: right; padding: 4px 8px; font-weight: normal;">z</th><td id="T_2973b_row2_col0" class="data row2 col0" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;">differential</td><td id="T_2973b_row2_col1" class="data row2 col1" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;">vertical temperature variation</td><td id="T_2973b_row2_col2" class="data row2 col2" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;">dz/dt=x * y - lor_beta * z,</td><td id="T_2973b_row2_col3" class="data row2 col3" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;">reduced-form dynamics</td></tr><tr style="border-spacing: 0px; border-collapse: collapse; border: none !important; vertical-align: middle; text-align: right; background-color: rgba(130, 130, 130, 0.08);"><th id="T_2973b_level0_row3" class="row_heading level0 row3" style="border-spacing: 0px; border-collapse: collapse; border: none !important; vertical-align: middle; text-align: right; padding: 4px 8px; font-weight: normal;">distance1</th><td id="T_2973b_row3_col0" class="data row3 col0" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;">statevar</td><td id="T_2973b_row3_col1" class="data row3 col1" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;"></td><td id="T_2973b_row3_col2" class="data row3 col2" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;">distance1=np.sqrt((x-np.sqrt(lor_beta*(lor_rho-1)))**2 + (y-np.sqrt(lor_beta*(lor_rho-1)))**2 + (z-(lor_rho-1))**2),</td><td id="T_2973b_row3_col3" class="data row3 col3" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;">distance to the equilibrium 1</td></tr><tr style="border-spacing: 0px; border-collapse: collapse; border: none !important; vertical-align: middle; text-align: right;"><th id="T_2973b_level0_row4" class="row_heading level0 row4" style="border-spacing: 0px; border-collapse: collapse; border: none !important; vertical-align: middle; text-align: right; padding: 4px 8px; font-weight: normal;">distance2</th><td id="T_2973b_row4_col0" class="data row4 col0" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;">statevar</td><td id="T_2973b_row4_col1" class="data row4 col1" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;"></td><td id="T_2973b_row4_col2" class="data row4 col2" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;">distance2=np.sqrt((x+np.sqrt(lor_beta*(lor_rho-1)))**2 + (y+np.sqrt(lor_beta*(lor_rho-1)))**2 + (z-(lor_rho-1))**2),</td><td id="T_2973b_row4_col3" class="data row4 col3" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;">distance to the equilibrium 2</td></tr><tr style="border-spacing: 0px; border-collapse: collapse; border: none !important; vertical-align: middle; text-align: right; background-color: rgba(130, 130, 130, 0.08);"><th id="T_2973b_level0_row5" class="row_heading level0 row5" style="border-spacing: 0px; border-collapse: collapse; border: none !important; vertical-align: middle; text-align: right; padding: 4px 8px; font-weight: normal;">lor_sigma</th><td id="T_2973b_row5_col0" class="data row5 col0" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;"></td><td id="T_2973b_row5_col1" class="data row5 col1" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;">Prandtl number</td><td id="T_2973b_row5_col2" class="data row5 col2" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;"></td><td id="T_2973b_row5_col3" class="data row5 col3" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;"></td></tr><tr style="border-spacing: 0px; border-collapse: collapse; border: none !important; vertical-align: middle; text-align: right;"><th id="T_2973b_level0_row6" class="row_heading level0 row6" style="border-spacing: 0px; border-collapse: collapse; border: none !important; vertical-align: middle; text-align: right; padding: 4px 8px; font-weight: normal;">lor_rho</th><td id="T_2973b_row6_col0" class="data row6 col0" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;"></td><td id="T_2973b_row6_col1" class="data row6 col1" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;">Rayleigh number</td><td id="T_2973b_row6_col2" class="data row6 col2" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;"></td><td id="T_2973b_row6_col3" class="data row6 col3" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left;"></td></tr><tr style="border-spacing: 0px; border-collapse: collapse; border: none !important; vertical-align: middle; text-align: right; background-color: rgba(130, 130, 130, 0.08);"><th id="T_2973b_level0_row7" class="row_heading level0 row7" style="border-spacing: 0px; border-collapse: collapse; border: none !important; vertical-align: middle; text-align: right; padding: 4px 8px; font-weight: normal; color: rgb(0, 0, 0); font-family: &quot;Segoe WPC&quot;, &quot;Segoe UI&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">lor_beta</th><td id="T_2973b_row7_col0" class="data row7 col0" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left; color: rgb(0, 0, 0); font-family: &quot;Segoe WPC&quot;, &quot;Segoe UI&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"></td><td id="T_2973b_row7_col1" class="data row7 col1" style="border-spacing: 0px; border-collapse: collapse; border: none !important; padding: 4px 8px; text-align: left; color: rgb(0, 0, 0); font-family: &quot;Segoe WPC&quot;, &quot;Segoe UI&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Geometric factor</td><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>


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
hub.plot(tini=200,tend=400) # Plot the results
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













































