# 🐦 Twitter Problem Classification: Komunitas Marah-Marah (BiLSTM Edition)

This repository contains the advanced development of my research on classifying emotional venting on Twitter. This version upgrades the previous methodology by implementing the **BiLSTM** algorithm for better contextual understanding.

---

## 📌 Project Overview

### 🔍 Background
"Komunitas Marah-Marah" on Twitter serves as a digital outlet for users to express suppressed emotions. Building upon my previous research, this study dives deeper into the triggers and categories of these expressions using a more robust deep learning architecture.

### 🎯 Objective
To classify 17,276 tweets into 6 psychological categories (based on consultation with **Dr. Rina Mulyati, S.Psi., M.Si.**):
* 📚 **Studi** | 🏠 **Keluarga** | 💖 **Percintaan**
* 💼 **Karier/Pekerjaan** | 👤 **Personal** | ❔ **Tidak Diketahui**

### 🚀 Evolution of Research
This project is an improvement of my previously published work. While the earlier study utilized **LSTM**, this project implements **BiLSTM** to capture bidirectional dependencies in text, leading to more nuanced classification.

* **Previous Work (LSTM):** Published in *Jurnal Media Informatika Budidarma (SINTA 3)*. 
    [🔗 Access my previous paper here](https://ejurnal.stmik-budidarma.ac.id/index.php/mib/article/view/6755).
* **Current Work (BiLSTM):** Thesis project focusing on architectural enhancement, improved accuracy, and **reducing overfitting** through more advanced regularization techniques.


---

## ⚙️ Methodology

1.  **Scraping:** Automated collection of 17,276 data points using **Selenium**.
2.  **Preprocessing:** * `Case Folding` -> `Tokenization` -> `Normalization` (Slang to Formal).
    * **Stemming:** Using `Sastrawi` for Indonesian root word extraction.
3.  **Data Balancing:** **Undersampling** based on the 2nd lowest category frequency to maintain data integrity while reducing bias.
4.  **Modeling:** Training **BiLSTM** layers with Dropout for regularization.

---

## 📊 Comparison Note
Unlike the standard LSTM used in my first publication, the BiLSTM in this repository processes data in two directions (forward and backward), which is significantly more effective for the informal and fragmented sentence structures found in Indonesian Twitter data.



---
*Developed by Dian Sukma as part of an Undergraduate Thesis Project.*
