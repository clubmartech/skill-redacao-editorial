---
name: redacao-editorial
description: >-
  Escrever, pesquisar e preparar artigo, verbete ou notícia no formato editorial do projeto,
  com fontes verificadas, autoria, HTML limpo, revisão e atualização sem duplicatas.
  Usa produção local pelo Codex CLI com pesquisa web ao vivo quando autorizada, preservando
  briefing e evidências antes do envio ao CMS. Use para "cria conteúdo", "redige artigo",
  "pesquisa atualizada", "conteúdo via Codex CLI" ou "expande esse post".
  NÃO use para peça visual, copy de anúncio (`copywriting`) nem auditoria de texto pronto
  (agente revisor).
license: MIT
metadata:
  author: "Dionatha Rodrigues - Club Martech"
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

## Antes de começar: contexto do projeto

Esta skill se adapta ao seu negócio pelo arquivo de contexto do projeto (`CONTEXTO-DO-PROJETO.md` na raiz
do projeto, ou o caminho em `CONTEXTO_PROJETO`). Campos que ela usa: `marca.nome`, `marca.tom_de_voz`,
`marca.palavras_evitar`, `marca.config_visual`, `marca.autor_nome`, `marca.autor_cargo`, `marca.autor_url`,
`marca.autor_perfil_social`, `mercado.idioma`, `mercado.paises`, `publico.principal`, `canais.cms`,
`canais.cms_conector`, `operacao.aprovacao`, `operacao.regras_do_projeto`, `editorial.formatos`,
`editorial.tipos_de_conteudo`, `editorial.categorias`, `editorial.exemplos_de_referencia`.
Se o arquivo não existir ou faltar um campo necessário, pergunte ao usuário só o que faltar para a tarefa
atual e ofereça gravar no arquivo (modelo em `references/contexto-do-projeto.md`). Nunca invente valores.

# Redação editorial — parecer que saiu do mesmo acervo

Cada formato tem estrutura própria, testada em produção, com bugs conhecidos e regras que só existem porque alguém já errou. Esta skill faz qualquer texto novo parecer do mesmo acervo, não de um gerador genérico.

## Decida o formato antes de escrever

| Formato | Quando | Referência |
| --- | --- | --- |
| **Artigo** | evergreen, aprofundado, ensina conceito ou processo | [`references/artigo-blog.md`](references/artigo-blog.md) |
| **Verbete** | definição curta e estruturada de termo | [`references/verbete-glossario.md`](references/verbete-glossario.md) |
| **Notícia** | fato datado, ancorado em fonte externa, relevância curta | [`references/noticia.md`](references/noticia.md) |

Não está claro qual? Pergunte — formato errado produz texto no tamanho errado e sem o que leitor e buscador esperam daquela página.

## O que os três têm em comum

- **Frontmatter no topo**, nunca resíduo de exportação do editor visual. Autoria fixa do projeto (`marca.autor_*`); `id`, `slug` e `url` só quando o post já existe. Data histórica só com pedido explícito (reposiciona o post na cronologia).
- **Corpo em HTML limpo do editor**, nunca Markdown puro; sem `<h1>` no corpo (o título vem do campo próprio).
- **Tom do texto escrito** (ponto de partida; o `marca.tom_de_voz` manda): direto e casual, sem gíria, "você" (ou o tratamento da sua variante do português), sem emoji, **abre com analogia concreta do mundo físico** antes da definição técnica, nega com moderação para definir por contraste, **nomeia o erro comum e o corrige**, fecha com ação concreta, sem travessão como muleta. A fala das aulas não é a voz do texto publicado. Ler um artigo de referência inteiro ajuda mais que a lista de regras.
- **Alegação forte carrega a própria nuance.** Número de fornecedor, benchmark de quem vende, comparação entre ferramentas e promessa de ganho vêm seguidos, no mesmo lugar, do que os enfraquece — quem mediu, com que régua, o que ficou de fora. Seção de limitações no fim não conta: no fim ninguém lê. A caixa não leva rótulo ("Nuance."). Como escrever: [`references/nuance.md`](references/nuance.md).
- **Mídia interna escolhida pela informação**, não por hábito: infográfico, gráfico pelo tipo de número, mapa, print oficial, ilustração gerada ou embed de vídeo, podcast e post, com teto por formato: [`references/midia-interna.md`](references/midia-interna.md).
- **Termo técnico ganha tooltip** na primeira ocorrência (jargão em inglês, sigla, termo contábil, jurídico ou estatístico), com explicação curta e sem alegação nova: [`references/tooltips.md`](references/tooltips.md).

