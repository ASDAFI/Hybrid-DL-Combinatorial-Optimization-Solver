# Hybrid DL–Combinatorial Optimization Solver

## Introduction
Combinatorial optimization problems have a wide range of applications across various industries, making their efficient solution highly valuable. Traditional solvers aim to find feasible and near-optimal solutions within limited computation time.  
In this study, we explore how **machine learning (ML)** and **deep learning (DL)** techniques can be integrated with traditional combinatorial optimization methods to enhance their performance and scalability.

## Challenges
In machine learning and deep learning, the focus is typically on optimization over continuous spaces. However, incorporating **discrete constraints**—which are fundamental in combinatorial optimization—poses significant challenges. Designing models that can effectively handle such constraints remains an open research problem.

## Our Study
We investigate several case studies and aim to develop a **generalizable framework** for integrating ML/DL with combinatorial optimization approaches.

### Case 1 – Hybrid Branch-and-Price with Graph Neural Networks (GNNs)

#### Graph Multi-Coloring
In the **pricing phase** of the graph multi-coloring problem, one must solve the **Maximum Weighted Independent Set (MWIS)** problem, which serves as a core subproblem in many NP-complete problems.  
In the corresponding notebook (`MWIS`), we compare different solvers—such as greedy heuristics and dynamic programming—and examine their scalability to larger graphs.

##### Semi-Supervised Analysis
We generate synthetic datasets from small graphs and use them to train and evaluate models based on the **MISGIN architecture**. This architecture, introduced in the notebook, provides a semi-supervised framework for learning to approximate MWIS solutions efficiently.
