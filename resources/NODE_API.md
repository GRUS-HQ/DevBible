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
