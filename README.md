# Notebooks
<p>
<a href="#wip"><img src="https://img.shields.io/badge/status-work_in_progress-ea7233?style=flat&labelColor=555555" alt="status:work in progress"></a>
</p>

Experiments in machine learning for differential equations, genomics, particle physics, neural simulation, and 3D reconstruction. The notebooks are exploratory, independent examples rather than a single library or pipeline. Most generate figures and print evaluation metrics; several train models or download public data and pretrained weights.

## Quantum algorithms

For quantum algorithms, see the [directory](https://github.com/minorllama/ml-notebooks/tree/main/quantum_algorithms) and the [readme](https://github.com/minorllama/ml-notebooks/blob/main/quantum_algorithms/README.md)

## Getting started

Run commands from the repository root so notebooks can import the local helper modules and write their outputs in predictable locations. For example, with Python 3.12:

```sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyterlab numpy scipy pandas matplotlib scikit-learn torch
jupyter lab
```

Open a notebook and run its cells in order. The command above installs a common starting set, not every experiment's dependencies: see the notes below and the imports in the relevant notebook. There is no pinned, repository-wide environment, so package compatibility and accelerator installation depend on your platform. Select a PyTorch build appropriate for your CPU or CUDA installation. Training times, memory needs, and results vary with hardware and configuration; some notebooks have quick or synthetic-data settings.

### Additional dependencies and environments

- The Poisson GNN uses `torch-geometric`; install a version compatible with the installed PyTorch build. The spatial transcriptomics notebook also uses `h5py` for real Visium data.
- The DNA-model notebooks use `transformers`, `huggingface-hub`, `tqdm`, and `threadpoolctl`, in addition to the common packages. The MFASS notebook documents a tested Python 3.12 package set in its first cell. Both download model weights and run model code from a pinned remote revision; inspect the model and notebook before running. They can take substantial time and memory.
- The single-cell RNA-seq notebook uses `umap-learn` for UMAP visualizations (and falls back to PCA if it is unavailable).
- `tiny_nerf.ipynb` also needs `pillow`. The spiking examples use `snntorch`, or `nengo` and `networkx` for the scale-free notebook.
- The Nengo-DL script documents a separate Python 3.10 environment and older TensorFlow, Keras, NumPy, Nengo and Nengo-DL versions in its header. The TensorFlow/PyTorch compilation example needs both frameworks; compiled PyTorch CPU execution on Linux also needs a C++ compiler such as `g++`.

## PDEs and operator learning

- [Viscous Burgers and conditional diffusion](burgers_denoising_diffusion.ipynb): Evaluates a periodic Burgers solution with the Cole–Hopf transform, then trains a conditional diffusion model to reconstruct missing high-frequency modes from low-pass snapshots. Its PINN section is a placeholder.
- [KPZ Fourier operator](kpz_operator_learning.ipynb): Learns a pathwise terminal solution map for the periodic KPZ equation using Fourier ridge regression, with stochastic heat and Picard baselines.
- [KPZ Fourier neural operator](kpz_fourier_neural_operator.ipynb): Trains a one-dimensional FNO for the same type of pathwise problem and compares it with simpler baselines on held-out trajectories.
- [Deep Ritz for p-Laplace](deep_ritz_p_laplace.ipynb): Minimizes an energy functional for a nonlinear elliptic problem on the unit square and checks the solution and gradient against a manufactured solution.
- [Poisson GNN on irregular meshes](gnn_poisson_eqn_irregular_mesh.ipynb): Trains a message-passing graph network on finite-element solutions of Poisson problems and compares predictions on irregular meshes.
- [Black–Scholes PINN](obligatory_blackscholes_pinn.ipynb): Trains a physics-informed neural network for the Black–Scholes equation. This notebook calls `.cuda()` directly and requires a CUDA-enabled PyTorch setup unless edited.

[burgers.py](burgers.py) supplies periodic Burgers data and the Cole–Hopf solver; [diffusion.py](diffusion.py) contains the diffusion model and training helpers. [pinn.py](pinn.py) provides a separate Burgers PINN implementation; the notebook does not currently run it. The KPZ examples compare against a numerical solver at a particular discretization and parameter setting, not an exact solution or a demonstrated speedup.

## Genomics and transcriptomics

- [Bulk RNA-seq and estrogen receptor status](bulk_rnaseq_estrogen_receptor_status_classifier.ipynb): Compares an ESR1 marker with multigene classifiers on the SCAN-B cohort, using cross-validation and held-out patients. This evaluates within-cohort generalization.
- [Single-cell RNA-seq and immune cell identity](single_cell_rnaseq_kang_pbmc.ipynb): Trains cell-type classifiers on untreated PBMCs and evaluates them on untreated and interferon-stimulated cells from held-out donors.
- [Spatial transcriptomics and cortical layers](spatial_transcriptomics_cortical_layers.ipynb): Compares spot-only, neighborhood and graph-based predictors of cortical layers, with donor-level evaluation on the DLPFC Visium dataset.
- [MFASS and a frozen nucleotide transformer](mfass_splicing_frozen_nucleotide_transformer.ipynb): Tests whether differences in frozen DNA-model embeddings improve prediction of variant effects on exon inclusion over simpler sequence/position features. The existing experiment reports a negative result for that comparison.
- [HyenaDNA and non-TATA promoters](hyena_dna_fine_tuned_nontata_promoter.ipynb): Compares sequence-based baselines and pretrained features, then fine-tunes HyenaDNA on a promoter classification benchmark (to do: add write up to notebook).
- [Tryptophan synthase fitness landscape](TrpB_search_epistasis.ipynb): Investigates sample-efficient protein engineering using an experimentally characterized fitness landscape comprising over 159,000 variants of tryptophan synthase (TrpB), implementing a Bayesian optimization framework for sequential protein sequence selection. The contribution of epistatic interactions is also explored. 

The single-cell notebook defaults to `DATA_MODE = "kang"`, downloading the Kang PBMC GEO data to `data/kang_pbmc`; set it to `"synthetic"` for generated data. The bulk RNA-seq notebook defaults to `DATA_MODE = "scanb"` and downloads GEO data to `data/scanb`; it also offers `"synthetic"`. The spatial notebook defaults to `"visium"`, downloading data and annotations to `data/dlpfc_visium`; set `DATA_MODE = "synthetic"` for generated sections. The DNA notebooks download datasets and pretrained models, cache features in `mfass-cache` or `promoter-cache`, and write metrics, predictions and plots under `mfass-results` or `promoter-results`. See their configuration cells for smaller runs and other settings. Data downloads require network access and can be large; the notebooks specify their sources and revisions.

## Particle physics and geometric learning

- [Symmetry-aware SUSY classifier](susy_classifier_geometric_deep_learning.ipynb): Compares classifiers trained on raw, derived, and symmetry-aware event features from the UCI SUSY dataset, and checks rotation, pseudorapidity-shift, and lepton-exchange invariance.
- [Lorentz-equivariant particle graph](lorentz_equivariant_susy_graph.ipynb): Trains a Lorentz-equivariant message-passing classifier on generated toy decay events and checks its invariance to boosts, rotations, and particle permutations.

The SUSY classifier streams an initial subset of the public dataset or can read a local `SUSY.csv.gz` or `SUSY.csv` from the notebook directory or `data/`; the complete archive is large. The graph notebook generates its own toy events: the UCI SUSY table contains event-level features, not the particle four-vectors needed by the graph model. Its results are an architecture demonstration, not a detector-level SUSY analysis.

## Neural simulation

- [Spiking nerual nets and MNIST](snn_mnist.py): Trains a spiking classifier on scikit-learn's built-in **digits** dataset (8×8 images, despite the filename). Run `python snn_mnist.py`.
- [Synchronization in scale-free networks](scalefree.ipynb): Explores synchronization in a scale-free network of leaky integrate-and-fire neurons using Nengo and NetworkX. For related Izhikevich and Kuramoto examples, see [Synchrony](https://github.com/CanadianNeuromorphicEngineeringWorkshop/Synchrony).
- [Nengo ensemble readout training](tf_nengo_ensembl_example.py): Trains a Nengo ensemble readout with Nengo-DL and TensorFlow. Follow its environment instructions before running `python tf_nengo_ensembl_example.py`.

## Model compilation

[Comparison of model_compilation with tensorflow and pytorch](model_compilation_tensorflow_torch.py): Trains equivalent small classifiers side by side in TensorFlow and PyTorch. It compares eager execution with TensorFlow graph execution and PyTorch compilation; `xla` additionally enables TensorFlow XLA. Both models start with the same weights and use the same synthetic data and training batches.

```sh
python model_compilation_tensorflow_torch.py eager
python model_compilation_tensorflow_torch.py graph
python model_compilation_tensorflow_torch.py xla
```

The script requires both TensorFlow and PyTorch. PyTorch's compiled CPU mode on Linux also needs a C++ compiler such as `g++` on `PATH`. The first compiled batch can take substantially longer than subsequent batches.

## 3D reconstruction

[Tiny NeRF from scratch](tiny_nerf.ipynb) renders a synthetic scene with known cameras and compares radiance fields with and without Fourier features on held-out views, using color and depth metrics. Set `QUICK_CHECK = True` for a short pipeline check; the default trains two models and writes generated artifacts locally.

![authpr](https://raw.githubusercontent.com/minorllama/ml-notebooks/refs/heads/main/assets/author.svg)

<p>
  <a href="#what-im-looking-for"><img src="https://img.shields.io/badge/open_to-full--time_roles_%26_contracts-ea7233?style=flat&labelColor=555555" alt="Open to full-time roles and contracts"></a>
</p>
