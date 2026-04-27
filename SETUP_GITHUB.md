# 🚀 Guia: Fazer Push para GitHub

Este guia passo-a-passo mostra como enviar este repositório para GitHub.

---

## 📋 Pré-requisitos

### 1. Criar conta GitHub (se não tiver)
- Acesse: https://github.com
- Clique "Sign up"
- Preencha dados e confirme email

### 2. Instalar Git
```bash
# macOS
brew install git

# Ubuntu/Debian
sudo apt-get install git

# Verificar instalação
git --version
```

### 3. Configurar Git (primeira vez)
```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu.email@example.com"
```

---

## 🔑 Autenticação SSH (Recomendado)

### Gerar chave SSH
```bash
ssh-keygen -t ed25519 -C "seu.email@example.com"
# Pressione Enter para todas as perguntas (usa default)
```

### Adicionar SSH key ao GitHub
1. Copie a chave pública:
```bash
cat ~/.ssh/id_ed25519.pub
# Copie todo o output
```

2. No GitHub:
   - Clique seu avatar → Settings
   - SSH and GPG keys → New SSH key
   - Cole a chave pública
   - Clique "Add SSH key"

### Testar conexão
```bash
ssh -T git@github.com
# Deve mostrar: "Hi [seu-usuario]! You've successfully authenticated"
```

---

## 📦 Criar Repositório no GitHub

### Opção A: Via GitHub Web (Recomendado para Iniciantes)

1. **Acesse** https://github.com/new
2. **Preencha**:
   - Repository name: `survey-ia-redes`
   - Description: `Survey: IA + Redes Móveis (2024-2025) | 100+ papers, 7 linhas de pesquisa`
   - Visibility: **Public** (para compartilhar com grupo)
   - ✅ Marque: "Add a README file" (NÃO - vamos usar nosso)
   - ✅ License: MIT (já temos)

3. **Clique** "Create repository"

4. **Copie o URL SSH**:
   - Verde "Code" → SSH
   - Copie: `git@github.com:seu-usuario/survey-ia-redes.git`

---

## ⬆️ Fazer Push Local para GitHub

### 1. Adicione o repositório remoto
```bash
cd /media/rey/bk/UFPA/Mestrado/2026.1/Redes_comunicacao/survey-ia-redes

# Substitua seu-usuario pelo seu GitHub username
git remote add origin git@github.com:seu-usuario/survey-ia-redes.git

# Verifique
git remote -v
# Deve mostrar:
# origin  git@github.com:seu-usuario/survey-ia-redes.git (fetch)
# origin  git@github.com:seu-usuario/survey-ia-redes.git (push)
```

### 2. Renomeie branch (opcional, mas recomendado)
```bash
# Mude de master para main (GitHub padrão)
git branch -M main
```

### 3. Faça push!
```bash
git push -u origin main
# Deve mostrar:
# Branch 'main' set up to track remote branch 'main' from 'origin'.
```

---

## ✅ Verificação

Visite: `https://github.com/seu-usuario/survey-ia-redes`

Você deve ver:
- ✅ Todos os arquivos do repositório
- ✅ README.md renderizado na página inicial
- ✅ Estrutura de pastas (docs/, projects/, etc)
- ✅ Descrição "Survey: IA + Redes Móveis"

---

## 📤 Próximas Vezes (Push Simples)

Depois do primeiro push, é bem simples:

```bash
# Faça alterações nos arquivos
echo "novo conteúdo" >> arquivo.md

# Stage + Commit + Push em uma linha
git add -A && git commit -m "Descrição das mudanças" && git push
```

---

## 🔗 Compartilhar com o Grupo

Envie este link para os membros do grupo:
```
https://github.com/seu-usuario/survey-ia-redes
```

### Para outros clonarem
```bash
git clone https://github.com/seu-usuario/survey-ia-redes.git
```

---

## 🆘 Troubleshooting

### Erro: "Permission denied (publickey)"
**Solução**: SSH key não está configurada
```bash
# Gere novamente
ssh-keygen -t ed25519 -C "seu.email@example.com"
# Adicione ao GitHub (veja seção "Adicionar SSH key ao GitHub")
```

### Erro: "fatal: 'origin' already exists"
**Solução**: Remote já foi adicionada
```bash
# Remova
git remote remove origin

# Adicione novamente com URL correta
git remote add origin git@github.com:seu-usuario/survey-ia-redes.git
```

### Erro: "fatal: The current branch main has no upstream"
**Solução**: Use `-u` flag na primeira vez
```bash
git push -u origin main
```

### GitHub não mostra os arquivos
**Solução**: Espere 1-2 minutos e atualize a página

---

## 💡 Dicas Úteis

### 1. Adicionar CNAME para custom domain (opcional)
```bash
echo "seu-dominio.com" > CNAME
git add CNAME && git commit -m "Add custom domain" && git push
```

### 2. Habilitar GitHub Pages (para documentação)
- Vá para Settings → Pages
- Source: Deploy from branch
- Branch: main, folder: /docs
- Sua doc estará em: `https://seu-usuario.github.io/survey-ia-redes`

### 3. Adicionar badges ao README
```markdown
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)]...
[![Stars](https://img.shields.io/github/stars/seu-usuario/survey-ia-redes)]...
```

### 4. Configurar .gitignore avançado
```bash
# Nosso .gitignore já contém:
- OS files (.DS_Store, etc)
- IDEs (.vscode, .idea, etc)
- Python cache (__pycache__, etc)
- Data files (*.csv, datasets/)
```

---

## 🔄 Workflow Completo (Referência)

```bash
# 1. Clone (novo colaborador)
git clone git@github.com:seu-usuario/survey-ia-redes.git
cd survey-ia-redes

# 2. Crie uma branch para features
git checkout -b feature/novo-survey

# 3. Faça alterações
echo "Novo conteúdo" >> docs/novo.md

# 4. Stage + Commit
git add docs/novo.md
git commit -m "Add novo survey"

# 5. Push para GitHub
git push -u origin feature/novo-survey

# 6. Abra um Pull Request no GitHub
# - Vá para repository
# - Clique "Compare & Pull Request"
# - Descreva mudanças
# - Clique "Create Pull Request"

# 7. Merge (admin)
# - Verifique mudanças
# - Clique "Merge pull request"
```

---

## 📚 Próximas Ações para o Grupo

### Para VOCÊ (maintainer)
1. ✅ Criar repositório GitHub
2. ✅ Fazer push inicial
3. ✅ Adicionar colaboradores
   - Settings → Collaborators
   - Invite members do grupo
4. ✅ Configurar discussões
   - Settings → Features
   - Habilitar "Discussions"

### Para GRUPO
1. Clone o repositório
2. Explore a documentação
3. Abra issues com sugestões
4. Contribua com novos papers/projetos
5. Discuta ideias em "Discussions"

---

## 📞 Ajuda

Se encontrar problemas:

1. **Erros Git**: Consulte https://git-scm.com/docs
2. **GitHub**: Help → Contact GitHub Support
3. **SSH**: https://docs.github.com/en/authentication/connecting-to-github-with-ssh
4. **Este repositório**: Abra uma Issue

---

**Pronto?** Você está na seção "Fazer Push Local para GitHub" → item 1! 🚀

---

**Última atualização**: Abril 2026
