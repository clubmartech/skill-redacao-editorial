# redacao-editorial

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Conteúdo editorial**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Escrever, pesquisar e preparar artigo, verbete ou notícia no formato editorial do projeto, com fontes verificadas, autoria, HTML limpo, revisão e atualização sem duplicatas. Usa produção local pelo Codex CLI com pesquisa web ao vivo quando autorizada, preservando briefing e evidências antes do envio ao CMS.

**Quando usar.** Use para "cria conteúdo", "redige artigo", "pesquisa atualizada", "conteúdo via Codex CLI" ou "expande esse post".

**Quando não usar.** NÃO use para peça visual, copy de anúncio (`copywriting`) nem auditoria de texto pronto (agente revisor).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Abra o agente na raiz do projeto (onde está o CONTEXTO-DO-PROJETO.md) e informe o tipo de peça: artigo, verbete ou notícia.
2. Traga o tema e, se houver, as fontes oficiais que devem sustentar o texto; sem fonte, a skill pesquisa e registra URL e data.
3. Peça a validação do pacote local (scripts/validar_conteudo.py) antes de qualquer envio ao CMS.
4. Revise as marcas [NECESSITA FONTE] e só então autorize o envio como rascunho.

## Exemplo

**Pedido ao agente:**

> Escreve um verbete de glossário sobre 'janela de atribuição' para o blog de uma consultoria de e-commerce em Lisboa.

**O que você recebe:**

Verbete em HTML limpo: definição em um parágrafo com o termo no título, como se usa, exemplo com números fictícios identificados como tal, termos relacionados e fontes linkadas; relatório do validador (tamanho, links, estrutura) e lista de pendências para revisão humana.

**Script da skill, para conferir instalação e opções** — rode dentro da pasta da skill (`redacao-editorial/` neste repositório ou `~/.claude/skills/redacao-editorial/` depois de instalar):

```bash
python3 scripts/validar_conteudo.py --help
```

## O que vem no repositório

```
SKILL.md
references/
  artigo-blog.md
  contexto-do-projeto.md
  criterio-anti-slop.md
  elementos-estilizados.md
  interface.md
  midia-interna.md
  noticia.md
  nuance.md
  producao-codex-cli.md
  sinais-de-texto-ia.md
  tooltips.md
  verbete-glossario.md
scripts/
  validador-editorial.exemplo.json
  validar_conteudo.py
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `marca.nome` | Empresa Exemplo |
| `marca.tom_de_voz` | ex.: direto e próximo; técnico e sóbrio; divertido |
| `marca.palavras_evitar` | termos que a marca não usa |
| `marca.config_visual` | caminho do `marca.json` (paleta, fontes, logo) |
| `marca.autor_nome` | ver `references/contexto-do-projeto.md` da skill |
| `marca.autor_cargo` | ver `references/contexto-do-projeto.md` da skill |
| `marca.autor_url` | ver `references/contexto-do-projeto.md` da skill |
| `marca.autor_perfil_social` | ver `references/contexto-do-projeto.md` da skill |
| `mercado.idioma` | ex.: pt-BR, pt-PT, es-MX, en-US |
| `mercado.paises` | ex.: Brasil; Portugal; México; Estados Unidos |
| `publico.principal` | quem compra/usa, em uma frase |
| `publico.nivel` | iniciante, intermediário, avançado |
| `canais.cms` | ex.: WordPress, Webflow, Ghost, Shopify, site estático |
| `canais.cms_conector` | nome do conector MCP ou API do CMS, se houver |
| `canais.prefixo_css` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.aprovacao` | quem aprova antes de publicar |
| `operacao.regras_do_projeto` | arquivo de regras/guardrails do projeto, se houver |
| `operacao.repositorio_ativos` | onde ficam imagens, vídeos, sons (ver `ATIVOS_DIR`) |
| `editorial.formatos` | ver `references/contexto-do-projeto.md` da skill |
| `editorial.tipos_de_conteudo` | ver `references/contexto-do-projeto.md` da skill |
| `editorial.categorias` | ver `references/contexto-do-projeto.md` da skill |
| `editorial.exemplos_de_referencia` | ver `references/contexto-do-projeto.md` da skill |
| `editorial.validador_config` | ver `references/contexto-do-projeto.md` da skill |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

| Variável | Obrigatória | Segredo | Para que serve | Como preencher |
| --- | --- | --- | --- | --- |
| `MARCA_CONFIG` | não | não | Caminho do `marca.json` (paleta, fontes, logo). | padrão $PROJETO_RAIZ/marca.json |
| `PROJETO_RAIZ` | não | não | Raiz do seu projeto. | padrão: diretório atual Ex.: `~/meu-projeto`. |
| `SITE_URL` | não | não | domínio próprio, para contar links internos | ou dominios_proprios no JSON ou campo site do marca.json Ex.: `https://exemplo.com`. |
| `VALIDADOR_CONFIG` | não | não | caminho do JSON de regras do validador | padrão $PROJETO_RAIZ/validador-editorial.json; sem arquivo, regras neutras |

## Identidade visual (`marca.json`)

Os scripts e modelos visuais leem cores, fontes e logo do `marca.json` (caminho em `MARCA_CONFIG`; padrão
`marca.json` na raiz do projeto). Sem ele, usam uma paleta neutra e avisam. Partida: `marca.exemplo.json`
deste repositório. Para criar a identidade do zero, use a skill
[`identidade-de-marca`](https://github.com/clubmartech/skill-identidade-de-marca).

## Requisitos

**Programas de linha de comando**

- `codex` — `npm i -g @openai/codex` e `codex login`
- `wp` — wp-cli no servidor (acesso por SSH)

**Python 3.10+** — os scripts usam só a biblioteca padrão.

## Instalação

```bash
gh repo clone clubmartech/skill-redacao-editorial
cd skill-redacao-editorial
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Em terminal interativo, o `instalar.sh` pergunta cada variável do `.env.example` e grava em
`~/.config/skills/skills.env` (permissão 600); as chaves de API que os scripts sabem ler do Keychain do macOS
podem ir para lá. Para carregar as variáveis em todo terminal:

```bash
echo '[ -f "$HOME/.config/skills/skills.env" ] && source "$HOME/.config/skills/skills.env"' >> ~/.zshrc
```

Prefere à mão? `cp .env.example .env`, preencha e rode `set -a; source .env; set +a` antes dos scripts.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `redacao-editorial` (no Claude Code, `/skills` lista as instaladas).
3. Rode um script com `--help` para conferir dependências e variáveis antes do uso real.

## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`acervo-de-midia`](https://github.com/clubmartech/skill-acervo-de-midia)
- [`acervo-do-curso`](https://github.com/clubmartech/skill-acervo-do-curso)
- [`identidade-de-marca`](https://github.com/clubmartech/skill-identidade-de-marca)
- [`imagens-de-destaque`](https://github.com/clubmartech/skill-imagens-de-destaque)
- [`infograficos`](https://github.com/clubmartech/skill-infograficos)
- [`noticias-automacao`](https://github.com/clubmartech/skill-noticias-automacao)
- [`producao-de-video`](https://github.com/clubmartech/skill-producao-de-video)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`seo-e-geo`](https://github.com/clubmartech/skill-seo-e-geo)
- [`site-wordpress`](https://github.com/clubmartech/skill-site-wordpress)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
