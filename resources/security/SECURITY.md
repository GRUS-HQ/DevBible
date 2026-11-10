# Checklist de Segurança para Developers

Práticas para desenvolvimento, deploy e revisão de código. Complementa [ARCHITECTURE.md](../architecture/ARCHITECTURE.md), [REST_API.md](../web/REST_API.md), [FRONTEND.md](../web/FRONTEND.md) e [A11Y.md](./A11Y.md).

## Autenticação & Autorização

| Prática | Descrição |
|---------|-----------|
| Hash de palavras-passe | Usar bcrypt, Argon2 ou scrypt, nunca MD5/SHA1 |
| MFA | Exigir autenticação multi-factor em contas sensíveis |
| JWT | Definir expiração curta, usar refresh tokens, assinar com chave forte |
| RBAC | Princípio do menor privilégio, negar por defeito |
| Sessões | Cookies com `HttpOnly`, `Secure`, `SameSite=Strict` |
| Enumeração de utilizadores | Mensagens genéricas no login ("Credenciais inválidas"), sem revelar se o email existe |
| Ownership (IDOR) | Validar no backend que o utilizador só acede aos seus recursos; nunca confiar em IDs enviados pelo cliente |

## Sessão & Frontend

| Prática | Descrição |
|---------|-----------|
| Expiração no cliente | Timestamp em `localStorage` é apenas UX; a autorização real é valida pelo backend via `exp` do JWT |
| Limpeza de sessão | Ao expirar ou falhar, remover todos os dados sensíveis: token, IDs, dados de perfil e timestamp |
| Tokens em URLs | Nunca enviar tokens em query strings, redirects ou logs |
| `localStorage` | Guardar apenas preferências não sensíveis (tema, idioma), com valores validados; nunca injetar HTML a partir dele |
| Erros em produção | Error boundaries sem stack traces ou mensagens internas; detalhes apenas no logger |
| 404 | Devolver status HTTP 404 real, não 200 com conteúdo de erro, e aplicar `noindex` |
| Clock skew | Comparações de tempo tolerantes a pequenos desvios de fuso horário |

## Mobile & Android

| Prática | Descrição |
|---------|-----------|
| Release | Sem `DEBUG`, com minify/shrink e assinatura de release |
| Backup | `allowBackup=false` ou regras que excluam dados sensíveis |
| Logs | Desativar BODY/headers em release; nunca registar tokens |
| Segredos no APK | Tratar chaves do cliente como públicas; não autorizar operações sensíveis |
| Auth | Enviar o token do utilizador e validar no servidor; evitar bearer estático |
| Rede | Bloquear cleartext e definir URLs de produção |

Ver [ANDROID.md](../tools/ANDROID.md) para o guia completo.

## Firebase & Firestore

| Prática | Descrição |
|---------|-----------|
| ID tokens | Validar no servidor com `verifyIdToken` |
| Rules | Negar por defeito, verificar ownership/roles e testar no emulador |
| Consultas | Paginar e manter queries compatíveis com as rules |
| Admin SDK | Apenas no servidor; service account fora do Git |
| FCM | Validar o destinatário e remover tokens inválidos |

Ver [FIREBASE.md](../tools/FIREBASE.md) para o guia completo.

## Input & Validação

| Prática | Descrição |
|---------|-----------|
| SQL Injection | Usar queries parametrizadas / ORMs, nunca concatenar input |
| XSS | Escapar output, usar CSP, sanitizar HTML |
| CSRF | Tokens anti-CSRF em formulários e mutações de estado |
| Carregamento de ficheiros | Validar MIME type, tamanho, renomear, fora do webroot |
| Rate Limiting | Limitar pedidos por IP/sessão em endpoints sensíveis |
| Proteção contra força bruta | Limites por rota (`/login` vs `/signup`), lockout progressivo, CAPTCHA e alertas de tentativas falhadas |

## Dados & Segredos

| Prática | Descrição |
|---------|-----------|
| Segredos | Nunca commitar `.env` ou chaves, usar vaults ou env vars |
| Encriptação | Dados sensíveis encriptados em repouso (AES-256) e em trânsito (TLS 1.2+) |
| PII | Minimizar dados pessoais armazenados, anonimizar logs |
| Cópias de segurança | Cópias regulares, testadas, encriptadas e com retenção definida |
| Registos | Nunca registar palavras-passe, tokens ou dados bancários |
| Scripts de arranque | Não expor env sensíveis em logs nem usar `shell: true` com input não sanitizado |

## Licenciamento & Conteúdo

| Prática | Descrição |
|---------|-----------|
| Dados de terceiros | Confirmar direitos de uso antes de versionar dados, imagens ou ficheiros de terceiros |
| Fontes | Verificar licença de redistribuição (ex.: SIL OFL) e incluir apenas os pesos usados |
| Peso | Usar `font-display: swap` ou `optional`; evitar centenas de KB por família |
| Atribuição | Preservar autor e fonte do conteúdo importado |
| Dados críticos | Validar IDs e mapeamentos (ex.: clubes, categorias) antes de aplicar substituições em massa |

## Infraestrutura & Rede

| Prática | Descrição |
|---------|-----------|
| DB público | Bases de dados nunca expostas à internet, usar VPC/private network |
| Portas | Fechar portas desnecessárias, usar security groups restritivos |
| Dependências | Atualizar regularmente, auditar com `npm audit` / `pip-audit` |
| Contentores | Imagens minimalistas, sem root, com análise de vulnerabilidades |
| WAF | Considerar Web Application Firewall para produção |
| IoT/OT | Atualizar firmware, remover senhas padrão, acesso remoto apenas por VPN |
| Interfaces de gestão | Nunca expor à internet pública, usar VPN ou rede protegida |

