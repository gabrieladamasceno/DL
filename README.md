# Além dos Modelos Tabulares: Avaliando o BERT-Tiny na Detecção de Ataques Zero-Day em Redes 5G

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-ee4c2c.svg)](https://pytorch.org/)
[![HuggingFace](https://img.shields.io/badge/🤗%20Transformers-BERT--Tiny-yellow.svg)](https://huggingface.co/google/bert_uncased_L-2_H-128_A-2)
[![Colab](https://img.shields.io/badge/Environment-Google%20Colab-F9AB00.svg)](https://colab.research.google.com/)

Repositório oficial com os códigos, notebooks e pipelines experimentais do artigo **"Além dos Modelos Tabulares: Avaliando o BERT-Tiny na Detecção de Ataques Zero-Day em Redes 5G"**, desenvolvido no Centro de Informática (CIn) da Universidade Federal de Pernambuco (UFPE).

---

## 📋 Visão Geral

A integração nativa de Inteligência Artificial nas redes móveis **5G/6G** amplia a superfície de exposição a ataques **Zero-Day**, que exploram vulnerabilidades inéditas capazes de contornar mecanismos tradicionais de defesa. 

Este projeto investiga o compromisso (*trade-off*) entre **eficácia de detecção** e **sustentabilidade operacional** (CPU, memória RAM, tempo de execução e consumo energético), confrontando três classificadores tabulares baseados em árvores (**Decision Tree**, **Random Forest** e **CatBoost**) com a arquitetura compacta baseada em Transformer **BERT-Tiny** (`google/bert_uncased_L-2_H-128_A-2`) em dois conjuntos de dados reais de redes móveis: **5G-NIDD** e **NetsLab-5G Open RAN**.

### Principais Achados
* **Complementaridade Arquitetural:** Modelos baseados em árvores operam na escala de **milijoules (mJ)** durante a inferência e apresentam alto desempenho em ataques volumétricos de rede. Por outro lado, o **BERT-Tiny** supera amplamente os classificadores tabulares em ameaças semânticas e de camada de aplicação no NetsLab-5G — atingindo **98,57%** de acurácia Zero-Day em *XSS*, **97,02%** em *SQL Injection* e **99,97%** em *Slowloris* — além de mitigar o gargalo do *UDP Flood* (**99,96%**) no 5G-NIDD.
* **Caminho para Arquiteturas Híbridas:** Os resultados fundamentam sistemas de detecção em cascata para redes 5G/6G, combinando filtros tabulares ultraleves no primeiro estágio com modelos Transformer compactos para fluxos na zona de incerteza ou tráfego crítico de aplicação.

---

## 📂 Estrutura do Repositório

```text
DL/
├── 5GNIDD/                                        # Experimentos no dataset 5G-NIDD (8 cenários Zero-Day)
│   ├── BERTTiny_5G_NIDD.ipynb                     # Fine-tuning (LoRA) e avaliação do BERT-Tiny
│   ├── Catboost_All_Attacks.ipynb                 # Treinamento e avaliação Zero-Day com CatBoost
│   ├── DT_All_Attacks.ipynb                       # Treinamento e avaliação Zero-Day com Decision Tree
│   └── Random_Forest_All_Attacks.ipynb            # Treinamento e avaliação Zero-Day com Random Forest
├── NETSLAB/                                       # Experimentos no dataset NetsLab-5G (14 cenários Zero-Day)
│   ├── BERTTiny_NetsLab_5G.ipynb                  # Fine-tuning (LoRA) e avaliação do BERT-Tiny
│   ├── NetsLab_5G_Catboost_All_Attacks.ipynb      # Treinamento e avaliação Zero-Day com CatBoost
│   ├── NetsLab_5G_DT_All_Attacks.ipynb            # Treinamento e avaliação Zero-Day com Decision Tree
│   └── NetsLab_5G_Random_Forest_All_Attacks.ipynb # Treinamento e avaliação Zero-Day com Random Forest
├── BERT_TINY_Graphs_5GNIDD.ipynb                  # Geração de gráficos comparativos e radar (5G-NIDD)
├── BERT_TINY_Graphs_NetsLab5G.ipynb               # Geração de gráficos comparativos e radar (NetsLab-5G)
├── Features_5G_NIDD.ipynb                         # Seleção, análise e serialização de features (5G-NIDD)
├── Features_NetsLab_5G.ipynb                      # Seleção, análise e serialização de features (NetsLab-5G)
└── README.md
```

---

## 🔬 Metodologia e Protocolo Experimental

### 1. Conjuntos de Dados
* **5G-NIDD:** Telemetria real de rede 5G contendo **24 atributos** de tráfego e sinalização (TTL, flags TCP/ICMP, tamanhos médios de pacote, RTT, volume de bytes, etc.) cobrindo 8 categorias de ataque (*HTTP Flood, ICMP Flood, SYN Flood, SYN Scan, Slow Rate DoS, TCP Connect Scan, UDP Flood* e *UDP Scan*).
* **NetsLab-5G Open RAN:** Telemetria de ambiente de testes Open RAN / O-Cloud contendo **16 atributos** de fluxo e camada de aplicação cobrindo 14 categorias de ataque (*Directory Brute Force, FTP, HTTP Flood, ICMP, OS Fingerprinting, SQL Injection, SSH, SYN, Slowloris, TCP ACK, TCP Port Scan, UDP, UDP Port Scan* e *XSS*).

### 2. Fluxo *Leave-One-Attack-Out* (Simulação Zero-Day)
Para evitar vazamento de dados (*data leakage*) e garantir rigor na avaliação fora da distribuição:
1. Limpeza de instâncias ausentes ou corrompidas.
2. Divisão estratificada dos dados em **80% treino** e **20% teste**.
3. Isolamento iterativo de uma classe de ataque por rodada: a classe alvo é removida de $D_{\text{train}}$ e mantida exclusivamente em $D_{\text{test}}$.
4. Balanceamento via **SMOTE** aplicado estritamente sobre a partição de treinamento ($D_{\text{train}}$) após a remoção da classe Zero-Day.

### 3. Configuração dos Modelos
* **Decision Tree (`scikit-learn`):** `max_depth=10`, `random_state=42`.
* **Random Forest (`scikit-learn`):** `n_estimators=100`, `max_depth=10`, `random_state=42`.
* **CatBoost (`CatBoostClassifier`):** `iterations=500`, `learning_rate=0.05`, `depth=6`, otimizando *Logloss* (Entropia Cruzada Binária).
* **BERT-Tiny (`google/bert_uncased_L-2_H-128_A-2`):** ~4,4M parâmetros ($L=2, H=128, A=2$), ajustado com **LoRA** ($r=8$, $\alpha=16$, `dropout=0.1`) nas matrizes de projeção *Query* e *Value*, `learning_rate=3e-5`, `weight_decay=0.01`, `warmup_ratio=0.1`, `batch_size=128` (treino) / `512` (avaliação), `epochs=1`, sobre subamostragem de 15.000 instâncias antes do SMOTE por cenário.

---

## 📊 Métricas Avaliadas

* **Desempenho de Detecção:** Acurácia, Precisão, Recall, F1-Score e Taxa de Detecção Zero-Day ($ZD_{DR}$).
* **Eficiência Computacional e Sustentabilidade:** Uso médio de CPU (%), Alocação de Memória RAM (MB), Tempo de Execução (s) e Consumo Energético estimado ($E = z \cdot (C \cdot \theta \cdot f)^3 \cdot t$, em Joules/milijoules).

---

## 🚀 Como Executar

Os experimentos foram projetados para execução no **Google Colaboratory** (CPU Intel® Xeon® 2.0 GHz, 16 GB RAM).

1. Clone o repositório:
   ```bash
   git clone https://github.com/gabrieladamasceno/DL.git
   cd DL
   ```
2. Instale as dependências principais:
   ```bash
   pip install numpy pandas scipy scikit-learn catboost imbalanced-learn torch transformers peft psutil matplotlib seaborn
   ```
3. Baixe os datasets originais (**5G-NIDD** e **NetsLab-5G**) e ajuste os caminhos de entrada nos notebooks dentro de `5GNIDD/` e `NETSLAB/`.
4. Execute os notebooks de pré-processamento (`Features_*.ipynb`), seguidos pelos notebooks de treinamento/avaliação de cada modelo e pelos notebooks de visualização (`BERT_TINY_Graphs_*.ipynb`).

---

## 📝 Citação

Caso utilize este código ou os resultados em sua pesquisa, por favor cite:

```bibtex
@inproceedings{damasceno2026berttiny,
  title={Al{\'e}m dos Modelos Tabulares: Avaliando o BERT-Tiny na Detec{\c{c}}{\~a}o de Ataques Zero-Day em Redes 5G},
  author={Damasceno, Maria Gabriela L. and Chabi, Abdel Fadyl},
  institution={Centro de Inform{\'a}tica (CIn), Universidade Federal de Pernambuco (UFPE)},
  year={2026}
}
```

---

## 👩‍💻 Autores

* **Maria Gabriela Lima Damasceno** — Centro de Informática (CIn/UFPE) (`mgld@cin.ufpe.br`)
* **Abdel Fadyl Chabi** — Centro de Informática (CIn/UFPE) (`afc9@cin.ufpe.br`)
