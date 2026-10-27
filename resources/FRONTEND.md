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

Consultar [A11Y.md](./A11Y.md) para navegação por teclado, foco, ARIA, contraste e formulários. Acessibilidade faz parte da definição de concluído de qualquer componente, não é um extra.

## Regra de Ouro

> Estrutura desorganizada não dói no Dia 1. Destrói a produtividade no Dia 100.
