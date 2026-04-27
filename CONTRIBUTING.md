# 🤝 Guia de Contribuição

Obrigado por considerar contribuir para este repositório! Este guia fornece diretrizes para tornar o processo o mais fácil possível.

## 📋 Tipos de Contribuições

### 🐛 Reportar Bugs
- Links mortos em papers/surveys
- Erros de digitação ou formatação
- Informações desatualizadas

**Como reportar:**
1. Abra uma [Issue](https://github.com/reyso/survey-ia-redes/issues)
2. Descreva o problema detalhadamente
3. Inclua prints/evidências se possível
4. Marque com `bug`

### ✨ Sugerir Novos Papers/Surveys
- Papers recentes (2024+) em IA + Redes
- Surveys abrangentes de relevância
- Código/datasets públicos associados

**Como sugerir:**
1. Crie uma [Issue](https://github.com/reyso/survey-ia-redes/issues) com label `enhancement`
2. Inclua: título, ano, DOI/link, resumo
3. Indique qual linha de pesquisa está relacionada
4. Marque com `paper-suggestion`

### 💡 Sugerir Ideias de Projetos
- Novos projetos para disciplina
- Implementações práticas
- Benchmarks e comparações

**Como sugerir:**
1. Abra um [Pull Request](https://github.com/reyso/survey-ia-redes/pulls)
2. Coloque na pasta apropriada: `projects/{iniciante|intermediario|avancado}`
3. Inclua: objetivos, datasets, benchmarks
4. Template disponível em `projects/TEMPLATE.md`

### 📚 Melhorias na Documentação
- Clareza nas explicações
- Adição de exemplos
- Melhor organização

---

## 🔄 Processo de Pull Request

### Antes de Começar
1. Fork o repositório
2. Crie uma branch: `git checkout -b feature/sua-feature`
3. Faça as alterações

### Padrão de Commits
```bash
# Adicionar novo paper
git commit -m "docs: add paper on [topic] (year)"

# Sugerir projeto
git commit -m "projects: add [project-name] for [level]"

# Corrigir bug
git commit -m "fix: correct link in [section]"

# Atualizar documentação
git commit -m "docs: update [section] with new information"
```

### Abrir um PR
1. Faça push para sua branch
2. Abra um [Pull Request](https://github.com/reyso/survey-ia-redes/pulls)
3. Descreva as mudanças em detalhes
4. Referencie issues relacionadas com `Closes #123`
5. Aguarde revisão

### Checklist para PR
- [ ] Modificações testadas
- [ ] Links verificados funcionam
- [ ] Formatação markdown consistente
- [ ] Sem conflitos com main
- [ ] Descrição clara das mudanças
- [ ] Referências inclusas quando relevante

---

## 📐 Padrões de Estilo

### Markdown
- Use `# ` para título principal
- Use `## ` para seções
- Use tabelas para dados estruturados
- Use listas com `-` ou `*`
- Mantenha linhas ≤120 caracteres

### Papers/Referências
```markdown
**Título da Publicação**
- **Ano**: 2024
- **Autores**: Nome Sobrenome, et al.
- **Publicação**: Venue (IEEE, Springer, etc)
- **Escopo**: Descrição breve do conteúdo
- **Palavras-chave**: palavra1, palavra2, palavra3
- **Link**: [DOI/URL](https://...)
```

### Projetos
```markdown
## Nome do Projeto

**Nível**: Iniciante/Intermediário/Avançado
**Tempo**: 1-2 meses
**Linhas**: mMIMO, SDN, etc.

### Objetivo
Descrição clara do que será implementado

### Dataset
- Fonte
- Tamanho
- Disponibilidade

### Método
- Técnica IA principal
- Benchmarks esperados

### Referências
Lista de papers-chave
```

---

## 🎯 Áreas com Prioridade para Contribuição

1. **Atualização RIS + IA** (Q3 2026)
   - Novos papers em Superfícies Reconfiguráveis
   - Implementações com GNN

2. **Expansão THz + Deep Learning** (Q4 2026)
   - Papers em Terahertz + IA
   - Datasets THz públicos

3. **Tradução para Português**
   - `i18n/pt-BR/` branch
   - Tradução de survey principal

4. **Implementações Práticas**
   - Código em GitHub
   - Notebooks Jupyter
   - Docker containers

5. **Benchmarks**
   - Comparações de métodos
   - Resultados reproduzíveis

---

## 🧪 Testando Contribuições

Antes de fazer PR, verifique:

```bash
# Verificar formatação markdown
npm install -g markdownlint
markdownlint '**/*.md'

# Verificar links
npm install -g markdown-link-check
find . -name "*.md" -exec markdown-link-check {} \;
```

---

## 📞 Dúvidas?

- Abra uma [Discussion](https://github.com/reyso/survey-ia-redes/discussions)
- Email: reyso.ct@gmail.com
- Issues com label `question`

---

## 🙏 Obrigado!

Suas contribuições fazem este projeto melhor para toda a comunidade.

---

**Última atualização:** Abril 2026
