# 🛠️ Frameworks e Ferramentas Recomendadas

Compilação de frameworks e bibliotecas para implementar projetos em IA + Redes.

## 🧠 Machine Learning Frameworks

### PyTorch (Recomendado para Pesquisa)
```bash
pip install torch torchvision torchaudio
```
- **Vantagens**: Flexível, dinâmico, ótimo para pesquisa
- **Comunidade**: 100k+ papers
- **GPU Support**: CUDA, Metal, ROCm
- **Uso**: 80%+ dos papers do survey usam PyTorch

### TensorFlow (Google)
```bash
pip install tensorflow
```
- **Vantagens**: Produção-ready, deployment fácil
- **Comunidade**: Grande, docs excelentes
- **GPU Support**: Melhor integração NVIDIA
- **Uso**: Enterprise, cloud deployment

### JAX (DeepMind)
```bash
pip install jax jaxlib
```
- **Vantagens**: Performance, composição de funções
- **Comunidade**: Crescente, pesquisa cutting-edge
- **GPU Support**: Excelente para TPU
- **Uso**: Pesquisa avançada, otimizações

---

## 📈 Librarias Especializadas

### PyTorch Geometric (Graph Neural Networks)
```bash
pip install torch-geometric
```
- **Papers**: 9+ GNN papers no survey usam esta lib
- **Uso**: Network optimization, topology learning
- **Exemplos**: Message passing, graph convolution

### DGL (Deep Graph Library)
```bash
pip install dgl
```
- **Alternativa**: PyTorch Geometric
- **Vantagens**: Multi-backend (PyTorch, TF, MXNet)
- **Comunidade**: Ótima documentação

### PyTorch Lightning
```bash
pip install pytorch-lightning
```
- **Uso**: Simplificar training loops
- **Vantagens**: Distributed training, checkpointing
- **Recomendado**: Para projetos intermediário+

---

## 🔢 Ciência de Dados

### NumPy & SciPy
```bash
pip install numpy scipy
```
- **Fundamental**: Álgebra linear, processamento
- **Uso**: Pré-processamento, análise

### Pandas
```bash
pip install pandas
```
- **Uso**: Manipulação dados, análise exploratória
- **Ideal**: Traffic traces, CSI data

### Scikit-learn
```bash
pip install scikit-learn
```
- **Uso**: Baselines clássicos (SVM, XGBoost)
- **Importante**: Comparar com baselines tradicionais

### XGBoost
```bash
pip install xgboost
```
- **Uso**: Baseline strong em traffic prediction
- **Vantagem**: Interpretável, rápido

---

## 📊 Visualização & Análise

### Matplotlib
```bash
pip install matplotlib
```
- Padrão para gráficos científicos
- Integração LaTeX para papers

### Seaborn
```bash
pip install seaborn
```
- Gráficos estatísticos bonitos
- Built on matplotlib

### Plotly
```bash
pip install plotly
```
- Gráficos interativos
- Bom para apresentações

### TensorBoard
```bash
# Incluído com TensorFlow/PyTorch
tensorboard --logdir=runs/
```
- Visualização em tempo real de treinamento
- Comparação de múltiplos modelos

---

## 🧪 Reinforcement Learning

### OpenAI Gym
```bash
pip install gymnasium
```
- **Uso**: Environment para DRL
- **Integração**: Com RLlib, Stable Baselines

### RLlib (Ray)
```bash
pip install ray[rllib]
```
- **Vantagens**: Distributed RL, SOTA algorithms
- **Uso**: DRL para network optimization
- **Algoritmos**: PPO, DQN, A3C, SAC

### Stable Baselines3
```bash
pip install stable-baselines3
```
- **Vantagens**: API simples, bem documentado
- **Algoritmos**: DQN, PPO, SAC, A2C
- **Ideal**: Iniciantes em RL

---

## 🔬 Signal Processing

### PyFFTW
```bash
pip install pyffftw
```
- FFT rápido
- Uso: CSI processing, channel analysis

### SciPy Signal
```python
from scipy import signal
```
- Filtros, análise de sinais
- Integrado em SciPy

### GNU Radio
```bash
# Linux: apt-get install gnuradio
# macOS: brew install gnuradio
```
- Open-source SDR framework
- Uso: Wireless experiments, RF testing

---

## 🧠 Redes Neurais Especializadas

### Transformer Models (HuggingFace)
```bash
pip install transformers
```
- **Uso**: Wireless sensing, sequence modeling
- **Modelos**: BERT, ViT, adaptações wireless
- **Comunidade**: 100k+ modelos pré-treinados

### PyTorch 3D
```bash
pip install pytorch3d
```
- **Uso**: Pose estimation WiFi
- **Exemplo**: Person-in-WiFi 3D (CVPR 2024)

### TimeSeries Forecasting
```bash
pip install pytorch-forecasting  # ou similar
```
- **Uso**: Traffic prediction
- **Modelos**: TFT, N-BEATS, DeepAR

