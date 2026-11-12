# Git Cheatsheet (Básico → Avançado)

![Imagem](../images/git-workflow.png)

## Básico

| Comando | Descrição |
|---------|-----------|
| `git init` | Iniciar novo repositório |
| `git clone <url>` | Copiar repositório remoto |
| `git status` | Verificar alterações |
| `git add <ficheiro>` | Adicionar ficheiro ao stage |
| `git add .` | Adicionar todos os ficheiros |
| `git commit -m "mensagem"` | Guardar alterações |
| `git log` | Ver histórico de commits |
| `git diff` | Ver alterações não staged |

## Intermédio

| Comando | Descrição |
|---------|-----------|
| `git branch` | Listar branches |
| `git branch <nome>` | Criar nova branch |
| `git checkout <nome>` | Mudar de branch |
| `git switch <nome>` | Alternativa moderna ao checkout |
| `git merge <branch>` | Fundir branch na atual |
| `git stash` | Guardar alterações não commitadas |
| `git stash pop` | Restaurar alterações guardadas |
| `git reset --soft <commit>` | Desfazer mas manter alterações staged |
| `git reset --hard <commit>` | Resetar e apagar alterações |
| `git pull` | Buscar e fundir alterações remotas |
| `git push` | Enviar commits para remoto |

## Avançado

| Comando | Descrição |
|---------|-----------|
| `git rebase <branch>` | Reaplicar commits noutra branch |
| `git cherry-pick <commit>` | Aplicar commit específico |
| `git revert <commit>` | Desfazer commit com novo commit |
| `git reflog` | Histórico de todas as ações |
| `git bisect` | Encontrar commit que introduziu bug |
| `git blame <ficheiro>` | Ver quem editou cada linha |
| `git tag <nome>` | Marcar commit |
| `git push origin --tags` | Enviar tags para remoto |

## Mirror

| Comando | Descrição |
|---------|-----------|
| `git clone --mirror <url>` | Clonar repositório completo (inclui todos os refs) |
| `git remote update` | Atualizar mirror com alterações remotas |
| `git push --mirror <url>` | Push de todos os refs (branches, tags) para novo remoto |
| `git remote add mirror <url>` | Adicionar segundo remoto como mirror |
| `git fetch --all` | Buscar de todos os remotos |
| `git push --all <remote>` | Push de todas as branches |
| `git push --tags <remote>` | Push de todas as tags |
