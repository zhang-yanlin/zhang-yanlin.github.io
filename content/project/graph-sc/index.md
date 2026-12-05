---
title: Graph-regularized synthetic control
date: '2026-10-16T00:00:00Z'
summary: Estimating a counterfactual when many comparison units look alike.
tags:
- Causal Inference
url_pdf: https://arxiv.org/pdf/2610.24113
links:
  - name: arXiv
    url: https://arxiv.org/abs/2610.24113
  - name: Waymo data
    url: https://waymo.com/open/data/motion/
---

A synthetic control estimates what would have happened without an intervention by combining observations from comparison units, or donors. When several donors track the same pre-intervention history, quite different sets of weights can fit equally well.

With Sungyong Chung and Alireza Talebpour, I developed Graph-SC to connect similar donors in a graph and discourage sharp differences between their weights. We studied how this choice affects stability in simulations and applied the method to California tobacco sales and driving trajectories.
