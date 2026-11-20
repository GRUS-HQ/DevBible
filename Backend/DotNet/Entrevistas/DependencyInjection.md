# 🚀 Guia de Injeção de Dependências (DI) para Programadores .NET

A Injeção de Dependências é um dos conceitos mais importantes no ASP.NET Core. No entanto, saber o que a sigla significa não é suficiente para demonstrar experiência no mundo real.

Abaixo estão 30 perguntas de entrevista organizadas por três níveis de experiência.

---

## 🟢 Júnior (0–2 Anos)
**Foco:** Fundamentos, registo, tempos de vida (lifetimes) e utilização.

1. O que é a Injeção de Dependências (DI)?
2. Quais são os benefícios de utilizar DI?
3. Quais são os diferentes tipos de DI?
4. O que são Service Lifetimes no .NET (Transient, Scoped, Singleton)?
5. Como registar e resolver uma dependência no .NET Core?
6. Qual é o papel do \IServiceCollection\ e do \IServiceProvider\?
7. Como injetar dependências num controller ou num serviço?
8. Qual é a diferença entre DI e o padrão Service Locator?
9. O que é a injeção por construtor e porque é geralmente a preferida?
10. Como testar uma classe que utiliza DI?

---

## 🟠 Nível Médio (2–5 Anos)
**Foco:** Design, padrões, configuração e utilização no mundo real.

1. Como escolher o tempo de vida (lifetime) correto para um serviço (Transient, Scoped, Singleton)?
2. Como registar múltiplas implementações da mesma interface?
3. O que é Keyed / Named DI e quando utilizá-la (ex: .NET 8 Keyed Services)?
4. Como lidar com dependências opcionais em DI?
5. Como injetar configuração (\IOptions\, \IOptionsMonitor\) usando DI?
6. Como usar DI com \HttpClient\ (\IHttpClientFactory\)?
7. Como evitar uma dependência circular?
8. Como desenhar e registar serviços genéricos abertos (ex: \IRepository<T>\)?
9. Como gerir dependências descartáveis (\IDisposable\ / \IAsyncDisposable\)?
10. Como estruturar a DI para uma aplicação modular ou em camadas?

---

## 🔵 Sénior (5+ Anos)
**Foco:** Arquitetura, escalabilidade, desempenho e cenários avançados.

1. Como desenhar uma configuração de DI limpa e de fácil manutenção para uma grande aplicação?
2. Como usar DI para suportar extensibilidade (ex: padrão plugin/strategy, feature toggles)?
3. Como lidar com cross-cutting concerns (logging, métricas, caching, resiliência) usando DI?
4. Como integrar bibliotecas de terceiros (ex: MediatR, AutoMapper, Polly) via DI?
5. Como desenhar DI para microsserviços e num sistema distribuído?
6. Quais são as considerações de desempenho e os trade-offs (prós e contras) da DI?
7. Como gerir DI em background services / hosted services?
8. Como lidar com cenários multi-tenant (multi-inquilino) usando DI?
9. Como refatorar um sistema fortemente acoplado para utilizar DI de forma eficaz?
10. Quais são os anti-padrões comuns de DI e como os evitar?

---

## 💡 Dica de Entrevista

Não te fiques apenas por pedir aos candidatos para explicarem os tempos de vida dos serviços. Dá-lhes um cenário prático:

> *"O que acontece quando um serviço Singleton depende de um serviço Scoped, e como o corrigirias?"*

A explicação revela frequentemente mais sobre o candidato do que definições decoradas.

---
*Baseado no Cheatsheet original de DI para .NET.*
