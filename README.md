# 🤖 Survey: IA + Redes Móveis (2024-2025)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Last Updated](https://img.shields.io/badge/Last%20Updated-Abril%202026-blue)](https://github.com/reyso/survey-ia-redes)
![Papers](https://img.shields.io/badge/Papers%20Catalogados-100%2B-brightgreen)
![Coverage](https://img.shields.io/badge/Linhas%20de%20Pesquisa-7%2F7-brightgreen)

---

## 📋 Sobre Este Repositório

Este repositório contém uma **compilação abrangente de surveys, papers e recursos** sobre **Inteligência Artificial aplicada a Redes Móveis e Comunicações** para fins acadêmicos e de pesquisa.

**Objetivo**: Servir como **guia de referência** para pesquisadores, mestrandos e alunos de disciplinas em redes de comunicação, fornecendo:

- ✅ 100+ papers científicos (2024-2025)
- ✅ Mapeamento de 7 linhas de pesquisa principais
- ✅ Técnicas de IA mais usadas em redes
- ✅ Datasets públicos disponíveis
- ✅ Ideias de projetos por nível de dificuldade
- ✅ Ferramentas e frameworks recomendados
- ✅ Tendências emergentes em 6G + IA

---

## 🎯 7 Linhas de Pesquisa Mapeadas

| # | Área | ⭐ Prioridade | Papers | Status |
|---|------|--------|--------|--------|
| 1️⃣ | **mMIMO** (Massive MIMO) | ⭐⭐⭐ Alta | 15+ | ✅ Completo |
| 2️⃣ | **Cellfree** (Cell-free MIMO) | ⭐⭐⭐ Alta | 8+ | ✅ Completo |
| 3️⃣ | **O-RAN** (Open RAN + RIC) | ⭐⭐⭐ Alta | 6+ | ✅ Completo |
| 4️⃣ | **SDN** (Software-Defined Networking) | ⭐⭐⭐ Alta | 10+ | ✅ Completo |
| 5️⃣ | **Small Cells** (Densificação) | ⭐⭐ Média | 7+ | ✅ Completo |
| 6️⃣ | **WiFi Sensing** (Detecção RF) | ⭐⭐ Média | 8+ | ✅ Completo |
| 7️⃣ | **User-Centric Networks** | ⭐ Média | 5+ | ✅ Completo |

---

## 📁 Estrutura do Repositório

```
survey-ia-redes/
├── README.md                                    # Este arquivo
├── .gitignore
├── LICENÇA
│
├── docs/
│   ├── README_IA_REDES.md                      ⭐ COMECE AQUI
│   ├── SUMARIO_EXECUTIVO.md                    📊 Overview completo
│   ├── INICIO_RAPIDO.txt                       🚀 Quick start guide
│   ├── INDICE_COMPLETO.txt                     📑 Índice visual
│   │
│   ├── surveys/
│   │   └── SURVEY_IA_REDES_MOVEIS_2024-2025.md # 100+ papers catalogados
│   │
│   ├── referencias/
│   │   └── REFERENCIAS_RAPIDAS.md              # Tabelas por tópico
│   │
│   └── checklists/
│       └── CHECKLIST_UTILIZACAO.md             # Procedimentos step-by-step
│
├── projects/                                    # Ideias de projetos
│   ├── iniciante/                              # 1-2 meses
│   │   └── README.md
│   ├── intermediario/                          # 2-4 meses
│   │   └── README.md
│   └── avancado/                               # 4+ meses
│       └── README.md
│
├── datasets/
│   └── DATASETS_PUBLICOS.md                   # Recursos de dados
│
├── tools/
│   ├── FRAMEWORKS.md                          # PyTorch, TensorFlow, etc
│   └── SIMULADORES.md                         # NS-3, MATLAB, GNU Radio
│
└── images/                                      # Diagramas, tabelas
    └── (diagrams, charts)
```

---

## 🚀 Como Começar

### 1️⃣ **Primeiro Acesso**
```bash
# Clone o repositório
git clone https://github.com/seu-usuario/survey-ia-redes.git
cd survey-ia-redes

# Abra o guia rápido
cat docs/INICIO_RAPIDO.txt
```

### 2️⃣ **Escolha seu Perfil**

- 👨‍🎓 **Estudante iniciante**: Leia `docs/README_IA_REDES.md` (seção "Iniciante")
- 🔬 **Pesquisador**: Leia `docs/SUMARIO_EXECUTIVO.md`
- 👨‍💼 **Professor/Orientador**: Veja `docs/checklists/CHECKLIST_UTILIZACAO.md`
- 🚀 **Implementador**: Procure em `projects/` por seu nível

### 3️⃣ **Leia o Survey Principal**
```
docs/surveys/SURVEY_IA_REDES_MOVEIS_2024-2025.md
    ↓
    Escolha uma linha de pesquisa (mMIMO, Cellfree, etc)
    ↓
    Leia 3-5 papers-chave identificados
    ↓
    Procure dataset/implementação em projects/
```

### 4️⃣ **Acesse os Dados**
- **Datasets públicos**: `datasets/DATASETS_PUBLICOS.md`
- **Ferramentas**: `tools/FRAMEWORKS.md`
- **Simuladores**: `tools/SIMULADORES.md`

---

## 📊 Destaques do Survey

### Top Técnicas de IA em Redes

| Técnica | Aplicações | Papers | Dificuldade |
|---------|-----------|--------|------------|
| **CNN** | CSI feedback, activity recognition | 12+ | 🟢 Baixa |
| **LSTM/GRU** | Traffic prediction, handover | 10+ | 🟢 Baixa |
| **Transformer** | Channel estimation | 8+ | 🟡 Média |
| **GNN** | Network optimization | 9+ | 🟡 Média |
| **DRL/DQN** | Resource allocation | 7+ | 🟠 Alta |
| **Deep Unfolding** | Channel estimation (model-driven) | 4+ | 🟠 Alta |
| **Federated Learning** | Distributed training | 4+ | 🟠 Alta |

### Tendências Emergentes 2024-2025

🔥 **Model-Driven Deep Learning** - Redes com física integrada  
🔥 **Transformers em Wireless** - Migração de Vision/NLP  
🔥 **Explainable AI (XAI)** - Requisito crítico 6G  
🔥 **Graph Neural Networks** - Otimização distribuída  
🔥 **RIS + IA** - Superfícies reconfiguráveis inteligentes  
🔥 **THz + Deep Learning** - Comunicações terahertz  
🔥 **WiFi Sensing 3D** - CVPR 2024 innovation  

---

## 💡 Ideias de Projetos Prontas

### ⏱️ **Nível Iniciante** (1-2 meses)
- [ ] Predição de tráfego SDN com LSTM
- [ ] Channel estimation básico com CNN
- [ ] Activity recognition WiFi com CNN
- [ ] Load balancing heurístico vs ML

### ⏱️ **Nível Intermediário** (2-4 meses)
- [ ] CSI feedback com autoencoder + GNN
- [ ] Handover prediction com LSTM+Attention
- [ ] Alocação de recursos cellfree com DRL
- [ ] Network slicing automation com DQN

### ⏱️ **Nível Avançado** (4+ meses)
- [ ] Pose estimation multi-pessoa com WiFi
- [ ] GNN para otimização distribuída O-RAN
- [ ] Model-driven deep learning para precoding
- [ ] Federated learning para slicing distribuído

**Veja `projects/` para templates, datasets e benchmarks!**

---

## 📚 Recursos Principais

### Documentação
| Arquivo | Conteúdo | Público |
|---------|----------|---------|
| `README_IA_REDES.md` | Overview completo (⭐ comece aqui) | ✅ |
| `SURVEY_IA_REDES_MOVEIS_2024-2025.md` | 100+ papers detalhados | ✅ |
| `SUMARIO_EXECUTIVO.md` | Findings principais | ✅ |
| `REFERENCIAS_RAPIDAS.md` | Tabelas de referência | ✅ |
| `CHECKLIST_UTILIZACAO.md` | Procedimentos | ✅ |

### Datasets Disponíveis
- **EHUNAM** (WiFi CSI) - 1.2 TB - Nature Scientific Data
- **CSI-HAR** (Activity Recognition) - 10 GB+ - GitHub
- **3GPP** (Channel Models) - Público
- **Google/Facebook DC** (Traffic Traces) - Público
- **IEEE 802.11ac** (CSI Measurements) - Múltiplos papers

### Ferramentas e Frameworks
- **ML**: PyTorch, TensorFlow, JAX
- **Networks**: NS-3, MATLAB Communications
- **Graphs**: PyTorch Geometric, DGL
- **RF/Signal**: GNU Radio, PyFFTW
- **RL**: OpenAI Gym, RLlib

---

## 📈 Estatísticas

- ✅ **100+ papers** catalogados
- ✅ **7 linhas** de pesquisa cobertas (7/7)
- ✅ **10+ técnicas** de IA mapeadas
- ✅ **8+ datasets** públicos identificados
- ✅ **50+ ideias** de projetos
- ✅ **30+ conferências/journals** referenciados
- ✅ **85%+ links** verificados funcionais

---

## 🤝 Contribuindo

Este é um repositório comunitário! Contribuições são bem-vindas:

1. **Adicionar papers novos**: Abra uma [Issue](https://github.com/reyso/survey-ia-redes/issues)
2. **Sugerir projetos**: Crie um [Pull Request](https://github.com/reyso/survey-ia-redes/pulls)
3. **Reportar links mortos**: Avise via Issue
4. **Traduzir conteúdo**: Crie uma branch `i18n/`

**Diretrizes**: Veja [CONTRIBUTING.md](CONTRIBUTING.md)

---

## 📖 Como Citar

Se este repositório foi útil em sua pesquisa, cite como:

```bibtex
@misc{survey_ia_redes_2026,
  author = {UFPA Redes Móveis Group},
  title = {Survey: Inteligência Artificial em Redes Móveis (2024-2025)},
  year = {2026},
  publisher = {GitHub},
  howpublished = {\url{https://github.com/reyso/survey-ia-redes}}
}
```

---

## 📞 Contato & Suporte

- **Issues**: [GitHub Issues](https://github.com/reyso/survey-ia-redes/issues)
- **Discussões**: [GitHub Discussions](https://github.com/reyso/survey-ia-redes/discussions)
- **Email**: reyso.ct@gmail.com (manutenedor)

---

## 📄 Licença

Este projeto é licenciado sob a **MIT License** - veja [LICENSE](LICENSE) para detalhes.

---

## 🙏 Créditos

**Compilado com apoio de:**
- Grupo de Pesquisa em Redes Móveis (UFPA)
- Assistente IA (Claude Code)
- Comunidade acadêmica wireless

**Última atualização:** Abril 2026  
**Próxima atualização:** Q3 2026 (RIS + IA, THz + DL)

---

<div align="center">

### ⭐ Se este repositório foi útil, considere deixar uma star! ⭐

[Voltar ao Topo](#-survey-ia--redes-móveis-2024-2025)

</div>
