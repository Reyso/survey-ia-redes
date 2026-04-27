# Checklist de Utilização - Survey IA em Redes Móveis

## ✅ Pré-Utilização

### Instalação/Setup
- [ ] Baixar todos os arquivos .md e .txt
- [ ] Colocar em pasta acessível (`/survey` ou similar)
- [ ] Criar backups dos arquivos
- [ ] Verificar links (opcional, para offline use)

### Familiarização (15-30 min)
- [ ] Ler este checklist completamente
- [ ] Ler INICIO_RAPIDO.txt
- [ ] Ler README.md
- [ ] Folhear INDICE_COMPLETO.txt para visão geral

---

## 📚 Se você é MESTRANDO

### Fase 1: Escolher Tema (1 dia)

**Passo 1: Explorar opções**
- [ ] Abrir REFERENCIAS_RAPIDAS.md
- [ ] Ir para "Tabela 8: Alinhamento com Linhas"
- [ ] Listar as 7 linhas do grupo
- [ ] Notar quantidade de papers cada uma

**Passo 2: Identificar interesse pessoal**
- [ ] Qual tópico você mais gosta?
- [ ] Qual tem mais papers (Tabela 8)?
- [ ] Qual tem dados públicos (Tabela 4)?
- [ ] Qual tem código base (Tabela 9)?

**Passo 3: Validar com advisor**
- [ ] Falar com seu advisor/professor
- [ ] Confirmar alinhamento com grupo
- [ ] Discutir escopo realista
- [ ] Estabelecer timeline

### Fase 2: Pesquisa Bibliográfica (1 semana)

**Passo 4: Localizar papers principais**
- [ ] Abrir SURVEY_IA_REDES_MOVEIS_2024-2025.md
- [ ] Navegar para seção correspondente (via índice)
- [ ] Identificar 1 survey abrangente
- [ ] Selecionar 2-3 papers principais recentes
- [ ] Notar autores/venues (credibilidade)

**Passo 5: Verificar recursos**
- [ ] Consultare "Método IA" usado em cada paper
- [ ] Verificar "Dataset" mencionado
- [ ] Anotar disponibilidade de código
- [ ] Conferir "Potencial Projeto" descrito

**Passo 6: Avaliar complexidade**
- [ ] Abrir REFERENCIAS_RAPIDAS.md
- [ ] Ir para "Tabela 7: Complexidade do Projeto"
- [ ] Ver estimativa de tempo
- [ ] Ver pré-requisitos necessários
- [ ] Avaliar se realista para seu cronograma

### Fase 3: Leitura e Compreensão (2-3 semanas)

**Passo 7: Ler papers selecionados**
- [ ] Comece com o survey (visão ampla)
- [ ] Depois papers específicos (detalhes)
- [ ] Anote conceitos-chave
- [ ] Identifique gaps mencionados
- [ ] Procure datasets citados

**Passo 8: Procurar dados e código**
- [ ] Consulte Tabela 4 para datasets públicos
- [ ] Visite sites dos datasets (download se possível)
- [ ] Consulte Tabela 9 para código base
- [ ] Clone repositório de referência
- [ ] Teste executar código base (hello world)

**Passo 9: Entender o método IA**
- [ ] Qual é a rede neural usada? (Tabela 2)
- [ ] Qual é a função loss?
- [ ] Como são os hiperparâmetros?
- [ ] Qual é o dataset de treinamento?
- [ ] Qual métrica de avaliação?

### Fase 4: Planejamento do Projeto (1-2 semanas)

**Passo 10: Definir escopo próprio**
- [ ] O que você vai melhorar/estender?
- [ ] Qual é a novidade (vs. paper base)?
- [ ] Qual será o dataset (público ou coleta)?
- [ ] Qual será o timeline (realista)?
- [ ] Qual é o success metric?

**Passo 11: Preparar ambiente**
- [ ] Escolher framework ML (Tabela 5)
- [ ] Instalar dependências
- [ ] Configurar GPU (se necessário)
- [ ] Setup git repo para seu projeto
- [ ] Criar virtual environment

