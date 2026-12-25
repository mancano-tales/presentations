# presentations

Repositório de apresentações de Tales Mançano — slides em PDF e, no futuro, decks web construídos em Quarto/revealjs. Publicado via GitHub Pages e linkado a partir do [site pessoal](https://tales.mancano.org/).

## Estrutura

- `talks/<slug>/index.qmd` — metadados do talk (título, data, evento e lugar, em português e inglês) e os slides abertos na página.
- `talks/<slug>/AAAA-MM-DD_Evento_Tema.pdf` — os slides. O nome do arquivo traz a data e o evento, nunca `slides.pdf`. O site só publica PDF; os PPTX originais ficam na pasta, sem publicar.
- `talks/<slug>/index.qmd` com `format: revealjs` — para talks feitos como deck web nativo (em vez de arquivo binário). O formato se declara no próprio arquivo (`theme: simple`, `slide-number: true`), nunca no `_quarto.yml`: com os dois formatos lá, o revealjs sobrescreve a página HTML de todos os talks.
- `index.qmd` e `en/index.qmd` — a lista em português e em inglês, mais recente primeiro.

## Minicurso Agentes de IA para Pesquisa

Os slides das duas sessões entram na lista como qualquer apresentação (`talks/2026-11-11_dcp-agentes-de-ia/`). A fonte, a ementa e os materiais ficam em [`course-llm-agents-for-research`](https://github.com/mancano-tales/course-llm-agents-for-research).

## O que fica aqui e o que não fica

Este repositório é público e existe para divulgar o que já foi apresentado: slides, título, data, evento e lugar. Preparação, submissões, prazos, contatos e notas de cada evento ficam em repositório privado; nada disso entra aqui.

## Como adicionar uma apresentação nova

1. Crie `talks/<slug>/` (sugestão de nome: `YYYY-MM-DD_titulo-curto` ou `YYYY-MM_titulo-curto` se o dia exato não importa).
2. Coloque o PDF com data e evento no nome (`2026-11-25_CEM-Seminario-2_Quem-Paga-a-Conta.pdf`) ou o deck revealjs.
3. Copie o `index.qmd` de outro talk e troque `title`, `date`, `when`, `event`, `place` (e as versões `-en`), `slides-lang` (`PT` ou `EN`, o idioma dos slides), o texto e o nome do PDF.
4. `git add`, commit, push — o GitHub Actions renderiza e publica em `gh-pages` automaticamente.

## Renderizar localmente

`quarto preview` funciona normalmente para conferir o site enquanto edita.

Para gerar o `_site/` completo localmente (o que o CI faz), **não use `quarto render .`** — o Quarto 1.9.x tem um bug onde a etapa final de mover as páginas renderizadas para o `output-dir` aborta o lote inteiro na primeira página processada, deixando as demais de fora mesmo tendo renderizado com sucesso (reproduzido em Windows e Linux). O workaround é renderizar uma página por vez:

```bash
for f in index.qmd en/index.qmd $(find talks -name index.qmd); do
  quarto render "$f" || true   # o erro de saída é esperado (ver .github/workflows/publish.yml)
done
# o mesmo bug impede a cópia automática dos PDFs — copie manualmente:
find talks -type f -name "*.pdf" | while read -r f; do
  mkdir -p "_site/$(dirname "$f")" && cp "$f" "_site/$f"
done
```

## Datas e versões

As datas foram conferidas em 2026-12-25 com certificados, programações, e-mails e agenda. Regras das páginas:

- `date` ordena a lista; `when` é o texto que aparece nela. Quando o dia exato não é conhecido, `when` traz o período do evento ou só o ano.
- Cada página aponta para um arquivo só. Outras versões continuam na pasta, sem link.
- `2025_antitrust-industrial-policy-verify-data` é uma versão anterior dos slides da SASE 2025: fica no repositório como rascunho, fora do site. A resenha de Schedelik nunca foi apresentada e fica fora da lista.
- Nos PPTX incluídos a partir de 2026-12-25, as notas do apresentador foram retiradas.
- As pastas não mudam de nome depois de publicadas, mesmo quando a data no nome é aproximada ou errada: o endereço público depende delas.
