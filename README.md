# Safaricom: Telco or Bank? A Sum-of-the-Parts Valuation

An Excel model that values Safaricom by splitting it into **M-Pesa** and **the rest of the group**, valuing each with its own multiple and comparing the result with the market price. It then reverses the model to ask a different question: if the rest of Safaricom is valued like a telco, *what multiple does today's share price imply for M-Pesa?*
![Summary of results](summary.png)

**One-page memo:** [Safaricom_SOTP_Memo.pdf](Safaricom_SOTP_Memo.pdf)

## Key findings (share price KSh 34.50, 18 November 2026)

- **Base-case value: KSh 30.20 per share**, 12.5% below the price, within a range of **KSh 20.83 to KSh 43.03**.
- If the rest of Safaricom is valued like a telco (5.2x EBITDA), today's price implies **M-Pesa trades at about 9.5x to 11.1x EBITDA**, close to Airtel Money's 10.5x.
- The market therefore **already prices M-Pesa like a mobile money business**. On these assumptions Safaricom looks fairly priced to slightly rich, not clearly undervalued.
- Justifying the current price needs an M-Pesa multiple of about **12.0x at a 30% margin, 10.3x at 40%, and 9.3x at 50%**.

| | Low | Base | High |
|---|---|---|---|
| M-Pesa EBITDA margin (assumed) | 35% | 42% | 48% |
| M-Pesa EV/EBITDA | 5.2x | 7.9x | 10.5x |
| Rest of group EV/EBITDA | 4.1x | 5.2x | 7.1x |
| Enterprise value (KSh bn) | 974.4 | 1,349.9 | 1,863.7 |
| **Value per share (KSh)** | **20.83** | **30.20** | **43.03** |
| vs price of KSh 34.50 | -39.6% | -12.5% | +24.7% |

Market snapshot: market cap about KSh 1,382bn, enterprise value about KSh 1,522bn, P/E 14.4x, EV/EBITDA 6.9x, dividend yield 5.8%.

## Method

1. Estimate **M-Pesa EBITDA** as FY26 M-Pesa revenue (KSh 182.7bn) times an assumed margin (low, base, high).
2. **Rest of group EBITDA** is group EBITDA (KSh 220.5bn) minus M-Pesa EBITDA.
3. Apply a **telco multiple** to the rest of the group, and a blend of telco and mobile money multiples to M-Pesa.
4. Add the parts, **subtract net debt** (KSh 139.8bn), and divide by shares outstanding (about 40.07bn).
5. **Reverse the model** to find the M-Pesa multiple the market price implies, and build a **sensitivity table** of value per share against M-Pesa margin and multiple.

## How to use the workbook

Open `Safaricom_SOTP_Model.xlsx`. The sheets are:

| Sheet | What it holds |
|---|---|
| Conclusion | Key findings and what they mean (the text updates from the model) |
| Inputs | Reported figures with source, period and a *Verified?* status |
| Market | Market cap, enterprise value and multiples |
| Peers | MTN, Vodacom, Airtel Africa and Airtel Money multiples, with dates and sources |
| SOTP | The valuation, the implied M-Pesa multiple, a margin sanity check and the sensitivity table |
| About | Method, sources, assumptions and limits |

To test your own view, change the yellow **M-Pesa margin** cells on the SOTP sheet and the peer multiples on the Peers sheet. Everything else updates.

## Limitations

- Safaricom **does not disclose M-Pesa's profit**, so the margin is an assumption.
- Ethiopia's losses sit inside the "rest of the group".
- Minorities and leases are ignored in the enterprise value.
- Peer multiples come from data sites and carry different dates (Vodacom and Airtel Africa are older readings). Airtel Money has only just listed, grows faster and earns in dollars, so its multiple is an upper reference, not a target.
- The model uses FY26 figures and does not forecast.
- Safaricom figures were cross-checked across several press reports; the official results documents were not opened. Check the *Verified?* column on the Inputs sheet.

**Educational project, not investment advice.**

## Sources

- Safaricom FY26 and HY27 (six months to 30 September 2026) results, as reported in the press
- NSE share price, 18 November 2026
- multiples.vc and alphaspread.com for peer multiples (dates on the Peers sheet)
- Airtel Money half-year results to September 2026 and its London Stock Exchange listing

## Files

| File | Description |
|---|---|
| `Safaricom_SOTP_Model.xlsx` | The valuation model |
| `Safaricom_SOTP_Memo.pdf` | One-page summary of the findings |
| `summary.png` | Image of the one-page summary |

## Skills shown

Valuation (sum-of-the-parts, EV/EBITDA, reverse valuation), sensitivity analysis, financial modelling in Excel, source verification, and clear written communication.

## Author

**James G. Masaulu**, Economics and Mathematics, University of Nairobi

- LinkedIn: [linkedin.com/in/james-masaulu-0b065a282](https://www.linkedin.com/in/james-masaulu-0b065a282)
- GitHub: [github.com/james2025-stack](https://github.com/james2025-stack)
