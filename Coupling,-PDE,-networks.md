# Introduction

As you have seen [before], CHIMES is manipulating behind each symbolic field (Temperature, GDP, prices...) a tensor. 
Numerically, they are always of the following structure: 

1. Time (for each time step)
2. Parrallel (for uncertainty, sensitivity, and multiple values without interaction)
3. Region (when you have multiple fixed locations)
4. Vector (when you have multiple agents)
5. Coupling (when multiple agents are coupled)

They allow tensoral calculation, a method that allows coupling between them at a very low numerical cost, and even lower conceptual cost: as long as you do not use them, you can do everything without added complexity. 


### What a tensor dynamics mean ? 

Tensor is, in a nutshell, the generalization of considering elements with more dimensions. Typically, a scalar is a tensor of dimension 0, a vector a tensor of dimension 1, a matrix 2 and so on. 
Tensor dynamics means that the state of your system is described with a tensor (or an ensemble of tensors) and the evolution of each will depends of other elements from the tensors than its own line. If only elements for its coordinate are used, it's parrallel computing. 

Tensor dynamics is interesting for: 
* parrallel computing/broadcasting approaches (as seen before)
* coupling elements and interaction between components of a same field

By abuse of vocabulary, we will call multisectoral/multi-agents any field that has more than one element on the fourth (vector) or fifth (coupling) component

## Partial differential equations as tensor dynamics 

### Nabla $\nabla$ and PDE
A very classic problem in physics is diffusion. There is a concentration field $C(\mathbf{x},t)$ with value varying on space $\mathbf{x}$ position and time. We drop the $(\mathbf{x},t)$ dependency for practicality. The general structure is:


$\dfrac{\partial C}{\partial t} = - \vec{div}.(D  \overrightarrow{grad C}) $ 

It can be written in one dimension as: 

$\dfrac{\partial C}{\partial t} = - \dfrac{\partial}{\partial x} \left( D \dfrac{\partial^2 C}{\partial x^2} \right)$ 

$\dfrac{\partial C}{\partial t} = -D \dfrac{\partial^2 C}{\partial x^2}$ 

Often, we use the spatial operator nabla $\nabla$ to represent the spatial operator. 

$\vec{\nabla}=\frac{\partial}{\partial x}\vec{u_x} + \frac{\partial}{\partial y}\vec{u_y} + \frac{\partial}{\partial z}\vec{u_z}$

In consequence, the classical operators can be written as:

$\overrightarrow{grad \phi}=\vec{\nabla} \phi = \frac{\partial\phi}{\partial x} \vec{u_x} + \frac{\partial\phi}{\partial y} \vec{u_y} + \frac{\partial\phi}{\partial z} \vec{u_z}$ 

$\vec{div}\vec{A}= \vec{\nabla}\cdot\vec{A}
={{\partial A_x} \over \partial x}
+{{\partial A_y}\over \partial y}
+{{\partial A_z} \over \partial z}$

$\vec{Rot}(\vec{A}) =\vec{\nabla} \times \vec{A} = \bigg(\frac{\partial A_z}{\partial y}-\frac{\partial A_y}{\partial z}\bigg)\vec{u_x} + \bigg(\frac{\partial A_x}{\partial z}-\frac{\partial A_z}{\partial x}\bigg)\vec{u_y}+\bigg(\frac{\partial A_y}{\partial x}-\frac{\partial A_x}{\partial y}\bigg)\vec{u_z}$

$\Delta \phi = \nabla^2 \phi = \vec{\nabla} \cdot (\vec{\nabla} \phi) = \Delta\phi = \frac{\partial^2\phi}{\partial x^2} + \frac{\partial^2\phi}{\partial y^2} + \frac{\partial^2\phi}{\partial z^2}$

The system can now be written as: 

$\dfrac{\partial C}{\partial t} = - \vec{\nabla}.(D  \overrightarrow{\nabla C}) $ or if D is uniform in space
 
$\dfrac{\partial C}{\partial t} = - D \nabla^2 C $ 


Consequently, spatial PDE can be seen as the dynamics between a field (here $C$) and a coupling operator $\nabla$. 

### From $\nabla$ to matrix operations: finite differences

The numerical resolution of PDE never entirely solves a system spatially. We discretize space, the same way we do for time. Consequently, we introduce a spatial grid and calculate spatial values at the node of the grid.

Let's say we have N dots to cover space; we now have $\forall i \in N$, $x\to x_i$, $y\to y_i$ , $C(t) \to C_i(t)$. We arrange that into vectors typically : 

$C= \begin{pmatrix} C_1 \\ C_2 \\ ... \\ C_N \end{pmatrix}$

$x= \begin{pmatrix} x_1 \\ x_2 \\ ... \\ x_N \end{pmatrix}$


