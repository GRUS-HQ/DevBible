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
