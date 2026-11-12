# Arquitetura Frontend

## Estrutura de Pastas (React)

```
src/
├── api/            # Chamadas à API e configuração
├── assets/         # Imagens, fontes, multimédia estática
├── components/     # Componentes UI reutilizáveis
│   ├── layout/
│   └── ui/
├── context/        # Estado global (React Context API)
├── data/           # Dados estáticos ou mock
├── hooks/          # Custom hooks (lógica reutilizável)
├── pages/          # Páginas e componentes de rota
├── redux/          # Estado global avançado (Redux Toolkit)
├── services/       # Lógica de negócio e funções relacionadas
└── utils/          # Funções utilitárias e auxiliares
```

## Plano de Aprendizagem

| Fase | Tópicos |
|------|---------|
| 1. Fundamentos | HTML, CSS, JavaScript, DOM, ES6+ |
| 2. React | Components, Props, State, useEffect, Forms, Routing |
| 3. Arquitetura | Estrutura de pastas, separação de responsabilidades |
| 4. Nível Profissional | Custom Hooks, Context API, Redux Toolkit, Auth, Protected Routes, API Layer, Error Handling |
| 5. Avançado | TypeScript, React Query, Next.js, Testing, Performance, CI/CD |

## Acessibilidade

Consultar [A11Y.md](../security/A11Y.md) para navegação por teclado, foco, ARIA, contraste e formulários. Acessibilidade faz parte da definição de concluído de qualquer componente, não é um extra.

## Regra de Ouro

> Estrutura desorganizada não dói no Dia 1. Destrói a produtividade no Dia 100.


---

# Next.js

Estrutura, caching, configuração e segurança em Next.js (App Router). Complementa [FRONTEND.md](./FRONTEND.md), [SECURITY.md](./SECURITY.md) e [NODE_API.md](./NODE_API.md).

## Índice

