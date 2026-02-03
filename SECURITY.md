# 🔒 Política de Segurança

## Versões Suportadas

Mantemos atualizações de segurança para as seguintes versões:

| Versão | Suportada          |
| ------ | ------------------ |
| Latest | ✅ Sim             |
| < Latest -1 | ⚠️ Críticas apenas |
| < Latest -2 | ❌ Não             |

## 🚨 Reportando Vulnerabilidades

A **DSW Solution** leva a segurança de seus projetos a sério. Agradecemos sua ajuda em reportar vulnerabilidades de forma responsável.

### Como Reportar

**NÃO** reporte vulnerabilidades de segurança através de issues públicas.

Ao invés disso, envie um email para:

📧 **security@dswsolution.com.br**

Inclua as seguintes informações:

1. **Tipo de vulnerabilidade** (ex: XSS, SQL Injection, RCE)
2. **Localização** (URL, arquivo, função afetada)
3. **Passos para reproduzir** o problema
4. **Impacto potencial** da vulnerabilidade
5. **Sugestões de correção** (se houver)

### O Que Esperar

- **Confirmação inicial:** Dentro de 48 horas
- **Atualização de status:** Dentro de 7 dias
- **Resolução:** Prazo varia conforme severidade

### Severidade e Priorização

| Severidade | Descrição | SLA |
|------------|-----------|-----|
| 🔴 Crítica | Execução remota de código, comprometimento total | 24-48h |
| 🟠 Alta | Exposição de dados sensíveis, bypass de auth | 7 dias |
| 🟡 Média | XSS, CSRF, escalação de privilégios limitada | 14 dias |
| 🟢 Baixa | Information disclosure menor, DoS limitado | 30 dias |

## 🏆 Reconhecimento

Reconhecemos e agradecemos pesquisadores de segurança que reportam vulnerabilidades de forma responsável:

- Seu nome/handle pode ser incluído em nosso Hall of Fame (com sua permissão)
- Possibilidade de recompensa para vulnerabilidades críticas (caso a caso)

## 🛡️ Práticas de Segurança

Implementamos as seguintes práticas em nossos projetos:

- ✅ Dependências auditadas regularmente
- ✅ Análise estática de código (SAST)
- ✅ Revisão de código obrigatória
- ✅ Secrets gerenciados via ferramentas seguras
- ✅ CI/CD com verificações de segurança
- ✅ HTTPS/TLS obrigatório
- ✅ Autenticação segura (OAuth2, JWT, B2C)

## 📚 Recursos

- [OWASP Top 10](https://owasp.org/Top10/)
- [CWE/SANS Top 25](https://cwe.mitre.org/top25/)
- [GitHub Security Advisories](https://github.com/advisories)

---

**Obrigado por ajudar a manter nossos projetos seguros!**

*— Equipe de Segurança DSW Solution*
