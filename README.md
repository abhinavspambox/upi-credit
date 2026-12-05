# UPI × Credit

[![Live](https://img.shields.io/badge/Live_dashboard-open-c6ff3d?style=flat-square&logo=githubpages&logoColor=black)](https://abhinavspambox.github.io/projects/upi-credit/) ![Python](https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white) ![No dependencies](https://img.shields.io/badge/dependencies-none-success?style=flat-square) [![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

**Everyday spending in India lives on the UPI QR code.** This project measures how far UPI has pulled away from credit cards and designs a "credit on QR" product for a premium card issuer.

[**Live dashboard**](https://abhinavspambox.github.io/projects/upi-credit/) · [Portfolio](https://abhinavspambox.github.io/) · [Dataset](https://github.com/abhinavspambox/india-payments-data)

![UPI × Credit dashboard](docs/screenshot.png)

## The signal

| Measure | Value |
| --- | --- |
| UPI transactions, Oct 2026 | 25.47 billion (record) |
| UPI value, Oct 2026 | ₹31.53 lakh crore |
| Average UPI payment, Jan → Oct 2026 | ₹1,306 → ₹1,238 |
| UPI value vs all card spend, each month Jan–Sep 2026 | 13.5× to 15.2× |

Only RuPay credit cards can be linked to UPI, and they already carry about 38% of credit card transactions by volume but about 8% by value (Bernstein, Oct 2025).

## The product

A **"credit on QR" companion** for a premium cardholder: a virtual RuPay credit card on the same credit limit, capped rewards on small QR payments, one statement, and customer-set spend caps.

**North star:** monthly active days across both cards. **Guardrails:** reward cost per transaction, fraud loss rate, delinquency.

## Riskiest assumption

Do premium cardholders want rewards on small QR payments at all? Planned test: 8 interviews plus a fake-door "Link to UPI" button that counts taps. *Status: not yet run.*

## How to use

**1. View it online (no setup).** Open the [live dashboard](https://abhinavspambox.github.io/projects/upi-credit/). It works on phones and desktops.

**2. Run it on your computer.** You need [Python 3](https://www.python.org/downloads/). Nothing else to install: the script uses only the standard library.

```bash
git clone https://github.com/abhinavspambox/upi-credit.git
cd upi-credit
python3 analysis.py        # on Windows: python analysis.py
```

It reads `data.csv` (UPI) and `card_monthly.csv` (cards) and prints a month-by-month table of UPI volume, value and average payment, how many times all card spend UPI moved that month (the `UPI / cards` column), and growth since January.

To view the dashboard offline, open `index.html` in any browser (double-click it). It's a single self-contained file, so no server is needed.

**3. Reuse the data.** The CSV files open in Excel or Google Sheets and load with one line of pandas. Every row has a `source_url`, so you can check any number against the original release. For the same data across all projects, see [India Payments Data](https://github.com/abhinavspambox/india-payments-data).

## Files

| File | Contents |
| --- | --- |
| `data.csv` | UPI volume and value by month, Jan–Oct 2026, with source links |
| `card_monthly.csv` | Credit card spend by month, for the UPI-vs-cards comparison |
| `analysis.py` | Reproduces every number on the dashboard |
| `index.html` | The dashboard (open in a browser) |

---

Part of [Abhinav Kumar Tarkar's product portfolio](https://abhinavspambox.github.io/). Figures are compiled from public RBI and NPCI releases as reported in the press; every row links to its source. Product proposals are my own and do not reflect any employer's plans.
