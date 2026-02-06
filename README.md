# Incentive Modeling

DeFi incentive campaign analysis and modeling tool built with Streamlit.

## Features

### Incentives Computation
Calculate relationships between capacity, budget, and incentive rate using the invariant:

```
budget = capacity × rate × (duration / 365)
```

- **Single Variable mode**: Fix one variable, visualize valid combinations of the other two
- **Two Variables mode**: Input two known values, calculate the third

### Campaign Simulation
Simulate up to 5 concurrent incentive campaigns over time with growing capacity. Three distribution strategies:

- **Variable Rate**: Distributes budget evenly across all epochs
- **Fixed Rate**: Maintains constant annual rate until budget is exhausted
- **Capped Rate**: Merkl approach — compares needed vs available per epoch, dilutes when necessary

Includes interactive charts (rate vs capacity, budget consumption) and CSV export.

## Setup

```bash
uv sync
```

## Run

```bash
uv run streamlit run app.py
```

The app runs at `http://localhost:8501`.
