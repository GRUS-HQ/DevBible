# Firebase

Autenticação, Firestore, Security Rules, FCM e Admin SDK. Complementa [SECURITY.md](./SECURITY.md), [ANDROID.md](./ANDROID.md) e [NODE_API.md](./NODE_API.md).

## Índice

- [Authentication](#authentication)
- [Firestore](#firestore)
- [Security Rules](#security-rules)
- [Índices](#índices)
- [Admin SDK](#admin-sdk)
- [Cloud Messaging (FCM)](#cloud-messaging-fcm)
- [Emulator Suite](#emulator-suite)
- [Checklist](#checklist)

## Authentication

- O cliente autentica com Firebase Auth; o **servidor valida o ID token** com `admin.auth().verifyIdToken(token)`.
- Nunca confiar no `uid` enviado pelo cliente sem validar o token.
- Usar *custom claims* para roles (`role: "staff"`) e verificar no servidor e nas rules.
- Tokens são de curta duração; o SDK renova-os. Não guardar ID tokens em logs.
- Erros de login devem ser genéricos ("Credenciais inválidas") para não enumerar contas.

## Firestore

- Modelar por consultas: desnormalizar o que é lido em conjunto, mas evitar duplicação sem dono claro.
- Usar `FieldValue.serverTimestamp()` para datas críticas.
- Transações/batches para operações atómicas; nunca ler-modificar-escrever sem transação.
- **Evitar `collection().get()` sem paginação** em coleções que crescem; usar `limit`, cursores e índices.
- Regras de segurança **não são filtros**: a query tem de ser compatível com as rules.

## Security Rules

Princípios: negar por defeito, validar autenticação, ownership e roles, e testar com o emulador.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function signedIn() {
      return request.auth != null;
    }
    function isOwner(uid) {
      return signedIn() && request.auth.uid == uid;
    }
    function isStaff() {
      return signedIn() && request.auth.token.role == 'staff';
    }

    match /users/{uid} {
      allow read, update: if isOwner(uid) || isStaff();
      allow create: if isOwner(uid);
      allow delete: if isStaff();
    }

    match /products/{productId} {
      allow read: if signedIn();
      allow write: if isStaff();
    }

    match /audit_logs/{logId} {
      allow read: if isStaff();
      allow write: if false; // apenas Admin SDK
    }
  }
}
```

- Não usar `allow read, write: if true` nem wildcards amplos (`match /{document=**}`) sem regras específicas.
- Validar campos no `request.resource.data` (tipos, tamanhos, campos permitidos).
- Escritas administrativas devem passar pelo Admin SDK (que ignora as rules), não pelo cliente.

## Índices

- Índices compostos para consultas com `where` + `orderBy` ou vários `where`.
- Manter `firestore.indexes.json` no repo e fazer deploy com a CLI.
- Consultas sem índice falham em produção apesar de funcionarem no emulador com aviso.

## Admin SDK

- Usar **apenas no servidor**. Nunca incluir service account no cliente.
- Configurar via `FIREBASE_SERVICE_ACCOUNT` (JSON ou base64) ou caminho para ficheiro.
- Ignorar `admin-sdk.json`/service account no Git e rodar chaves periodicamente.
- Aplicar menor privilégio à service account (não usar Owner).
- Fazer fail-fast se a credencial não estiver configurada; não arrancar em modo inseguro.

## Cloud Messaging (FCM)

- Guardar tokens por utilizador e remover tokens inválidos após erro `UNREGISTERED`.
- Preferir tópicos para broadcasts e tokens para mensagens dirigidas.
- Enviar notificações pelo Admin SDK no servidor; nunca expor a server key no cliente.
- Validar que o destinatário da notificação corresponde ao recurso (evitar notificar outro utilizador).

## Emulator Suite

```bash
firebase emulators:start
```

- Desenvolver e testar rules localmente com `@firebase/rules-unit-testing`.
- Testar cenários: sem auth, owner, outro utilizador, staff, campos inválidos.
- Usar dados de seed e nunca apontar testes para o projeto de produção.

## Checklist

- [ ] ID tokens validados no servidor
- [ ] Rules deny-by-default, com ownership e roles
- [ ] Rules testadas no emulador
- [ ] Índices compostos versionados
- [ ] Service account apenas no servidor e ignorada no Git
- [ ] Leituras paginadas e queries compatíveis com as rules
- [ ] Tokens FCM inválidos removidos
