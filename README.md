# Renormalisation-of-Complex-Networks
The flow of complex networks should be consistent with its governing mechanism. We propose an algorithm for renormalisation of complex networks incorporating its underlying governing mechanism.
The algorithm uses probabilistic embedding of nodes of a network into a low dimensional space using variational encoders. The likeliness of a graph in reconstruction is estimated through a variational decoder. The model is trained to maximize ELBO. With the Battacharyya distance as a metric is the latent space, nearby nodes are grouped together. The probabilistic embedding of the supernode endows a hierarchical embedding across scales. The relavant decoder specific to a scale is trained in accordance to the RG condition.

'RG_complex_networks.pdf' contains a detailed presentation of the scheme. 'RG_VAE_gpu.ipynb' contains the implimentation tailored for performance through GPUs.  

## VAE renormalisation group write-up

[`vae_rg/`](vae_rg/) contains the detailed write-up of the scheme, *A Variational-Autoencoder Renormalisation Group for Complex Networks*:

- [`vae_rg/vae_rg_writeup.pdf`](vae_rg/vae_rg_writeup.pdf) — compiled write-up
- [`vae_rg/vae_rg_writeup.tex`](vae_rg/vae_rg_writeup.tex) — LaTeX source (figures in [`vae_rg/figures/`](vae_rg/figures/))
- [`vae_rg/degree_0_4_cell.py`](vae_rg/degree_0_4_cell.py) — notebook cell for the degree-distribution plot across RG levels

![RG levels 0–4](vae_rg/figures/rg_levels_0_4.png)
