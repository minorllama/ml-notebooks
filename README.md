# Machine learning for PDEs: Operator learning, PINNs, diffusion models

### Viscous Burgers: Cole–Hopf transform, Fourier RK4, a PINN, and diffusion

The project has two experiments on the periodic domain $x\in[0,2\pi)$ with viscosity $\nu=0.025$. The first solves the same initial-value problem three ways. The second learns a conditional distribution over the missing Fourier modes of a snapshot drawn from a family of initial conditions.

### KPZ equation 

We consider operator learning and FNO approaches to KPZ equation. 

### Black-Scholes model

A PINN is trained for solution to the Black-Scholes equation. 

# Spiking neurals nets

* [snn_mnist](snn_mnist.py): A first example training a spiking neural network.

* [nengo-dl + tensorflow example](tf_nengo_ensembl_example.py): A first example training a nengo neuron ensembl.

### Synchronization

* [scale-free networks](scalefree.ipynb): Example looking at synchronization in small world leaky-integrate-and-fire neuron networks. For Izhikevich neurons and Kuramoto models, see: [synchrony](https://github.com/CanadianNeuromorphicEngineeringWorkshop/Synchrony)

## Sidebars

* [Compiling models with tensorflow and torch](model_compilation_tensorflow_torch.py): Side-by-side example using `torch.compile` and `xla` for `tensorflow`.

# Experiments with DNA Doundation models

To do: add write up to existing notebooks

# Stochastic interpolants

Add notebooks





