# Locally Constrained Policy Optimization (LCPO): Online Reinforcement Learning in Non-stationary Context-Driven Environments

NOTE: This is an implementation of the paper by the authors cited below. It is their original work!

## Overview

LCPO is an online reinforcement learning algorithm tailored for non-stationary context-driven environments. The repository provides implementations and experiments to advance the understanding and performance of agents operating under these challenging conditions.

## Installation

To set up the LCPO project on your local machine:

1. **Clone the Repository**:

   ```bash
   git clone https://github.com/pouyahmdn/LCPO.git
   ```

2. **Navigate to the Project Directory**:

   ```bash
   cd LCPO
   ```

3. **Install Dependencies**:

Python (3.8 tested) for all experiments. Install PyTorch according to the website [instructions](https://pytorch.org). Install the remaining required packages via `pip` (or `conda`):

   ```bash
   pip install -r requirements.txt
   ```
4. **Reproducing Evaluations**:

Navigate into each folder and run the command specified in the respective README.md file. You are free to modify the hyperparameters based on the hardware available to you.

## License

This project is licensed under the [MIT License](LICENSE). You are free to use, modify, and distribute this software in accordance with the license terms.

## Citation

If you use LCPO for your research, please cite our [paper](https://openreview.net/pdf?id=l6QnSQizmN):

```bibtex
@inproceedings{
   hamadanian2025online,
   title={Online Reinforcement Learning in Non-Stationary Context-Driven Environments},
   author={Pouya Hamadanian and Arash Nasr-Esfahany and Malte Schwarzkopf and Siddhartha Sen and Mohammad Alizadeh},
   booktitle={The Thirteenth International Conference on Learning Representations},
   year={2025},
   url={https://openreview.net/forum?id=l6QnSQizmN}
}
```