**Passo 12: Primeiro commit**
- [ ] Fork/clone código base
- [ ] Documentar fontes
- [ ] Criar README com projeto escopo
- [ ] Fazer primeiro commit
- [ ] Planejar milestones

### Fase 5: Implementação (3-6 meses)

**Passo 13: Reproduzir baseline**
- [ ] Executar código original
- [ ] Reproduzir resultados reportados
- [ ] Documentar desvios (se houver)
- [ ] Validar compreensão

**Passo 14: Coletar/preparar dados**
- [ ] Se usando dados públicos: download e validação
- [ ] Se coletando próprios: planejamento e execução
- [ ] Análise exploratória dos dados
- [ ] Divisão train/val/test

**Passo 15: Implementar extensão**
- [ ] Modificar método conforme planejado
- [ ] Testar incrementalmente
- [ ] Documentar mudanças
- [ ] Comparar com baseline

**Passo 16: Avaliar e publicar**
- [ ] Rodas experimentos completos
- [ ] Análise estatística dos resultados
- [ ] Escrita de relatório/paper
- [ ] Preparação de apresentação
- [ ] Submissão (se aplicável)

---

## 👨‍🏫 Se você é PROFESSOR

### Preparação de Disciplina (2-4 semanas antes semestre)

**Passo 1: Selecionar tópico de módulo**
- [ ] Abrir REFERENCIAS_RAPIDAS.md
- [ ] Ir para "Tabela 8: Alinhamento com Linhas"
- [ ] Escolher 1 tópico para módulo (ex: network slicing)
- [ ] Verificar quantidade de papers (adequado para 2-4 aulas?)

**Passo 2: Preparar material didático**
- [ ] Abrir SURVEY principal
- [ ] Navegar para seção correspondente
- [ ] Selecionar 1 survey abrangente
- [ ] Selecionar 2-3 papers principais
- [ ] Selecionar 1 paper implementação/aplicação
- [ ] Anota insights-chave de cada

**Passo 3: Preparar apresentações**
- [ ] Criar slide deck com overview (survey)
- [ ] Detalhar cada paper selecionado
- [ ] Incluir diagramas/visualizações
- [ ] Preparar discussão de pontos-chave
- [ ] Incluir referências aos links

**Passo 4: Procurar dataset para laboratório**
- [ ] Consultar Tabela 4
- [ ] Verificar acessibilidade do dataset
- [ ] Avaliar tamanho (laptop-compatible?)
- [ ] Preparar script de download/validação
- [ ] Se dataset grande: considerar subset

**Passo 5: Configurar ambiente lab**
- [ ] Escolher framework ML (Tabela 5)
- [ ] Preparar docker image ou virtual env
- [ ] Testar no computador(ões) laboratorial
- [ ] Documentar setup em README
- [ ] Preparar troubleshooting guide

**Passo 6: Definir projeto final**
- [ ] Selecionar 1 baseline paper
- [ ] Definir escopo do projeto (realista para 4-8 semanas)
- [ ] Preparar dados/código inicial
- [ ] Escrever projeto specification
- [ ] Preparar rubrica avaliação

### Durante Disciplina (Semanal)

**Passo 7: Aula de apresentação**
- [ ] Revisar slides antes de aula
- [ ] Ter papers impressos/links preparados
- [ ] Preparar exemplos de código para mostrar
- [ ] Testar links dos papers
- [ ] Ter backup offline (PDF) dos papers

**Passo 8: Laboratório prático**
- [ ] Validar dataset está acessível
- [ ] Testar código base executa
- [ ] Preparar guia passo-a-passo
- [ ] Ter FAQ preparado
- [ ] Reservar tempo para troubleshooting

**Passo 9: Feedback e iteração**
- [ ] Coletar feedback dos alunos
- [ ] Responder dúvidas
- [ ] Sugerir papers adicionais se interesse
- [ ] Acompanhar progresso de projetos
- [ ] Orientar extensões propostas

