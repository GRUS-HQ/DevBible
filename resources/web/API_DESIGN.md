# API Design (REST & Node.js)

Este guia cobre desde as convenções REST até ao hardening de APIs Express.

# Regras para Desenhar uma REST API

12 regras que custam pouco no dia 1 e evitam migrações quando os clientes já dependem da API.

> Regra de ouro: os verbos são os métodos HTTP, não o URL.

---

## Índice

- [1. Nomes de recursos consistentes](#1-nomes-de-recursos-consistentes)
- [2. Versionar desde o dia 1](#2-versionar-desde-o-dia-1)
- [3. Status codes reais](#3-status-codes-reais)
- [4. Paginação em todas as listas](#4-paginação-em-todas-as-listas)
- [5. DTOs, não o schema da base de dados](#5-dtos-não-o-schema-da-base-de-dados)
- [6. Rate limiting](#6-rate-limiting)
- [7. Escritas idempotentes](#7-escritas-idempotentes)
- [8. Um único formato de erro](#8-um-único-formato-de-erro)
- [9. Autenticação no header](#9-autenticação-no-header)
- [10. Documentação OpenAPI](#10-documentação-openapi)
- [11. Health checks](#11-health-checks)
- [12. Observabilidade desde o dia 1](#12-observabilidade-desde-o-dia-1)

---

## 1. Nomes de recursos consistentes

- Substantivos no plural, kebab-case, sem verbos. Os métodos HTTP são os verbos.
- `GET /api/order-items`, nunca `GET /api/getOrderItems`.

## 2. Versionar desde o dia 1

- Colocar `/v1/` no base path antes de o primeiro cliente entrar em produção.
- Quando o v1 for descontinuado, anunciar a data no header `Sunset`.

## 3. Status codes reais

- `201` para criação, `204` para eliminação, `409` para conflito, `422` para input inválido.
- Um `200` com erro no body quebra retries e alertas.

## 4. Paginação em todas as listas

- Usar cursors em tabelas grandes. Offsets profundos ficam lentos e os inserts mudam linhas entre páginas.
- Filtrar e ordenar com query params: `?status=active&sort=-createdAt`.

## 5. DTOs, não o schema da base de dados

- Validar cada request body contra um schema antes de chegar à lógica de negócio.
- Mapear o que sai. IDs internos, colunas de auditoria e hashes de passwords ficam dentro.

## 6. Rate limiting

- Um cliente ruidoso não pode derrubar a API para os restantes.
- Devolver `429` com `Retry-After`. Com mais de uma instância, guardar os contadores no Redis.

## 7. Escritas idempotentes

- `GET`, `PUT` e `DELETE` são idempotentes por definição. `POST` não é.
- Aceitar o header `Idempotency-Key` no `POST` e repetir a primeira resposta num retry.

## 8. Um único formato de erro

- Todos os endpoints devolvem erros no mesmo formato, para os clientes os interpretarem de uma só forma.
- RFC 9457 (Problem Details) é um formato pronto a usar. Um error handler global garante-o.

## 9. Autenticação no header

- Enviar tokens em `Authorization: Bearer`, nunca na query string. As query strings acabam nos access logs.
- Autenticação e autorização são middlewares separados.

## 10. Documentação OpenAPI

- Escrever a spec antes do código e revê-la como código.
- Uma spec dá docs, validação de requests, clientes gerados e contract tests.

## 11. Health checks

- `/health` diz ao load balancer que o processo está vivo.
- Manter a liveness probe barata. Se consultar a base de dados, uma falha da base de dados reinicia todos os pods.

## 12. Observabilidade desde o dia 1

- Logs JSON estruturados com request ID, user ID e duração em cada request.
- Passar um correlation ID entre serviços. Medir latência e taxa de erro por endpoint.

---

## Ver também

- [SYSTEM_DESIGN.md](../architecture/SYSTEM_DESIGN.md) — rate limiting, idempotência e API Gateways
- [SECURITY.md](../security/SECURITY.md) — autenticação, autorização e validação de input
- [DISTRIBUTED_PATTERNS.md](../architecture/DISTRIBUTED_SYSTEMS.md) — API Gateway e padrões de integração


---

# API Node.js / Express

Estrutura, configuração e hardening de APIs Express em produção. Complementa [REST_API.md](./REST_API.md), [SECURITY.md](./SECURITY.md) e [CODE_REVIEW.md](./CODE_REVIEW.md).

## Índice

- [Estrutura](#estrutura)
- [Configuração e Segredos](#configuração-e-segredos)
- [Middleware Essencial](#middleware-essencial)
- [Autenticação e Autorização](#autenticação-e-autorização)
- [Validação](#validação)
- [Erros](#erros)
- [Rate Limiting e Cache](#rate-limiting-e-cache)
- [Logging e Observabilidade](#logging-e-observabilidade)
- [Checklist](#checklist)

## Estrutura

```
backend/
├── server.js          # bootstrap (app.listen)
├── app.js             # criação da app e middleware
├── routes/
├── middleware/
├── services/
├── config/
├── utils/
└── .env.example
```

- Separar *bootstrap* de *app* para facilitar testes (exportar a app sem `listen`).
- Adicionar `/health` e *graceful shutdown* (`SIGTERM`/`SIGINT`).

## Configuração e Segredos

- Validar variáveis obrigatórias no arranque e falhar cedo se faltarem.
- Nunca usar defaults para segredos (`API_PASSWORD` em falta não deve aceitar `Bearer undefined`).
- Versionar `.env.example` com todas as chaves e placeholders; ignorar `.env*`.
- Não registar segredos nem payloads completos.

## Middleware Essencial

```js
import express from 'express';
import helmet from 'helmet';
import cors from 'cors';

const app = express();

app.disable('x-powered-by');
app.use(helmet());
app.use(cors({ origin: ['https://app.exemplo.pt'], credentials: true }));
app.use(express.json({ limit: '100kb' }));
```

- `cors()` sem opções aceita qualquer origem — usar *allowlist*.
- Limite de body pequeno por defeito; aumentar só em rotas de upload.
- Preferir `multipart/form-data` para ficheiros em vez de base64 em JSON.
- Definir `trust proxy` quando atrás de proxy/load balancer (necessário para `req.ip` correto).

## Autenticação e Autorização

- Validar **ID token/JWT no servidor** (assinatura, `exp`, emissor e audience).
- Comparações de segredos com `crypto.timingSafeEqual`, não com `===`.
- Verificar **ownership e roles** em cada recurso; não confiar em IDs do body/query.
- Proteger endpoints administrativos e jobs manuais (não deixar triggers internos públicos).
- Devolver 401 para não autenticado e 403 para sem permissão.

## Validação

- Usar `zod`, `joi` ou `express-validator` em body, query e params.
- Fazer *whitelist* de campos; nunca reencaminhar `req.body` inteiro para APIs de terceiros.
- Validar tamanho, tipo e formato antes de chamar serviços externos.

## Erros

- Um *error handler* central no fim da cadeia.
- Logar o erro completo no servidor; devolver mensagem genérica ao cliente.
- Não expor `error.message`, stack traces nem detalhes do upstream.
- Usar códigos HTTP corretos e um formato de erro consistente.

```js
app.use((err, req, res, next) => {
  logger.error('Unhandled error', { requestId: req.id, err });
  res.status(500).json({ error: 'Internal server error' });
});
```

## Rate Limiting e Cache

- `express-rate-limit` por rota; limites distintos para login e leitura.
- Em multi-instância, usar store partilhado (Redis) — memória local não sincroniza.
- Cache com TTL e invalidação explícita; em memória serve apenas uma instância.
- Evitar Map sem limpeza (memory leak) para rate limit/cache.

## Logging e Observabilidade

- Logger estruturado (`pino`/`winston`) com níveis e `request-id`.
- *Redactar* `authorization`, cookies, tokens e PII.
- Não usar `console.log` com objetos inteiros em produção.
- Medir latência e erros por rota; alertar em 5xx e falhas de autenticação.

## Checklist

- [ ] Env obrigatórias validadas no arranque
- [ ] `.env.example` completo e `.env` ignorado
- [ ] CORS com allowlist e body limitado
- [ ] Tokens validados no servidor com roles/ownership
- [ ] Endpoints internos autenticados
- [ ] Validação de input com whitelist
- [ ] Error handler central sem leaks
- [ ] Rate limit com store partilhado (se multi-instância)
- [ ] Logs estruturados e sem segredos
- [ ] `/health` e graceful shutdown

---

## Node.js Interview Questions

Perguntas para testar o conhecimento do runtime do Node.js. Tenta responder sem pesquisar.

### Fundamentals
- [ ] 1. O que é o Node.js e como é diferente do JavaScript?
- [ ] 2. Qual a diferença entre CommonJS e ES Modules?
- [ ] 3. O que é o Event Loop e porque é importante?
- [ ] 4. Qual a diferença entre código síncrono e assíncrono?
- [ ] 5. Qual a diferença entre process.nextTick(), setImmediate() e setTimeout()?

### Intermediate
- [ ] 6. O Node.js é realmente single-threaded?
- [ ] 7. Qual a diferença entre Promise.all() e Promise.allSettled()?
- [ ] 8. O que são Streams e quando as usar?
- [ ] 9. O que é um Buffer no Node.js?
- [ ] 10. O que é um Middleware no Express?
- [ ] 11. Como tratas erros em código assíncrono no Node.js?
- [ ] 12. Qual a diferença entre dependencies e devDependencies?

### Advanced
- [ ] 13. O que acontece quando o Node.js recebe 1.000 pedidos HTTP concorrentes?
- [ ] 14. Qual a diferença entre worker_threads e child_process?
- [ ] 15. O que é backpressure em Streams do Node.js?
- [ ] 16. O que pode bloquear o Event Loop?
- [ ] 17. Como o Node.js lida com tarefas intensivas de CPU?
- [ ] 18. Qual a diferença entre autenticação e autorização?
- [ ] 19. Como implementarias rate limiting numa API Node.js?
- [ ] 20. Como investigarias um memory leak numa aplicação Node.js?
