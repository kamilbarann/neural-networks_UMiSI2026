# Neural Networks & Deep Learning — from scratch

Lab notebooks for the *Neural Networks and Deep Learning* (Sieci Neuronowe i
Uczenie Głębokie) course at AGH University of Science and Technology. Every model
and training algorithm here is **implemented from scratch in NumPy** — no PyTorch,
TensorFlow or Keras — to make the underlying mathematics explicit: forward and
backward passes, energy-based models, and gradient-based optimization are all
written by hand.

## Labs

| # | Topic |
|---|-------|
| `lab01` | Feed-forward networks, activation functions, weight/filter visualization |
| `lab02` | Classification & data visualization (`scikit-learn`, `matplotlib`) |
| `lab03` | Restricted Boltzmann Machines — **Contrastive Divergence (CD)** |
| `lab04` | **Persistent Contrastive Divergence (PCD)** |
| `lab05` | Momentum optimization; **Deep Belief Networks (DBN)** |
| `lab06` | **Backpropagation from scratch**; MNIST classification |
| `lab07` | L1 / L2 regularization; MLP pretraining |
| `lab08` | ReLU & Max-Norm regularization; RBM & DBN; MLP |
| `lab09` | MLP training & MNIST classification |
| `lab10` | **Autoencoders** |
| `lab11` | Autoencoder trained with **Nesterov accelerated gradient descent** |
| `lab12` | **Convolutional layers + backprop (CNN from scratch)** |
| `lab13` | **Word2Vec** with negative sampling |

Most experiments use the **MNIST** dataset. Notebooks include their rendered
outputs (training curves, learned filters, reconstructions).

## Stack

- **Python**, **NumPy** — all networks and training algorithms (from scratch)
- **scikit-learn** — datasets, baselines and evaluation utilities
- **Matplotlib** — visualizations
- **Jupyter**

## Running

```bash
# create an environment and install the dependencies
pip install numpy scikit-learn matplotlib jupyter

jupyter lab
```

Then open any `labNN.ipynb`.
