# 📚 Ideias de Projetos - IA + Redes Móveis

Esta pasta contém **ideias de projetos estruturadas por nível de dificuldade** para a disciplina de Redes de Comunicação.

## 📂 Organização

```
projects/
├── iniciante/       # 1-2 meses
├── intermediario/   # 2-4 meses
└── avancado/        # 4+ meses
```

---

## 🟢 Projetos Iniciante (1-2 meses)

**Ideal para**: Alunos novos em IA ou redes  
**Requisitos**: Python básico, NumPy, conceitos de ML

### Exemplos:
- Predição de tráfego SDN com LSTM
- Channel estimation mMIMO com CNN
- Activity recognition WiFi com CNN
- Load balancing ML vs heurístico

**Vantagens**:
- ✅ Datasets públicos fáceis de encontrar
- ✅ Implementação relativamente direta
- ✅ Resultados visíveis rapidamente
- ✅ Bom para aprender fundamentos

---

## 🟡 Projetos Intermediário (2-4 meses)

**Ideal para**: Mestrandos com experiência em IA  
**Requisitos**: PyTorch/TensorFlow, otimização, algoritmos

### Exemplos:
- CSI feedback com autoencoder + GNN
- Handover prediction com LSTM+Attention
- Alocação de recursos cellfree com DRL
- Network slicing automation com DQN
- Beam selection com neural networks

**Vantagens**:
- ✅ Pesquisa mais original
- ✅ Publicável em conferências
- ✅ Integra múltiplas técnicas
- ✅ Impacto mensurável

---

## 🔴 Projetos Avançado (4+ meses)

**Ideal para**: Pesquisadores/doutorando  
**Requisitos**: Pesquisa independente, publicações

### Exemplos:
- Pose estimation multi-pessoa com WiFi (CVPR 2024)
- GNN para otimização distribuída O-RAN
- Model-driven deep learning para precoding
- Federated learning para network slicing
- Explainable AI para RAN intelligent controller

**Vantagens**:
- ✅ Potencial de publicação top-tier
- ✅ Contribuição acadêmica significativa
- ✅ Integração com pesquisa atual
- ✅ Colaborações interinstitucionais

---

## 📋 Como Usar Esta Pasta

### Passo 1: Escolha Seu Nível
- Iniciante? → Abra `iniciante/README.md`
- Intermediário? → Abra `intermediario/README.md`
- Avançado? → Abra `avancado/README.md`

### Passo 2: Explore Projetos
Cada pasta contém:
- Descrição do projeto
- Objetivos claros
- Dataset(s) necessários
- Benchmarks esperados
- Referências (papers)

### Passo 3: Verifique Pré-requisitos
Cada projeto lista:
- Conhecimentos necessários
- Ferramentas/libs
- Tempo estimado
- Complexidade

### Passo 4: Execute
- Clone os datasets
- Reproduza resultados baseline
- Implemente suas melhorias
- Documente progresso

---

## 🎯 Matriz de Seleção Rápida

| Se você quer... | Nível | Sugestão |
|---|---|---|
| Aprender IA básico | Iniciante | `iniciante/traffic-prediction-sdnsdnn.md` |
| Seu primeiro artigo | Intermediário | `intermediario/resource-allocation-cell-free.md` |
| Pesquisa original | Avançado | `avancado/pose-estimation-wifi.md` |
| Implementação rápida | Iniciante | `iniciante/activity-recognition-wifi.md` |
| Desafio técnico | Avançado | `avancado/gnn-oran-optimization.md` |

---

## 📚 Linhas de Pesquisa Cobertas

Cada projeto está **alinhado com as 7 linhas** do grupo:

- **mMIMO**: Channel estimation, precoding, beamforming
- **Cellfree**: Resource allocation, user association
- **O-RAN**: RIC, network optimization, intelligent control
- **SDN**: Network slicing, traffic prediction, orchestration
- **Small Cells**: Handover, load balancing, placement
- **WiFi Sensing**: Activity recognition, pose estimation
- **User-Centric**: Predictive slicing, personalization

---

## 💾 Datasets Recomendados

Veja `../datasets/DATASETS_PUBLICOS.md` para:
- Descrição completa
- Links de download
- Como usar em projetos
- Modelos pré-treinados

---

## 🛠️ Ferramentas Recomendadas

Veja `../tools/`:
- `FRAMEWORKS.md` - ML libraries
- `SIMULADORES.md` - Network simulators

---

## 🤝 Contribuindo Novos Projetos

Quer adicionar uma ideia de projeto?

1. **Use o template**: `TEMPLATE.md`
2. **Crie um PR**: Descreva seu projeto
3. **Siga padrões**: Veja `../CONTRIBUTING.md`
4. **Inclua**: Objetivo, dataset, benchmark, referências

---

## ⭐ Projetos Destaque

### 🔥 Mais Populares Atualmente
1. **Handover Prediction** - Intermediário - Mobile networking
2. **Traffic Prediction** - Iniciante - SDN/ML fundamentals
3. **WiFi Activity Recognition** - Intermediário - Sensing + CV

### 🚀 Mais Inovadores
1. **Pose Estimation WiFi** - Avançado - CVPR 2024 approach
2. **GNN para O-RAN** - Avançado - Graph learning
3. **Explainable RIC** - Avançado - 6G + XAI

---

## 📈 Progresso Típico

```
Mês 1:  Exploração + Setup (dataset, env)
Mês 2:  Baseline + implementação método
Mês 3:  Otimização + resultados
Mês 4:  Escrita artigo + submissão
```

---

## 🎓 Recursos de Aprendizagem

Antes de começar, recomendo:

- **IA Basics**: Fast.ai, Andrew Ng courses
- **Redes**: SDN/O-RAN tutorials no YouTube
- **WiFi Sensing**: CVPR 2024 workshop
- **GNN**: Stanford CS224W

---

## 📞 Suporte

- Dúvidas sobre projeto? → Abra uma [Issue](https://github.com/reyso/survey-ia-redes/issues)
- Ideia de novo projeto? → [Discussions](https://github.com/reyso/survey-ia-redes/discussions)
- Dataset não funciona? → [Issue com tag `dataset-issue`]

---

**Última atualização:** Abril 2026

👉 **Próximo passo**: Escolha seu nível e abra o README correspondente!
