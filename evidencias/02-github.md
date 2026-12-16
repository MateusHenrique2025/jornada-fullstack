# Evidência 02 — GitHub

**Data:** 15/12/2026
**Ambiente:** Windows, PowerShell no VS Code, Git 2.56.0

## Repositório

https://github.com/MateusHenrique2025/jornada-fullstack (público)

## Comandos executados

```bash
git init
git add .
git commit -m "chore: projeto inicial Minha Jornada Full Stack"
git branch -M main
git remote add origin https://github.com/MateusHenrique2025/jornada-fullstack.git
git push -u origin main
git log --oneline
```

## Histórico

```text
98759bc ci: adiciona workflow de integração contínua
06d568b feat: adiciona Dockerfile e .dockerignore
9f7e085 chore: projeto inicial Minha Jornada Full Stack
```

## Confirmação no GitHub

Abri a página do repositório no GitHub e confirmei que o código da aplicação está lá: as pastas `src/`, `test/` e `scripts/`, os arquivos `package.json`, `package-lock.json` e `README.md`, além do `Dockerfile` e do `.dockerignore`. A pasta `dist/` não foi enviada, porque está no `.gitignore`.

Observação: nesta etapa a `main` ainda tem o Dockerfile da primeira versão. O Dockerfile do roteiro está na branch `feat/ci` e chega à `main` com o merge do Pull Request.

## Explicação

**Qual a diferença entre commit e push?**
O commit grava um ponto do histórico do projeto, com os arquivos que eu escolhi (`git add`) e uma mensagem, e isso acontece só no meu computador. O push envia esses commits para o repositório remoto no GitHub, onde o código fica publicado e disponível para o CI e para outras pessoas. Posso fazer vários commits sem nenhum push, e só o que foi enviado com push aparece no GitHub.