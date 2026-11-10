# Android (Kotlin + Compose)

Arquitetura, configuração de build e segurança para apps Android nativas. Complementa [ARCHITECTURE.md](./ARCHITECTURE.md), [SECURITY.md](./SECURITY.md) e [FIREBASE.md](./FIREBASE.md).

## Índice

- [Arquitetura e Camadas](#arquitetura-e-camadas)
- [Estrutura de Pacotes](#estrutura-de-pacotes)
- [Build Types e Release](#build-types-e-release)
- [Configuração e Segredos](#configuração-e-segredos)
- [Rede e Autenticação](#rede-e-autenticação)
- [Persistência e Backup](#persistência-e-backup)
- [Dependências](#dependências)
- [Testes](#testes)
- [Checklist](#checklist)

## Arquitetura e Camadas

- **MVVM + Repository + DI (Hilt)**: `ViewModel` expõe estado, `Repository` isola dados, `View` só renderiza.
- **Fluxo unidirecional**: eventos sobem, estado desce. Usar `StateFlow`/`UiState` imutável.
- **Domínio independente**: `domain/` sem dependências de Android, Retrofit ou Firebase.
- **Erros como dados**: `Result<T>` ou `UiState` com loading/success/error explícitos.
- **DI por feature**: módulos Hilt pequenos e coesos, não um módulo gigante.

## Estrutura de Pacotes

```
app/src/main/java/com/exemplo/app/
├── di/                 # Módulos Hilt
├── data/               # Fontes de dados (api, local)
├── domain/             # Modelos e contratos
├── repository/         # Implementações de repositório
├── ui/
│   └── feature/        # View + ViewModel + components/
├── navigation/         # Rotas e grafo
└── utils/              # Constantes e helpers
```

## Build Types e Release

| Configuração | Debug | Release |
|--------------|-------|---------|
| `applicationIdSuffix` | `.debug` | — |
| `isMinifyEnabled` | `false` | `true` |
| `isShrinkResources` | `false` | `true` |
| `buildConfigField("boolean", "DEBUG", ...)` | `true` | `false` |
| Logging de rede | `BODY` | `NONE` |
| Assinatura | keystore de debug | keystore de release (fora do repo) |

- Nunca fixar `DEBUG = true` no `defaultConfig`.
- Ativar `minify` + `shrinkResources` em release e manter `proguard-rules.pro` atualizado.
- Assinatura via variáveis de ambiente/CI, nunca versionar `.jks`/`.keystore`.

## Configuração e Segredos

- Ler URLs/chaves de `local.properties` (ignorado) ou de variáveis de CI, não do código.
- Versionar um `local.properties.example` **preenchido** com as chaves necessárias e placeholders.
- Evitar duas fontes de verdade para o mesmo URL (ex.: constante no código + `BuildConfig`).
- **Tudo o que entra no APK é público**: chaves no cliente servem apenas para identificar a app, nunca para autorizar operações sensíveis.
- Não usar um bearer estático partilhado entre app e backend; usar tokens de utilizador de curta duração.

## Rede e Autenticação

- Configurar `networkSecurityConfig` e bloquear cleartext em release.
- Não deixar `http://localhost` como default de produção.
- Validar o token **no servidor** (Firebase ID token, OAuth ou JWT com `exp`/assinatura).
- Interceptor OkHttp pode injetar o token, mas nunca o registar em logs.
- Desativar logs de headers/body em release; em debug, filtrar `Authorization` e dados pessoais.
- Timeouts explícitos (connect/read/write) e retry apenas em operações idempotentes.

## Persistência e Backup

- `android:allowBackup="false"` ou regras de backup que excluam tokens, bases de dados e ficheiros sensíveis.
- Preferir `EncryptedSharedPreferences`/Keystore para segredos locais.
- Não guardar tokens em `SharedPreferences` simples sem encriptação.
- Limpar sessão e caches ao fazer logout.

## Dependências

- Usar **version catalog** (`gradle/libs.versions.toml`) para todas as versões.
- Não misturar versões hardcoded com o catálogo.
- Evitar dependências duplicadas ou versões conflituosas (ex.: dois `okhttp-logging-interceptor`).
- Alinhar `compileSdk`/`targetSdk` e manter BOMs (Compose, Firebase) atualizados.

## Testes

- Unitários: JUnit + `kotlinx-coroutines-test` + Turbine para `Flow`.
- UI: Compose UI Test para ecrãs críticos.
- Instrumentados: fluxos de login e navegação principal.
- CI a correr `assembleDebug`, `testDebugUnitTest` e lint em cada PR.

## Checklist

- [ ] Release sem `DEBUG`, com minify/shrink e assinatura correta
- [ ] `allowBackup` desativado ou com exclusões
- [ ] Sem segredos hardcoded nem bearer estático
- [ ] Logs de rede desativados em release
- [ ] `local.properties.example` documentado
- [ ] Cleartext bloqueado e URLs de produção definidos
- [ ] Versões centralizadas e sem dependências duplicadas
- [ ] Testes unitários e de UI a correr em CI
