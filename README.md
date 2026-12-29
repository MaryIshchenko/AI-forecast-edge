# ai-forecast-edge

Can an AI predict real events better than a prediction market? I built this to find out.

## Why I built it

- To test AI and see what it can and can't do
- To practice working with Claude
- For fun

## What it does

It's a Python project that takes questions that are already settled on Kalshi, Polymarket, and Manifold, asks Claude for its predictions, and compares them with what the market thought. Web search stays off during tests, so Claude can't look up the answers.

In my first scoring run, the AI did not beat the market.

## Try it

This runs on sample questions with a fake forecaster, so you don't need an API key:

```bash
pip install -r requirements.txt
python src/run_experiment.py --mock
```