## Sinais de texto de IA antes de entregar

Escreva sem os padrões do catálogo [`references/sinais-de-texto-ia.md`](references/sinais-de-texto-ia.md): ênfase inflada ("marcou um momento decisivo"), atribuição vaga ("estudos mostram"), cópula evitada ("serve como"), paralelismo negativo ("não é só X, é Y"), fecho-resumo e sinônimo pomposo. Na seção de vazamentos, nenhuma frase de chat, placeholder ou rastro de ferramenta chega ao texto publicado: é o único grupo que bloqueia a publicação. Os demais se corrigem com fato, fonte ou caso específico, nunca trocando uma palavra por outra.

## Critério anti-slop antes de entregar

O catálogo acima trata do estilo; slop é custo e responsabilidade. Uma peça é slop quando quem produz coloca menos esforço nela do que pede a quem lê, e usar IA não decide isso sozinho. Antes de passar para a revisão humana, a peça responde sim às três perguntas: **tem dono** que responde por ela, **tem algo próprio** (dado, caso, posição ou exemplo que um concorrente não teria) e **quem lê sai com mais do que gastou**. Falhou: volta com o motivo e se corrige com fato, fonte, caso ou corte. A profundidade da revisão segue a faixa de risco da peça, sem dispensar a revisão humana de conteúdo público; volume publicado nunca é critério de pronto; erro que volta vira checagem no validador ou no checklist. Premissas, faixas de risco e conta da assimetria: [critério anti-slop](references/criterio-anti-slop.md).

## Conferência visual e estrutural antes do envio

Ao criar ou atualizar um artigo, abrir a referência do formato e as convenções de HTML do contexto do projeto. Tabelas, títulos, listas, imagens, legendas e navegação reutilizam os componentes editoriais existentes. HTML válido e texto correto não comprovam aderência ao formato publicado.

Imagem interna exige `infograficos`, seu script base e a referência do arquétipo escolhido, além da direção vigente de imagens internas. Não substituir esses componentes por caixas e setas desenhadas do zero. Conferir fonte carregada, logo oficial, relação explicada, densidade e posição na seção. Thumbnail e imagem interna têm funções diferentes.

A quantidade de mídia vem da necessidade editorial e do teto vigente, nunca de uma meta de SEO. Se o analisador recomendar mais imagens que o permitido, manter o teto e registrar a pontuação parcial. Conferir o artigo renderizado em desktop e móvel antes de declarar pronto.

## Produção local pelo Codex CLI

Quando autorizado, o Codex CLI pode pesquisar fontes atuais e redigir os arquivos locais,
inclusive como alternativa a um executor indisponível. Use pesquisa web **ao vivo**, registre
URLs, datas e o escopo realmente consultado; conhecimento prévio e metadados não equivalem
a leitura da fonte. Confira o modelo disponível e as opções da CLI instalada antes do lote.

O fluxo é briefing e inventário → pesquisa atualizada → texto e metadados locais → revisão
→ validação → envio ao CMS por SSH ou MCP → releitura. Arquivos gerados, mensagens finais
e término do processo não provam conclusão: confira todos os itens do inventário. Preserve
IDs, slugs, histórico e restrições já autorizadas, incluindo imagens pausadas. Pesquisa web
não amplia permissão para publicar.

Receita, divisão de propriedade, evidências e retomada:
[`references/producao-codex-cli.md`](references/producao-codex-cli.md).

## Antes de escrever: duplicidade

