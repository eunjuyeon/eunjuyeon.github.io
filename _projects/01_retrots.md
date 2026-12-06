---
layout: page
title: RetroTS
description: Multimodal retrieval-augmented time-series forecasting with LLM-based context verification · selected as an outstanding project
img: assets/img/projects/card-retrots-overview.jpg
importance: 1
category: research
permalink: /projects/retrots/
---

**NLP course team project, Korea University · Spring 2026 · team of 2 · selected as an outstanding project at the end of the semester**

### Overview

RetroTS forecasts a time series by retrieving similar past episodes and asking whether they really resemble the present.
Two windows can look alike as numbers while coming from very different situations ("false similarity").
RetroTS keeps numerical work and contextual judgment separate:

- **PatchTST** encodes the time series and drives similarity search.
- A sentence encoder (all-MiniLM-L6-v2) embeds the accompanying text, and **FAISS** retrieves candidates using chart and text similarity together.
- An **LLM** checks each retrieved candidate and labels it as a valid analogue or a false similarity. The forecast is built mainly from the valid ones.

<div class="row mt-3 justify-content-center" style="margin-left:0;margin-right:0"><div class="col-12"><img src="/assets/img/projects/retrots-overview.jpg" class="img-fluid rounded" alt="RetroTS framework overview"></div></div>
<div class="caption">Framework overview (figure from the team's final report).</div>

### My role

- Preprocessed and integrated **FNSPID** (financial news and stock prices)
- Designed the **diverge analysis** framework, which isolates the LLM's contribution by comparing samples where RetroTS and Naive RAG predict different directions
- Modified the model to reach the best results in the **Economy** domain, running the pipeline on an AWS EC2 GPU instance
- Ran the **failure analysis** across FNSPID and other domains
- Designed the result tables and figures, and wrote the Experiments, Analysis, and Conclusion sections of the report

### Results

Economy domain of Time-MMD (n = 144).

| Method                     | Directional accuracy | MAE reduction vs. Pure TS |
| -------------------------- | -------------------- | ------------------------- |
| Pure TS (PatchTST)         | 53.47%               | –                         |
| Time-LLM                   | 58.33%               | +5.63%                    |
| Naive RAG (w/o reflection) | 61.81%               | +5.08%                    |
| **RetroTS**                | **70.14%** (p < 0.0001) | **+11.14%**            |

<div class="row mt-3 justify-content-center" style="margin-left:0;margin-right:0"><div class="col-12"><img src="/assets/img/projects/retrots-results.png" class="img-fluid rounded" alt="RetroTS results on the Economy domain"></div></div>
<div class="caption">Economy domain results. I designed this figure.</div>

The gain over Naive RAG isolates the contribution of LLM-based context verification.
On FNSPID (individual stocks with news), the effect was not significant, which we interpret as evidence that the approach works only when the accompanying text is causal and structured.

### Tech

Python · PyTorch · PatchTST · SentenceTransformers · FAISS · LLM APIs · AWS EC2

### Links

- Code: [github.com/seohyeon0508/261RCOSE46101](https://github.com/seohyeon0508/261RCOSE46101)
- Final report: [Team7_RetroTS_FinalReport.pdf](https://github.com/seohyeon0508/261RCOSE46101/blob/main/Team7_RetroTS_FinalReport.pdf)
