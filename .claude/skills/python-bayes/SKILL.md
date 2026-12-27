---
name: python-bayes
description: Bayesian inference in Python with Stan through stanli, ArviZ 1.x diagnostics and LOO, posterior summaries computed from draws, and sharing Stan models with R/brms. Use when fitting or checking Bayesian models in Python.
---

# Bayesian Inference in Python

The Python mirror of the r-bayes skill. Models are written in **Stan** and
sampled with **stanli**, so the same `.stan` file runs from R (brms, stanli)
and Python with the same result.

## Core Packages

```bash
uv add stanli arviz numpy polars
```

stanli interprets Stan over precompiled stan-math kernels: **no C++
toolchain and no compile step**. The PyPI wheel includes its runtime.

## Fit a Model

```python
import numpy as np
import stanli

model = stanli.Model(stan_file="models/linear.stan", data=stan_data, seed=1)
fit = model.sample(chains=4, seed=1, warmup=1000, samples=1000)

print(fit.summary(["alpha", "beta", "sigma"]))  # mean, MCSE, quantiles, ESS, R-hat
print(fit.diagnose())                           # divergences, treedepth, E-BFMI, R-hat, ESS
```

Pass Stan code as a string with `stan_code=` instead of `stan_file=`.
`fit.summary()` returns a `Summary` object; `.to_pandas()` converts it.

Sampler options follow CmdStan: `delta` (adapt delta, default 0.8),
`max_depth` (default 10), `metric` (`"diag_e"`, `"dense_e"`, `"unit_e"`),
`inits`, `thin`, `parallel_chains`.

### Write Models That Support Checking

Put pointwise log-likelihood and replicated data in `generated quantities`;
LOO and posterior predictive checks need them.

```stan
data { int<lower=0> N; vector[N] x; vector[N] y; }
parameters { real alpha; real beta; real<lower=0> sigma; }
model {
  alpha ~ normal(0, 2);
  beta ~ normal(0, 1);
  sigma ~ exponential(1);
  y ~ normal(alpha + beta * x, sigma);
}
generated quantities {
  vector[N] log_lik;
  vector[N] y_rep;
  for (n in 1:N) {
    log_lik[n] = normal_lpdf(y[n] | alpha + beta * x[n], sigma);
    y_rep[n] = normal_rng(alpha + beta * x[n], sigma);
  }
}
```

## Convergence Diagnostics

```python
print(fit.diagnose())
n_divergent = int(np.sum(fit.divergences))   # attribute, not a method
```

Thresholds (Vehtari et al., 2021): R-hat < 1.01; bulk and tail ESS > 100 per
chain; no divergences. Divergences mean the posterior was not explored
correctly: reparameterise (non-centred random effects) or raise `delta`, do not
ignore them.

## Posterior Summaries from Draws

```python
beta = fit.stan_variable("beta")          # all chains, flattened

{
    "median": float(np.median(beta)),
    "q2.5": float(np.quantile(beta, 0.025)),
    "q97.5": float(np.quantile(beta, 0.975)),
    "p_positive": float(np.mean(beta > 0)),
    "p_meaningful": float(np.mean(np.abs(beta) > 0.1)),  # threshold from domain knowledge
}
```

Report posterior probabilities of direction and of practically meaningful
effects with their intervals, not "significance".

## ArviZ 1.x

ArviZ 1.0 is a rewrite built on `xarray.DataTree`. Plot functions were renamed
(for example `plot_ppc_dist`, `plot_trace_dist`, `plot_rank`,
`plot_prior_posterior`, `plot_forest`), and the default interval is an 89%
equal-tailed interval.

`fit.to_arviz()` puts every Stan variable in the `posterior` group. Move
`log_lik` and `y_rep` into the groups ArviZ looks for before LOO or PPCs:

```python
import arviz as az

idata = fit.to_arviz()
post = idata["posterior"].to_dataset()
idata["log_likelihood"] = post[["log_lik"]].rename({"log_lik": "y"})
idata["posterior_predictive"] = post[["y_rep"]].rename({"y_rep": "y"})

# PPC plots also need the observed data, on the same dimension as y_rep
import xarray as xr
idata["observed_data"] = xr.Dataset({"y": (("y_rep_dim_0",), y_observed)})

az.summary(idata, var_names=["alpha", "beta", "sigma"], ci_prob=0.95)
loo = az.loo(idata)          # check Pareto k: values > 0.7 make LOO unreliable
az.plot_ppc_dist(idata)
az.plot_rank(idata, var_names=["alpha", "beta"])
```

Without the move, `az.loo()` fails with "log likelihood not found"; without
`observed_data`, `az.plot_ppc_dist()` fails with a `TypeError`.

## Sharing Models with R

brms generates Stan code and data; stanli samples them from Python with the
same result. Export from R, sample in Python:

```r
writeLines(brms::make_stancode(y ~ x, data = d), "models/model.stan")
jsonlite::write_json(brms::make_standata(y ~ x, data = d), "models/data.json",
                     auto_unbox = TRUE, digits = NA)
```

```python
import json
from pathlib import Path

data = json.loads(Path("models/data.json").read_text())
fit = stanli.Model(stan_file="models/model.stan", data=data, seed=1).sample(chains=4, seed=1)
fit.stan_variable("b_Intercept"), fit.stan_variable("b")
```

brms parameter names (`b`, `b_Intercept`, `sd_group__1`, …) carry over.

## marginaleffects

The Python `marginaleffects` package works with statsmodels, scikit-learn and
linearmodels fits, **not** with Stan posteriors. For Bayesian models compute
predictions and contrasts from posterior draws directly:

```python
alpha = fit.stan_variable("alpha")
beta = fit.stan_variable("beta")

x_grid = np.array([-1.0, 0.0, 1.0])
pred = alpha[:, None] + beta[:, None] * x_grid       # draws x grid
contrast = pred[:, 2] - pred[:, 0]                   # effect of x: -1 -> +1

np.quantile(contrast, [0.025, 0.5, 0.975])
```

For non-linear links, transform each draw (`1 / (1 + np.exp(-eta))`) before
summarising; never transform the summary.

## Workflow

1. **DAG** for causal questions (dagitty in R, or reason it out explicitly)
2. **Priors** from domain knowledge; prior predictive check by sampling with
   the likelihood switched off
3. **Fit** with stanli; four chains
4. **Diagnose**: `fit.diagnose()`; resolve divergences before reading results
5. **Check fit**: posterior predictive checks and LOO (Pareto k)
6. **Summarise** from draws, with posterior probabilities and intervals

## Limits of stanli to Know

`optimize()` returns the penalised MLE by default, as CmdStan does
(`jacobian=False`). Before stanli 0.36.0 it always included the Jacobian, which
changes the estimate of any constrained parameter, such as `sigma`. `laplace()`
defaults to `jacobian=True`.

From its documentation: Pathfinder is single-path; standalone generated quantities over an earlier fit
are not available. Approximations (ADVI, Pathfinder, Laplace) are not checked
against the posterior: compare with `sample()` before relying on one.

## Anti-Patterns

```python
fit.divergences()                     # TypeError: it is an array attribute
az.loo(fit.to_arviz())                # fails: move log_lik into log_likelihood first
np.random.seed(1)                     # pass seed= to Model and sample()
p = 1 / (1 + np.exp(-np.mean(eta)))   # transform draws, then summarise
"significant" if q025 > 0 else ...     # report P(effect > 0) and the interval
```
