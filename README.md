# How many matrix–vector products determine rare Gaussian quadratic-form probabilities?

**[Read the English draft (PDF)](paper.pdf)** · [Japanese draft (PDF)](paper.ja.pdf) · [日本語の概要](README.ja.md)

How much extra work does it take to estimate a one-in-a-trillion risk after estimating a one-in-a-million risk?

We study a Gaussian quadratic form whose matrix is accessible through exact matrix–vector products. One estimate must meet a prescribed relative error at every threshold down to the chosen minimum probability.

For positive definite matrices with eigenvalues in a fixed interval bounded away from zero, we prove matching upper and lower bounds on the worst-case number of products. At fixed accuracy and confidence, the cost grows logarithmically with the reciprocal of the minimum probability until it reaches the order of the matrix dimension. The bounds count queries only. Postprocessing time is excluded.

The paper also examines how knowing the trace or higher spectral moments changes the cost. Section 7 illustrates the estimates with a synthetic camera inspection experiment.