---

## 🔬 Se você é PESQUISADOR

### Identificação de Gaps (1-2 semanas)

**Passo 1: Análise de tendências**
- [ ] Abrir SUMARIO_EXECUTIVO.md
- [ ] Ler seção "Tendências de Pesquisa 2024-2025"
- [ ] Notar quais tópicos têm muitos papers (saturado?)
- [ ] Notar quais tópicos têm poucos papers (oportunidade!)
- [ ] Identificar tópicos "emergentes" vs "trending"

**Passo 2: Exploração profunda em interesse**
- [ ] Escolher 1 tópico de interesse
- [ ] Abrir SURVEY principal → seção correspondente
- [ ] Ler todos os papers naquela seção
- [ ] Criar tabela comparativa de métodos
- [ ] Anotar gaps mencionados pelos autores

**Passo 3: Busca de combinações não exploradas**
- [ ] Listar principais técnicas por tópico (Tabela 2)
- [ ] Listar principais aplicações (Tabela 3)
- [ ] Procurar combinações (técnica A + aplicação B)?
- [ ] Verificar se alguém já fez (buscar no arXiv)
- [ ] Avaliar viabilidade

**Passo 4: Consulta de literatura adicional**
- [ ] Usar Google Scholar para tópico escolhido
- [ ] Filtrar por "2024" onwards
- [ ] Procurar papers não capturados neste survey
- [ ] Compilar lista atualizada
- [ ] Identificar autores-chave no campo

### Proposição de Nova Pesquisa (2-4 semanas)

**Passo 5: Definir research question**
- [ ] O que não foi explorado?
- [ ] Por que seria importante?
- [ ] Como propõe solucionar?
- [ ] Qual é a inovação?
- [ ] Como vai validar?

**Passo 6: Preliminar literature review**
- [ ] Expandir busca além este survey
- [ ] Ler 5-10 papers mais relevantes
- [ ] Escrever resumo de cada (500 palavras)
- [ ] Compilar tabela comparativa
- [ ] Identificar "position" da sua proposta

**Passo 7: Metodologia**
- [ ] Definir método proposto (técnica IA + aplicação)
- [ ] Descrever experimentos
- [ ] Identificar baselines para comparação
- [ ] Planejar métricas de avaliação
- [ ] Estimar compute requirements

**Passo 8: Dados e Reprodutibilidade**
- [ ] Identificar dataset (público ou coletar?)
- [ ] Ou simular cenário próprio
- [ ] Planejar código aberto (GitHub)
- [ ] Preparar ambiente (Docker, req.txt, etc)
- [ ] Documentar para reprodução

### Execução da Pesquisa (6-12 meses)

**Passo 9: Implementação**
- [ ] Setup git repo com issues/milestones
- [ ] Implementação incremental do método
- [ ] Testing contínuo
- [ ] Documentação detalhada
- [ ] Regular commits com mensagens boas

**Passo 10: Experimentação**
- [ ] Rodas experimentos extensivos
- [ ] Múltiplas seeds para robustez
- [ ] Comparação com baselines
- [ ] Análise de ablation
- [ ] Documentar surprising findings

**Passo 11: Análise estatística**
- [ ] Testar significância dos resultados
- [ ] Confidence intervals
- [ ] Análise de variância
- [ ] Comparação de métodos
- [ ] Avaliar generalização

**Passo 12: Disseminação**
- [ ] Escrever paper (arXiv first?)
- [ ] Preparar código aberto (GitHub)
- [ ] Documentar datasets (se novo)
- [ ] Submeter para conference/journal
- [ ] Apresentar em seminários

---

## 📚 Se é APRENDIZ (Autodidático)

### Roteiro de Aprendizado (4-8 semanas)

**Semana 1-2: Exploração Geral**
- [ ] Ler README.md completamente
- [ ] Ler INICIO_RAPIDO.txt
- [ ] Folhear INDICE_COMPLETO.txt
- [ ] Listar 5 tópicos que interessam
- [ ] Notar qual tem mais papers

