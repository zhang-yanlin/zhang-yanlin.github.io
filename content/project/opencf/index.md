---
title: OpenCF car-following benchmark
date: '2026-09-15T00:00:00Z'
summary: A shared test of how well a model predicts a following vehicle’s response to its leader.
tags:
- Traffic Flow Modeling
- Trajectory Data
url_code: https://github.com/sungyong-chung/OpenCF-Benchmark
links:
  - name: Leaderboard
    url: https://sungyong-chung.github.io/OpenCF-Benchmark/
  - name: Test data
    url: https://github.com/sungyong-chung/OpenCF-Benchmark/tree/main/benchmark_data
  - name: ITSC paper
    url: /publication/opencf/
---

With Sungyong Chung and Alireza Talebpour, I worked on OpenCF, an open benchmark built from observed leader–follower trajectories. Models are tested on common held-out pairs. Short-horizon predictions measure immediate responses, while longer simulations reveal how spacing errors accumulate.

The [benchmark repository](https://github.com/sungyong-chung/OpenCF-Benchmark) provides test inputs, evaluation scripts, and a link to the leaderboard.
