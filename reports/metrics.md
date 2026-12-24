# Evaluation

Test period: 2025-12-18 → 2026-12-18 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 22.1 | 39.6 | 72% | 25.8 |
| Model without occasion features | 21.9 | 39.0 | 72% | 25.4 |
| Persistence (today's AQI) | 24.2 | 44.1 | 70% | 24.2 |
| 7-day mean | 34.0 | 58.6 | 62% | 39.2 |

Per city (model, MAE): delhi 58.0, dhaka 11.9, karachi 9.4, kolkata 21.8, lahore 15.1, mumbai 16.1

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 28.6 | 48.9 | 65% | 37.8 |
| Model without occasion features | 28.4 | 48.3 | 64% | 39.0 |
| Persistence (today's AQI) | 35.2 | 61.3 | 60% | 39.8 |
| 7-day mean | 37.2 | 64.0 | 60% | 42.8 |

Per city (model, MAE): delhi 68.1, dhaka 16.1, karachi 10.8, kolkata 33.0, lahore 19.5, mumbai 24.1

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 31.0 | 52.2 | 61% | 41.8 |
| Model without occasion features | 30.7 | 52.3 | 62% | 41.9 |
| Persistence (today's AQI) | 40.8 | 69.6 | 58% | 48.5 |
| 7-day mean | 39.0 | 67.0 | 57% | 44.3 |

Per city (model, MAE): delhi 73.5, dhaka 17.4, karachi 11.9, kolkata 35.6, lahore 21.2, mumbai 26.2
