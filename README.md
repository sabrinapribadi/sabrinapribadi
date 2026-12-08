# Sabrina Pribadi

Data scientist and ML engineer. 6 years of hands-on analytics in mobile networks: radio network planning, traffic and capacity forecasting, site selection. M.Eng. in Information Engineering (computer vision thesis, IEEE conference paper). Google Professional Machine Learning Engineer.

## How I run an ML project

1. **Pass mark first.** Each experiment gets a gate before any run; failed gates are reported, not hidden.
2. **Leakage hunted early.** Time-based splits, out-of-time tests, rolling origins, replication of published benchmarks.
3. **Strong baselines.** Every model must beat a simple method and, where one exists, the published result.
4. **Decisions on record.** Each choice is an ADR with the options, the deciding number and what would prove it wrong.

## Projects (public data, code, results pages)

| Project | Research question | Model work | Outcome (including failures) |
|---|---|---|---|
| [Forecasting benchmark](https://github.com/sabrinapribadi/time-series-forecasting-comparison) · [results](https://sabrinapribadi.github.io/time-series-forecasting-comparison/) | Do zero-shot foundation models beat trained forecasters? | 15 methods: ARIMA, Holt-Winters, gradient boosting, LSTM, N-BEATS, Chronos-2, TimesFM-2.5, Moirai-2.0; rolling 24-hour test over 145 origins; Diebold–Mariano | Found look-ahead leakage in the original benchmark and rebuilt it. Chronos-2 misses by 1.13 °C vs 1.40 °C for Holt-Winters (19% lower error). |
| [AI housing analyst](https://github.com/sabrinapribadi/ai-housing-analyst) · [results](https://sabrinapribadi.github.io/ai-housing-analyst/) | Does a small fine-tuned model match API models on grounded answers? | LoRA fine-tuning of Qwen3-1.7B on Qwen3-8B teacher data (3 seeds), served with vLLM; hybrid retrieval with reranking; two-judge evaluation | Retrieval nDCG@10 0.459 to 0.545. The fine-tuned model failed all three pre-set gates (grounding, abstention, latency and cost); reported in full. |
| [Multimodal damage assessment](https://github.com/sabrinapribadi/multimodal-damage-assessment) · [results](https://sabrinapribadi.github.io/multimodal-damage-assessment/) | Does radar (SAR) add to optical images for building damage? | PyTorch ResNet-18 with an optical-gated SAR branch, Lovász-Softmax loss, ablation against an optical-only twin | Gate (+5 points macro F1) never met in six phases; best +2.2. Optical-only wins on test. |
| [Graph fraud detector](https://github.com/sabrinapribadi/graph-fraud-detector) · [results](https://sabrinapribadi.github.io/graph-fraud-detector/) | Can graph models flag illicit Bitcoin transactions over time? | Random forest, GraphSAGE and GAT on the Elliptic graph; LinUCB bandit for the alert threshold | Found and fixed inverted labels; illicit F1 0.815 vs published 0.788. Every model collapses after a market shutdown (F1 0.904 to 0.031). |
| [Subscription churn at scale](https://github.com/sabrinapribadi/subscription-churn-at-scale) · [results](https://sabrinapribadi.github.io/subscription-churn-at-scale/) | Who to call before they churn, on 410M listening records? | Spark point-in-time features, calibrated LightGBM, out-of-time test; LambdaMART tried | Top 10% of calls reach 65% of churners vs 54% for the current rule. 3 of 8 pre-registered phases failed and are reported. |
| [Well-log lithology](https://github.com/sabrinapribadi/well-log-lithology) · [results](https://sabrinapribadi.github.io/well-log-lithology/) | Does a North Sea rock-type model transfer to another basin? | XGBoost, LightGBM and a 1D CNN on FORCE 2020; blind-well tests; out-of-basin tests on 28,906 Kansas logs | 4th-place level of 13 finalists on blind wells. Transfer failed 0 of 6 gates, so the service is limited to the validated domain. |
| [Next site planner](https://github.com/sabrinapribadi/next-site-planner) · [results](https://sabrinapribadi.github.io/next-site-planner/) | Where would one more mobile site lift speeds for the most people? | Spark on Databricks over 6.4M H3 hexagons, 7 countries; kriging vs LightGBM | LightGBM failed its gate, so kriging was deployed. Plans lift 1.5 to 3.8 times as many people as KPI ranking. |

Each repo has a technical walkthrough (`build.html`), ADRs and CI.

## Tools

PyTorch, Hugging Face (PEFT, TRL), vLLM, LightGBM, XGBoost, scikit-learn, Darts, statsmodels, MLflow, Spark, Databricks, BigQuery, SQL, Python, R, Docker, FastAPI, GitHub Actions.

## Publication

Sabrina, S. Wibirama and I. Ardiyanto, "An Improved Pupil Detection Method under Eyeglass Occlusions", APCoRISE 2019. [doi:10.1109/APCoRISE46197.2019.9318871](https://doi.org/10.1109/APCoRISE46197.2019.9318871)

[LinkedIn](https://www.linkedin.com/in/sabrinapribadi/)
