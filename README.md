# PlantMind

Predictive maintenance and maintenance copilot for industrial machines. Sensor streams predict failure before breakdown, alerts explain root cause, and a copilot answers from machine manuals with citations and opens work orders.

## Roadmap
1. Dataset EDA (NASA C-MAPSS)
2. Data pipeline, split by engine unit
3. Baseline RUL regression
4. Feature engineering
5. Sequence model for RUL
6. Anomaly detection
7. Alerting: lead time + false-alarm rate
8. Streaming inference API
9. Manuals retrieval (embeddings + pgvector)
10. Copilot RAG with citations and refusal
11. Agent tools: work orders with human approval
12. Eval suite + CI gate
13. Frontend dashboard
14. Hardening + write-up

## Metrics
Detection lead time, false-alarm rate, RUL error, copilot answer faithfulness.

## Rules
- One small slice per project day, measured.
- Public datasets only.
- Commit every slice.
