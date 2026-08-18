<img src="assets/uom.jpeg" alt="The University of Manchester" width="220">

# Summer School: Hands-on Scientific Machine Learning

Materials for the **Hands-on Scientific Machine Learning** summer school.

Spin-up session led by Sergio Angelini & Nianzhi Hang ·  Materials prepared by Vijay Nandurdikar

Organisers: Dr Miguel Beneitez, Dr Tim Tang & Dr Saleh Rezaeiravesh · The University of Manchester

## Pre-course: Python for ML Spin-Up

A beginner-friendly notebook to get everyone up to speed before the course starts. No prior Python experience needed.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VijayN10/Summer-School-Hands-on-Scientific-Machine-Learning/blob/main/Python_for_ML_Spin_Up.ipynb)

**What it covers:**

1. Just enough Python — variables, lists, loops, functions
2. Estimating π with a Monte Carlo simulation
3. NumPy, Matplotlib, and SciPy basics
4. Training a small neural network to learn sin(x) with PyTorch
5. CPUs, GPUs, and parallelism — including hands-on shared-memory (OpenMP-style multiprocessing) and message-passing (MPI with mpi4py) exercises, plus a JAX GPU demo
6. Reading error messages and debugging
7. A final challenge to test yourself

## How to run

**During the school — MaSC portal:**

1. Log in to the [MaSC portal](https://masc-portal.soe.manchester.ac.uk) (on campus or UoM VPN).
2. At the *Server Options* screen choose **4 CPU cores** and **0 GPUs**, then start the session. (To change later: **File → Hub Control Panel → Stop My Server**, then restart.)
3. In the file browser, open `ml-summer-school-2026` (the shared course folder). If it's missing, run in a Terminal: `ln -s /mnt/projects/ml-summer-school-2026 ~/ml-summer-school-2026` and refresh.
4. Copy the notebook to your home folder (the shared folder is read-only): `cp ~/ml-summer-school-2026/Python_for_ML_Spin_Up.ipynb ~/`
5. Open your copy and select the **"Python (ML Summer School 2026)"** kernel — all packages are preinstalled.

GPU work runs through short Slurm batch jobs — the portal has only 4 GPUs in total, so please don't hold one in a notebook session. Section 5 of the notebook walks through it.

**Colab (optional):** click the Colab badge above — everything runs in your browser, nothing to install.

**Locally (optional):**

```bash
git clone https://github.com/VijayN10/Summer-School-Hands-on-Scientific-Machine-Learning.git
cd Summer-School-Hands-on-Scientific-Machine-Learning
pip install jupyter numpy scipy matplotlib torch jax
jupyter notebook Python_for_ML_Spin_Up.ipynb
```

---

<sub>Licensed under the [MIT License](LICENSE) — free to use and adapt with attribution.</sub>