Busca fulltext de CMS é frouxa. Para cada tema, busque com (a) o termo técnico, (b) a tradução, (c) um sinônimo de mercado, e julgue pelo **título** se o resultado trata do tema central. Cobertura parcial → decida com o usuário: expandir o existente, ângulo diferenciado ou pular.

A mesma busca dá os **posts afetados** da nota de impacto (notícia ou artigo com fato novo, quando o projeto usa o índice de impacto): guarde os que têm o tema como assunto central e ainda não tratam do fato, e complete com a sugestão do mecanismo de alertas do CMS depois de criar o post.

## Antes de publicar: formatação e tamanho

Dois greps: tag HTML quebrada em duas linhas e link Markdown aninhado. Contagem de palavras de **texto puro** (sem tags) — `wc -w` no bruto infla. **Nota do plugin de SEO acima do corte do projeto** (ex.: 80 no Rank Math; ignore se não há plugin com nota): keyword de 2–4 palavras no começo do título SEO, no slug, no 1º parágrafo, num H2 e no alt da imagem de destaque; densidade natural; mídia útil dentro do teto editorial; links internos e 1–2 fontes externas DoFollow. Tabela e ordem de correção na referência `nota-rank-math.md` da skill `seo-e-geo`. Ao melhorar conteúdo publicado, siga a premissa daquele conteúdo e pare no passo que chega ao corte.

**Validador antes de publicar (obrigatório):** `python3 scripts/validar_conteudo.py PASTA --buscar-fontes --fonte <texto da fonte lida>` (caminho relativo a esta skill; regras do projeto em `validador-editorial.json`, modelo em `scripts/validador-editorial.exemplo.json`) sobre a pasta com o corpo (`noticia.html` ou `conteudo.html`) e o `meta.json`. Ele cobra tamanho, voz, termos proibidos, estrutura, metadados, links 200, fontes (`link_sources`), categoria, tags, teto de mídia e, se ligada, nota de impacto, e confere se cada número e data do texto aparece numa fonte lida. Fonte bloqueada a robô: leia no navegador e passe o texto em `--fonte`. Cálculo próprio vai declarado em `meta.json` → `calculos`; post do site usado como fonte, em `fontes_internas`. FALHA impede publicar; cada CONFERIR é lido por alguém antes de seguir. Achado não prova que é o mesmo fato: número decimal só em tabela de fonte longa sai marcado como possível coincidência.

## Publicar

1. Slug livre (`count` com status `any` = 0). 2. `dry_run` primeiro, sempre. 3. Sem H1 no `content`. 4. **Confirme `status` com o usuário** — `draft` por padrão. 5. Depois de criar, injete keyword e meta description. 6. Notícia grava os campos próprios do tipo. 7. **Nota de impacto** em notícia e artigo (se o projeto usa o índice, `noticias.impacto`): `impacto_nota` (1 a 10), `impacto_motivo` (nível do fato + ajustes) e `impacto_posts` (IDs), também no `meta.json` como `impacto` para o validador. Artigo sem fato novo leva 1. Nota 6 ou mais abre alerta nos posts; 8 ou mais insere a caixa "Atualização" em post publicado e precisa ser citada ao usuário. Régua e fluxo: [`indice-de-impacto.md`](../noticias-automacao/references/indice-de-impacto.md).

## Atualizar em vez de duplicar

Tema com artigo raso ou desatualizado: **expanda preservando `id`, `slug` e `url`** — evita duplicata e canibalização. Confira o estado real no CMS antes de editar; export local pode estar atrás.

**Post com alerta de atualização.** Antes de editar qualquer post, veja se ele está na fila de revisão do mecanismo de alertas do projeto (se houver). Se estiver, a revisão faz parte da edição:

1. Abra cada notícia ou artigo de origem do alerta e leia a fonte primária citada nele.
2. Integre o fato à seção do post que ele muda (não só no topo), com data e fonte, e corrija o que ficou errado; fato que não muda nada no post também se registra, para fechar o alerta com motivo.
3. Caixa automática ("Atualização em…"): mantenha como registro ou remova o bloco se o fato já estiver integrado no texto; nunca deixe caixa e texto se contradizendo.
4. Feche com "Marcar como revisado" no painel do CMS ou pelo comando equivalente do mecanismo de alertas. O aviso vira "Atualizado em dd/mm/aaaa após: …"; revisão sem o fato integrado não fecha alerta.

