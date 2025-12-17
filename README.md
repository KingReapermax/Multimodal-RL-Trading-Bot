# Multimodal Reinforcement Learning Trading Bot 📈🤖

[![LinkedIn Discussion](https://img.shields.io/badge/LinkedIn-View_Full_Project_Post_%26_Discussion-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/posts/ikshwak-gannoju_the-report-activity-7407050581959151617-4BUw?utm_source=share&utm_medium=member_desktop&rcm=ACoAAEw8bO4BGmqIVnJF823VLhVL1159VJUDeYo)

---

**Course Project:** Artificial Intelligence (EC-422) | **Institution:** IIT (BHU), Varanasi

## 🚀 Project Overview
This repository contains the source code for a **Multimodal RL Trading Bot** developed by **Gannoju Ikshwak** and **Tanuj Guha**. The system integrates quantitative market data with unstructured social sentiment to optimize trading decisions.

### 💡 Key Technical Components:
* **Reinforcement Learning:** Implemented a **Soft Actor-Critic (SAC)** agent using `stable-baselines3` to handle continuous action spaces.
* **NLP Pipeline:** Utilized **FinBERT** (`ProsusAI/FinBERT`) to extract sentiment scores from filtered Tesla tweets.
* **Synthetic Data:** Engineered a **Stochastic Differential Equation (SDE)** model to generate 100k synthetic price points for robust training:
    $$d(\ln P_{t+1}) = (\mu_0 + \alpha s_t)dt + \sigma_0(1+\beta|s_t|)dW_t$$
* **Hybrid Features:** Incorporated predictions from **LSTM** and **XGBoost** regression models as state observations.

## 📂 Repository Contents
* **Source Code:** Implementation of the RL agent, NLP processing, and stochastic modeling.
* **Report:** A detailed PDF report is included in this repository outlining the methodology and results.

> **Note:** For a visual breakdown of the results (including Portfolio Value graphs and Sharpe Ratio analysis), please click the LinkedIn button above.

---
*Created by Gannoju Ikshwak (23124016) & Tanuj Guha (23124055)*