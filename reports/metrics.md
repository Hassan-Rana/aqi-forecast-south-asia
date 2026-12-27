# Evaluation

Test period: 2025-12-21 → 2026-12-21 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 21.8 | 38.9 | 73% | 24.1 |
| Model without occasion features | 21.9 | 39.0 | 72% | 24.6 |
| Persistence (today's AQI) | 24.3 | 44.2 | 70% | 24.2 |
| 7-day mean | 34.1 | 58.7 | 61% | 39.2 |

Per city (model, MAE): delhi 56.6, dhaka 11.5, karachi 9.4, kolkata 21.5, lahore 15.5, mumbai 16.2

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 29.1 | 49.5 | 64% | 39.6 |
| Model without occasion features | 28.7 | 49.1 | 65% | 37.3 |
| Persistence (today's AQI) | 35.4 | 61.5 | 60% | 39.8 |
| 7-day mean | 37.3 | 64.2 | 59% | 42.8 |

Per city (model, MAE): delhi 67.8, dhaka 16.1, karachi 10.8, kolkata 35.8, lahore 19.9, mumbai 24.3

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 32.8 | 55.9 | 60% | 46.9 |
| Model without occasion features | 32.2 | 55.8 | 62% | 44.4 |
| Persistence (today's AQI) | 40.9 | 69.8 | 58% | 48.5 |
| 7-day mean | 39.2 | 67.2 | 57% | 44.3 |

Per city (model, MAE): delhi 77.7, dhaka 17.8, karachi 11.8, kolkata 40.7, lahore 22.1, mumbai 26.5