## Direção e revisão criativa por modalidade

Associe promessa, mecanismo, prova e objeção às fontes vigentes. Em variações, nomeie a hipótese que muda; não confunda troca de adjetivo com teste. O argumento precisa continuar claro sem depender da imagem; fluência não comprova conversão.

Quando a tarefa exigir direção, continuidade ou avaliação criativa, consulte as habilidades criativas documentadas pelo projeto, se houver. Para câmera, luz e gesto, use as skills `fotografia`, `iluminacao` e `acao`, se instaladas, apenas quando necessárias.

## Referências

| Se a pergunta é… | Abra |
| --- | --- |
| estrutura, tamanho e exemplo de cada formato | os três arquivos de formato em [`references/`](references) |
| sinal de texto gerado por IA, placeholder, frase de chat ou rastro de ferramenta | [`references/sinais-de-texto-ia.md`](references/sinais-de-texto-ia.md) |
| qualificar alegação, número de fornecedor, comparação de ferramenta | [`references/nuance.md`](references/nuance.md) |
| explicar termo técnico com tooltip no corpo do texto | [`references/tooltips.md`](references/tooltips.md) |
| tabelas, tooltips, código, citações e elementos estilizados | [`references/elementos-estilizados.md`](references/elementos-estilizados.md) |
| produção local e pesquisa web ao vivo pelo Codex CLI | [`references/producao-codex-cli.md`](references/producao-codex-cli.md) |
| campos do contexto, autoria, frontmatter, HTML do editor, publicação no CMS, duplicidade e atualização | [`references/contexto-do-projeto.md`](references/contexto-do-projeto.md) |
| critério anti-slop: dono, algo próprio, revisão por risco | [`references/criterio-anti-slop.md`](references/criterio-anti-slop.md) |

## Finalidade, comportamento e evidência

Antes do rascunho, identifique problema/público, comportamento e decisão apoiada; ajuste profundidade e próxima ação à finalidade. Não force venda em conteúdo educativo nem estatísticas em toda peça. Dados externos precisam de origem, período, população e limite junto à alegação; números de palestra não viram benchmark ou prova de resultado. Reaproveite briefing e fontes vigentes.

## Consistência e autoria no trabalho

Ao reaproveitar conteúdo, registrar fonte, versão e núcleo factual preservado; adaptar abertura, profundidade e próxima ação ao leitor. Usar dúvidas e objeções documentadas para atualizar conteúdo. Conferir promessa, clareza e demonstração além do tom conversado; não fabricar experiência, emoção ou resultado para parecer humano.

## Conecta com

| Quando o trabalho for… | Vá para |
| --- | --- |
| Keyword-foco, duplicidade por busca, `llms.txt` | [`seo-e-geo`](../seo-e-geo/SKILL.md) |
| O que o curso ou material do projeto diz do tema | [`acervo-do-curso`](../acervo-do-curso/SKILL.md) |
| Capa | [`imagens-de-destaque`](../imagens-de-destaque/SKILL.md) |
| Operar o CMS | [`site-wordpress`](../site-wordpress/SKILL.md) |
| Auditar ou editar o mínimo para tirar marcas de IA preservando a voz do autor | `no-ai-slop` (modo detectar ou editar), se instalada |
| Passada completa de limpeza e depois devolver voz (inglês) | `anti-ai-slop-writing` e `human-mannerisms` |
| Runbook de notícias | [`noticias-automacao`](../noticias-automacao/SKILL.md) |

## Guard-rails

Escrever e preparar: livre. Publicar é ação visível ao público — confirme antes da criação real (não do dry-run), a menos que o usuário já tenha pedido publicação direta nesta conversa. Texto de IA passa por revisão humana.
