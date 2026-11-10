# Code Review

Checklist para revisão de pull requests. Complementa [SECURITY.md](./security/SECURITY.md), [NODE_API.md](./NODE_API.md), [NEXTJS.md](./NEXTJS.md) e [ANDROID.md](./ANDROID.md).

## Índice

- [Segredos e Configuração](#segredos-e-configuração)
- [Autenticação e Autorização](#autenticação-e-autorização)
- [Dados e Privacidade](#dados-e-privacidade)
- [Frontend](#frontend)
- [Mobile](#mobile)
- [Dependências e CI](#dependências-e-ci)
- [Testes](#testes)
- [Documentação e Commits](#documentação-e-commits)

## Segredos e Configuração

- [ ] Sem tokens, chaves, passwords ou URLs internas no código/docs
- [ ] `.env` ignorado e `.env.example` atualizado com placeholders
- [ ] Sem service accounts, `google-services.json` ou keystores versionados
- [ ] Configuração por ambiente (dev/staging/prod), sem defaults de produção

## Autenticação e Autorização

- [ ] Tokens validados no servidor (assinatura, `exp`, emissor)
- [ ] Ownership e roles verificados por recurso
- [ ] Sem bearer estático partilhado no cliente
- [ ] Endpoints internos e jobs manuais autenticados
- [ ] 401 vs 403 corretos; mensagens sem enumeração de utilizadores

## Dados e Privacidade

- [ ] Logs sem tokens, passwords ou PII
- [ ] Input validado e campos com whitelist
- [ ] Erros não expõem stack traces nem detalhes do upstream
- [ ] Queries paginadas e índices adequados
- [ ] Dados sensíveis encriptados/limitados ao necessário

## Frontend

- [ ] Sem `ignoreBuildErrors`/`ignoreDuringBuilds`
- [ ] Sem `console.log` de dados sensíveis
- [ ] Headers de segurança e CSP corretos
- [ ] `localStorage` só com preferências não sensíveis
- [ ] Acessibilidade (foco, labels, contraste, teclado)

## Mobile

- [ ] Release sem `DEBUG=true` e com minify/shrink
- [ ] Logging de rede desativado em release
- [ ] `allowBackup` desativado ou com exclusões
- [ ] Sem segredos no APK; `networkSecurityConfig` aplicado
- [ ] Versões centralizadas e sem dependências duplicadas

## Dependências e CI

- [ ] Dependências atualizadas e auditadas (`npm audit`/`pip-audit`)
- [ ] Actions fixadas a tag major ou SHA
- [ ] `permissions` do workflow com menor privilégio
- [ ] Um único lockfile por projeto
- [ ] CI corre lint, typecheck, testes e build

## Testes

- [ ] Alteração acompanhada de testes (unitários/integração)
- [ ] Fluxos críticos cobertos (auth, pagamentos, permissões)
- [ ] Sem testes comentados ou ignorados sem justificação

## Documentação e Commits

- [ ] README/instalação atualizados com o novo comportamento
- [ ] Sem artefactos de build (`.aux`, `.synctex.gz`, `.lck`, `dist/`)
- [ ] Commits atómicos e com prefixo (`feat:`, `fix:`, `docs:`, `security:`)
- [ ] Alterações de segurança/configuração separadas de documentação
- [ ] Ficheiros internos (`TASKS.md`, notas) sem informação privada
