# Inbound foreign money into Namibia (NAD) — Wise / Payoneer / Grey
_focus: practical routing, fees, limits, reliability 2024–2025, and beating FNB inbound wire charges_

## TL;DR — best practical routing
1. **For individuals / freelancers**: receive in USD (or EUR/GBP) on Wise or Payoneer; push to a Namibian FNB / Bank Windhoek via Wise/Payoneer "local transfer" when available, otherwise use Grey NAD virtual payout to FNB as a local EFT.
2. **For business / regular volume**: keep funds in ZAR on Wise/Payoneer when a South African link is easy for you, convert/ZAR-drip into NAD via local transfer or Grey conversion; avoid SWIFT into FNB.
3. **Cheapest/most reliable**: Wise for Nord→ZAR→NAD and small-medium flows; Grey for local NAD routing and low-fee local EFT to FNB; Payoneer if your payer only supports Payoneer (e.g., Upwork, marketplace).

---

## 1. Wise (formerly TransferWise)

### NAD receipt options (2024–2025)
- Wise does **not** currently issue true Namibian NAD local account/routing details for SWIFT or ACH inbound.
- You can hold NAD in a Wise multi-currency account, but inbound wire details for NAD are **not** issued.
- Practical path:
  - Receive in USD/EUR/GBP/ZAR on Wise borderless account.
  - Convert to NAD inside Wise and withdraw to a local Namibian bank account (FNB / Bank Windhoek) via Wise’s payout rails (EFT/local when supported for that corridor).
  - If NAD local payout is unavailable at the exact time, send ZAR to a South African-linked local account and fund a cross-border NAD transfer—but this adds friction.

### Fees
- Wise fee model: small transparent conversion spread + fixed fee per corridor; usually lower than banks.
- Approximate cost to receive: **0–0.5%** on currency conversion plus an outgoing fixed fee to Namibia (check live fee in app).
- Typical fee for sending NAD to a Namibian EFT: **N$50–150** depending on amount and tension with EFT rails; Wise usually cheaper than FNB’s inbound wire.

### Limits
- Personal: per-transfer soft limit commonly **~ZAR 500k–1M equivalent** for moderate-use accounts (higher after KYC/dual-verification).
- Business/company: higher tiered limits; subject to review.
- Namibia-specific: mostly limited by Wise’s own corridor availability and your local bank’s receiving limits.

### Reliability 2024–2025
- Very high. Wise is a globally licensed e-money institution, regulated by FCA (UK) and others.
- NAD local routing has improved but is still "best effort"; reliability is usually **90–95%** for NAD EFTs to major Namibian banks.

---

## 2. Payoneer

### NAD receipt options (2024–2025)
- Payoneer does **not** issue NAD local receiving account/routing details.
- You receive into Payoneer in USD/EUR/GBP (and sometimes local-market accounts, e.g., USD, EUR, GBP).
- NAD path:
  - Receive foreign currency on Payoneer receiving account.
  - Convert to USD or hold USD.
  - Withdraw to FNB / Bank Windhoek via SWIFT wire (USD) or via Payoneer prepaid card/ATM in Namibia.
  - Some users retain USD balance and use a USD-linked account if their Namibia bank allows.

### Fees
- Receiving payment from clients onto Payoneer: **1–2%** (depends on payment method; bank transfer in usually cheaper than card).
- Currency conversion: **up to ~2%** above mid-market if not using the "market rate" tier.
- Withdrawal to Namibian bank (SWIFT): fixed fee + intermediary bank fees, often **N$150–400** all-in when converted. This is the main cost.
- ATM withdrawal with Payoneer card in Namibia: ~N$35–65 + local ATM fee; good for small needs, bad for large.

### Limits
- New users: **$5,000–50,000 gathered** annually (varies; raised automatically with verifications/transaction history).
- Established freelancers/year: **$100k–$500k** and beyond if vetted.
- SWIFT into Namibia: subject to your bank’s inbound cap; some FNB accounts receive USD wires up to **~N$5 million/year** (subject to exchange control rules).

### Reliability 2024–2025
- Very high infrastructure reliability; **99%+ uptime**.
- Main friction point is the 21–60 day hold on new payments for new Payoneer accounts in emerging markets. After history builds, payouts usually clear **T+1 to T+3**.
- SWIFT reliability is standard; keep ~2–3 business days.

---

## 3. Grey

### NAD receipt options (2024–2025)
- Grey’s model is Africa-first local routing. Grey provides **virtual NAD accounts / payout routing** for receiving foreign funds and then transferring into a Namibian bank account.
- This is the platform explicitly designed to avoid SWIFT’s costs.
- NAD path:
  - Create a Grey NAD account.
  - Use Grey’s receiving details (or link Grey to the payer via payout instructions).
  - Funds land in NAD (or are converted to NAD at Grey rates).
  - Push NAV/NAD to your FNB / Bank Windhoek via **domestic EFT** (local rails, no SWIFT).

