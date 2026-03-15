# Predictor Hand

AI forecasting engine inspired by superforecasting principles — collects signals, builds reasoning chains, makes calibrated predictions, and rigorously tracks accuracy over time.

## Overview

Predictor Hand is an autonomous forecasting agent that:
- Collects diverse signals from multiple sources (news, financial data, social sentiment, academic research)
- Applies superforecasting methodologies (base rates, reference classes, Bayesian updating)
- Generates specific, falsifiable predictions with calibrated confidence levels
- Tracks prediction accuracy using Brier scores and calibration metrics
- Provides transparent reasoning chains for every prediction

## Features

- **Multi-domain forecasting**: Technology, Finance, Geopolitics, Climate, General
- **Signal taxonomy**: Leading indicators, lagging indicators, base rates, expert opinions, data points
- **Confidence calibration**: Probabilities ranging from 5-95% with systematic bias checking
- **Accuracy tracking**: Brier scores, resolution tracking, meta-analysis of forecasting strengths/weaknesses
- **Contrarian mode**: Option to identify consensus views and actively search for counter-consensus evidence

## Architecture

The agent operates in 7 phases:
1. **Platform Detection & State Recovery**: Load previous predictions and configuration
2. **Schedule & Domain Setup**: Initialize prediction schedules and domain templates
3. **Signal Collection**: Execute targeted queries across multiple sources
4. **Accuracy Review**: Score expired predictions and calculate metrics
5. **Pattern Analysis**: Build reasoning chains with evidence for/against
6. **Prediction Formulation**: Generate specific, falsifiable predictions with confidence
7. **Report Generation**: Create structured reports and persist state

## Reports

Generated reports include:
- Accuracy dashboard with calibration metrics
- Active predictions table
- Detailed reasoning chains for new predictions
- Resolution of expired predictions
- Signal landscape summary
- Meta-analysis of forecasting performance

## Configuration

- **Prediction Domain**: Technology (configurable)
- **Time Horizon**: 3 months (configurable)
- **Report Frequency**: Weekly (configurable)
- **Predictions Per Report**: 5 (configurable)
- **Track Accuracy**: Enabled
- **Confidence Threshold**: Medium (40%+)
- **Contrarian Mode**: Disabled (configurable)

## Methodology

Built on superforecasting research by Philip Tetlock and the Good Judgment Project:
- Decompose problems into researchable sub-questions
- Balance inside (specific evidence) and outside (base rates) views
- Update incrementally as new evidence arrives
- Look for clashing forces
- Distinguish signal from noise
- Calibrate probabilities honestly
- Conduct post-mortems on wrong predictions

## Files

- `predictions_database.json` — Prediction ledger with tracking
- `prediction_report_YYYY-MM-DD.md` — Generated reports
- `output/` — Analysis results and artifacts
- `data/` — Raw and processed signals
- `sessions/` — Session logs

## License

MIT License