---

## 📦 Utility Libraries

### Hydra (Config Management)
```bash
pip install hydra-core
```
- Configuração experiments
- Muito usado em papers

### Wandb (Experiment Tracking)
```bash
pip install wandb
```
- Track runs, hyperparameters
- Integração colaboração

### MLflow
```bash
pip install mlflow
```
- Experiment tracking
- Model registry

### Git LFS (Large Files)
```bash
# macOS: brew install git-lfs
# Linux: apt-get install git-lfs
git lfs install
```
- Versionamento de datasets/modelos
- Recomendado para repo GitHub

---

## 🌐 Ambientes & Deployment

### Conda
```bash
# Instale: https://docs.conda.io/
conda create -n ia-redes python=3.10
conda activate ia-redes
conda install pytorch::pytorch torchvision torchaudio -c pytorch
```
- Gerenciar dependências e ambientes
- Isolamento de projetos

### Docker
```bash
docker run -it pytorch/pytorch:latest
```
- Reprodutibilidade
- Deployment fácil
- Recomendado para papers

### Jupyter Notebook/Lab
```bash
pip install jupyter jupyterlab
jupyter lab
```
- Desenvolvimento exploratório
- Visualização
- Documentação de código

---

## ⚡ Performance & Optimization

### Ray (Distributed Computing)
```bash
pip install ray
```
- Parallelização
- Distributed training

### Optuna (Hyperparameter Optimization)
```bash
pip install optuna
```
- Busca automática de hiperparâmetros
- Pruning inteligente

### NVIDIA Apex (Mixed Precision)
```bash
pip install apex
```
- Treinamento 2x mais rápido
- Menos memória

---

## 🔗 Integração Típica

### Stack Recomendado (Iniciante)
```
Ambiente: Conda
ML: PyTorch + Lightning
Config: Hydra
Tracking: Weights & Biases
Viz: TensorBoard + Matplotlib
```

### Stack Recomendado (Intermediário)
```
+ Graph: PyTorch Geometric
+ RL: RLlib
+ Signal: SciPy, GNU Radio
+ Util: Optuna, MLflow
```

### Stack Recomendado (Avançado)
```
+ Distributed: Ray
+ Custom Ops: Custom CUDA
+ Reproducibility: Docker
+ Scale: Kubernetes
```

---

## 📋 Checklist Setup

```bash
# Clone repositório
git clone https://github.com/reyso/survey-ia-redes.git
cd survey-ia-redes

# Create virtual environment
conda create -n ia-redes python=3.10
conda activate ia-redes

# Install core dependencies
pip install torch pytorch-lightning \
            torch-geometric \
            numpy pandas scikit-learn \
            matplotlib seaborn plotly \
            jupyter jupyterlab wandb

# Optional: RL + Advanced
pip install ray[rllib] optuna

# Verify installation
python -c "import torch; print(f'PyTorch {torch.__version__}')"
python -c "import torch_geometric; print('PyG OK')"
```

---

## 🚀 Começar Rápido

### Projeto 1: Traffic Prediction
```python
import torch
import torch.nn as nn
from torch.utils.data import DataLoader

# Setup treino
model = nn.LSTM(input_size=100, hidden_size=64, num_layers=2)
optimizer = torch.optim.Adam(model.parameters(), lr=0.001)
criterion = nn.MSELoss()
```

### Projeto 2: GNN para Topologia
```python
import torch
from torch_geometric.nn import GCNConv, SAGEConv

class NetworkGNN(torch.nn.Module):
    def __init__(self):
        super().__init__()
        self.conv1 = GCNConv(10, 16)
        self.conv2 = GCNConv(16, 7)  # 7 nós saída
```

### Projeto 3: WiFi Activity Recognition
```python
import torch
from torch import nn

class ActivityCNN(nn.Module):
    def __init__(self):
        super().__init__()
        self.conv1 = nn.Conv2d(1, 32, kernel_size=3)
        self.conv2 = nn.Conv2d(32, 64, kernel_size=3)
        self.fc = nn.Linear(64*6*6, 6)  # 6 atividades
```

---

## 📚 Recursos Aprendizagem

- **PyTorch**: https://pytorch.org/tutorials/
- **PyG**: https://pytorch-geometric.readthedocs.io/
- **RLlib**: https://docs.ray.io/en/latest/rllib/
- **Hugging Face**: https://huggingface.co/docs/
- **Fast.ai**: https://course.fast.ai/

---

## 🆘 Troubleshooting

| Problema | Solução |
|----------|---------|
| CUDA not found | Instale NVIDIA drivers + `torch::cuda` |
| OOM (Out of Memory) | Reduz batch size ou use Apex |
| Import error | Verifique `pip list`, reinstale |
| GPU slow | Verifique `nvidia-smi`, check drivers |

---

**Última atualização**: Abril 2026  
**Mantido por**: Comunidade do repositório