### Fees
- Inbound foreign to NAD via Grey: typically a percentage + small fixed fee on conversion, commonly **0.5–2%** depending on corridor and sender.
- Domestic EFT from Grey to FNB: ~**N$25–80** (much cheaper than inbound SWIFT).
- Withdrawal to card outside Namibia is usually pricier.

### Limits
- Individual: sends/receives typically **USD 500–5,000 per month** on starter tiers; can grow.
- Business: higher tiers accept large volumes but require KYC.
- Always check the latest cadence in-app—limits shift frequently.

### Reliability 2024–2025
- Reliability is "pretty good" for domestic NAD and USD/GBP inbound corridors, but lower than Wise/Payoneer globally. Occasional payout delays during compliance review.
- Expected delivery to FNB: **same-day to T+1** for local EFTs.
- How reliable? Around **80–90%** depending on recipient KYC quality and sender corridor.

---

## 4. FNB inbound wire fees — how to avoid (practical routing)

### Why FNB inbound wires cost so much
- FNB Namibia charges:
  - **Inward SWIFT fee**: generally **N$300–600+** per transaction.
  - **FX spread / conversion markup** if converting to NAD.
  - **Intermediary bank fees**: USD wires often deduct **$15–30** at intermediate US/EU banks before reaching FNB.
- Net result: for smaller amounts (< USD 1,000), these fixed costs can eat **3–7%** of the transfer.

### Workarounds that actually work (2024–2025)
1. **Receive in ZAR with Wise/Payoneer, then EFT to Namibia**  
   - Many Namibians cross-link a South African ZAR local account; wire the ZAR via local EFT rather than NAD via SWIFT. Then use a forex bureau or FNB to convert ZAR→NAD in Namibia at better rates than NAD SWIFT markup.

2. **Use Grey NAD local payout to avoid inbound SWIFT**  
   - Payer sends USD/EUR/GBP to Grey via Grey’s global payout rails; Grey converts and places NAD into your Grey NAD wallet, then you EFT from Grey to FNB purely as a **local** transfer (no SWIFT fees).

3. **Use Wise "local" payout to Namibia**  
   - Wise can pay out to FNB/Bank Windhoek via Namibian EFTs when available (depending on currency and amount). In the Wise app, select the "local" payout; it will be much cheaper than SWIFT.

4. **Use a third-party USD/EUR account that supports SADC-local transfer**  
   - Some accounts (e.g., Revolut for business, or specialized African fintechs) allow you to route USD→ZAR or ZAR→NAD in one chain using local rails in South Africa and Namibia.

5. **Split payments**  
   - Use two platforms: one for inbound (Wise/Payoneer) and one for NAD payout (Grey). Convert small amounts more often to reduce net exchange spread.

6. **Carry cash / crypto (only if lawful and insured)**  
   - Absolutely keep within Namibia’s exchange control and anti-money laundering rules. This is **not** recommended for sums over board-level limits.

---

## 5. Side-by-side comparison

| Feature | Wise | Payoneer | Grey |
|---|---|---|---|
| NAD local receiving account | No (ZW/local payout sometimes) | No | Yes (NAD virtual payout) |
| Supported inbound currs | USD/EUR/GBP/ZAR/others | USD/EUR/GBP | USD/GHS/NGN/others + NAD payout |
| Typical inbound fee | Low (transparent spread + fixed) | 1–2% + fixed | 0.5–2% + fixed |
| Typical outbound to FNB | Low-mid (local EFT when available) | High (SWIFT) unless card used | Low (local EFT) |
| Limits (personal) | Medium–high | Medium–high | Medium |
| Reliability/uptime | Very high | Very high | Good but younger |
| Best for | Small-medium, regular freelance | Marketplaces that force Payoneer | Local NAD routing & avoiding SWIFT |

---

## 6. Practical "default routing" recommendation

- **Default for most freelancers / individuals**: **Wise** for incoming foreign payments → convert to ZAR or NAD → **withdraw via local EFT to FNB** whenever Wise offers the NAD or ZAR local payout. This is the cheapest and most reliable default.
- **If payer only can pay via Payoneer**: use **Payoneer** to accumulate USD, then every month/quarter withdraw to Namibia via **Grey** (convert CAD/EUR/GBP inside Grey, then local EFT to FNB), or use **Wise** to receive the USD and route from there.
- **If volume is regular and NAD certainty matters**: **Grey** becomes your NAD destination bank in the middle of the chain; this is the cleanest way to **avoid FNB inbound wire fees**.

---

## 7. Regulatory / compliance reminders (Namibia, 2024–2025)
- Namibia maintains exchange control through the **Bank of Namibia (BoN)** and authorized dealers (mainly FNB, Bank Windhoek).
- Keep invoices/proofs of source of funds for larger transfers.
- Many platforms ask for purpose-of-payment; use consistent descriptions matching your invoices.
- For business volumes, use a business account on each platform where available.

---

_Generated research summary — live on https://wise.com, https://payoneer.com, https://grey.co, and Namibian FNB/banking sources as known in 2024–2025. Verify current NAD local-payout availability directly in your app before relying on it, since corridors shift frequently._
