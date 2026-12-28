# How Many Times Must We Rerun a Data Analyst?

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/how-many-times-must-we-rerun-a-data-analyst.html) | [DOI](https://doi.org/10.5281/zenodo.25723210)

How often must an analyst rerun a data-dependent selection rule to estimate the population mean of its chosen function?

Each run takes an input sample and returns an entire bounded function. For n independent Gaussian observations with unknown mean and identity covariance in dimension d, the minimax squared error is of order d/(nT) when n ≥ Cd and the total number of runs T lies between 1 and d^(1/4). The same tradeoff holds for distributions on d symbols when n ≥ Cd². A sample amplification algorithm uses batches of simulated observations to evaluate projected updates. The lower bound allows adaptive choices of the samples submitted to the analyst.

Keywords: data-dependent queries, adaptive data analysis, sample amplification, generalization, Gaussian mean estimation, discrete distributions