## Supply Chain & CI/CD

| Prática | Descrição |
|---------|-----------|
| Runtime | Usar versões LTS e alinhar o campo `engines`; confirmar suporte no ambiente de deploy |
| Dependências | Correr auditoria após atualizar (Vite, `source-map-js`, etc.) e verificar breaking changes |
| GitHub Actions | Fixar tags major estáveis (`actions/checkout@v4`) ou, idealmente, um SHA; tags móveis são vetor de supply chain |
| Permissões do workflow | Menor privilégio: `contents: read` chega para build e testes; não conceder `write` sem necessidade |
| `GITHUB_TOKEN` | Usar apenas onde necessário e nunca logar em passos de debug |
| Runners | Manter imagens atualizadas e não perder cobertura de versões suportadas na matriz |

## Build & Repositório

| Prática | Descrição |
|---------|-----------|
| `.env.example` | Versionar com placeholders e manter atualizado |
| Lockfiles | Um por projeto (npm ou pnpm), nunca ambos |
| Artefactos | Não versionar `.aux`, `.synctex.gz`, `.lck`, `dist/` ou `build/` |
| Service accounts | Ignorar `admin-sdk.json` e `google-services.json` |
| Boilerplate | Corrigir nomes de `package.json` e metadata de geradores |

## SEO, Metadados & PII

| Prática | Descrição |
|---------|-----------|
| Metadados | `canonical`, Open Graph, JSON-LD e `sitemap.xml` sem URLs temporárias, previews (`deploy-preview-*`) ou rotas removidas |
| Dados estruturados | JSON-LD sem email, telefone, morada ou dados pessoais não intencionais |
| `lang` | Sincronizar `<html lang>` com o idioma efetivo da página |
| CSP e inline | Recalcular o hash de scripts inline (ex.: JSON-LD) ao alterar HTML; validar em staging |
| Ficheiros públicos | `TASKS.md`, `SITE-REVIEW.md` e README sem notas privadas, prazos, contactos ou IDs de serviços |
| Documentação de deploy | Sem tokens de build, IDs de site ou variáveis de ambiente reais; usar placeholders |

## Observabilidade & Resposta

| Prática | Descrição |
|---------|-----------|
| Registos estruturados | Logs com contexto (user_id, request_id) para rastrear incidentes |
| Alertas | Monitorizar logins falhados, spikes de tráfego, erros 5xx |
| Incident Response | Ter plano definido: deteção → contenção → erradicação → recuperação |
| Post-mortem | Documentar incidentes e aprender com eles |

## Checklist Rápido Pré-Deploy

- [ ] Sem segredos no código
- [ ] HTTPS em todo o lado
- [ ] Headers de segurança (HSTS, X-Frame-Options, CSP)
- [ ] Rate limiting ativo
- [ ] DB não pública
- [ ] Dependências atualizadas
- [ ] Logs sem dados sensíveis
- [ ] Backup testado
- [ ] Sem stack traces expostos em produção
- [ ] 404 devolve status real e `noindex`
- [ ] `localStorage` sem dados sensíveis
- [ ] Tokens nunca em URLs ou logs
- [ ] Hashes de CSP atualizados após alterar HTML inline
- [ ] Ações de CI fixadas e com permissões mínimas
- [ ] Metadados e sitemap sem URLs temporárias ou PII
- [ ] Licenças de conteúdo e fontes verificadas
- [ ] Release mobile sem `DEBUG` e com backup desativado
- [ ] Firestore Rules testadas e deny-by-default
- [ ] `.env.example` atualizado e `.env` ignorado
- [ ] Um único lockfile por projeto

## Diretrizes para Contribuidores

- Confirma que os guias não incluem credenciais, tokens, chaves de API ou URLs internas, usa sempre placeholders genéricos nos exemplos.
- Verifica se os exemplos não expõem caminhos absolutos do ambiente local nem referências a repositórios privados.
- Conteúdo temporário não deve ser publicado, usa a pasta `toBeOrganized/` para rascunhos ou adiciona-a ao `.gitignore`.
- Não incluir alterações de código nas contribuições de documentação.
- Separa alterações de segurança ou configuração de alterações de documentação em commits distintos, para permitir reversão isolada.
- Ficheiros internos versionados (`TASKS.md`, `SITE-REVIEW.md`) não devem expor prioridades, prazos pessoais ou notas privadas se o repositório for público.
- Confirma os direitos de uso de dados e imagens de terceiros antes de os versionar.
- Exemplos de código não devem apresentar antipadrões como recomendados (eval, innerHTML com input não sanitizado, CORS * com credenciais, Firebase permissivo, segredos em NEXT_PUBLIC_*).

## Ver também

- [ARCHITECTURE.md](../architecture/ARCHITECTURE.md) — camadas e isolamento de responsabilidades
- [REST_API.md](../web/REST_API.md) — autenticação e boas práticas de endpoints
- [FRONTEND.md](../web/FRONTEND.md) — estrutura de projeto frontend
- [NEXTJS.md](../web/FRONTEND.md) — Next.js, caching e headers
- [NODE_API.md](../web/NODE_API.md) — hardening de APIs Express
- [ANDROID.md](../tools/ANDROID.md) — arquitetura e release Android
- [FIREBASE.md](../tools/FIREBASE.md) — Auth, Firestore Rules e FCM
- [CODE_REVIEW.md](../CODE_REVIEW.md) — checklist de revisão de PR
- [A11Y.md](./A11Y.md) — acessibilidade e qualidade de interface
