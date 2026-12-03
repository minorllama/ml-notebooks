# Machine learning for PDEs: Operator learning, PINNs, diffusion models

### Exploring the viscous Burgers equation: Cole–Hopf transform, Fourier RK4, a PINN, and diffusion

The project has two experiments on the periodic domain $x\in[0,2\pi)$ with viscosity $\nu=0.025$. The first solves the same initial-value problem three ways. The second learns a conditional distribution over the missing Fourier modes of a snapshot drawn from a family of initial conditions.

### KPZ equation 

We consider operator learning and FNO approaches to KPZ equation. 

### Deep Ritz for p-Laplace equation

### Graph Neural Network for Poisson equation

### Black-Scholes model

A PINN is trained for solution to the Black-Scholes equation. 

# Spiking neurals nets

* [snn_mnist](snn_mnist.py): A first example training a spiking neural network.

* [nengo-dl + tensorflow example](tf_nengo_ensembl_example.py): A first example training a nengo neuron ensembl.

### Synchronization

* [scale-free networks](scalefree.ipynb): Example looking at synchronization in small world leaky-integrate-and-fire neuron networks. For Izhikevich neurons and Kuramoto models, see: [synchrony](https://github.com/CanadianNeuromorphicEngineeringWorkshop/Synchrony)

## Sidebars

* [Compiling models with tensorflow and torch](model_compilation_tensorflow_torch.py): Side-by-side example using `torch.compile` and `xla` for `tensorflow`.

# Experiments with DNA Foundation models

* A negative result: evaluating [effect of single nucleotide variants on exon retention](mfass_splicing_frozen_nucleotide_transformer) using Multiplexed Functional Assay of Splicing (MFASS) data: the frozen transformer offers no gain in performance.

* [Fine tuning the Hyena DNA transformer](hyena_dna_fine_tuned_nontata_promoter) for recognizing non-TATA promoters. 

# Stochastic interpolants

Add notebooks

# Omics 

* Classifying [cortical layers using spatial transcriptomics data](spatial_transcriptomics_cortical_layers.ipynb)

* Predicting [estrogen receptor status](bulk_rnaseq_estrogen_receptor_status_classifier.ipynb) from tumor expression using bulk RNA-Seq data.  


Tryin to predict splicing changes using DNA foundation models.

A single-nucleotide variant can c



