---
type: decision
title: Rigorous Strategy Validation für addxion-trading
description: Walk-Forward als Standard, Regime-Mapping, strukturelle Edge, realistische Kosten. Die meisten Strategien sterben.
status: decided
owner: mike
updated: 2026-11-30
tags: [decision, trading, backtesting, regime, risk]
sources:
  - id: rohonchain-research
    resource: https://x.com/RohOnChain/status/2127052611899781137
    title: RohOnChain Grok-Bot Research Paper / related threads (Regime, Backtesting)
  - id: trading-repo
    resource: mkmike000/addxion-trading
    title: addxion-trading
---

# Festlegung

Strategie-Discovery und -Validierung in addxion-trading folgen harten Gates. Infrastruktur (Catalog, Units, Kill-Switch) ist vorhanden; die Qualität der Strategien entscheidet.

## Prinzipien (kritisch)

1. **Walk-Forward ist der Standard.**  
   Einfaches In-Sample / Out-of-Sample ist kontaminiert, sobald man mehrfach optimiert. Sliding Windows, Train auf Vergangenheit, Test auf nachfolgendem Fenster. Purged k-fold nur bei ML. Monte-Carlo (Trade-Shuffling) auf Überlebenden vor Live-Kapital.

2. **Signale nur auf closed bars.**  
   Ein Index-Shift trennt echten Backtest von Look-Ahead. Catalog und Indikatoren nutzen nur abgeschlossene Kerzen.

3. **Fees und Slippage entscheiden oft mehr als das Signal.**  
   250 Trades/Jahr bei 0,09 % Round-Trip kosten schon 22,5 % vor Slippage. Immer mit realistischen Kosten testen. Funding bei Perps nicht vergessen.

4. **Jede Idee benennt die Gegenseite.**  
   "Wer verliert auf der anderen Seite und warum systematisch?" Ohne strukturelle Edge kein Live-Status. Reine RSI-/SMA-Crosses haben oft keine.

5. **Regime-Awareness.**  
   Strategien werden mit den Regimen getaggt, in denen sie funktionieren (trending, mean-reverting, high-vol, crisis). Nur dann aktiv. Signale z. B. Trend-Stärke, Volatilität, Korrelation. Einfach halten — Überanpassung ist das Risiko.

6. **Die meisten Strategien sterben.**  
   Genug Varianten testen. Der beste Sharpe steigt mit √(2 ln N) allein durch Glück. Scorecard: Sharpe > 1, Profit Factor > 1.3, Drawdown ≤ 25 %, besser als Buy&Hold und einfacher Trend-Follower, Plateau statt Spike, mit verdoppelten Kosten noch positiv.

7. **Portfolio-Level bleibt hart.**  
   Max Drawdown, Daily Loss, Exposure, Korrelation. Circuit-Breaker und Kill-Switch nicht verhandelbar. Sizing so, dass ein 2-ATR-Stop ~1 % Equity kostet (oder konservativer).

## Was wir nicht tun

- Grok Bot oder externe Cloud-Agenten als Produktions-Discovery.
- Live schalten auf Basis eines einzigen Backtests.
- Regime oder Indikatoren überoptimieren.
- Stats aus Operator-Eigenmeldung statt aus echten Fills.

## Konsequenzen für addxion-trading

- Catalog bekommt Regime-Felder (oder eigene Regime-Unit).
- Operatoren filtern auf günstiges Regime.
- Freqtrade / eigene Validation mit Walk-Forward und Kosten.
- Neue Units starten weiter pausiert; Aktivierung nur nach bestandenem Gate.
- Dokumentation der Edge pro Strategie.

# Related

- Platform: [addxion-trading](../platforms/addxion-trading.md)
- Decision: [Agentic Trading Rails](agentic-trading-rails.md)
