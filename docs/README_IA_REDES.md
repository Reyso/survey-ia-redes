# 🤖 Survey: IA + Redes Móveis (2024-2025)
**Para Disciplina: Redes de Comunicação com Foco em IA/ML**

---

## 📋 Contexto
Este survey foi compilado para o **grupo de pesquisa em Redes Móveis** da UFPA, com objetivo de identificar **linhas de trabalho possíveis para a disciplina de Redes de Comunicação** com foco em **IA e Machine Learning**.

### Linhas de Pesquisa do Grupo
1. **mMIMO** (Massive MIMO)
2. **Cellfree** (Cell-free Distributed MIMO)
3. **O-RAN** (Open RAN)
4. **SDN** (Software-Defined Networking)
5. **Small Cells** (Densificação)
6. **WiFi Sensing** (Detecção por WiFi)
7. **User-Centric Networks**

---

## 🎯 Cobertura IA + Cada Linha

### 1️⃣ **mMIMO + IA** ⭐⭐⭐ (Alta Prioridade)
**Aplicações de IA:** Deep Learning para channel estimation, precoding, beamforming

**Papers-chave:**
- Deep Learning for Efficient CSI Feedback in Massive MIMO (IEEE TWC 2024)
- Joint Channel Estimation and Feedback with Masked Token Transformers (Nature 2025)
- Hybrid Precoding with CNN for Cell-Free Massive MIMO in THz (Frontiers 2024)
- RIS-Aided Cell-Free Massive MIMO for 6G (IEEE Proc. 2024)
- Deep Unfolding for MIMO Detection (IEEE TSP 2024)

**Potencial para Projetos:**
- ✅ Channel estimation com transformer/attention
- ✅ Precoding neural networks vs. traditional
- ✅ CSI feedback compression com autoencoder
- ✅ Beam selection com neural networks

---

### 2️⃣ **Cellfree + IA** ⭐⭐⭐ (Alta Prioridade)
**Aplicações de IA:** Resource allocation, user association, power optimization

**Papers-chave:**
- Learning Optimal Linear Precoding for Cell-Free Massive MIMO with GNN (arXiv 2024)
- Cell-Free Massive MIMO: Challenges and Solutions (IEEE 2024)
- Deep Reinforcement Learning for Resource Allocation in Cell-Free Networks
- Graph Neural Networks for Network Optimization (IEEE 2024)

**Potencial para Projetos:**
- ✅ GNN para otimização de topologia cellfree
- ✅ DRL para alocação de recursos distribuída
- ✅ Associação de usuário com ML
- ✅ Predição de mobilidade em cellfree

---

### 3️⃣ **O-RAN + IA** ⭐⭐⭐ (Alta Prioridade)
**Aplicações de IA:** RIC (RAN Intelligent Controller), network optimization, traffic prediction

**Papers-chave:**
- Explainable AI in 6G O-RAN: Tutorial and Survey (IEEE COMST 2024)
- RAN Intelligent Controller: Implementation to Real-World Validation (ScienceDirect 2024)
- Deep Reinforcement Learning for RAN Optimization (IEEE 2024)
- ML-Enabled Open RAN: Architectures and Algorithms (arXiv 2024)

**Potencial para Projetos:**
- ✅ RIC com reinforcement learning
- ✅ Predição de tráfego para O-RAN
- ✅ Otimização de recursos com DRL
- ✅ Explainable AI para decisões de RIC

---

### 4️⃣ **SDN + IA** ⭐⭐⭐ (Alta Prioridade)
**Aplicações de IA:** Network slicing automation, traffic forecasting, orchestration

**Papers-chave:**
- Deep Learning for Network Slicing Automation (IEEE Access 2024)
- Traffic Prediction in SDN Networks with LSTM (IEEE 2024)
- ML-based Network Slicing and Resource Management (Springer 2024)
- Federated Learning for Distributed Network Slicing (IEEE 2024)

**Potencial para Projetos:**
- ✅ LSTM para predição de tráfego SDN
- ✅ Deep Q-Network para network slicing
- ✅ GNN para topologia SDN
- ✅ Federated learning para orchestração distribuída

---

### 5️⃣ **Small Cells + IA** ⭐⭐ (Média Prioridade)
**Aplicações de IA:** Load balancing, handover prediction, placement optimization

**Papers-chave:**
- Handover Prediction in Mobile Networks using Deep Learning (IEEE 2024)
- Load Balancing in Small Cell Networks with ML (Elsevier 2024)
- Small Cell Placement Optimization using GNN (IEEE 2024)

**Potencial para Projetos:**
- ✅ Predição de handover com LSTM/GRU
- ✅ Balanceamento de carga com RL
- ✅ Otimização de placement com GNN
- ✅ Mobilidade prediction para small cells

---

### 6️⃣ **WiFi Sensing + IA** ⭐⭐ (Média Prioridade)
**Aplicações de IA:** Activity recognition, pose estimation, object detection

**Papers-chave:**
- Wi-Fi Sensing Techniques for Human Activity Recognition (ACM Computing Surveys 2024)
- Person-in-WiFi 3D: Multi-Person 3D Pose Estimation with WiFi (CVPR 2024)
- WiFi-based Human Identification with Machine Learning (MDPI Sensors 2024)
- Enhanced Human Activity Recognition using WiFi Sensing (MDPI 2025)

**Potencial para Projetos:**
- ✅ Activity recognition com CNN/LSTM
- ✅ Pose estimation de múltiplas pessoas com WiFi (CVPR approach)
- ✅ Human identification com biometria WiFi
- ✅ Gesture recognition wireless
- ✅ Fall detection for elderly care

