# Evidência 01 — Docker

**Data:** 15/12/2026
**Ambiente:** Windows, PowerShell no VS Code, Docker Desktop (Docker 29.9.3), Node 24 local

## Comandos executados

```bash
docker build -t jornada-fullstack:v1 .
docker images
docker run -d --name jornada-web -p 127.0.0.1:18081:80 jornada-fullstack:v1
docker ps
docker logs jornada-web
curl.exe -I http://localhost:18081
docker stop jornada-web
docker ps -a
docker start jornada-web
curl.exe -I http://localhost:18081
```

## Resultados

- **Build:** terminou com sucesso (17/17 etapas, "FINISHED", cerca de 14,7 s) e criou a imagem `jornada-fullstack:v1`.
- **Imagem:** `docker images` mostrou `jornada-fullstack:v1`, ID `e56fedadf162`, com 21 MB de conteúdo (73,6 MB de uso em disco).
- **Container:** `docker ps` mostrou `jornada-web` ativo na porta `127.0.0.1:18081->80/tcp`
- **HTTP:** `curl.exe -I` retornou `HTTP/1.1 200 OK`, Server nginx/1.27.5
- **Ciclo de vida:** após `docker stop`, o `docker ps -a` mostrou `Exited (0)`; após `docker start`, voltou `200 OK`
- **Página:** 11 módulos, 372h, busca por "React" retornou 2 módulos (prints abaixo).

![Página em localhost:18081](01-pagina.png)

![Lista com os 11 módulos](02-pagina.png)

![Busca por React com 2 módulos](03-pagina.png)

Observação: no PowerShell, `curl` é um alias de `Invoke-WebRequest`, então usei `curl.exe`.

## Explicações

**Por que Node.js e Nginx em estágios diferentes?**
O Node.js só é necessário para construir o site: ele instala as dependências (`npm ci`) e gera a pasta `dist/` (`npm run build`). Depois que os arquivos estáticos estão prontos, o Node não é mais preciso, porque quem entrega a página ao navegador é o Nginx. Separando em dois estágios, a imagem final leva só o Nginx e os arquivos prontos, sem Node, sem código-fonte e sem ferramentas de build. Isso deixa a imagem menor, mais simples e com menos coisas desnecessárias dentro.

**Qual a diferença entre imagem e container?**
A imagem é o pacote pronto e parado, uma espécie de molde que contém o sistema, o Nginx e os arquivos do site. O container é uma execução dessa imagem: é a imagem "ligada", rodando como um processo. A partir de uma mesma imagem posso criar vários containers. No exercício, a imagem `jornada-fullstack:v1` continuou existindo o tempo todo, e o container `jornada-web` foi parado (`Exited (0)`), continuou existindo parado e foi iniciado de novo com `docker start`.