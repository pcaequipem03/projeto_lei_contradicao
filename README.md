## 📂 Dataset Description

This repository provides two datasets for the study of contradiction detection between legislative bills.

---

### 1. `contradicao_real.csv`

A dataset of **real contradictory bill pairs**, manually curated by domain specialists based on legislative analysis documents.

Each row represents a pair of bills identified as contradictory.

**Columns:**

- `tipo1`: Type of the first bill  
- `num1`: Number of the first bill  
- `ano1`: Year of the first bill  
- `texto1`: Full text of the first bill  

- `tipo2`: Type of the second bill  
- `num2`: Number of the second bill  
- `ano2`: Year of the second bill  
- `texto2`: Full text of the second bill  

- `tema`: Thematic category of the contradiction (e.g., rodeo, gender, vaccination)

---

### 2. `contradicao_sintetico.csv` *(zipped)*

A dataset of **synthetic contradictory bills**, generated using a Large Language Model (LLM).  
Each example consists of an original bill and a synthetically generated version designed to contradict it.

**Columns:**

- `siglaTipoProjeto`: Type of the legislative bill  
- `numero`: Bill number  
- `ano`: Year of the bill  
- `complemento`: Additional metadata or descriptor (if available)  
- `texto_original`: Original bill text  
- `texto_contraditorio_sintetico`: Synthetic contradictory version of the original text  

---