- [Estrutura App Router](#estrutura-app-router)
- [Server vs Client Components](#server-vs-client-components)
- [Route Handlers e Caching](#route-handlers-e-caching)
- [Configuração](#configuração)
- [Segurança e Headers](#segurança-e-headers)
- [Imagens e Performance](#imagens-e-performance)
- [Qualidade](#qualidade)
- [Checklist](#checklist)

## Estrutura App Router

```
app/
├── layout.tsx        # layout raiz (html/body)
├── page.tsx          # página inicial
├── globals.css
└── api/
    └── recurso/
        └── route.ts  # route handler
components/
├── ui/               # primitivos (shadcn/Radix)
└── feature/          # componentes de domínio
lib/                  # utils e clients
```

- `layout.tsx` define `<html lang>`, metadata e providers.
- Componentes de domínio separados dos primitivos de UI.

## Server vs Client Components

- Server Components por omissão; `"use client"` só quando há estado, efeitos ou APIs do browser.
- Não passar segredos nem clients Admin para componentes client.
- Chamadas a APIs internas em Server Components evitam round-trips no browser.
- Evitar `useEffect` para dados que podem ser obtidos no servidor.

## Route Handlers e Caching

- Definir runtime quando necessário (`export const runtime = 'nodejs'` para SDKs Node).
- Cache explícito: `export const revalidate = 60` ou `fetch(url, { next: { revalidate: 60 } })`.
- Para dados que mudam pouco (estatísticas, catálogo), cachear em vez de consultar a base em cada pedido.
- Validar input e limitar a resposta; não devolver tudo sem paginação.
- Não devolver `200` com `{ error }` no corpo — usar o status HTTP correto.
- Proteger rotas que expõem dados sensíveis e aplicar rate limit quando aplicável.

## Configuração

```js
// next.config.mjs
const nextConfig = {
  // não usar ignoreBuildErrors
  images: {
    remotePatterns: [{ protocol: 'https', hostname: 'exemplo.pt' }],
  },
}
export default nextConfig
```

- **Não** ativar `typescript.ignoreBuildErrors` nem `eslint.ignoreDuringBuilds`.
- **Não** desativar `images.unoptimized` sem motivo (ex.: export estático).
- Um único lockfile (`package-lock.json` **ou** `pnpm-lock.yaml`), nunca ambos.
- Corrigir `name` do `package.json` e remover metadata de gerador (`generator: "v0.app"`).

## Segurança e Headers

```js
const securityHeaders = [
  { key: 'X-Frame-Options', value: 'DENY' },
  { key: 'X-Content-Type-Options', value: 'nosniff' },
  { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
  { key: 'Permissions-Policy', value: 'camera=(), microphone=(), geolocation=()' },
  { key: 'Content-Security-Policy', value: "default-src 'self'; img-src 'self' data: https:;" },
]
```

- Aplicar headers via `next.config` ou middleware.
- CSP com scripts inline exige `nonce`/hash; recalcular após alterar HTML inline.
- Não expor `NEXT_PUBLIC_*` com segredos; essas variáveis vão para o browser.
- Usar `server-only` para módulos que nunca devem chegar ao cliente.

## Imagens e Performance

- Usar `next/image` com `width`/`height` ou `fill` + `sizes`.
- Configurar `remotePatterns` em vez de desativar otimização.
- Evitar bibliotecas grandes sem *code splitting*; importar ícones individualmente.
- Medir Core Web Vitals e evitar dados bloqueantes no `layout`.

## Qualidade

- ESLint instalado **e** configurado (o script `lint` deve funcionar).
- `tsc --noEmit` no CI, sem erros ignorados no build.
- Testes de componentes e de route handlers.
- CI: `lint` → `typecheck` → `test` → `build`.

## Checklist

- [ ] Sem `ignoreBuildErrors`/`ignoreDuringBuilds`
- [ ] Um único lockfile e `package.json` limpo
- [ ] ESLint configurado e a correr
- [ ] Headers de segurança definidos
- [ ] Route handlers com cache/validação/status corretos
- [ ] Segredos apenas no servidor
- [ ] Imagens otimizadas
- [ ] Metadata, `lang` e acessibilidade revistos


---

## Acessibilidade (A11Y)

# Acessibilidade (A11Y)

Práticas para tornar interfaces utilizáveis por teclado, leitores de ecrã e pessoas com baixa visão. Complementa [FRONTEND.md](./FRONTEND.md) e [SECURITY.md](./SECURITY.md).

## Índice

- [Navegação por Teclado](#navegação-por-teclado)
- [Foco](#foco)
- [ARIA](#aria)
- [Contraste & Movimento](#contraste--movimento)
- [Formulários](#formulários)
- [Checklist Rápido](#checklist-rápido)

## Navegação por Teclado

| Prática | Descrição |
|---------|-----------|
| Skip link | Alvo (`#main` ou equivalente) existe em todas as páginas e fica visível ao receber foco |
| Ordem de foco | Seguir a ordem visual e lógica da página |
| Focus trap | Modais e menus prendem o foco enquanto estão abertos |
| Restauro de foco | Devolver o foco ao botão que abriu o menu/modal ao fechar |
| Atalhos | Não intercetar teclas sem alternativa ou forma de desativar |

## Foco

| Prática | Descrição |
|---------|-----------|
| `:focus-visible` | Nunca remover em botões, links e inputs |
| Contraste | Indicador de foco visível em ambos os temas (claro/escuro) |
| Consistência | Mesmo estilo de foco em todos os elementos interativos |

## ARIA

| Prática | Descrição |
|---------|-----------|
| `aria-current="page"` | Aplicar ao link ativo da navegação |
| `aria-expanded` / `aria-controls` | Corretos no toggle de menus e acordeões |
| Landmarks | Usar `header`, `nav`, `main` e `footer` com labels acessíveis |
| Conteúdo dinâmico | `aria-live` para mensagens de estado e erros |
| Uso parcimonioso | Preferir HTML semântico; ARIA só quando necessário |

## Contraste & Movimento

| Prática | Descrição |
|---------|-----------|
| Contraste | WCAG AA: 4.5:1 para texto normal, 3:1 para texto grande |
| `prefers-reduced-motion` | Respeitar a preferência e remover animações sem esconder conteúdo |
| Estados intermédios | Evitar elementos presos em `opacity: 0` após remover animações |
| Blur e overlays | Garantir legibilidade do texto sobreposto em ambos os temas |
| Redimensionamento | Texto utilizável até 200% sem perda de conteúdo |

## Formulários

| Prática | Descrição |
|---------|-----------|
| Labels | Todo o input tem `<label>` associado ou `aria-label` |
| Erros | Identificar o campo e descrever o erro; não depender apenas da cor |
| Autocomplete | Atributos corretos (`email`, `current-password`, etc.) |
| Idioma | `<html lang>` sincronizado com o idioma efetivo da página |

## Checklist Rápido

- [ ] Skip link funcional e visível ao receber foco
- [ ] Navegação completa por teclado
- [ ] Foco visível e restaurado ao fechar overlays
- [ ] ARIA correto e sem excesso
- [ ] Contraste WCAG AA
- [ ] `prefers-reduced-motion` respeitado
- [ ] Labels, erros e idioma acessíveis
