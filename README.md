# rattle-stats

Pure-Rattle streaming statistics, bounded-memory quantile estimation (`TDigest`), probability distribution divergences, and **Wald's Sequential Probability Ratio Test (`Sprt`)** for the [Rattle](https://github.com/anthropics/rattle) programming language (`x86_64-linux`).

## Features

- **Numerically Stable Streaming Moments (`OnlineMoments`, `Ewma`)** — Welford single-pass mean/variance/stddev with Chan's parallel merge formula, plus Exponentially Weighted Moving Average (`Ewma`).
- **Streaming Quantile Estimator (`TDigest`)** — Dunning's `t-digest` sketch with $\arcsin$ $k_1(q, \delta)$ tail-preserving centroid compression for sharp `p50`, `p90`, `p95`, `p99`, and `cdf` queries in bounded memory.
- **Information-Theoretic Divergences** — Normalized symmetric Jensen-Shannon divergence (`js_divergence` $\in [0, 1]$), smoothed Kullback-Leibler divergence (`kl_divergence`), Total Variation distance (`total_variation_distance`), and Pearson's $\chi^2$ goodness-of-fit statistic (`chi_square_statistic`).
- **Wald's Sequential Probability Ratio Test (`Sprt`)** — Sequential hypothesis testing ($H_0$ vs $H_1$) over both categorical/multinomial distributions and Bernoulli rates with configurable Type-I ($\alpha$) and Type-II ($\beta$) error bounds (`AcceptH0`, `AcceptH1`, `Continue`).

## Bazel Usage

```python
bazel_dep(name = "rattle_stats", version = "0.1.0")
git_override(
    module_name = "rattle_stats",
    remote = "https://github.com/PraxisGrove/rattle-stats.git",
    commit = "<COMMIT_SHA>",
)
```

## License

Apache-2.0
