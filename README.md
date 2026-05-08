# Optimized Smart Trader

A Python-based algorithmic trading and backtesting system designed to simulate trading strategies using historical market data.

## Features

- Fair value estimation models
- Dynamic inventory/risk management
- Position limits
- Multi-level order book processing
- Market auction factor (MAF) bidding strategy
- Automated trade execution simulation
- Daily PnL tracking and backtesting

## Technologies Used

- Python
- Pandas
- Dataclasses

## Strategy Overview

The strategy evaluates bid/ask edges against estimated fair values and dynamically adjusts thresholds based on current inventory exposure.

Key concepts include:
- Inventory skew adjustment
- Position flattening before market close
- Liquidity-aware execution
- Statistical anchor estimation

## Running the Project

Install dependencies:

```bash
pip install pandas
