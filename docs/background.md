# Project Background — Yufei Qiao

This file captures the context relevant to building the Python/pandas learning project. It is a reference for future sessions.

---

## About Me

- Computer Engineering graduate (UBC, BASc, 2018)
- Stronger background in Java, SQL/MySQL, PHP, debugging, and backend development
- Returning to technical work after a period in education consulting (2022–2024)
- Python and pandas are **new and actively developing skills** — this project is how I'm learning them
- Goal: build practical, defensible Python/pandas skills through a finance-related CSV automation project

---

## My Python/Pandas Skill Level (Honest)

- Comfortable with: variables, loops, functions, lists/dictionaries, file handling, basic scripts
- **pandas: new — learning through this project**
- Do not assume advanced Python knowledge; explain things clearly
- By the end of this project, the goal is light practical experience with pandas

---

## The Project

**Title:** Commodity Futures Margin & Settlement Reporting Automation

**Type:** Independent learning project using synthetic (made-up) data

**Stack:** Python, pandas, CSV files only

**Story:** During a Java backend internship at a financial exchange technology company (Esunny, affiliated with Zhengzhou Commodity Exchange), I was exposed to how financial systems rely on structured rules, settlement data, margin logic, and repeated reporting workflows. I wanted to explore how similar workflows could be handled with Python and pandas. This project simulates that.

---

## Input CSV Files

| File | Key Columns |
|------|-------------|
| `positions.csv` | member_id, account_id, product, contract, direction (long/short), lots, open_price, previous_settlement_price, current_settlement_price |
| `contract_specs.csv` | product, contract, contract_multiplier, margin_rate, price_limit_rate, currency |
| `member_funds.csv` | member_id, available_cash, settlement_reserve, previous_margin_balance |
| `collateral.csv` | member_id, collateral_type, market_value, haircut_rate |
| `market_prices.csv` | contract, current_settlement_price, previous_settlement_price, daily_price_change |

---

## Calculations to Perform

- Contract / notional value
- Daily mark-to-market P&L
- Required margin (based on margin rate)
- Collateral value after haircut
- Available margin balance
- Margin shortfall or excess
- Price movement flags
- Missing/invalid data exceptions

Keep calculations simple — this is a learning project, not a real exchange system.

---

## Output Reports

| File | Contents |
|------|----------|
| `daily_member_margin_report.csv` | Member-level: margin requirement, available funds, collateral-adjusted balance, P&L, shortfall/excess, exception flag |
| `contract_exposure_report.csv` | Contract-level: position value, mark-to-market P&L, required margin, price movement flag |
| `margin_exception_report.csv` | Members/accounts with insufficient margin, abnormal price movement, missing prices, invalid records |
| `data_quality_report.csv` | Missing values, duplicates, invalid contract codes, negative lots, missing member or price data |

---

## Key Financial Concepts (Plain Language)

- **Product:** commodity type (e.g. cotton, sugar, oil)
- **Contract:** a specific futures contract (e.g. Cotton May 2026)
- **Position:** who holds what and how much — NOT the same as price
- **Lots:** number of contracts held
- **Long:** profits if price goes up
- **Short:** profits if price goes down
- **Margin:** money required to back a position
- **Collateral haircut:** reduction applied to collateral value for safety
- **Mark-to-market P&L:** daily profit/loss based on settlement price movement
- **Shortfall/excess:** whether available funds cover required margin

---

## What This Project Should NOT Claim

- Not a real exchange system
- Not using real trading data
- Not a PFE model or Basel-compliant risk engine
- Not production-grade
- Data is entirely synthetic

---

## How to Help Me Learn

- Explain pandas concepts clearly — I am learning as we build
- Walk through each step before writing code
- Point out common beginner mistakes when relevant
- Keep the code readable and well-commented
- Build incrementally: one piece at a time
