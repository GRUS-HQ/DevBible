# Checklist de Segurança para Developers

## Autenticação & Autorização

| Prática | Descrição |
|---------|-----------|
| Hash de palavras-passe | Usar bcrypt, Argon2 ou scrypt, nunca MD5/SHA1 |
| MFA | Exigir autenticação multi-factor em contas sensíveis |
| JWT | Definir expiração curta, usar refresh tokens, assinar com chave forte |
| RBAC | Princípio do menor privilégio, negar por defeito |
| Sessões | Cookies com `HttpOnly`, `Secure`, `SameSite=Strict` |

## Input & Validação

| Prática | Descrição |
|---------|-----------|
| SQL Injection | Usar queries parametrizadas / ORMs, nunca concatenar input |
| XSS | Escapar output, usar CSP, sanitizar HTML |
| CSRF | Tokens anti-CSRF em formulários e mutações de estado |
| Carregamento de ficheiros | Validar MIME type, tamanho, renomear, fora do webroot |
| Rate Limiting | Limitar pedidos por IP/sessão em endpoints sensíveis |

## Dados & Segredos

| Prática | Descrição |
|---------|-----------|
| Segredos | Nunca commitar `.env` ou chaves, usar vaults ou env vars |
| Encriptação | Dados sensíveis encriptados em repouso (AES-256) e em trânsito (TLS 1.2+) |
| PII | Minimizar dados pessoais armazenados, anonimizar logs |
| Cópias de segurança | Cópias regulares, testadas, encriptadas e com retenção definida |
| Registos | Nunca registar palavras-passe, tokens ou dados bancários |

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

## Diretrizes para Contribuidores

- Confirma que os guias não incluem credenciais, tokens, chaves de API ou URLs internas, usa sempre placeholders genéricos nos exemplos.
- Verifica se os exemplos não expõem caminhos absolutos do ambiente local nem referências a repositórios privados.
- Conteúdo temporário não deve ser publicado, usa a pasta `toBeOrganized/` para rascunhos ou adiciona-a ao `.gitignore`.
- Não incluir alterações de código nas contribuições de documentação.
