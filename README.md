# Vietnam Quant (`vietnamquant.com`) — Daily Cryptographic Ledger Anchors

- **Scope:** Vietnam Equities (HOSE / HNX / UPCoM) — Independent Systematic Execution.
- **Data Status:** Live Real-Time Forward-Test Ledger (Simulated Execution on Live Exchange Feed, Net of Fees, Tax & Slippage).
- **Verification:** Append-Only SHA-256 + Bitcoin OpenTimestamps Daily Anchor (`20:00 UTC+7`).
- **Cooperation:** 100% Non-Custodial, Trade-Execution-Only API (Open for Pilot / Prop Desk Evaluation).

## How to Independently Verify Any Daily Anchor
1. Download both `anchors/YYYY-MM-DD_ledger.txt` and `anchors/YYYY-MM-DD_ledger.txt.ots` from this repository.
2. Drag and drop both files simultaneously onto [https://opentimestamps.org/](https://opentimestamps.org/) (or run `ots verify YYYY-MM-DD_ledger.txt.ots`).
3. Confirm that the SHA-256 digest in `YYYY-MM-DD_ledger.txt` matches the live ledger at `https://vietnamquant.com` and is attested by the Bitcoin blockchain.
