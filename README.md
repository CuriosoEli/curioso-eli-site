# Site do Curioso Eli — QualityCast #147

Site estático com os 10 cortes do QualityCast #147 com o Dr. Thomaz Baesso.
A página inicial lista os 10 cortes e cada corte tem sua própria página de
artigo em `artigos/`, com texto, imagem do vídeo, vídeo embutido do YouTube,
pontos principais e dados estruturados (JSON-LD Article + VideoObject) para o
Google indexar. `sitemap.xml` e `robots.txt` incluídos.

## Conteúdo

- 10 cards, um por corte, do 01 ao 10, com o link de cada Short.
- Links verificados em 2026-12-08: os 10 IDs estão no `index.html` e no JSON-LD.
- Playlist completa: https://www.youtube.com/playlist?list=PLcxk0y5flMU0
- Canal: https://www.youtube.com/@CuriosoEli

## Para publicar (falta só escolher o caminho)

O GitHub e a Vercel já estão criados e logados no navegador da nuvem como
**CuriosoEli**, mas a conexão do Muse com o GitHub está na conta antiga
**notuevile** — só ela aparece em `github accounts`. Por isso o repositório
não pode ser criado pelo conector sem antes resolver a conta.

Caminho 1 — conectar a conta CuriosoEli no Muse (recomendado):
abrir https://agent.meta.ai/connectors/github/accounts/link e entrar como
CuriosoEli. Depois o Muse cria o repositório `curioso-eli-site` (ou outro nome
que o Eli escolher) nessa conta e a Vercel importa de lá.

Caminho 2 — criar o repositório pelo navegador, que já está logado como
CuriosoEli no github.com, subir o `index.html` e importar na Vercel.

Nenhum repositório foi criado até agora e nada foi publicado.
