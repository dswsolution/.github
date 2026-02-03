# 🤝 Guia de Contribuição

Obrigado pelo interesse em contribuir com os projetos da **DSW Solution**! Este documento apresenta as diretrizes para contribuições.

## 📋 Índice

- [Código de Conduta](#código-de-conduta)
- [Como Contribuir](#como-contribuir)
- [Padrões de Código](#padrões-de-código)
- [Commits](#commits)
- [Pull Requests](#pull-requests)
- [Reportando Bugs](#reportando-bugs)

## 📜 Código de Conduta

Ao contribuir com nossos projetos, você concorda em seguir nosso [Código de Conduta](CODE_OF_CONDUCT.md). Esperamos um ambiente respeitoso e inclusivo.

## 🚀 Como Contribuir

### 1. Fork e Clone

```bash
# Fork o repositório no GitHub
# Clone seu fork
git clone https://github.com/SEU_USUARIO/NOME_REPO.git
cd NOME_REPO

# Adicione o upstream
git remote add upstream https://github.com/dswsolution/NOME_REPO.git
```

### 2. Crie uma Branch

```bash
# Atualize a main
git checkout main
git pull upstream main

# Crie sua branch
git checkout -b tipo/descricao-curta
```

**Tipos de branch:**
- `feature/` - Nova funcionalidade
- `fix/` - Correção de bug
- `docs/` - Documentação
- `refactor/` - Refatoração
- `test/` - Testes

### 3. Desenvolva

Siga os [padrões de código](#padrões-de-código) do projeto e adicione testes quando aplicável.

### 4. Commit

Siga o padrão [Conventional Commits](#commits).

### 5. Push e Pull Request

```bash
git push origin sua-branch
```

Abra um Pull Request seguindo nosso template.

## 🎨 Padrões de Código

### Geral

- Use **TypeScript** quando disponível
- Prefira **funções puras** e **imutabilidade**
- Mantenha funções pequenas e focadas
- Documente código complexo
- Use nomes descritivos para variáveis e funções

### Formatação

- 2 espaços para indentação
- Ponto e vírgula obrigatório (JS/TS)
- Aspas simples para strings
- Máximo 100 caracteres por linha

### Testes

- Escreva testes para novas funcionalidades
- Mantenha cobertura mínima de 80%
- Use padrão AAA (Arrange, Act, Assert)
- Mock apenas o necessário

## 📝 Commits

Seguimos o padrão [Conventional Commits](https://www.conventionalcommits.org/):

```
tipo(escopo): descrição curta

Corpo opcional explicando o que e por quê.

Footer opcional (BREAKING CHANGE, closes #123)
```

### Tipos permitidos:

| Tipo | Descrição |
|------|-----------|
| `feat` | Nova funcionalidade |
| `fix` | Correção de bug |
| `docs` | Documentação |
| `style` | Formatação (sem mudança de código) |
| `refactor` | Refatoração |
| `test` | Testes |
| `chore` | Manutenção geral |
| `perf` | Melhorias de performance |
| `ci` | CI/CD |

### Exemplos:

```bash
feat(auth): adiciona autenticação via OAuth2
fix(api): corrige timeout em requisições longas
docs(readme): atualiza instruções de instalação
refactor(components): extrai lógica de formulário
```

## 🔍 Pull Requests

### Antes de abrir um PR:

- [ ] Código segue os padrões do projeto
- [ ] Testes passam localmente
- [ ] Sem conflitos com a branch main
- [ ] Documentação atualizada (se aplicável)
- [ ] PR template preenchido completamente

### Durante o review:

- Responda feedbacks prontamente
- Faça squash de commits de correção
- Mantenha discussões técnicas, respeitosas e construtivas

## 🐛 Reportando Bugs

Use nossos [templates de issue](https://github.com/dswsolution/.github/issues/new/choose) para reportar bugs ou solicitar features.

Inclua:
- Descrição clara do problema
- Passos para reproduzir
- Comportamento esperado vs. atual
- Screenshots ou logs relevantes
- Informações do ambiente

## 💬 Dúvidas?

- Abra uma [Discussion](https://github.com/orgs/dswsolution/discussions)
- Entre em contato: [contato@dswsolution.com.br](mailto:contato@dswsolution.com.br)

---

**Obrigado por contribuir! 🎉**

*— Equipe DSW Solution*