**Semana 2-3: Aprendizado Moderado**
- [ ] Ler REFERENCIAS_RAPIDAS.md inteira
- [ ] Entender estrutura de cada tabela
- [ ] Ler SUMARIO_EXECUTIVO.md
- [ ] Entender tendências principais
- [ ] Escolher 2-3 tópicos para deep dive

**Semana 3-4: Leitura de Papers**
- [ ] Para cada tópico, ler 1 survey
- [ ] Ler abstracts de 5-10 papers principais
- [ ] Ler 2-3 papers completos (focus em método IA)
- [ ] Tomar notas em markdown
- [ ] Compilar suas notas em documento

**Semana 4-5: Código e Implementação**
- [ ] Para cada paper, procurar GitHub
- [ ] Clone 2-3 repositórios principais
- [ ] Tente rodar código base
- [ ] Entenda estrutura do código
- [ ] Execute sobre exemplos

**Semana 5-6: Hands-on Learning**
- [ ] Modifique código simples (hiperparâmetros)
- [ ] Experimente com outro dataset
- [ ] Visualize resultados
- [ ] Documente o que aprendeu
- [ ] Compare diferentes métodos

**Semana 6-8: Consolidação**
- [ ] Escolha 1 projeto simples
- [ ] Implemente end-to-end
- [ ] Documente todo processo
- [ ] Compartilhe (blog post, etc)
- [ ] Reflect sobre aprendizado

---

## 🎯 Monitoramento Contínuo

### Manter Survey Atualizado

**Trimestral (cada 3 meses):**
- [ ] Buscar novos papers no arXiv/journals
- [ ] Verificar se papers perderam links (404s)
- [ ] Adicionar novos papers à seção apropriada
- [ ] Atualizar tabelas se necessário
- [ ] Notar novas tendências

**Anualmente (cada 12 meses):**
- [ ] Grande revisão do documento
- [ ] Re-organizar se necessário
- [ ] Compilar novo SUMARIO_EXECUTIVO
- [ ] Validar que ainda alinhado com grupo
- [ ] Considerar novo versioning (v2.0, etc)

---

## 🚨 Troubleshooting

### Links não funcionam (404s)

**Solução:**
- [ ] Tente Google Scholar (procure título do paper)
- [ ] Tente ResearchGate
- [ ] Contate autor diretamente (email)
- [ ] Verifique preprint version (arXiv)
- [ ] Reporte na issue do survey (se GitHub)

### Não consigo achar um paper

**Solução:**
- [ ] Procure no arXiv.org
- [ ] Procure no Google Scholar
- [ ] Tente ProQuest (se acesso via universidade)
- [ ] Contacte colega da universidade
- [ ] Email aos autores (geralmente respondem)

### Não consigo achar um dataset

**Solução:**
- [ ] Procure na página do author
- [ ] Procure na página do conference/journal
- [ ] Contacte autores diretamente
- [ ] Simule um dataset similar
- [ ] Use dataset público como proxy

### Código não roda

**Solução:**
- [ ] Verificar versão Python/dependências
- [ ] Instalar versões específicas mencionadas (requirements.txt)
- [ ] Usar Docker (mais reproducível)
- [ ] Procurar issues no GitHub
- [ ] Contactar autores ou issue tracker

---

## ✅ Final Verification

Antes de começar seu projeto/disciplina/pesquisa:

- [ ] Selecionou tema principal?
- [ ] Leu pelo menos 1 survey?
- [ ] Verificou dados públicos (ou plano coleta)?
- [ ] Encontrou código base (ou plano implementação)?
- [ ] Entendeu método IA principal?
- [ ] Estabeleceu timeline realista?
- [ ] Confirmou com advisor/orientador?
- [ ] Setup ambiente pronto?
- [ ] Primeiro teste executado?
- [ ] Documento iniciar salvo?

Se todos acima: **Você está pronto para começar!** 🚀

---

**Checklist criado: Abril 2026**
**Referência: Survey IA em Redes Móveis 2024-2025**

