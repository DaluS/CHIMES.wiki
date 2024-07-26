# Introduction

As you have seen [before], CHIMES manipulates the tensor behind each symbolic field (Temperature, GDP, prices, etc.). 
Numerically, they are always of the following structure: 

1. Time (for each time step)
2. Parallel (for uncertainty, sensitivity, and multiple values without interaction)
3. Region (when you have multiple fixed locations)
4. Vector (when you have multiple agents)
5. Coupling (when multiple agents are coupled)

They allow tensorial calculation, a method that will enable coupling between them at a very low numerical cost and even lower conceptual cost. You can do everything without added complexity if you do not use them. 

### Numpy broadcasting as the hidden trick

When doing calculations with CHIMES, everything is handled with numpy arrays. One of their strengths is [broadcasting](https://numpy.org/doc/stable/user/basics.broadcasting.html): the system handles the tensor's dimensions in C and always finds an intelligent way to deal with objects of different dimensions. As a result, you do not have to worry about what is happening under the hood. Coupling is only done when explicitly asked, and the tensor structure does not slow the resolution. 

### What does tensor dynamics mean? 

In summary, a tensor is a generalization of considering elements with more dimensions. Typically, a scalar is a tensor of dimension 0, a vector a tensor of dimension 1, a matrix 2, and so on. 
Tensor dynamics means that the state of your system is described with a tensor (or an ensemble of tensors), and the evolution of each will depend on other elements from the tensors rather than its line. If only elements for its coordinate are used, it's parallel computing. 

Tensor dynamics is interesting for: 
* parallel computing/broadcasting approaches (as seen before)
* coupling elements and interaction between components of the same field

By abuse of vocabulary, we will call multisectoral/multi-agents any field with more than one element on the fourth (vector) or fifth (coupling) component.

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

### From $\nabla$ to matrix operations

The numerical resolution of PDE never entirely solves a system spatially. We discretize space the same way we do for time. Consequently, we introduce a spatial grid and calculate spatial values at the grid node.

Let's say we have N dots to cover space; we now have $\forall i \in N$, $x\to x_i$, $y\to y_i$ , $C(t) \to C_i(t)$. We arrange that into vectors typically : 

$$C= \begin{pmatrix} C_1 \\ C_2 \\ ... \\ C_N \end{pmatrix}$$

$$x= \begin{pmatrix} x_1 \\ x_2 \\ ... \\ x_N \end{pmatrix}$$

The values of x depend on how we discretize space. For example, with a uniform space: 

$x_{i+1} = x_i + dx$

Now, each component of $C$ might interact with each component at every step. We thus have $\dot{C_i} = f_i(C_1,...C_N)$ . 

We can note that as a matrix coupling F $\forall i,j \in (N,N) , F_{ij} $. The bigger $F_{i,j}$, the more the value of $C_j$ will influence the evolution of $C_i$. With [ ] representing the matrix product, we have:

$\dot{C} = [F C]$

In that case, we have replaced our continuous spatial dynamics on $C$ with a vector $C_i$ and a coupling matric $F_{ij}$ that we must create. 

#### Creating the F matrix: illustration with finite difference

Each system will have a different $F$ matrix, maybe at each step. In the case of diffusion, it's relatively easy to build using a method called [finite differences](https://en.wikipedia.org/wiki/Finite_difference_method). Spatial derivatives are transformed into operations with neighbouring points using Taylor expansion. For example, centred differences in one dimension create the operator nabla into : 

$$\nabla= \begin{pmatrix}
 0 & (2dx)^{-1} & 0     & ... & 0\\ 
-(2dx)^{-1}     & \ddots& \ddots & 0 & ... \\ 
0         & \ddots& \ddots & \ddots & 0 \\
...         & ...& \ddots & \ddots & \ddots  \end{pmatrix}$$

Do not forget to add your limit conditions. Many other forms exist for such a matrix, each having a different stability and resolution order (Fourier, Tchebichev...). The same approach 

With such an approach, the problem becomes : 

$\dot{C} = [ \nabla ( D [\nabla C])]$, we replace second-order partial derivative by two matrix multiplications. 

This can be illustrated in [this model file](https://github.com/DaluS/CHIMES/blob/devel/models/EXAMPLES/_model_PDE-Diffusion.py). Nabla is a parameter for coupling regions. It is a matrix defined by the region and agent dimensions.

## Matrix and networks

PDE can be seen as a particular case of network dynamics in which each node is connected to its neighbour. A complementary example can be explored through a Network of springs. We consider $N$ nodes of mass $m_i$, with position $x_i,y_i$ and speed $v^x_i,v^y_i$, connected by a network of springs as in [this model](https://github.com/DaluS/CHIMES/blob/CHIMESCHIMES/models/_model_Spring_Network.py). 

Typically, the dynamics of one spring is $\dot{\vec{v}} = -k (dist-l_0)\vec{u}$ where $dist$ is the length of the spring, and u the length. 

To expand it as a network, we construct matrices $K$ and $L0$ representing all nodes simultaneously. If there is a spring of stiffness k and length l0 between i and j, then $K_{ij}=K_{ji}=k$, $L0_{ij}=L0_{ji}=l0$. 

In consequence, the dynamics is : 
$$\dot{v}^x_i = - \sum_j k_{ij} (dist(x_i,x_j)-L0_{ij}) cos(\theta_i) $$

With $dist(x_i,x_j)= ((x_i - x_j )**2 + (y_i - y_j )^2)^{1/2}$ and $\theta_{ij} = atan( (y_i-y_j) / (x_i-x_j))$







