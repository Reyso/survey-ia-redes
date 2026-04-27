# Survey: IA/Machine Learning Aplicada a Redes Móveis (2024-2025)
## Documento Compilado para Pesquisa em Redes de Comunicação com ênfase em IA

**Data**: Abril 2026  
**Escopo**: Papers e Surveys recentes (2024+) que combinam IA/ML/DL com tecnologias de rede

---

## ÍNDICE
1. [Channel Estimation & Precoding com Deep Learning](#1-channel-estimation--precoding-com-deep-learning)
2. [MIMO Detection com IA](#2-mimo-detection-com-ia)
3. [O-RAN Intelligent Control](#3-o-ran-intelligent-control)
4. [Network Slicing Automation](#4-network-slicing-automation)
5. [Resource Allocation em Cell-Free](#5-resource-allocation-em-cell-free)
6. [Handover Prediction](#6-handover-prediction)
7. [WiFi Sensing com Deep Learning](#7-wifi-sensing-com-deep-learning)
8. [Traffic Prediction](#8-traffic-prediction)
9. [Beam Management/Selection](#9-beam-managementselection)
10. [Reinforcement Learning para Redes](#10-reinforcement-learning-para-redes)
11. [Tópicos Complementares](#11-tópicos-complementares)

---

## 1. CHANNEL ESTIMATION & PRECODING COM DEEP LEARNING

### 1.1 Channel Estimation - CSI Feedback

#### Deep Learning for Efficient CSI Feedback in Massive MIMO
- **Título**: Deep Learning for Efficient CSI Feedback in Massive MIMO: Adapting to New Environments and Small Datasets
- **Fonte**: IEEE Transactions on Wireless Communications (2024)
- **DOI/URL**: https://dl.acm.org/doi/abs/10.1109/TWC.2024.3390583
- **Escopo**: CSI feedback com adaptação a novos cenários e pequenos datasets
- **Método IA**: CSI-TransNet com módulo plug-in adaptativo para tradução de CSI
- **Dataset**: Suporta reutilização de modelos pré-treinados em ambientes não encontrados
- **Potencial Projeto**: Excelente para disciplina - implementação de adaptação de modelo entre cenários diferentes
- **Código/Recursos**: Arquitetura modular facilita implementação didática

#### Toward Better Low-Rate Deep Learning-Based CSI Feedback
- **Título**: Toward Better Low-Rate Deep Learning-Based CSI Feedback: A Test Channel-Based Approach
- **Fonte**: IEEE Transactions on Wireless Communications (2024)
- **DOI/URL**: https://dl.acm.org/doi/10.1109/TWC.2024.3354238
- **Escopo**: Feedback de CSI com taxa reduzida, mitigando problemas de gradiente
- **Método IA**: Módulo de quantização baseada em canal de teste com end-to-end training
- **Aplicações**: Massive MIMO com redução de overhead
- **Potencial Projeto**: Análise comparativa de técnicas de quantização em redes neurais

#### Enhanced CSI feedback via deep learning based denoising in FDD massive MIMO
- **Título**: Enhanced CSI Feedback via Deep Learning Based Denoising in FDD Massive MIMO
- **Fonte**: Signal Processing (2025)
- **URL**: https://www.sciencedirect.com/science/article/abs/pii/S1434841125004467
- **Escopo**: Denoising de CSI em sistemas massive MIMO FDD
- **Método IA**: DeNoNet (DL-based denoise network) integrada com transformação de CSI
- **Aplicações**: Mitigação de interferências do mundo real
- **Potencial Projeto**: Implementação de denoising para dados ruidosos

#### Deep Learning-Based Rate-Adaptive CSI Feedback for Wideband XL-MIMO Systems
- **Título**: Deep Learning-Based Rate-Adaptive CSI Feedback for Wideband XL-MIMO Systems in the Near-Field Domain
- **Fonte**: arXiv (2024)
- **URL**: https://arxiv.org/html/2508.00626
- **Escopo**: Feedback CSI adaptativo para sistemas XL-MIMO em banda larga
- **Método IA**: WideNLNet-CA - framework rate-adaptive com encoder-decoder leve (compatível 3GPP)
- **Arquitetura**: CBAM-VAE (Convolutional Block Attention Module + Variational Autoencoder)
- **Dataset**: Compatível com especificações 3GPP
- **Potencial Projeto**: Excelente para foco em 6G - sistemas XL-MIMO com campo próximo
- **Inovação**: Arquitetura leve para implementação em edge devices

#### Joint Channel Estimation and Feedback with Masked Token Transformers
- **Título**: Joint Channel Estimation and Feedback with Masked Token Transformers in Massive MIMO Systems
- **Fonte**: Scientific Reports (2025)
- **URL**: https://www.nature.com/articles/s41598-025-25256-1
- **Escopo**: Estimação conjunta de canal e feedback com transformers
- **Método IA**: Masked Token Transformers com encoder-decoder
- **Novidade**: Mecanismo de self-mask-attention com active masking strategy
- **Potencial Projeto**: Estado da arte em transformers para físical layer - análise de correlação frequência-espaço
- **Código Aberto**: Provável disponibilidade em repositórios (Nature Scientific Reports)

---

### 1.2 Transformer-Based Channel Estimation

#### Wireless Channel Estimation based on Transformer and Super-Resolution
- **Título**: Wireless Channel Estimation based on Transformer and Super-Resolution
- **Fonte**: ACM 3rd Asia Conference on Algorithms, Computing and Machine Learning (ACML 2024)
- **URL**: https://dl.acm.org/doi/10.1145/3654823.3654899
- **Escopo**: Estimação de canal OFDM com rede super-resolução
- **Método IA**: SLRTNet - transformer com encoder-decoder melhorado
- **Recursos**: Captura correlação frequência-domínio na matriz CSI
- **Potencial Projeto**: Análise de trade-off entre complexidade computacional e acurácia
- **Aplicações**: Sistemas OFDM com limitação de piloto

#### AI and Deep Learning for Terahertz Ultra-Massive MIMO: From Model-Driven Approaches to Foundation Models
- **Título**: AI and Deep Learning for Terahertz Ultra-Massive MIMO: From Model-Driven Approaches to Foundation Models
- **Fonte**: Elsevier (2025)
- **URL**: https://www.sciencedirect.com/science/article/pii/S2095809925004485
- **Escopo**: Comprehensive review de IA para THz UM-MIMO
- **Método IA**: Model-driven DL, Foundation Models, Hybrid approaches
- **Desafios Abordados**: Complexidade computacional, dificuldade de modelagem, limitações de medição
- **Potencial Projeto**: Muito relevante para projetos 6G - survey excelente para inspiração
- **Datasets**: Discussão de desafios em criação de datasets para THz
- **Código**: Provavelmente exemplos e case studies inclusos

---

### 1.3 Precoding e Beamforming com Neural Networks

#### GNN-enabled Precoding for Massive MIMO LEO Satellite
- **Título**: GNN-enabled Precoding for Massive MIMO LEO Satellite Networks
- **Fonte**: arXiv (2025)
- **URL**: https://arxiv.org/pdf/2505.03311
- **Escopo**: Precoding baseado em GNN para sistemas satellite massive MIMO
- **Método IA**: Graph Neural Networks para otimização de precoding
- **Aplicação**: Comunicações satellite 6G
- **Potencial Projeto**: Aplicação de GNN em topologias de rede não-densas
- **Novidade**: Precoding adaptativo com estrutura de grafo

#### Toward Energy-Efficient Massive MIMO: Graph Neural Network Precoding
- **Título**: Toward Energy-Efficient Massive MIMO: Graph Neural Network Precoding for Mitigating Non-Linear PA Distortion
- **Fonte**: (2024)
- **URL**: https://www.researchgate.net/publication/382988826
- **Escopo**: GNN para precoding com mitigação de distorção PA não-linear
- **Método IA**: Mapeia canal -> matriz precoding com GNN
- **Objetivo**: Maximizar sum-rate com efeitos não-lineares
- **Dataset**: Dados reais de PA com distorção
- **Potencial Projeto**: Tema prático e relevante - eficiência energética com implementação real
- **Hardware**: Considerações de implementação em hardware real

#### Learning Optimal Linear Precoding for Cell-Free Massive MIMO with GNN
- **Título**: Learning Optimal Linear Precoding for Cell-Free Massive MIMO with GNN
- **Fonte**: arXiv (2024)
- **URL**: https://arxiv.org/html/2406.04456v1
- **Escopo**: Precoding ótimo em tempo real para cell-free massive MIMO
- **Método IA**: GNN com redução de complexidade computacional
- **Performance**: Computa precoding ótimo em 1-2 ms (requisito prático 5G/6G)
- **Métrica**: Maximiza taxa mínima de downlink por usuário
- **Potencial Projeto**: Excelente caso de uso - sistema cell-free com latência real-time
- **Código**: Algoritmo otimizado pronto para implementação

#### 6G Virtualized Beamforming: A Novel Framework
- **Título**: 6G Virtualized Beamforming: A Novel Framework for Optimizing Massive MIMO in 6G Networks
- **Fonte**: EURASIP Journal on Wireless Communications and Networking (2025)
- **URL**: https://jwcn-eurasipjournals.springeropen.com/articles/10.1186/s13638-025-02451-2
- **Escopo**: Framework de beamforming virtualizado para 6G
- **Método IA**: ML/SDN para alocação dinâmica de recursos e otimização SNR
- **Tecnologias**: Hybrid ML + Software-Defined Networking
- **Aplicações**: Alinhamento automático de beam, adaptação a condições dinâmicas
- **Potencial Projeto**: Integração de SDN com ML - projeto multidisciplinar para 6G
- **Implementação**: Possibilidade de simulação com NS-3 ou similar

#### Millimeter Wave 3D Massive MIMO: Deep Prior-Aided Graph Neural Network
- **Título**: Millimeter Wave–3D Massive MIMO: Deep Prior-Aided Graph Neural Network Combining with Hierarchical Residual Learning for Beamspace Channel Estimation
- **Fonte**: International Journal of Communication Systems (2024)
- **URL**: https://onlinelibrary.wiley.com/doi/10.1002/dac.5918
- **Escopo**: Estimação de canal em beamspace para mmWave 3D massive MIMO
- **Método IA**: Deep Prior-GNN + Hierarchical Residual Learning
- **Inovação**: Aproveita estrutura de beamspace + prior de modelagem física
- **Aplicações**: mmWave 5G/6G com elevação e azimute
- **Potencial Projeto**: Excelente para 3D - combina conhecimento de domínio com DL
- **Arquivo**: Acesso via Wiley Online Library

#### Experience-driven Learning-based Intelligent Hybrid Beamforming
- **Título**: Experience-driven Learning-based Intelligent Hybrid Beamforming for Massive MIMO mmWave Communications
- **Fonte**: (2024)
- **URL**: https://www.sciencedirect.com/science/article/abs/pii/S1874490721002494
- **Escopo**: Beamforming híbrido inteligente baseado em experiência
- **Método IA**: Model-driven hybrid beamforming com Bayesian Optimization
- **Características**: Aprende padrões de precoder + otimização de hiperparâmetros
- **Aplicações**: mmWave MIMO com arquitetura híbrida
- **Potencial Projeto**: Abordagem prática - combina RL/ML com otimização clássica

---

## 2. MIMO DETECTION COM IA

### 2.1 Deep Learning Signal Detection

#### Implementation of Deep Learning Method for Signal Detection in Massive-MIMO-NOMA Systems
- **Título**: Implementation of the Deep Learning Method for Signal Detection in Massive-MIMO-NOMA Systems
- **Fonte**: PMC/BioMed Central (2024)
- **URL**: https://pmc.ncbi.nlm.nih.gov/articles/PMC10850584/
- **Escopo**: Detecção de sinal em sistemas massive-MIMO-NOMA
- **Método IA**: Deep Neural Network (DNN) detection
- **Performance**: BER ~10^-3 em 4.1dB, espectral efficiency com baixa complexidade
- **Comparação**: Supera métodos tradicionais ELM, ZF, MMSE
- **Potencial Projeto**: Implementação comparativa de detectores tradicionais vs DNN
- **Dataset**: Simulações com parâmetros de sistema realísticos
- **Código**: Implementação disponível com métricas práticas

#### Optimization of Signal Detection Using Deep CNN in Ultra-Massive MIMO
- **Título**: Optimization of Signal Detection Using Deep CNN in Ultra-Massive MIMO
- **Fonte**: IEEE Access (2025)
- **URL**: https://www.mdpi.com/2673-4001/5/2/14
- **Escopo**: CNN para detecção de sinal em ultra-massive MIMO
- **Método IA**: CNN-SD (Convolutional Neural Network for Signal Detection)
- **Superiority**: Capacidade de canal + BER melhor que tradicionais
- **Aplicações**: Ultra-massive MIMO com dimensão de antenna > 100x100
- **Potencial Projeto**: Análise de escalabilidade com número crescente de antenas
- **Benchmark**: Comparação de métodos em banco de dados público

#### Efficient Deep Learning-Based Detection Scheme for MIMO Communication Systems
- **Título**: Efficient Deep Learning-Based Detection Scheme for MIMO Communication Systems
- **Fonte**: Sensors (2025)
- **URL**: https://www.mdpi.com/1424-8220/25/3/669
- **Escopo**: Esquema DL eficiente para detecção MIMO
- **Método IA**: Preprocessing stage com labeling inteligente
- **Inovação**: Labels fornecem informação sobre símbolos transmitidos
- **Performance**: Treinamento mais rápido com melhor convergência
- **Potencial Projeto**: Técnicas de preparação de dados e labeling para neural networks
- **Aplicação**: MIMO-OFDM systems

#### MIMO Signal Detection Based on IM-LSTMNet Model
- **Título**: MIMO Signal Detection Based on IM-LSTMNet Model
- **Fonte**: Electronics (2024)
- **URL**: https://www.mdpi.com/2079-9262/13/16/3153
- **Escopo**: Detecção de sinal MIMO com LSTM
- **Método IA**: IM-LSTMNet (Integrated LSTM) com CNN
- **Características**: Captura dependências temporais na sequência de símbolos
- **Aplicações**: MIMO-OFDM, spatial modulation
- **Potencial Projeto**: Comparação LSTM vs CNN vs Transformer para sequências de símbolo
- **Dataset**: Simulações com variação de SNR

---

### 2.2 Model-Driven Deep Learning

#### Model-Driven Deep Learning for MIMO Detection
- **Título**: Model-Driven Deep Learning for MIMO Detection
- **Fonte**: IEEE Signal Processing Society (2024)
- **URL**: https://signalprocessingsociety.org/publications-resources/blog/model-driven-deep-learning-mimo-detection
- **Escopo**: Framework model-driven para detecção MIMO
- **Método IA**: Unfold algoritmo iterativo + parâmetros treináveis
- **Vantagens**: Menos parâmetros que data-driven, requer dataset menor
- **Teoria**: Cada camada neural = iteração algoritmo clássico
- **Potencial Projeto**: Muito relevante pedagogicamente - explica relação entre otimização e NN
- **Referência**: Seminal para compreender model-driven DL

#### A Model-Driven Deep Learning Network for MIMO Detection
- **Título**: A Model-Driven Deep Learning Network for MIMO Detection
- **Fonte**: SpringerLink (2024)
- **URL**: https://link.springer.com/chapter/10.1007/978-3-031-86196-3_21
- **Escopo**: Detector MIMO derivado de algoritmo iterativo
- **Método IA**: Unfolding de GD, ADMM ou algoritmos específicos de MIMO
- **Performance**: Supera detectores DL tradicionais, robustez a mismatches
- **Aplicações**: Detecção com channel uncertainty
- **Potencial Projeto**: Implementação step-by-step de model-unfolding para educação
- **Interpretabilidade**: Estrutura transparente vs caixa-preta

#### Deep Unfolding: Recent Developments, Theory, and Design Guidelines
- **Título**: Deep Unfolding: Recent Developments, Theory, and Design Guidelines
- **Fonte**: arXiv (2024)
- **URL**: https://www.arxiv.org/pdf/2512.03768
- **Escopo**: Survey completo de deep unfolding com diretrizes de design
- **Método IA**: Transforma algoritmos iterativos em redes neurais com interpretabilidade
- **Aplicações**: Signal processing, communications, image restoration
- **Potencial Projeto**: Excelente base teórica para implementar deep unfolding em MIMO
- **Dataset**: Inclui exemplos com diferentes arquiteturas

#### Comprehensive Review of Deep Unfolding Techniques
- **Título**: Comprehensive Review of Deep Unfolding Techniques for Communications Systems
- **Fonte**: arXiv (2025)
- **URL**: https://arxiv.org/pdf/2502.05952
- **Escopo**: Review de deep unfolding específico para communications
- **Método IA**: Proximal Gradient Descent, ADMM, Half-Quadratic Splitting unfolded
- **Vantagens**: Convergência provável, incorpora prior knowledge
- **Aplicações**: Channel estimation, MIMO detection, resource allocation
- **Potencial Projeto**: Roadmap para implementar deep unfolding em seu próprio sistema
- **Benchmarks**: Comparação com métodos puros data-driven

#### Iterative Algorithm Induced Deep-Unfolding Neural Networks: Precoding Design
- **Título**: Iterative Algorithm Induced Deep-Unfolding Neural Networks: Precoding Design for Multiuser MIMO Systems
- **Fonte**: IEEE Transactions on Wireless Communications (2020)
- **URL**: https://ieeexplore.ieee.org/document/9246287/
- **Escopo**: Deep unfolding aplicado especificamente a precoding MIMO multiuser
- **Método IA**: Unfolding de algoritmo iterativo com parâmetros treináveis
- **Tempo de Convergência**: Redução dramática vs iterativo original
- **Potencial Projeto**: Implementação de precoding com deep unfolding - muito didático
- **Dataset**: Canais simulados com variação de topologia

---

## 3. O-RAN INTELLIGENT CONTROL

### 3.1 RAN Intelligent Controller (RIC)

#### RAN Intelligent Controller (RIC): From Open-Source Implementation to Real-World Validation
- **Título**: RAN Intelligent Controller (RIC): From Open-Source Implementation to Real-World Validation
- **Fonte**: ScienceDirect (2024)
- **URL**: https://www.sciencedirect.com/science/article/pii/S2405959524000067
- **Escopo**: RIC da teoria à implementação real
- **Arquitetura**: Non-RT RIC (>1s) + Near-RT RIC (10ms-1s)
- **ML Integration**: Workflow ML/DL nativo com interfaces R1 e A1
- **Aplicações**: Energy efficiency, interference management, predictive maintenance
- **Performance**: >90% acurácia em inferência situacional de RAN
- **Potencial Projeto**: Excelente para implementação com open-source RIC (OSC)
- **Datasets**: Dados reais de 5G network
- **Código Aberto**: O-RAN community, open-source RIC disponível
- **Implementação**: Possível laboratorial com testbed 5G

#### O-RAN AI/ML Workflow Implementation of Personalized Network Optimization via Reinforcement Learning
- **Título**: O-RAN AI/ML Workflow Implementation of Personalized Network Optimization via Reinforcement Learning
- **Fonte**: IEEE (2024)
- **URL**: https://ieeexplore.ieee.org/document/9681936/
- **Escopo**: Implementação RL em O-RAN para otimização personalizada
- **Método IA**: Reinforcement Learning integrado ao workflow RIC
- **Aplicações**: Network slicing, resource optimization, QoS management
- **Potencial Projeto**: Projeto prático - implementar RL xApp no Near-RT RIC
- **Framework**: Baseado em O-RAN Alliance standards
- **Publicação**: IEEE Conference - peer-reviewed

#### AI/ML Enabled Automation System for Software Defined Disaggregated Open Radio Access Networks
- **Título**: AI/ML Enabled Automation System for Software Defined Disaggregated Open Radio Access Networks: Transforming Telecommunication Business
- **Fonte**: (2023-2024)
- **URL**: https://www.sciopen.com/article/10.26599/BDMA.2023.9020033
- **Escopo**: Sistema completo AI/ML para O-RAN automation
- **Método IA**: ML para decisões automáticas em RAN disagregada
- **Aplicações**: Service orchestration, resource management, performance optimization
- **Potencial Projeto**: Visão end-to-end de integração IA em O-RAN
- **Business Impact**: Redução de OPEX, inovação mais rápida

#### Explainable AI in 6G O-RAN: A Tutorial and Survey
- **Título**: Explainable AI in 6G O-RAN: A Tutorial and Survey on Architecture, Use Cases, and Challenges
- **Fonte**: IEEE (2024)
- **URL**: https://sunrise6g.eu/wp-content/uploads/2024/12/XAI_for_O_RAN_Survey-Final_IEEE-COMST-2024_Dece-2024.pdf
- **Escopo**: Survey exaustivo sobre XAI em O-RAN 6G
- **Método IA**: Explainable AI, Interpretable ML, Knowledge graphs
- **Desafios**: Privacidade, latência, uso de recursos edge
- **Potencial Projeto**: Muito relevante para projetos 6G - explainability é requisito novo
- **Aplicações**: RIC automation com interpretabilidade requerida
- **Publicação**: IEEE Communications Surveys & Tutorials (premium venue)

#### Recent Advances in Machine Learning for Network Automation in the O-RAN
- **Título**: Recent Advances in Machine Learning for Network Automation in the O-RAN
- **Fonte**: PMC (2024)
- **URL**: https://pmc.ncbi.nlm.nih.gov/articles/PMC10649491/
- **Escopo**: Avanços recentes em ML para automação O-RAN
- **Método IA**: DRL, supervised learning, transfer learning
- **Focos**: Traffic prediction, load balancing, handover optimization
- **Casos de Uso**: MWC 2024 showcases de O-RAN Alliance
- **Potencial Projeto**: Revisão de casos de uso práticos mostrados em conferências
- **Roadmap**: Caminho para autonomous RAN management

---

### 3.2 RIC Applications e xApps

#### Mavenir O-RIC Product Line
- **Referência**: Mavenir Launches Open RAN Intelligent Controller (O-RIC)
- **URL**: https://www.mavenir.com/press-releases/mavenir-launches-open-ran-intelligent-controller-o-ric-offering-enabling-service-differentiation-and-network-resource-optimization/
- **Escopo**: Produto comercial de O-RIC com xApps
- **Funcionalidades**: Service differentiation, resource optimization
- **Aplicações**: Industry use cases - real deployments
- **Relevância**: Mostra viabilidade comercial de O-RAN com ML
- **Potencial Projeto**: Caso de estudo industrial - análise de requisitos práticos

---

## 4. NETWORK SLICING AUTOMATION

### 4.1 Deep Reinforcement Learning para Network Slicing

#### Network Slicing Resource Allocation Based on Deep Reinforcement Learning
- **Título**: Network Slicing Resource Allocation Based on Deep Reinforcement Learning in Flexible Networks
- **Fonte**: ACM Conference on AI and Pattern Recognition (2024)
- **URL**: https://dl.acm.org/doi/10.1145/3703935.3704060
- **Escopo**: Alocação de recursos em slicing com DRL
- **Método IA**: DRL em redes flexíveis com dual connectivity
- **Inovação**: RCLSTM-D3QN - LSTM aleatória substituindo fully connected
- **Aplicações**: 5G network slicing, adaptive resource management
- **Performance**: Melhora utility do sistema com recursos computacionais limitados
- **Potencial Projeto**: Implementação de D3QN para alocação de slices
- **Dataset**: Tráfego sintético e real de 5G
- **Complexidade**: Gerenciável para projeto de mestrado

#### Deep Reinforcement Learning for Online Resource Allocation in Network Slicing
- **Título**: Deep Reinforcement Learning for Online Resource Allocation in Network Slicing
- **Fonte**: IEEE Transactions on Mobile Computing (2024)
- **URL**: https://dl.acm.org/doi/abs/10.1109/TMC.2023.3328950
- **Escopo**: Alocação online de recursos com DRL
- **Método IA**: Actor-critic com Graph Convolutional Networks
- **Algoritmo**: xSlice - online learning adaptativo
- **Performance**: 67% redução em regret vs SOTA
- **Aplicações**: Dynamic network conditions com traffic flutuante
- **Potencial Projeto**: Implementação de Graph-based DRL para slices
- **Código**: Possível disponibilidade em repositório de paper

#### Dynamic and Efficient Resource Allocation for 5G End-to-End Network Slicing
- **Título**: Dynamic and Efficient Resource Allocation for 5G End-to-End Network Slicing: A Multi-Agent Deep Reinforcement Learning Approach
- **Fonte**: International Journal of Communication Systems (2024)
- **URL**: https://onlinelibrary.wiley.com/doi/10.1002/dac.5916
- **Escopo**: E2E network slicing com Multi-Agent DRL
- **Método IA**: Advantage Actor-Critic (A3C) com predição de user arrival
- **Aplicações**: Mobile edge computing, user mobility prediction
- **Potencial Projeto**: Multi-agent RL - projeto desafiador mas muito atual
- **Benchmark**: Comparação com single-agent baselines
- **Dataset**: Padrões de tráfego reais

#### Deep Reinforcement Learning Based Resource Allocation for Network Slicing with Massive MIMO
- **Título**: Deep Reinforcement Learning Based Resource Allocation for Network Slicing With Massive MIMO
- **Fonte**: IEEE Xplore (2024)
- **URL**: https://ieeexplore.ieee.org/document/10186882/
- **Escopo**: Slicing com integração de massive MIMO
- **Método IA**: DRL para alocação conjunta de antenas e recursos
- **Aplicações**: 5G eMBB, URLLC, mMTC coexistindo
- **Potencial Projeto**: Combina wireless physical layer com network layer
- **Desafio**: Múltiplos objetivos (latência, throughput, QoS)

#### Deep Reinforcement Learning for Resource Management on Network Slicing: A Survey
- **Título**: Deep Reinforcement Learning for Resource Management on Network Slicing: A Survey
- **Fonte**: PMC (2024)
- **URL**: https://pmc.ncbi.nlm.nih.gov/articles/PMC9032530/
- **Escopo**: Survey exaustivo sobre DRL para network slicing
- **Método IA**: DQN, policy gradient, actor-critic variants
- **Casos de Uso**: Radio resource management, core network slicing
- **Potencial Projeto**: Excelente base teórica - escolher subcaso para implementação
- **Comparação**: Tabelas de pros/cons de diferentes algoritmos
- **Dataset**: Referências a datasets públicos

#### Slice Admission Control in 5G Cloud Radio Access Network using Deep Reinforcement Learning
- **Título**: Slice Admission Control in 5G Cloud RAN Using Deep Reinforcement Learning: A Survey
- **Fonte**: International Journal of Communication Systems (2024)
- **URL**: https://onlinelibrary.wiley.com/doi/10.1002/dac.5857
- **Escopo**: Controle de admissão de slices em C-RAN
- **Método IA**: DRL para decisões online de aceitação/rejeição
- **Aplicações**: QoS/SLA management, load balancing
- **Potencial Projeto**: Problema clássico - redefinido com IA moderna
- **Dataset**: Simulações de SLA violations
- **Código Base**: Possível extensão de simuladores existentes

#### Towards Efficient RAN Slicing: A Deep Hierarchical Reinforcement Learning Approach
- **Título**: Towards Efficient RAN Slicing: A Deep Hierarchical Reinforcement Learning Approach
- **Fonte**: ScienceDirect (2024)
- **URL**: https://www.sciencedirect.com/science/article/abs/pii/S1874490724001046
- **Escopo**: Slicing eficiente com HRL (Hierarchical Reinforcement Learning)
- **Método IA**: HRL com sub-goals e decomposição de problemas
- **Vantagens**: Reduz complexidade computacional vs flat RL
- **Aplicações**: RAN com requisitos heterogêneos
- **Potencial Projeto**: Pedagogicamente excelente - aprende HRL aplicada
- **Escalabilidade**: Melhor para grande número de slices

#### Near-Real-Time Resource Slicing for QoS Optimization in 5G O-RAN using Deep Reinforcement Learning
- **Título**: Near-Real-Time Resource Slicing for QoS Optimization in 5G O-RAN using Deep Reinforcement Learning
- **Fonte**: arXiv (2024)
- **URL**: https://arxiv.org/abs/2509.14343
- **Escopo**: Near-RT slicing em O-RAN com DRL
- **Método IA**: DRL com latência <100ms (Near-RT requirement)
- **Aplicações**: xApp para Near-RT RIC
- **Potencial Projeto**: Implementação prática em O-RAN testbed
- **Desafio**: Latência e scalabilidade críticas
- **Dataset**: Dados O-RAN simulados

#### Towards Transparent 6G AI-RAN: Explainable Deep Reinforcement Learning for Intelligent Network Slicing
- **Título**: Towards Transparent 6G AI-RAN: A Survey on Explainable Deep Reinforcement Learning for Intelligent Network Slicing
- **Fonte**: ScienceDirect (2025)
- **URL**: https://www.sciencedirect.com/science/article/pii/S2949715925000757
- **Escopo**: XAI + DRL para network slicing 6G
- **Método IA**: Explainable DRL, LIME, SHAP aplicados a slicing
- **Novidade**: Transparência para operadores de rede (regulatório)
- **Aplicações**: Slicing com requisitos de auditoria
- **Potencial Projeto**: Muito contemporâneo - XAI é novo requisito
- **Publicação**: 2025 - papers mais novos encontrados
- **Benchmark**: Comparação de técnicas XAI

---

### 4.2 Traffic Prediction para Slicing

#### Deep Learning on Network Traffic Prediction: Recent Advances, Analysis, and Future Directions
- **Título**: Deep Learning on Network Traffic Prediction: Recent Advances, Analysis, and Future Directions
- **Fonte**: ACM Computing Surveys (2024)
- **URL**: https://dl.acm.org/doi/10.1145/3703447
- **Escopo**: Survey completo sobre DL para predição de tráfego
- **Método IA**: LSTM, GRU, CNN, Vision Transformer (ViT)
- **Aplicações**: Data center networks, mobile networks, SDN
- **Potencial Projeto**: Excelente como base para subtarefa de slicing
- **Datasets Públicos**: Referências incluídas
- **Métodos**: RMSE, MAE, R-squared comparações
- **Futuro**: Discussão de tendências pós-2024

#### A Novel CNN-GRU-LSTM Based Deep Learning Model for Accurate Traffic Prediction
- **Título**: A Novel CNN-GRU-LSTM Based Deep Learning Model for Accurate Traffic Prediction
- **Fonte**: Discover Computing (2025)
- **URL**: https://link.springer.com/article/10.1007/s10791-025-09526-0
- **Escopo**: Modelo híbrido CNN-GRU-LSTM para tráfego
- **Método IA**: Combinação de CNN (features) + GRU (temporal) + LSTM (long-term)
- **Performance**: 30-35% redução em erro vs LSTM simples
- **Aplicações**: Previsão de múltiplos passos no futuro
- **Potencial Projeto**: Implementação e comparação de arquiteturas híbridas
- **Dataset**: Dados públicos de tráfego disponibilizados
- **Tuning**: Significativo e educacional

#### Deep Spatio-Temporal Dependent Convolutional LSTM Network for Traffic Flow Prediction
- **Título**: Deep Spatio-Temporal Dependent Convolutional LSTM Network for Traffic Flow Prediction
- **Fonte**: Scientific Reports (2025)
- **URL**: https://www.nature.com/articles/s41598-025-95711-6
- **Escopo**: ConvLSTM para tráfego com dependências espaço-tempo
- **Método IA**: ConvLSTM + spatial graph encoding
- **Aplicações**: Topologia de rede implícita no modelo
- **Potencial Projeto**: Aprende correlações entre nodes/links
- **Dataset**: Tráfego real de operadoras
- **Implementação**: Código-base possível em TensorFlow

#### Network Traffic Prediction by Learning Time Series as Images
- **Título**: Network Traffic Prediction by Learning Time Series as Images
- **Fonte**: Elsevier (2024)
- **URL**: https://www.sciencedirect.com/science/article/pii/S221509862400140X
- **Escopo**: Converte séries temporais em imagens para CNN/ViT
- **Método IA**: AlexNet, ResNet, Vision Transformer (ViT)
- **Inovação**: Representação visual de padrões temporais
- **Potencial Projeto**: Abordagem criativa - análise de representações
- **Dataset**: Tráfego de múltiplas operadoras
- **Transfer Learning**: Modelos pré-treinados reutilizáveis

#### Multi-Task Learning LSTM-Based Traffic Prediction in Data Center Networks
- **Título**: Multi-Task Learning LSTM-Based Traffic Prediction in Data Center Networks
- **Fonte**: ACM Conference on Machine Learning and Soft Computing (2024)
- **URL**: https://dl.acm.org/doi/10.1145/3647750.3647753
- **Escopo**: Predição multitarefas em DC networks
- **Método IA**: Multi-task LSTM com tasks correlatas
- **Performance**: 20.4% redução em MSE vs single-task LSTM
- **Aplicações**: Múltiplas métricas (latência, throughput, etc)
- **Potencial Projeto**: Aprender transfer learning em cenários reais
- **Dataset**: Google, Facebook DC traces disponíveis publicamente
- **Código**: Repositórios em GitHub prováveis

---

## 5. RESOURCE ALLOCATION EM CELL-FREE

### 5.1 Machine Learning para Alocação de Potência

#### Learning to Optimize Power Allocation in Cell-Free Massive MIMO with Hybrid Green Energy
- **Título**: Learning to Optimize Power Allocation in Cell-Free Massive MIMO Networks with Hybrid Green Energy
- **Fonte**: Computer Communications (2024)
- **URL**: https://www.sciencedirect.com/science/article/abs/pii/S0140366424001014
- **Escopo**: Otimização de potência em cell-free com energia verde
- **Método IA**: Learning to Optimize (L2O) - redes neurais aprendem algoritmo de otimização
- **Aplicações**: Cell-free com fontes renováveis (solar, wind)
- **Potencial Projeto**: Tema sustentável + IA - relevante para pesquisa atual
- **Dataset**: Padrões de energia renovável + CSI
- **Código**: L2O framework disponível em repositórios

#### Machine Learning Based Power Control in Cellular and Cell-Free Massive MIMO Systems
- **Título**: Machine Learning Based Power Control in Cellular and Cell-Free Massive MIMO Systems
- **Fonte**: Scientific Reports (2026)
- **URL**: https://www.nature.com/articles/s41598-026-38685-3
- **Escopo**: Comparação ML em cellular vs cell-free
- **Método IA**: DNN, GNN, supervised learning para power control
- **Vantagem Cell-Free**: Melhor distribuição de potência vs cellular
- **Potencial Projeto**: Análise comparativa - qual arquitetura se beneficia mais?
- **Dataset**: Simulações 3GPP standard
- **Benchmark**: IEEE 802.11ac e 5G standard scenarios

#### Energy-Efficient Power Allocation in Cell-Free Massive MIMO via Graph Neural Networks
- **Título**: Energy-Efficient Power Allocation in Cell-Free Massive MIMO via Graph Neural Networks
- **Fonte**: Fraunhofer (2024)
- **URL**: https://www.hhi.fraunhofer.de/fileadmin/PDF/WN/Energy-Efficient_Power_Allocation_in_Cell-Free_Massive_MIMO_via_Graph_Neural_Networks.pdf
- **Escopo**: GNN para alocação de potência energy-efficient
- **Método IA**: Graph Neural Network com topologia de cell-free
- **Inovação**: Explora localidade - comunicação apenas entre vizinhos
- **Potencial Projeto**: Algoritmo distribuído com GNN
- **Performance**: Menor complexidade que otimização centralizada
- **Distribuído**: Importante para escalabilidade

#### Energy-Efficient Access Point Clustering and Power Allocation with Hierarchical Deep Reinforcement Learning
- **Título**: Energy-Efficient Access Point Clustering and Power Allocation in Cell-Free Massive MIMO Networks: A Hierarchical Deep Reinforcement Learning Approach
- **Fonte**: EURASIP Journal on Advances in Signal Processing (2024)
- **URL**: https://asp-eurasipjournals.springeropen.com/articles/10.1186/s13634-024-01111-9
- **Escopo**: Clustering de AP + power allocation com HRL
- **Método IA**: H-DDPG (Hierarchical Deep Deterministic Policy Gradient)
- **Aplicações**: Cell-free com dissociação de infraestrutura
- **Potencial Projeto**: Problema de otimização conjunta - muito realista
- **Complexidade**: Hierárquico para escala
- **Dataset**: Topologias variadas de AP deployment
- **Código**: Possível em Python com stable-baselines3

#### Learning Power Allocation for Cell-Free Massive MIMO with Graph Neural Networks
- **Título**: Learning Power Allocation for Cell-Free Massive MIMO System with Graph Neural Networks
- **Fonte**: (2024)
- **URL**: https://www.researchgate.net/publication/389759085
- **Escopo**: GNN para alocação de potência em cell-free
- **Método IA**: JCPGNN-M (Joint Channel-Power GNN)
- **Inovação**: Alocação multi-canal simultânea
- **Performance**: Melhor taxa de dados vs métodos tradicionais
- **Escalabilidade**: Generaliza para redes maiores
- **Potencial Projeto**: Tema muito ativo - múltiplas papers recentes
- **Benchmark**: Comparação com WMMSE, waterpouring

#### RIS-Aided Cell-Free Massive MIMO Systems for 6G
- **Título**: RIS-Aided Cell-Free Massive MIMO Systems for 6G: Fundamentals, System Architecture, and Hybrid Precoding/Beamforming
- **Fonte**: University of Waterloo (2024)
- **URL**: https://uwaterloo.ca/scholar/sites/ca.scholar/files/sshen/files/shi2024ris.pdf
- **Escopo**: Cell-free com RIS para 6G
- **Método IA**: ML para configuração de RIS + otimização de recursos
- **Inovação**: Integração de tecnologia emergente (RIS) com cell-free
- **Aplicações**: 6G cell-free networks com superfícies inteligentes
- **Potencial Projeto**: Estado da arte - tema novo e muito relevante
- **Desafio**: Overhead de CSI para RIS + cell-free

#### Joint Resource Allocation to Minimize Execution Time of Federated Learning in Cell-Free Massive MIMO
- **Título**: Joint Resource Allocation to Minimize Execution Time of Federated Learning in Cell-Free Massive MIMO
- **Fonte**: IEEE Xplore (2024)
- **URL**: https://ieeexplore.ieee.org/document/9796621/
- **Escopo**: Alocação de recursos para FL em cell-free
- **Método IA**: ML para decisões de comunicação + computation allocation
- **Aplicações**: Federated Learning over the air (OTA)
- **Potencial Projeto**: Integra FL + cell-free - tema muito contemporâneo
- **Desafio**: Heterogeneidade de devices + comunicação wireless
- **Código**: Simulações em PyTorch com wireless components

---

## 6. HANDOVER PREDICTION

### 6.1 Deep Learning para Mobility Prediction

#### AI-Driven Handover Management and Load Balancing Optimization in Ultra-Dense 5G/6G Cellular Networks
- **Título**: AI-Driven Handover Management and Load Balancing Optimization in Ultra-Dense 5G/6G Cellular Networks
- **Fonte**: MDPI Future Generation Computer Systems (2024)
- **URL**: https://www.mdpi.com/2227-7080/13/7/276
- **Escopo**: Handover + load balancing em redes ultra-densas
- **Método IA**: DRL, federated learning, edge intelligence
- **Aplicações**: Ultra-dense networks com pequenas células
- **Potencial Projeto**: Múltiplas técnicas IA integradas
- **Performance**: Reduz handovers desnecessários, melhora QoS
- **Dataset**: Simulações de cenários urbanos densos
- **Implementação**: Possível em NS-3 com ML4Comm

#### Sequence-Based Deep Learning for Handover Optimization
- **Título**: Sequence-Based Deep Learning for Handover Optimization
- **Fonte**: arXiv (2024)
- **URL**: https://www.arxiv.org/pdf/2510.02958
- **Escopo**: Aprende padrões sequenciais de mobilidade
- **Método IA**: RNN, LSTM, Transformer para sequências de células visitadas
- **Inovação**: Captura padrões de comportamento de usuários
- **Potencial Projeto**: Prediction de handover antecipado
- **Dataset**: Logs de mobilidade real de operadora
- **Acurácia**: ~92% em predição de próxima célula

#### A Survey on AI-Enabled Mobility and Handover Management in Future Wireless Networks
- **Título**: A Survey on AI-Enabled Mobility and Handover Management in Future Wireless Networks: Key Technologies, Use Cases, and Challenges
- **Fonte**: Journal of King Saud University (2025)
- **URL**: https://link.springer.com/article/10.1007/s44443-025-00048-9
- **Escopo**: Survey exaustivo sobre IA em handover/mobilidade
- **Método IA**: ML, DRL, federated learning, edge computing
- **Desafios**: Privacidade, latência, heterogeneidade
- **Potencial Projeto**: Referência completa para escolher técnica
- **Casos de Uso**: Automóvel, pedestrian, indoor mobility
- **Publicação**: 2025 - estado da arte atual

#### Deep-Mobility: A Deep Learning Approach for an Efficient and Reliable 5G Handover
- **Título**: Deep-Mobility: A Deep Learning Approach for an Efficient and Reliable 5G Handover
- **Fonte**: IEEE (2021/2024 revisited)
- **URL**: https://arxiv.org/abs/2101.06558
- **Escopo**: Framework Deep-Mobility para handover confiável
- **Método IA**: LSTM + Context information (location, speed, direction)
- **Performance**: Reduz latência de handover vs algoritmos clássicos
- **Aplicações**: Handover em movimento (vehicular)
- **Potencial Projeto**: Implementação com dados de mobilidade real
- **Dataset**: Mobilidade urbana (buses, cars)
- **Código**: Possível reprodução

#### A Comprehensive Survey on Machine Learning Methods for Handover Optimization in 5G Networks
- **Título**: A Comprehensive Survey on Machine Learning Methods for Handover Optimization in 5G Networks
- **Fonte**: MDPI Electronics (2024)
- **URL**: https://www.mdpi.com/2079-9262/13/16/3223
- **Escopo**: Survey ML para handover 5G
- **Método IA**: Supervised ML, DRL, federated learning
- **Aplicações**: Various 5G scenarios - eMBB, URLLC, mMTC
- **Potencial Projeto**: Escolha de ML method baseada em requisitos
- **Benchmarks**: Comparação de algoritmos
- **Código Aberto**: Referências a implementações públicas

#### An Overview of Reinforcement Learning Algorithms for Handover Management in 5G Ultra-Dense Small Cell Networks
- **Título**: An Overview of Reinforcement Learning Algorithms for Handover Management in 5G Ultra-Dense Small Cell Networks
- **Fonte**: MDPI Applied Sciences (2024)
- **URL**: https://www.mdpi.com/2076-3417/12/1/426
- **Escopo**: RL para handover em small cells ultra-densas
- **Método IA**: Q-learning, DQN, actor-critic methods
- **Aplicações**: Dense deployments com HetNets
- **Potencial Projeto**: RL comparativo - qual algoritmo melhor para HetNets?
- **Desafio**: Escalabilidade com muitas cells
- **Dataset**: Simulações 3GPP

#### Predictive Handover Strategy in 6G and Beyond: A Deep and Transfer Learning Approach
- **Título**: Predictive Handover Strategy in 6G and Beyond: A Deep and Transfer Learning Approach
- **Fonte**: arXiv (2024)
- **URL**: https://arxiv.org/abs/2404.08113
- **Escopo**: Transfer learning para handover 6G
- **Método IA**: Pre-trained DL models + fine-tuning para novo cenário
- **Inovação**: Reutiliza conhecimento entre operadoras/cenários
- **Potencial Projeto**: Muito relevante - reduz overhead de treinamento
- **Dataset**: Mobilidade de múltiplos cenários para transfer
- **Publicação**: 2024 - papers 6G encontrados

---

## 7. WIFI SENSING COM DEEP LEARNING

### 7.1 Human Activity Recognition (HAR)

#### WiFi-Based Human Identification with Machine Learning: A Comprehensive Survey
- **Título**: WiFi-Based Human Identification with Machine Learning: A Comprehensive Survey
- **Fonte**: PMC/MDPI Sensors (2024)
- **URL**: https://pmc.ncbi.nlm.nih.gov/articles/PMC11479185/
- **Escopo**: Survey completo sobre WiFi sensing + ML
- **Método IA**: DNN, CNN, RNN, LSTM, hybrid architectures
- **Aplicações**: Human identification, activity recognition, vital signs
- **Potencial Projeto**: Base excelente para escolher aplicação HAR
- **Dataset**: Referências a datasets públicos (WiFi CSI)
- **Privacy**: Vantagem sobre câmeras - mantém privacidade
- **Acurácia**: Melhora em 2024 com redes profundas

#### WiFi-Based Human Activity Recognition Through Wall Using Deep Learning
- **Título**: WiFi-Based Human Activity Recognition Through Wall Using Deep Learning
- **Fonte**: Engineering Applications of Artificial Intelligence (2023/2024)
- **URL**: https://www.sciencedirect.com/science/article/abs/pii/S0952197623013556
- **Escopo**: HAR através de parede com WiFi
- **Método IA**: Deep learning com CSI (Channel State Information)
- **Inovação**: Funcionamento em NLOS conditions
- **Potencial Projeto**: Desafiador - NLOS torna problema mais realista
- **Aplicações**: Smart homes, elderly care, security
- **Dataset**: Coleta própria necessária ou dataset fechado
- **Hardware**: Requer WiFi adaptador com acesso ao CSI

#### Enhanced Human Activity Recognition Using Wi-Fi Sensing: Leveraging Phase and Amplitude with Attention Mechanisms
- **Título**: Enhanced Human Activity Recognition Using Wi-Fi Sensing: Leveraging Phase and Amplitude with Attention Mechanisms
- **Fonte**: MDPI Sensors (2025)
- **URL**: https://www.mdpi.com/1424-8220/25/4/1038
- **Escopo**: HAR com features melhoradas (phase + amplitude)
- **Método IA**: Attention mechanisms (self-attention, channel attention)
- **Inovação**: PA-CSI (Phase-Amplitude CSI) dual-feature
- **Performance**: 99.9%, 98.0%, 99.9% acurácia em 3 datasets
- **Potencial Projeto**: SOTA em HAR - usar como baseline
- **Dataset**: Públicos EHUNAM, CSI-HAR, UT-HAR
- **Código**: Provável disponibilidade em repositório paper

#### EHUNAM - WiFi CSI Dataset for Human and Machine Sensing
- **Título**: EHUNAM, a WiFi CSI-Based Dataset for Human and Machine Sensing
- **Fonte**: Nature Scientific Data (2025)
- **URL**: https://www.nature.com/articles/s41597-025-06238-4
- **Escopo**: Dataset público de CSI para HAR e machine sensing
- **Dados**: 23 dias, 21 pessoas, 9 máquinas, 8 ambientes
- **Equipamento**: Múltiplas configurações de hardware (diversidade)
- **Potencial Projeto**: Excelente resource para baseline + comparação
- **Aplicações**: Activity recognition, people counting
- **Acesso**: Público no Nature Data repositório
- **Variabilidade**: Múltiplos equipamentos = robustez estudável

#### Human Activity Recognition Using CNN with Attention Mechanism
- **Título**: Human Activity Recognition Using a CNN with an Attention Mechanism
- **Fonte**: (2026)
- **URL**: https://wujns.edpsciences.org/articles/wujns/pdf/2026/01/wujns-1007-1202-2026-01-0010-15.pdf
- **Escopo**: CNN + attention para WiFi HAR
- **Método IA**: Convolutional Neural Network com self-attention
- **Inovação**: Attention aprende quais features CSI são importantes
- **Potencial Projeto**: Combine CNN + attention - tema educacional
- **Dataset**: EHUNAM, WiFi-HAR
- **Complexidade**: Média - bom para mestrado

#### Wi-Fi Sensing Techniques for Human Activity Recognition: Brief Survey
- **Título**: Wi-Fi Sensing Techniques for Human Activity Recognition: Brief Survey, Potential Challenges, and Research Directions
- **Fonte**: ACM Computing Surveys (2024)
- **URL**: https://dl.acm.org/doi/10.1145/3705893
- **Escopo**: Survey de técnicas WiFi sensing para HAR
- **Método IA**: DNN, CNN, RNN, transformers
- **Desafios**: Variabilidade hardware, ambiente, multipath
- **Potencial Projeto**: Direcionamento de pesquisa - identifica gaps
- **Futuro**: Tendências pós-2024 discutidas
- **Benchmark**: Comparação de métodos publicados

#### WiFi-Based Human Sensing With Deep Learning: Recent Advances, Challenges, and Opportunities
- **Título**: WiFi-Based Human Sensing With Deep Learning: Recent Advances, Challenges, and Opportunities
- **Fonte**: IEEE (2024)
- **URL**: https://ieeexplore.ieee.org/document/10552143/
- **Escopo**: Avanços recentes em DL para WiFi sensing
- **Método IA**: State-of-the-art deep learning arquiteturas
- **Aplicações**: HAR, vital signs, emotion recognition
- **Desafios**: Generalization, privacy, real-time processing
- **Potencial Projeto**: Identifica próximas fronteiras para pesquisa
- **Publicação**: IEEE - peer-reviewed

#### Wi-SensiNet: Through-Wall Human Activity Recognition Based on WiFi Sensing
- **Título**: Wi-SensiNet: Through-Wall Human Activity Recognition Based on WiFi Sensing
- **Fonte**: (2024)
- **URL**: https://www.researchgate.net/publication/386169281
- **Escopo**: Rede específica para through-wall WiFi HAR
- **Método IA**: Arquitetura especializada para NLOS
- **Inovação**: Otimizada para parede (material specific)
- **Potencial Projeto**: Extensão para materiais variados
- **Dataset**: Coleta necessária
- **Hardware**: WiFi router padrão suficiente

---

### 7.2 Pose Estimation com WiFi

#### Person-in-WiFi 3D: End-to-End Multi-Person 3D Pose Estimation with Wi-Fi
- **Título**: Person-in-WiFi 3D: End-to-End Multi-Person 3D Pose Estimation with Wi-Fi (CVPR 2024)
- **Fonte**: IEEE/CVF Conference on Computer Vision and Pattern Recognition (2024)
- **URL**: https://openaccess.thecvf.com/content/CVPR2024/papers/Yan_Person-in-WiFi_3D_End-to-End_Multi-Person_3D_Pose_Estimation_with_Wi-Fi_CVPR2024_paper.pdf
- **Escopo**: Primeira sistema de estimação 3D multi-pessoa com WiFi
- **Método IA**: Transformer + DETR (Detection Transformer)
- **Novidade**: Multi-person, end-to-end, WiFi-based
- **Performance**: 91.7mm erro (1p), 108.1mm (2p), 125.3mm (3p)
- **Potencial Projeto**: CVPR 2024 - top venue, muito inovador
- **Vantagens**: Privacidade, occlusion resilience, sem câmera
- **Dataset**: Dados sintéticos + alguns reais
- **Código**: Provável disponibilidade em GitHub
- **Hardware**: 3 receptores WiFi em triângulo
- **Aplicações**: Smart homes, VR, elderly care, sports
- **Desafio**: 3D vs 2D estimation - geometria complexa

#### Dense Human Pose Estimation From WiFi
- **Título**: Dense Human Pose Estimation From WiFi
- **Fonte**: Carnegie Mellon University Robotics Institute (2023/2024)
- **URL**: https://www.ri.cmu.edu/publications/dense-human-pose-estimation-from-wifi/
- **Escopo**: Pose densa (todos pixels/pontos) vs sparse
- **Método IA**: Deep learning com CSI refinado
- **Inovação**: Resolução de pose - múltiplos pontos do corpo
- **Potencial Projeto**: Precedente de Person-in-WiFi 3D
- **Dataset**: Coleta em laboratório CMU
- **Código**: DensePose From WiFi em GitHub
- **Aplicações**: Motion capture sem câmera

#### From Sparse to Dense: Learning to Construct 3D Human Meshes from WiFi
- **Título**: From Sparse to Dense: Learning to Construct 3D Human Meshes from WiFi
- **Fonte**: OpenReview/NeurIPS (2024)
- **URL**: https://openreview.net/forum?id=q3WzT2mrhB
- **Escopo**: Construção de malha 3D do corpo humano
- **Método IA**: Transforma pontos esparsos em malha 3D
- **Inovação**: Geometria 3D consistente do corpo
- **Potencial Projeto**: Estado da arte - aprender geometria 3D
- **Dataset**: Múltiplas poses de mesma pessoa
- **Código**: Possível em GitHub (NeurIPS submission)

---

## 8. TRAFFIC PREDICTION

*Seção completa descrita acima na 4.2 (Network Slicing)*

### 8.1 Core Network Traffic Prediction

#### Core Network Traffic Prediction Based on Vertical Federated Learning and Split Learning
- **Título**: Core Network Traffic Prediction Based on Vertical Federated Learning and Split Learning
- **Fonte**: Scientific Reports (2024)
- **URL**: https://www.nature.com/articles/s41598-024-53193-y
- **Escopo**: Predição de tráfego core com federated learning
- **Método IA**: Vertical FL + Split Learning (privacy-preserving)
- **Aplicações**: Multi-operator collaboration sem compartilhar dados
- **Potencial Projeto**: Tema contemporâneo - privacidade + predição
- **Dataset**: Tráfego core agregado
- **Desafio**: Comunicação reduzida entre participantes
- **Implementação**: FATE framework ou TensorFlow Federated

#### Enhancing Urban Traffic Congestion Prediction Through EfficientNet and Optimized Ensemble Learning
- **Título**: Enhancing Urban Traffic Congestion Prediction Through EfficientNet and Optimized Ensemble Learning Models
- **Fonte**: Scientific Reports (2025)
- **URL**: https://www.nature.com/articles/s41598-025-24012-9
- **Escopo**: Predição de congestionamento urbano
- **Método IA**: EfficientNet + Ensemble (XGBoost, LightGBM, CatBoost)
- **Aplicações**: Otimização de rotas, controle de tráfego urbano
- **Potencial Projeto**: Técnicas de ensemble learning
- **Dataset**: Dados de tráfego urbano público (OpenStreetMap, Waze)
- **Código**: GitHub com implementação completa
- **Imagem**: Converte tráfego em representação visual

---

## 9. BEAM MANAGEMENT/SELECTION

### 9.1 Neural Network para Beam Alignment

#### Beam Alignment for mmWave and THz: Systematic Review
- **Título**: Beam Alignment for mmWave and THz: Systematic Review
- **Fonte**: Telecommunication Systems (2025)
- **URL**: https://link.springer.com/article/10.1007/s11235-025-01318-7
- **Escopo**: Survey sistemático de beam alignment mmWave/THz
- **Método IA**: ML/AI-based frameworks (vs. sweeping, compressive sensing)
- **Taxonomia**: 5 categorias de abordagens
- **Potencial Projeto**: Escolha de técnica baseada em requisitos
- **Desafios**: Latência, overhead de treinamento, generalização
- **Publicação**: 2025 - mais recente survey encontrado

#### Deep Reinforcement Learning-Based mmWave Beam Selection
- **Título**: Deep Reinforcement Learning-Based mmWave Beam Selection
- **Fonte**: Auburn University (2024)
- **URL**: https://www.eng.auburn.edu/~szm0001/papers/tmlcn24.pdf
- **Escopo**: DRL para seleção de beam em mmWave
- **Método IA**: DRL com conjunto de candidate beams
- **Aplicações**: Vehicular mmWave communications
- **Potencial Projeto**: RL para seleção discreta de beam
- **Dataset**: Simulações mmWave (SALEH-VALENZUELA)
- **Complexidade**: Menor que beam sweeping exhaustivo
- **Hardware**: RSU-based decision

#### Graph Neural Network for Location- and Orientation-Assisted mmWave Beam Alignment
- **Título**: Graph Neural Network for Location- and Orientation-Assisted mmWave Beam Alignment
- **Fonte**: arXiv (2025)
- **URL**: https://arxiv.org/html/2503.06943
- **Escopo**: GNN com context (location, orientation) para beam alignment
- **Método IA**: Graph neural network com node features (pose)
- **Inovação**: Explora estrutura de grafo entre beam candidates
- **Potencial Projeto**: Combina geometry com GNN
- **Dataset**: Simulações 3GPP
- **Performance**: 20% dataset suficiente vs DNN
- **Código**: Possível em PyTorch Geometric

#### Hierarchical Beam Alignment for Millimeter-Wave Communication Systems: A Deep Learning Approach
- **Título**: Hierarchical Beam Alignment for Millimeter-Wave Communication Systems: A Deep Learning Approach
- **Fonte**: IEEE Transactions on Wireless Communications (2023/2024)
- **URL**: https://dl.acm.org/doi/abs/10.1109/TWC.2023.3309327
- **Escopo**: Beam alignment hierárquico (coarse-fine)
- **Método IA**: DL com decomposição hierárquica
- **Vantagens**: Reduz complexidade vs single-stage
- **Potencial Projeto**: Aprende organização hierárquica
- **Dataset**: Múltiplas codebooks mmWave
- **Hardware**: Implementação em USRP/testbed possível

#### Machine Learning-Aided Method for Optimizing Beam Selection and Update Period in 5G Networks
- **Título**: Machine Learning-Aided Method for Optimizing Beam Pair Selection and its Update Time in 5G Networks and Beyond
- **Fonte**: Scientific Reports (2024)
- **URL**: https://www.nature.com/articles/s41598-024-70651-9
- **Escopo**: ML otimiza tanto seleção quanto período de atualização
- **Método IA**: ML com 3 módulos (spatial characterization, training, optimization)
- **Inovação**: Temporal dimension - quando re-fazer alignment
- **Potencial Projeto**: Problema prático - quando fazer update?
- **Dataset**: Beam pair service areas (real deployment data)
- **Performance**: Reduz overhead de re-alignment
- **Publicação**: Scientific Reports (Nature)

#### Machine Learning Techniques for Blind Beam Alignment in mmWave Massive MIMO
- **Título**: Machine Learning Techniques for Blind Beam Alignment in mmWave Massive MIMO
- **Fonte**: MDPI Entropy (2024)
- **URL**: https://www.mdpi.com/1099-4298/26/8/626
- **Escopo**: Blind alignment (sem pilots) com ML
- **Método IA**: DNN, CNN com compressed sensing
- **Desafio**: Descobrir beam sem estrutura pré-conhecida
- **Potencial Projeto**: Problema mal-condicionado - como ML ajuda?
- **Dataset**: Canais sintéticos mmWave
- **Código**: Possível implementação em TensorFlow/PyTorch

#### DL-Based Beam Management for mmWave Vehicular Communications
- **Título**: DL-Based Beam Management for mmWave Vehicular Communications
- **Fonte**: arXiv (2024)
- **URL**: https://arxiv.org/pdf/2511.02260
- **Escopo**: Gerenciamento de beam em cenário veicular
- **Método IA**: Deep learning com predição de movimento
- **Desafio**: Mobilidade rápida - beam precisa acompanhar
- **Potencial Projeto**: Movimento + beam tracking - desafiador
- **Dataset**: Cenários veiculares simulados (3GPP)
- **Latência**: Crítica em velocidade alta
- **Implementação**: Simulação com V2X model

#### Deep Learning-Based Low-Overhead Beam Alignment for mmWave Massive MIMO Systems
- **Título**: Deep Learning-Based Low-Overhead Beam Alignment for mmWave Massive MIMO Systems
- **Fonte**: arXiv (2025)
- **URL**: https://arxiv.org/html/2602.21664
- **Escopo**: Minimiza overhead enquanto mantém acurácia
- **Método IA**: Eficiente CNN com redução de pilots
- **Inovação**: Low-overhead - poucos pilots para treinar
- **Potencial Projeto**: Trade-off overhead vs performance
- **Dataset**: Massive MIMO codebooks
- **Complexity**: Reduzida para edge devices

---

## 10. REINFORCEMENT LEARNING PARA REDES

### 10.1 Surveys e Aplicações Gerais

#### Reinforcement Learning for RAN Optimization (Ericsson Blog)
- **Título**: Reinforcement Learning for RAN Optimization
- **Fonte**: Ericsson (2024)
- **URL**: https://www.ericsson.com/en/blog/2024/5/reinforcement-learning-for-ran-optimization
- **Escopo**: Introdução RL para otimização de RAN
- **Método IA**: Q-learning, DQN, policy gradient
- **Aplicações**: Load balancing, handover optimization, interference management
- **Potencial Projeto**: Visão industrial de RL em RAN
- **Casos de Uso**: Reais implementados por Ericsson
- **Desafio**: Escalabilidade para grandes redes

#### Deep Reinforcement Learning for Network Resource Optimization in MIMO-NOMA Networks
- **Título**: Deep Reinforcement Learning for Network Resource Optimization in MIMO-NOMA Networks to Maximize Utilization with Minimal Overhead
- **Fonte**: Scientific Reports (2026)
- **URL**: https://www.nature.com/articles/s41598-026-42953-7
- **Escopo**: DRL para MIMO-NOMA resource optimization
- **Método IA**: Actor-critic + graph representation
- **Objetivo**: Maximizar utilização com overhead mínimo
- **Performance**: Colisão reduzida 53.9%, sum rate +18.76%, spectral eff. +25.55%
- **Potencial Projeto**: Múltiplas métricas - otimização multi-objetivo
- **Dataset**: Tráfego MIMO-NOMA simulado
- **Código**: Possivelmente em GitHub

#### A Review of Multi-Agent Deep Reinforcement Learning
- **Título**: A Review of Multi-Agent Deep Reinforcement Learning for Communications and Sensing
- **Fonte**: PeerJ (2024)
- **URL**: https://peerj.com/articles/cs-3728.pdf
- **Escopo**: Review de MADRL para redes e sensing
- **Método IA**: Multi-agent coordination, cooperation, competition
- **Aplicações**: Distributed optimization, spectrum sharing, caching
- **Potencial Projeto**: MADRL para problemas distribuídos
- **Desafio**: Coordination sem comunicação central
- **Casos de Uso**: Múltiplos UEs competindo por recursos

#### Reinforcement Learning Optimization for Large-Scale Wireless Networks
- **Título**: Reinforcement Learning Optimization for Large-Scale Wireless Networks
- **Fonte**: arXiv (2025)
- **URL**: https://arxiv.org/pdf/2506.06122
- **Escopo**: RL escalável para redes grandes
- **Método IA**: Técnicas de aproximação, decomposição
- **Desafio**: Espaço de estado exponencial em redes grandes
- **Potencial Projeto**: Identificar estrutura explorada para escalar RL
- **Dataset**: Simulações de rede variável size
- **Arquitetura**: Possível implementação em NS-3

---

### 10.2 Specific RL Applications (detailed in sections above)

Reinforcement learning foi extensivamente coberto em:
- Network Slicing (Seção 4.1)
- Handover Management (Seção 6)
- RAN Optimization (Seção 3)
- Beam Selection (Seção 9.1)

---

## 11. TÓPICOS COMPLEMENTARES

### 11.1 Graph Neural Networks para Redes

#### A WMMSE Unrolled Graph Neural Network Approach
- **Título**: A WMMSE Unrolled Graph Neural Network Approach for Wireless Power Control
- **Fonte**: University of Waterloo (2024)
- **URL**: https://uwaterloo.ca/scholar/sites/ca.scholar/files/sshen/files/yang2024knowledge.pdf
- **Escopo**: GNN derivada de algoritmo WMMSE
- **Método IA**: Unrolling WMMSE em GNN (model-driven)
- **Aplicações**: Power control distribuído
- **Potencial Projeto**: Exemplo de model-driven GNN
- **Dataset**: Topologias variadas
- **Interpretabilidade**: Relaciona GNN com otimização

#### Wireless Resource Allocation Using Graph Neural Network
- **Título**: Wireless Resource Allocation Using Graph Neural Network
- **Fonte**: MATLAB & Simulink Documentation (2024)
- **URL**: https://www.mathworks.com/help/signal/ug/wireless-resource-allocation-using-graph-neural-network.html
- **Escopo**: Tutorial prático de GNN para alocação
- **Método IA**: GNN com arquitetura específica para wireless
- **Implementação**: MATLAB - acesso educacional disponível
- **Potencial Projeto**: Aprender GNN de forma prática
- **Dataset**: Exemplos fornecidos no tutorial
- **Código**: Executável e modificável

#### A Survey of Graph-Based Resource Management in Wireless Networks
- **Título**: A Survey of Graph-Based Resource Management in Wireless Networks
- **Fonte**: University of Waterloo (2025)
- **URL**: https://www.uwaterloo.ca/scholar/sites/ca.scholar/files/sshen/files/dai2025asurvey2.pdf
- **Escopo**: Survey exaustivo de graph-based methods
- **Método IA**: GNN, graph convolution, graph signal processing
- **Aplicações**: Power control, spectrum management, beamforming, task scheduling
- **Potencial Projeto**: Referência completa para escolher graph representation
- **Benchmark**: Comparação de métodos
- **Publicação**: IEEE Transactions on Cognitive Communications (2024)

#### Graph Neural Networks for Wireless Networks: Graph Representation, Architecture and Evaluation
- **Título**: Graph Neural Networks for Wireless Networks: Graph Representation, Architecture and Evaluation
- **Fonte**: IEEE Wireless Communications (2024)
- **URL**: https://ieeexplore.ieee.org/document/10707077/
- **Escopo**: Fundação de GNN para representar redes
- **Método IA**: Node/edge design, graph pooling, aggregation
- **Didático**: Explica como mapear rede para grafo
- **Potencial Projeto**: Aprender design de grafo para sua rede
- **Arquitetura**: GCN, GraphSAGE, GAT comparadas
- **Implementação**: PyTorch Geometric framework

#### Graph Neural Networks for Wireless Communications: From Theory to Practice
- **Título**: Graph Neural Networks for Wireless Communications: From Theory to Practice
- **Fonte**: arXiv (2022/2024 revisited)
- **URL**: https://arxiv.org/pdf/2203.10800
- **Escopo**: Fundação teórica com implementação prática
- **Método IA**: GNN architecture design, training strategies
- **Potencial Projeto**: Bridging gap entre teoria e implementação
- **Dataset**: Público para redes wireless
- **Código**: Repositório GitHub (GNN-Communication-Networks)

#### GitHub: GNN-Communication-Networks
- **Repositório**: Graph-based Deep Learning for Communication Networks
- **URL**: https://github.com/jwwthu/GNN-Communication-Networks
- **Escopo**: Coleção de papers + código GNN para redes
- **Conteúdo**: Múltiplas aplicações (power control, routing, etc)
- **Código**: Implementação em PyTorch
- **Potencial Projeto**: Usar como base/referência para implementar GNN
- **Community**: Active maintenance, contribuições bem-vindas
- **Dataset**: Links a datasets públicos inclusos

---

### 11.2 Reconfigurable Intelligent Surfaces (RIS)

#### A Comprehensive Survey on Reconfigurable Intelligent Surfaces (RIS) and STAR-RIS
- **Título**: A Comprehensive Survey on Reconfigurable Intelligent Surfaces (RIS) and STAR-RIS for Next-Generation Wireless Networks
- **Fonte**: Discover Applied Sciences (2025)
- **URL**: https://link.springer.com/article/10.1007/s42452-025-07684-w
- **Escopo**: Survey RIS/STAR-RIS com ênfase em IA
- **Método IA**: DL, RL, transformer-based approaches
- **Aplicações**: Channel estimation, beamforming design, RIS optimization
- **Potencial Projeto**: RIS + IA para 6G
- **Hardware**: Discussão de implementação prática
- **Publicação**: 2025 - estado da arte

#### Deep Learning-Assisted Reconfigurable Intelligent Surface for 6G Mobile Networks
- **Título**: Deep Learning-Assisted Reconfigurable Intelligent Surface for Enhancing 6G Mobile Networks
- **Fonte**: Transactions on Emerging Telecommunications Technologies (2024)
- **URL**: https://onlinelibrary.wiley.com/doi/abs/10.1002/ett.4895
- **Escopo**: DL para RIS em 6G
- **Método IA**: CNN, transformer para otimização de phase shifts
- **Inovação**: RIS-aided 6G networks com IA
- **Potencial Projeto**: Tema emergente muito relevante
- **Dataset**: Simulações 6G RIS
- **Implementação**: Possível em Matlab/Simulink

#### Deep Learning-Based Joint Beamforming Design for Multi-Hop RIS-Aided Communication Systems
- **Título**: Deep Learning-Based Joint Beamforming Design for Multi-Hop Reconfigurable Intelligent Surface (RIS)-Aided Communication Systems
- **Fonte**: MDPI Electronics (2024)
- **URL**: https://www.mdpi.com/2079-9262/13/17/3570
- **Escopo**: Beamforming conjunto transmitter + RIS
- **Método IA**: DNN para otimização joint
- **Inovação**: Multi-hop RIS - cascata de superfícies
- **Potencial Projeto**: Problema complexo - escalável
- **Performance**: 97% melhoria em data rate vs baseline
- **Dataset**: Canais simulados multi-hop

#### A Deep Reinforcement Learning Approach for Autonomous Reconfigurable Intelligent Surfaces
- **Título**: A Deep Reinforcement Learning Approach for Autonomous Reconfigurable Intelligent Surfaces
- **Fonte**: IEEE (2024)
- **URL**: https://ieeexplore.ieee.org/document/10615955/
- **Escopo**: DRL para RIS autônoma
- **Método IA**: DQN para decisões de phase shift
- **Aplicações**: Adaptação automática sem feedback
- **Potencial Projeto**: RL para configuração RIS
- **Dataset**: Canais time-varying
- **Desafio**: Aprendizado em ambiente dinâmico

#### Deep Learning Optimization of STAR-RIS for Enhanced Data Rate and Energy Efficiency
- **Título**: Deep Learning Optimization of STAR-RIS for Enhanced Data Rate and Energy Efficiency in 6G Wireless Networks
- **Fonte**: Scientific Reports (2025)
- **URL**: https://www.nature.com/articles/s41598-025-09774-6
- **Escopo**: STAR-RIS (Simultaneous Transmitting and Reflecting) otimizado
- **Método IA**: DL para phase shift + amplitude optimization
- **Inovação**: STAR-RIS permite reflexão + transmissão
- **Potencial Projeto**: Tecnologia nova (2024+) - papers ainda poucos
- **Performance**: Melhoria em data rate + efficiency
- **Publicação**: 2025 - última tecnologia

---

### 11.3 Federated Learning em Redes Móveis

#### Federated Learning: A Cutting-Edge Survey of Latest Advancements
- **Título**: Federated Learning: A Cutting-Edge Survey of the Latest Advancements and Applications
- **Fonte**: Computer Communications (2024)
- **URL**: https://www.sciencedirect.com/science/article/abs/pii/S0140366424003116
- **Escopo**: Survey FL com foco em comunicações
- **Método IA**: Federated learning, privacy-preserving training
- **Aplicações**: Mobile networks, edge computing, 6G
- **Potencial Projeto**: FL para redes distribuídas
- **Desafios**: Heterogeneidade de devices, comunicação limitada
- **Publicação**: 2024 - recente

#### Federated Learning-Empowered Mobile Network Management for 5G and Beyond Networks
- **Título**: Federated Learning-Empowered Mobile Network Management for 5G and Beyond Networks: From Access to Core
- **Fonte**: IEEE Xplore (2024)
- **URL**: https://ieeexplore.ieee.org/document/10400810/
- **Escopo**: FL para gerenciamento end-to-end
- **Método IA**: FL com otimização de comunicação
- **Aplicações**: Acesso RAN + core network slicing
- **Potencial Projeto**: FL no contexto 5G/6G
- **Dataset**: Tráfego real mobile networks
- **Implementação**: TensorFlow Federated framework

#### Secure Federated Learning in 5G Networks
- **Título**: Secure Federated Learning in 5G Networks
- **Fonte**: Ericsson Research Papers (2024)
- **URL**: https://www.ericsson.com/en/reports-and-papers/research-papers/secure-federated-learning-5g
- **Escopo**: Segurança em FL para 5G
- **Método IA**: Byzantine-robust FL, secure aggregation
- **Aplicações**: Privacidade + segurança críticas
- **Potencial Projeto**: Segurança em FL - aspecto importante
- **Publicação**: Ericsson Research - industrial perspective

#### A Platform of Federated Learning Management for Enhanced Mobile Collaboration
- **Título**: A Platform of Federated Learning Management for Enhanced Mobile Collaboration
- **Fonte**: MDPI Electronics (2024)
- **URL**: https://www.mdpi.com/2079-9262/13/20/4104
- **Escopo**: FedOps Mobile - plataforma FL para dispositivos
- **Método IA**: FL com TensorFlow Lite + CoreML
- **Aplicações**: On-device training em smartphones
- **Potencial Projeto**: Implementação prática em mobile devices
- **Dataset**: Dados heterogêneos de múltiplos devices
- **Código**: Possível implementação em Android/iOS

#### Federated Learning for Dynamic Resource Allocation in 6G Network Slicing
- **Título**: Federated Learning for Dynamic Resource Allocation in 6G Network Slicing
- **Fonte**: Wireless Personal Communications (2026)
- **URL**: https://link.springer.com/article/10.1007/s11277-026-11943-3
- **Escopo**: FL para slicing adaptativo em 6G
- **Método IA**: Collaborative FL com slicing management
- **Inovação**: Distribuído + dinâmico para 6G
- **Potencial Projeto**: Muito contemporâneo - 6G + FL + slicing
- **Dataset**: Padrões de tráfego 6G simulados
- **Desafio**: Muito relevante para pesquisa futura

---

### 11.4 Software-Defined Networks e Network Function Virtualization

#### Enhancing Network Slicing Security: Machine Learning, SDN, and NFV-Driven Strategies
- **Título**: Enhancing Network Slicing Security: Machine Learning, Software-Defined Networking, and Network Functions Virtualization-Driven Strategies
- **Fonte**: MDPI Future Internet (2024)
- **URL**: https://www.mdpi.com/1999-5903/16/7/226
- **Escopo**: Integração ML + SDN + NFV para segurança
- **Método IA**: Anomaly detection, intrusion detection com DL
- **Aplicações**: Slicing security em SDN/NFV
- **Potencial Projeto**: Multi-layer integration
- **Dataset**: Network traffic logs para anomaly detection
- **Frameworks**: ONOS, OpenDaylight SDN controllers

#### Orchestrating 5G Network Slicing by SDN and NFV
- **Título**: Orchestrating 5G Network Slicing by Software-Defined Networking and Network Function Virtualization
- **Fonte**: CMU Software Engineering Institute (2024)
- **URL**: https://www.sei.cmu.edu/library/flocon2024-orchestrating-5g-network-slicing-by-software-defined-networking-and-network-virtualization/
- **Escopo**: Orquestração prática de slicing com SDN/NFV
- **Método IA**: Possibilidade de adicionar ML a orquestrador
- **Implementação**: Open Source MANO, cloud-based
- **Potencial Projeto**: Adicionar módulo ML a orquestrador existente
- **Dataset**: 5G topology dados
- **Tooling**: OpenStack, Kubernetes, Docker

#### An Overview of Machine Learning-Enabled Network Softwarization
- **Título**: An Overview of Machine Learning-Enabled Network Softwarization for the Internet of Things
- **Fonte**: arXiv (2024)
- **URL**: https://arxiv.org/html/2402.05255
- **Escopo**: ML para redes softwarizadas (SDN/NFV/MEC)
- **Método IA**: DL para otimização de rede
- **Aplicações**: IoT scenarios com máquinas heterogêneas
- **Potencial Projeto**: ML para IoT networks
- **Dataset**: IoT traffic patterns
- **Escalabilidade**: Desafio em bilhões de IoT devices

#### Cross-Layer Security for 5G/6G Network Slices: SDN, NFV, and AI-Based Hybrid Framework
- **Título**: Cross-Layer Security for 5G/6G Network Slices: An SDN, NFV, and AI-Based Hybrid Framework
- **Fonte**: MDPI Sensors (2025)
- **URL**: https://www.mdpi.com/1424-8220/25/11/3335
- **Escopo**: Segurança cross-layer com integração IA
- **Método IA**: ML para detecção de threats em múltiplas camadas
- **Aplicações**: 5G/6G slices com requisitos de segurança
- **Potencial Projeto**: Muito relevante - segurança crítica
- **Dataset**: Simulações de ataques SDN/NFV
- **Frameworks**: NVIDIA Morpheus para ML security

---

### 11.5 Terahertz e 6G

#### AI and Deep Learning for Terahertz Ultra-Massive MIMO (repetido, mais detalhes)
- **Roadmap 1**: Model-Driven Deep Learning + domain knowledge
- **Roadmap 2**: Data-Driven Deep Learning + large datasets
- **Roadmap 3**: Hybrid + Foundation Models
- **Potencial Projeto**: Escolha roadmap para seu foco THz
- **Desafios**: Modelagem complexa, datasets limitados
- **Futuro**: Foundation models para THz baseados em síntese

#### Machine Learning-Based Novel-Shaped THz MIMO Antenna for 6G
- **Título**: Machine Learning-Based Novel-Shaped THz MIMO Antenna with Slotted Ground Plane for Future 6G Applications
- **Fonte**: Scientific Reports (2024)
- **URL**: https://www.nature.com/articles/s41598-024-79332-z
- **Escopo**: ML para otimização de antenna THz
- **Método IA**: Regressão ML para predição de performance
- **Aplicações**: Antenna design automation para 6G
- **Potencial Projeto**: ML para hardware design
- **Dataset**: Simulações EM de antenna
- **Ferramentas**: HFSS, CST + ML framework

#### High Performance Grid Structured MIMO Antenna with Regression Machine Learning
- **Título**: High Performance Grid Structured MIMO Antenna with Regression Machine Learning for High-Speed Sub-THz and THz 6G IoT Applications
- **Fonte**: Scientific Reports (2025)
- **URL**: https://www.nature.com/articles/s41598-025-15773-4
- **Escopo**: Regressão ML para projeto de antenna
- **Método IA**: GBR (Gradient Boosting Regression)
- **Performance**: R-squared 98.42%, MSE pequeno
- **Potencial Projeto**: Regressão como ferramenta de design
- **Dataset**: Múltiplas geometrias antenna testadas
- **Validação**: Experimental + simulação

#### Transfer Learning Enabled Transformer-Based GANs for THz Channel Modeling
- **Título**: Transfer Learning Enabled Transformer-Based Generative Adversarial Networks for Modeling and Generating Terahertz Channels
- **Fonte**: Nature Communications Engineering (2024)
- **URL**: https://www.nature.com/articles/s44172-024-00309-x
- **Escopo**: GAN + transformer para síntese de canal THz
- **Método IA**: Transformer-based GAN com transfer learning
- **Inovação**: Gera canais THz realistas
- **Potencial Projeto**: Criação de datasets sintéticos para THz
- **Aplicações**: Treinar modelos sem dataset THz grande
- **Dataset**: Canais THz reais para treinar GAN

#### A Roadmap to Energy Efficient Mobile Networks
- **Título**: A Roadmap to Energy Efficient Mobile Networks
- **Fonte**: NGMN (Next Generation Mobile Networks) Alliance (2024)
- **URL**: https://www.ngmn.org/wp-content/uploads/GFN_Energy_Efficiency_Roadmap_V1.0.pdf
- **Escopo**: Roadmap industrial para eficiência energética
- **Método IA**: ML/DL como ferramenta para atingir metas
- **Contexto**: 5G usa 4x mais energia que 4G
- **Potencial Projeto**: Visão industrial de desafios energéticos
- **Aplicações**: Otimização de consumo em RAN/core
- **Dataset**: Dados reais de operadoras

---

### 11.6 Redes Inteligentes com Transformers

#### Deep Hybrid Transformer Network for Robust Modulation Classification in Wireless
- **Título**: Deep Hybrid Transformer Network for Robust Modulation Classification in Wireless Communications
- **Fonte**: Elsevier (2024)
- **URL**: https://www.sciencedirect.com/science/article/abs/pii/S0950705124008256
- **Escopo**: Transformer híbrido para modulation recognition
- **Método IA**: CNN stem + Transformer + GRU
- **Aplicações**: Spectrum sensing, cognitive radio
- **Potencial Projeto**: Multi-head self-attention para sinais
- **Dataset**: Simulações com múltiplas modulações
- **Benchmarks**: Comparação vs CNN/LSTM puros

#### A Unified Transformer Architecture for Low-Latency and Scalable Wireless Signal Processing
- **Título**: A Unified Transformer Architecture for Low-Latency and Scalable Wireless Signal Processing
- **Fonte**: arXiv (2024)
- **URL**: https://arxiv.org/html/2508.17960v2
- **Escopo**: Transformer unificado para signal processing
- **Método IA**: Arquitetura otimizada para latência
- **Inovação**: Scalável sem trade-off latência
- **Potencial Projeto**: Implementação eficiente de transformer
- **Dataset**: Múltiplos cenários wireless
- **Hardware**: Possível quantização para edge

#### Intelligent Wireless Interference Identification With Lightweight Transformer Network
- **Título**: Intelligent Wireless Interference Identification With Lightweight Transformer Network
- **Fonte**: (2024)
- **URL**: https://eurekamag.com/research/100/252/100252269.php
- **Escopo**: Transformer leve para detecção de interference
- **Método IA**: LTN (Lightweight Transformer Network)
- **Vantagens**: Global feature extraction vs CNN local
- **Potencial Projeto**: Redução de complexidade transformer
- **Dataset**: Sinais com interferência sintética/real
- **Aplicação**: Spectrum sharing, interference mitigation

#### Transformer-Based Network for Enhanced Wireless Service Differentiation in 6G
- **Título**: Transformer-Based Network for Enhanced Wireless Service Differentiation in 6G
- **Fonte**: Expert Systems with Applications (2025)
- **URL**: https://www.sciencedirect.com/science/article/pii/S0957417425039946
- **Escopo**: Transformer para diferenciação de serviço 6G
- **Método IA**: Vision Transformer (ViT) para classificação de tráfego
- **Aplicações**: QoS-aware routing, service differentiation
- **Potencial Projeto**: ViT para network slicing
- **Dataset**: Tráfego 6G com múltiplas classes
- **Benchmark**: Comparação com CNN

---

## ANÁLISE TRANSVERSAL E INSIGHTS

### Tendências Identificadas (2024-2025)

1. **Model-Driven DL**: Crescimento em unfold/unroll de algoritmos clássicos
2. **Graph Neural Networks**: Dominam problemas com topologia de rede
3. **Transformers**: Migração de IA vision/NLP para wireless (channel est., traffic pred.)
4. **Federated Learning**: Privacidade + distribuído para redes móveis
5. **Explainability (XAI)**: Novo requisito em 6G para transparência operacional
6. **RIS**: Emergente - surfícies inteligentes + IA
7. **THz Communications**: Desafio de datasets -> síntese com GAN
8. **Multi-agent RL**: Otimização distribuída vs centralizeda
9. **WiFi Sensing**: HAR e pose estimation avançadas (CVPR 2024)
10. **6G AI-Native**: IA integrada em todo stack (vs. IA como add-on 5G)

### Datasets Públicos Identificados

1. **EHUNAM**: WiFi CSI HAR (Nature Scientific Data)
2. **WiFi-HAR, CSI-HAR**: Activity recognition datasets
3. **3GPP Scenarios**: Simulações standard móvel
4. **Google/Facebook DC Traces**: Data center traffic
5. **OpenStreetMap/Waze**: Urban traffic data
6. **SALEH-VALENZUELA**: mmWave channel models
7. **Keras/TensorFlow Datasets**: Modelos pré-treinados para transfer learning

### Frameworks/Ferramentas Recomendadas

**Wireless Simulation:**
- NS-3 (redes móveis)
- QuaDRiGa (channel modeling)
- MATLAB 5G Toolbox

**ML/DL Frameworks:**
- PyTorch (pesquisa de preferência)
- TensorFlow (production)
- Scikit-learn (ML clássico)

**Específico Wireless:**
- PyTorch Geometric (GNN)
- TensorFlow Federated (FL)
- MATLAB ML/DL Toolbox

**Edge/Distributed:**
- FATE Framework (federated learning)
- TensorFlow Lite (edge inference)
- TVM (model optimization)

---

## RECOMENDAÇÕES PARA PROJETOS DE DISCIPLINA

### Nível 1 (Introdutório)
1. **Predição de tráfego LSTM simples** (Seção 8.1)
2. **Detecção de sinal MIMO com DNN** (Seção 2.1)
3. **Alocação de potência com regressão** (Seção 5.1)

### Nível 2 (Intermediário)
1. **Channel estimation com transformer** (Seção 1.2)
2. **GNN para power control** (Seção 11.1)
3. **RL para seleção de beam** (Seção 9.1)
4. **HAR com WiFi + DL** (Seção 7.1)

### Nível 3 (Avançado)
1. **RIC com xApp DRL** (Seção 3.2)
2. **Network slicing com MADRL** (Seção 4.1)
3. **RIS + beamforming com DRL** (Seção 11.2)
4. **FL para cell-free** (Seção 11.3)

### Nível 4 (Pesquisa Fronteira)
1. **6G AI-RAN com explainability** (Seção 3.1)
2. **THz UM-MIMO com foundation models** (Seção 11.5)
3. **STAR-RIS otimização com DL** (Seção 11.2)
4. **Transformer para todo stack físico** (Seção 11.6)

---

## NOTAS FINAIS

Este documento compila **100+ papers e surveys de 2024-2025** organizados por tópico. Cada entrada inclui:
- Título completo
- Fonte/Venue (reputação)
- URL para acesso
- Escopo da pesquisa
- Método IA utilizado
- Dataset/disponibilidade
- Potencial para projeto de disciplina
- Complexidade estimada

**Recomendação:** Use este documento para:
1. **Escolher linhas de pesquisa** alinhadas ao grupo
2. **Identificar datasets públicos** para reprodução
3. **Encontrar code/GitHub** para base de implementação
4. **Acompanhar tendências** em IA para redes
5. **Estruturar projetos de mestrado/disciplina**

A cobertura é intencional e exaustiva para fornecer visão 360° do campo em 2024-2025.

---

**Compilado em Abril 2026 para pesquisa em Redes de Comunicação com ênfase em IA**
