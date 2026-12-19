### Andrew Cadotte

I build verification-first tooling — quantitative finance, formal methods, and applied ML — with a consistent rule: don't publish a claim without a machine-checked proof or a controlled, adversarial test behind it.

**Formal verification.** [`lean-cross-impact-no-price-manipulation`](https://github.com/cadottea/lean-cross-impact-no-price-manipulation) — a full Lean 4 machine verification (zero `sorry`, zero custom axioms) of passivity conditions under which nonlinear multi-asset transient market-impact models exclude price manipulation, including singular power-law memory kernels. Current work extends the verified framework toward an open pairwise-vs-global positivity question for these kernels.

**Quantitative finance.** [`quantlib-heston-calibration-stress-test`](https://github.com/cadottea/quantlib-heston-calibration-stress-test) — Heston model calibration under deliberately hostile initialization regimes, benchmarked against plain Levenberg-Marquardt and three non-selected control configurations (not just "any hybrid helps" — a real ablation). Result: ~15.7x reduction in held-out pricing RMSE versus hostile-init LM, reproduced across 36+ seed/regime/engine combinations and a 90-run generalization sweep. Reported as calibration robustness and held-out pricing-error reduction — explicitly not realized trading alpha.

[`qcl-native-pack-001`](https://github.com/cadottea/qcl-native-pack-001) — an audited, Lean-compatible engine package for QuantConnect/Lean research workflows, built on systematic ablation of a large mutation-candidate set against historical backtests. All performance figures are historical validation deltas under a fixed research protocol, not live trading results.

**Applied ML.** [`whisper-decoder-control-basin`](https://github.com/cadottea/whisper-decoder-control-basin) — a measured decoder-scoring intervention for whisper.cpp, validated with real cross-model transfer (11–18% relative WER reduction on hard test subsets, small and medium models) at near-constant compute, including the regions where it does *not* help.

---

Methodology across all of this: adversarial and hostile-case testing before any headline number, independent literature review before any novelty claim, and negative results published alongside positive ones.
