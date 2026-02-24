# Undergrad-thesis_PI-VAE-for-Cosmological-Field-Reconstruction-Parameter-Inference
A PI-VAE approach to cosmological parameter inference and reconstruction

In modern cosmology, predicting cosmological pa-
rameters is key to understanding the fundamental physical laws
of the universe and dictating how cosmic structures are formed,
evolve, and are observed. Parameters such as the total matter
density (Ωm) and the amplitude of matter fluctuations (σ8) cannot
be measured directly; instead, they have to be predicted based on
complicated, high-dimensional simulation maps or observational
data. Due to the complexity of these high-dimensional maps, tra-
ditional deep learning models often fail to give meaningful results,
as they may learn shortcuts to statistical patterns that appear
correct but ignore the actual laws of physics. In this work, a
Physics-Informed Variational Autoencoder (PI-VAE) is proposed
as a combined framework for learning compact representations of
cosmological fields while directly imposing fundamental physical
constraints to accurately reconstruct multi-channel cosmological
fields and infer key cosmological parameters from the learned
latent space. By attaching a lightweight parameter regression
head to the VAE, we investigate how physical information
stored in the latent representation can be used for parameter
predictions. We use the CAMELS (Cosmology and Astrophysics
with Machine Learning Simulations) dataset, which comprises
thousands of hydrodynamical simulations intended to systemat-
ically vary cosmological and astrophysical parameters [3]. Our
findings, supported by ablation experiments, highlight the poten-
tial of physics-guided deep generative models for cosmological
analysis by showing that physics-informed latent representations
can simultaneously achieve meaningful cosmological parameter
inference and accurate field reconstructio
