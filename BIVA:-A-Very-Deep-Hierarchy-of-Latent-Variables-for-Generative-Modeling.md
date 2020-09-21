Paper link: https://arxiv.org/pdf/1902.02102.pdf

pretty difficult to understand..

Bidirectional-Inference Variational Autoencoder (BIVA), characterized by a skip-connected generative model and an inference network formed by a bidirectional stochastic inference path.

Generative Model:In BIVA, at each layer 1, ..., L − 1 of the hierarchy we split the latent variable in two components, zi = (ziBU,ziTD), which belong to a bottom-up (BU) and top-down (TD) inference path, respectively.


Bidirectional inference network. Due to the non-linearities in the neural networks that parameterize the generative model, the exact posterior distribution pθ(z|x) is intractable and needs to be approximated. As for VAEs, we, therefore, define a variational distribution, qφ(z|x), that needs to be flexible enough to approximate the true posterior distribution, as closely as possible. We define a bottom-up (BU) and a top-down (TD) inference path, which is computed sequentially when constructing the posterior approximation for each data point x,