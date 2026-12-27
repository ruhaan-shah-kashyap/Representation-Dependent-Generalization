# Representation-Dependent Generalization

**Can curvature predict differences in generalization caused by equivalent input encodings?**

Initial research proposal — December 27, 2026

## Background

One question I want to explore is why neural networks can learn the same underlying problem differently depending on how the input is represented. Two encodings can contain exactly the same information, but that does not necessarily mean a neural network trained on one will perform as well as a network trained on the other.

What interests me is whether these differences can be explained, at least partly, by the geometry of the loss landscape.

## Research question

When the underlying learning task stays the same, how does changing the input representation affect generalization, and can loss landscape curvature predict those changes?

## Hypothesis

My hypothesis is that information-equivalent input representations can lead to systematically different generalization outcomes. I also hypothesize that curvature measurements taken during or after training may help predict these differences.

I want to test whether curvature provides useful predictive information beyond simpler measurements such as training loss and model size.

## Planned experiments

- Construct controlled learning tasks with multiple information-preserving input encodings.
- Train neural networks across different representations, architectures, learning rates and random seeds.
- Compare models using matched parameter counts and training budgets where possible.
- Measure training and held-out test performance, along with curvature statistics such as estimates of the largest Hessian eigenvalue and Hessian trace.
- Test whether curvature predicts generalization across held-out experimental configurations.
- Investigate whether any observed relationship survives changes in parameterization, input scaling and optimization settings.

An important part of the experiment will be separating the effects of representation from differences in convergence and model capacity. Curvature itself can depend on parameterization, so a correlation alone would not establish a causal explanation.

## What would count as evidence?

The hypothesis would gain support if equivalent encodings consistently produced different test performance under controlled conditions, and curvature improved predictions of those differences on experiments not used to fit the predictive model.

If the differences disappear after controlling for convergence, or curvature fails to improve predictions over simpler baselines, the hypothesis would need to be revised.

## Project status

This repository records the initial research direction. The experimental protocol and literature review are still being developed. No final results, causal conclusions or claims of originality are being made at this stage.

I plan to document the methodology, code, experimental results and limitations here as the project develops.
