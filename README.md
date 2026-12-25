# presentations

Repositório de apresentações de Tales Mançano — slides prontos (PDF/PPTX) e, no futuro, decks web construídos em Quarto/revealjs. Publicado via GitHub Pages e linkado a partir do [site pessoal](https://tales.mancano.org/).

## Estrutura

- `talks/<slug>/index.qmd` — metadados do talk (título, data, categorias) e link para o arquivo.
- `talks/<slug>/slides.pdf|pptx` — arquivo pronto, versionado como está.
- `talks/<slug>/index.qmd` com `format: revealjs` — para talks feitos como deck web nativo (em vez de arquivo binário). O formato se declara no próprio arquivo (`theme: simple`, `slide-number: true`), nunca no `_quarto.yml`: com os dois formatos lá, o revealjs sobrescreve a página HTML de todos os talks.
- `index.qmd` (raiz) — listagem automática de todos os talks, mais recente primeiro.

## Curso em repositório próprio

O minicurso [Agentes de IA para Pesquisa](https://tales.mancano.org/course-llm-agents-for-research/) não fica aqui: os slides, a ementa e os materiais estão em [`course-llm-agents-for-research`](https://github.com/mancano-tales/course-llm-agents-for-research).

## Como adicionar uma apresentação nova

1. Crie `talks/<slug>/` (sugestão de nome: `YYYY-MM-DD_titulo-curto` ou `YYYY-MM_titulo-curto` se o dia exato não importa).
2. Coloque o arquivo (`slides.pdf`/`slides.pptx`) ou o deck revealjs (`index.qmd` com formato `revealjs`).
3. Se o talk for um arquivo pronto, crie um `index.qmd` simples com YAML (`title`, `date`, `when`, `categories`) e um link `<a class="talk-download" href="slides.pdf">...</a>`.
4. `git add`, commit, push — o GitHub Actions renderiza e publica em `gh-pages` automaticamente.

## Renderizar localmente

`quarto preview` funciona normalmente para conferir o site enquanto edita.

Para gerar o `_site/` completo localmente (o que o CI faz), **não use `quarto render .`** — o Quarto 1.9.x tem um bug onde a etapa final de mover as páginas renderizadas para o `output-dir` aborta o lote inteiro na primeira página processada, deixando as demais de fora mesmo tendo renderizado com sucesso (reproduzido em Windows e Linux). O workaround é renderizar uma página por vez:

```bash
for f in index.qmd $(find talks -name index.qmd); do
  quarto render "$f" || true   # o erro de saída é esperado (ver .github/workflows/publish.yml)
done
# o mesmo bug impede a cópia automática dos slides.pdf/pptx — copie manualmente:
find talks -type f ! -name "*.qmd" | while read -r f; do
  mkdir -p "_site/$(dirname "$f")" && cp "$f" "_site/$f"
done
```

## Datas e versões

As datas foram conferidas em 2026-12-25 com certificados, programações, e-mails e agenda. Regras das páginas:

- `date` ordena a lista; `when` é o texto que aparece nela. Quando o dia exato não é conhecido, `when` traz o período do evento ou só o ano, e `date-format` mostra só o mês ou o ano na página.
- Cada página aponta para um arquivo só. Outras versões continuam na pasta, sem link.
- `2025_antitrust-industrial-policy-verify-data` é uma versão anterior dos slides da SASE 2025: fica acessível pela página da SASE, fora da lista.
- Nos PPTX incluídos a partir de 2026-12-25, as notas do apresentador foram retiradas.
- As pastas não mudam de nome depois de publicadas, mesmo quando a data no nome é aproximada ou errada: o endereço público depende delas.
