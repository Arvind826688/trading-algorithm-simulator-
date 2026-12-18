# Trading Algorithm Simulator

An interactive Python Dash & Plotly web application for simulating Moving Average Crossover and RSI trading strategies on synthetic price series.

**Status:** Prototype (uses synthetic random-walk sample data in `trade.py`)

## Key Capabilities

- **Strategy Simulation** (`trade.py`): Implements `moving_average_strategy` (short/long rolling windows) and `rsi_strategy` (RSI buy/sell thresholds).
- **Interactive Dash UI**: Strategy dropdown, parameter slider, and live Plotly price/signal and performance graphs.

## Architecture

```mermaid
flowchart LR
    UI["Dash UI (Dropdown + Slider)"] -->|Callback| Sim["trade.py (MA / RSI Strategies)"]
    Sim --> Data["Synthetic Price Data (pandas / numpy)"]
    Sim --> Charts["Plotly Price & Performance Figures"]
```

## Quick Start

```bash
pip install dash pandas numpy plotly
python trade.py
```

## Tech Stack
- Python 3, Dash, Plotly, pandas, NumPy.

## License
No license file is currently present in this repository.