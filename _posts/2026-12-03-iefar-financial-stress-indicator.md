---
title: "IEFAR: High-Frequency Financial Stress Indicator for Argentina"
author: NonAbelianCapu
date: 2026-12-03 11:00:00 -0300
categories: [Industry, Applied ML]
tags: [financial-stress, nowcasting, time-series, nlp, economic-indicators]
image:
  path: /assets/img/posts/iefar-banner.svg
external_url: /assets/slides/iefar_workshop_iiep_2026.pdf
external_label: Workshop slides (PDF)
---

This ongoing project for **Banco de la Provincia de Buenos Aires (BAPRO)**, carried out in collaboration with **ICC (UBA-CONICET)**, funded by the **Consejo Federal de Inversiones (CFI)** and with technical support from **FUNDACEN**, develops **IEFAR** (*Indicador de Estrés Financiero de Alta Frecuencia para Argentina*), a daily composite indicator of financial stress for Argentina.

The index aggregates 16 daily public series across five market dimensions—foreign exchange, sovereign debt, interest rates, liquidity, and equity—standardized with an expanding window so past values do not undergo look-ahead revisions. Evaluated over 2005–2026 against 14 reference stress episodes, the baseline specification captures all 14 episodes and achieves a pooled AUC of 0.856.

A second stage currently in progress focuses on real-time nowcasting to bridge publication lags in official market and central bank inputs, incorporating text representations of economic news and banking indicators.

### Methods & Tools
- Daily composite index construction across five financial market blocks (expanding-window standardization)
- Episode-based evaluation against historical stress events (pooled ROC-AUC)
- Textual signal extraction from economic news (keywords and language-model embeddings)
- Versioned real-time data pipeline and nowcasting models

### Presentation
- [IEFAR: un indicador de estrés financiero de alta frecuencia para Argentina (Slides, PDF)](/assets/slides/iefar_workshop_iiep_2026.pdf) — Presented at the *III Workshop de Datos e Indicadores Macroeconómicos*, IIEP (UBA-CONICET), Buenos Aires, December 3, 2026 (with Milena Valens Upegui, Rodrigo Castro, and Igal Kejsefman).

### Context
Status: **Ongoing project (2026 - Present)**.
