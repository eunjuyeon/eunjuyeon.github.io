---
layout: page
title: RetroTS
description: Multimodal retrieval-augmented time-series forecasting with LLM-based context verification
importance: 1
category: research
permalink: /projects/retrots/
---

**NLP course team project, Korea University · 2026 · team of 2**

### Overview

RetroTS forecasts a time series by retrieving similar past episodes and asking whether they really resemble the present.
Two windows can look alike as numbers while coming from very different situations ("false similarity").
RetroTS keeps numerical work and contextual judgment separate:

- **PatchTST** encodes the time series and drives similarity search.
- A sentence encoder (all-MiniLM-L6-v2) embeds the accompanying text, and **FAISS** retrieves candidates using chart and text similarity together.
- An **LLM** checks each retrieved candidate and labels it as a valid analogue or a false similarity. The forecast is built from the valid ones only.

### My role

- Built and ran the pipeline on AWS EC2 (GPU instance), including FAISS indexing, LLM-based false-similarity filtering, and batch evaluation
- Led model optimization for the Economy domain (Time-MMD), where RetroTS gave its strongest result
- Preprocessed FNSPID (financial news and stock prices) and ran cross-domain failure analysis, using the weak FNSPID result as evidence that the approach depends on causal, structured text

### Tech

Python · PyTorch · PatchTST · SentenceTransformers · FAISS · LLM APIs · AWS EC2

### Links

- Code: [github.com/seohyeon0508/261RCOSE46101](https://github.com/seohyeon0508/261RCOSE46101)
- Final report: [Team7_RetroTS_FinalReport.pdf](https://github.com/seohyeon0508/261RCOSE46101/blob/main/Team7_RetroTS_FinalReport.pdf)
