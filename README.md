# 🚀 Solana MEV Sniper Bot

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)
![Status](https://img.shields.io/badge/status-active-green.svg)

A high-frequency arbitrage and MEV (Maximum Extractable Value) bot designed for the Solana ecosystem. This bot monitors the mempool for large liquidity injections on Raydium and Orca, executing front-run and back-run strategies with minimal latency.

## ⚡ Features

- **Mempool Monitoring:** Real-time scanning of pending transactions via gRPC.
- **DEX Integration:** Supports Raydium, Orca, and Jupiter Aggregator.
- **Slippage Protection:** Dynamic slippage adjustment based on volatility.
- **Jito Bundles:** Support for Jito-Solana validator client to guarantee transaction inclusion.
- **Anti-Rug Logic:** Basic checks for liquidity lock and contract ownership renovation.

## 🛠 Installation

```bash
git clone [https://github.com/trampua/Solana-MEV-Sniper.git](https://github.com/trampua/Solana-MEV-Sniper.git)
cd Solana-MEV-Sniper
pip install -r requirements.txt