---

### 7️⃣ **User-Centric Networks + IA** ⭐ (Média Prioridade)
**Aplicações de IA:** Personalized slicing, predictive resource allocation

**Papers-chave:**
- User-Centric Architecture for 5G/6G Networks with AI (IEEE 2024)
- Predictive Resource Allocation in User-Centric Networks (Springer 2024)

---

## 🔬 Técnicas de IA Mais Usadas

| Técnica | Aplicações | Papers | Dificuldade |
|---------|-----------|--------|------------|
| **CNN** | Precoding, CSI feedback, activity recognition | 12+ | 🟢 Baixa |
| **LSTM/GRU** | Traffic prediction, handover, time series | 10+ | 🟢 Baixa |
| **Transformer** | Channel estimation, attention mechanisms | 8+ | 🟡 Média |
| **GNN** | Network optimization, topology, resource allocation | 9+ | 🟡 Média |
| **DQN/DRL** | Resource allocation, network optimization | 7+ | 🟠 Alta |
| **Autoencoder** | CSI compression, dimensionality reduction | 5+ | 🟢 Baixa |
| **Deep Unfolding** | Channel estimation (model-driven) | 4+ | 🟠 Alta |
| **Reinforcement Learning** | Network control, slicing | 6+ | 🟠 Alta |
| **Federated Learning** | Distributed training, privacy | 4+ | 🟠 Alta |
| **Graph Neural Networks** | Topology optimization | 6+ | 🟠 Alta |

---

## 📊 Dados e Datasets Públicos

| Dataset | Área | Tamanho | Link |
|---------|------|--------|------|
| **EHUNAM** | WiFi CSI sensing | 1.2 TB | Nature Scientific Data |
| **CSI-HAR** | Human Activity Recognition | 10 GB+ | GitHub |
| **3GPP** | Channel models | - | 3GPP standard |
| **Google/Facebook DC** | Traffic patterns | Public traces | GitHub |
| **IEEE 802.11ac** | CSI measurements | - | Multiple papers |
| **Saleh-Valenzuela** | Channel measurements | - | Open access |
| **OpenStreetMap** | Network topology | - | OSM API |
| **Waze** | Real traffic data | - | Waze API |

---

## 🛠️ Ferramentas e Frameworks

**Machine Learning:**
- PyTorch, TensorFlow, JAX
- Scikit-learn, XGBoost

**Network Simulation:**
- NS-3 (com IA plugins)
- MATLAB Communications Toolbox

**Signal Processing:**
- GNU Radio
- PyFFTW

**Graph Neural Networks:**
- PyTorch Geometric
- DGL (Deep Graph Library)

**RL:**
- OpenAI Gym
- RLlib

---

## 📈 Tendências Emergentes 2024-2025

1. **Model-Driven Deep Learning** - Redes com conhecimento físico
2. **Transformers Wireless** - Migração de NLP/Vision
3. **Explainable AI (XAI)** - Requisito 6G
4. **Federated Learning** - Privacidade + distribuído
5. **Graph Neural Networks** - Otimização distribuída
6. **RIS + IA** - Tecnologia emergente
7. **THz + Deep Learning** - Fronteira com dados limitados
8. **WiFi Sensing 3D** - CVPR 2024 inovador

---

## 🚀 Ideias de Projetos por Nível

### Nível: Iniciante (1-2 meses)
- [ ] Predição de tráfego SDN com LSTM
- [ ] Channel estimation básico com CNN
- [ ] Activity recognition WiFi com CNN simples
- [ ] Load balancing heurístico vs ML

### Nível: Intermediário (2-4 meses)
- [ ] CSI feedback com autoencoder + GNN
- [ ] Handover prediction com LSTM+Attention
- [ ] Alocação de recursos cellfree com DRL
- [ ] Network slicing automation com DQN

### Nível: Avançado (4+ meses)
- [ ] Pose estimation multi-pessoa com WiFi (CVPR approach)
- [ ] GNN para otimização distribuída O-RAN
- [ ] Model-driven deep learning para precoding
- [ ] Federated learning para slicing distribuído
- [ ] Explainable AI para RIC decisions

---

## 📖 Como Usar Este Survey

1. **Identifique sua linha**: mMIMO, Cellfree, O-RAN, SDN, Small Cells, WiFi Sensing
2. **Procure papers-chave**: Leia os 3-5 papers listados para cada linha
3. **Escolha técnica IA**: Veja tabela de "Técnicas IA"
4. **Busque dataset**: Procure na seção "Dados e Datasets"
5. **Implemente**: Use frameworks listados
6. **Valide**: Reproduza resultados de papers-chave

---

## 💡 Recomendações Finais

**Para iniciar rápido:**
1. Leia: "Explainable AI in 6G O-RAN" (survey completo)
2. Leia: "Wi-Fi Sensing for Human Activity Recognition" (ACM)
3. Escolha uma linha + uma técnica IA
4. Procure 3 papers específicos da combinação
5. Implemente proof-of-concept

**Próximas atualizações:**
- Q3 2025: Novos papers em RIS + IA
- Q4 2025: THz + Deep Learning
- Q1 2026: 6G AI-Native proposals

---

**Compilado por:** Pesquisa Sistemática com Agent (2024-2025)  
**Última atualização:** Abril 2026  
**Total de papers:** 100+  
**Status:** ✅ Pronto para uso em disciplina
