# Intelligent Optimisation of DC Motor Speed Control Using GA, PSO, and Hybrid GA-PSO

**Course:** EEM349 Computational Intelligence (2026/2027, Semester 1)  
**Group:** Group 11  
**Members:** Divyesh A/L Subash Sun (23303325), Agilendharaan a/l Prabhakaran (23300731), Anas Lukman bin Anuar (23304196)  
**Environment:** Python 3 (Google Colab) - `numpy`, `scipy`, `pandas`, `matplotlib`

### Overview & Reproducibility
This notebook formulates PID gain tuning ($K_p, K_i, K_d$) for a DC motor tracking a $1.0\text{ rad/s}$ step reference and compares **Genetic Algorithm (GA)**, **Particle Swarm Optimisation (PSO)**, and **Hybrid GA-PSO** against an untuned PID baseline and Random Search under an identical **1,500 fitness-evaluation budget**.  
* **To reproduce all results:** Run **Runtime → Restart session and run all**.  
* **Random seeds:** Single-run demonstrations use `seed = 42`; the 20-run benchmark and sensitivity studies use `seeds = 1..20`.

https://colab.research.google.com/drive/1R9CtB1IuWE87mxonmaVvAKeZwLYdjjpz
