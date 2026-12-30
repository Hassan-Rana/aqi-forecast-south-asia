# Evaluation

Test period: 2025-12-24 → 2026-12-24 (trained only on earlier data)

### 1-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 21.8 | 39.1 | 73% | 25.2 |
| Model without occasion features | 21.7 | 38.8 | 73% | 25.2 |
| Persistence (today's AQI) | 24.2 | 44.1 | 70% | 24.2 |
| 7-day mean | 34.1 | 58.8 | 62% | 39.2 |

Per city (model, MAE): delhi 56.4, dhaka 11.7, karachi 9.3, kolkata 21.7, lahore 15.2, mumbai 16.4

### 2-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 28.9 | 49.5 | 65% | 38.5 |
| Model without occasion features | 29.0 | 50.2 | 65% | 38.2 |
| Persistence (today's AQI) | 35.4 | 61.4 | 60% | 39.8 |
| 7-day mean | 37.3 | 64.2 | 60% | 42.8 |

Per city (model, MAE): delhi 69.7, dhaka 16.5, karachi 10.5, kolkata 32.4, lahore 20.4, mumbai 23.9

### 3-day-ahead AQI

| Method | MAE | RMSE | Category accuracy | MAE on festival/event days |
|---|---|---|---|---|
| Model (history + weather + occasions) | 31.1 | 52.5 | 61% | 44.0 |
| Model without occasion features | 30.7 | 51.7 | 62% | 40.2 |
| Persistence (today's AQI) | 41.0 | 69.8 | 58% | 48.5 |
| 7-day mean | 39.3 | 67.3 | 57% | 44.3 |

Per city (model, MAE): delhi 72.5, dhaka 17.7, karachi 11.9, kolkata 36.3, lahore 22.1, mumbai 26.0
