# Artigo de blog

Conteúdo evergreen que ensina um conceito, um processo ou uma decisão — não um fato datado (isso é notícia) nem uma definição curta (isso é verbete). É o formato mais longo e mais argumentativo dos três: o objetivo não é só informar, é mudar como o leitor decide alguma coisa depois de ler.

**Exemplo de referência para ler inteiro antes de escrever**: o artigo mais bem estruturado já publicado pelo projeto (`editorial.exemplos_de_referencia`). Ele mostra todos os padrões abaixo em ação real, incluindo os links internos, a tabela comparativa e o fechamento com ação concreta. Sem exemplo, use os padrões desta referência.

## Tamanho e estrutura

- **1.600–2.100 palavras de texto puro** (sem contar tags HTML — ver o comando de contagem no SKILL.md principal). Abaixo de 1.600 o artigo fica raso demais para competir com o resto do acervo; acima de 2.100 geralmente é sinal de que o tema devia ter sido dividido em dois artigos ligados por link interno.
- **6–8 H2** — cada um cobrindo uma faceta distinta do tema, não uma subdivisão arbitrária. Se um H2 tem menos de 100 palavras de conteúdo, provavelmente devia ser fundido com o anterior ou seguinte.
- **Pelo menos 1 tabela comparativa** em algum ponto do artigo — quase todo tema técnico tem um "A vs B" ou um "quando usar cada abordagem" que vira tabela naturalmente. Se o tema não tem nenhuma comparação binária ou multi-opção, considere se ele realmente comporta 1.600+ palavras.
- **4–8 links internos** para outros artigos ou verbetes do próprio site (caminhos conforme `editorial.tipos_de_conteudo`, ex.: `/blog/slug/`, `/glossario/slug/`), inseridos no meio de frases como parte natural da leitura, nunca como lista de "veja também" ao final. Antes de escrever, levante quais posts do acervo já existem sobre temas adjacentes — um artigo com poucos destinos de link fica preso no piso de referências, um com muitos fica mais rico e ajuda o SEO interno do site.

## Imagens internas, tabelas e componentes do artigo

- O formato da mídia interna (gráfico pelo tipo de número, mapa, print, ilustração gerada, embed de vídeo e podcast) sai de [`midia-interna.md`](midia-interna.md); o teto abaixo vale para os visuais, e o artigo admite ainda um embed.
- Antes de criar imagem interna, aplicar `infograficos`, importar seu script base e abrir o arquétipo pertinente. Escolher a relação visual pela dúvida da seção; não repetir uma grade genérica de caixas em todos os temas. Fonte, logo, paleta, pesos e renderização seguem a identidade vigente (`marca.json`).
- Máximo de uma imagem interna por 700 palavras completas: teto = piso(palavras / 700), incluindo as existentes. Manter pelo menos 700 palavras entre inserções. É limite, não meta: artigos de 1.600–2.099 palavras admitem no máximo duas; não acrescentar uma terceira para pontuar em SEO.
- Inserir o visual junto da explicação correspondente, com alt específico, legenda e fonte ou identificação de proposta/exemplo quando pertinente. Não usar assinatura textual em lugar do logo oficial nem rasterizar texto com fonte de fallback.
- Aplicar classes Gutenberg e componente responsivo de tabela conforme [contexto do projeto](contexto-do-projeto.md#corpo-em-html-do-editor-limpo-nunca-markdown-puro). Cabeçalho acessível, contêiner de rolagem e leitura móvel entram na conferência.
- Atualização preserva IDs, URLs e fatos. Conferir a fonte atual e a página pública; acrescentar classes e contêineres não autoriza alterar tema ou plugins.

## O esqueleto que funciona

Não é uma fórmula rígida como o glossário, mas o padrão que se repete nos artigos bem avaliados:

1. **Abertura sem H2** (2-3 parágrafos): define o termo/conceito com uma frase direta, imediatamente segue com uma **analogia do mundo físico** (não um case de empresa) que torna o conceito abstrato tangível, e fecha dizendo o que o artigo vai cobrir.
2. **H2 "por que isso importa" ou equivalente**: conecta o conceito técnico a uma dor ou decisão real do público do projeto (`publico.principal`) — não continue explicando o conceito em si, mostre a consequência de não entendê-lo.
3. **H2s centrais** (a maioria dos 6-8): cada um aprofunda uma faceta — como funciona, onde aparece na prática, o erro comum, a tabela comparativa, o que perguntar a um fornecedor ou dev. A ordem varia por tema, mas cada H2 deve terminar dizendo algo que o leitor pode fazer ou perguntar com essa informação, não só descrever.
4. **H2 final "Próximos passos para..."**: sempre a última seção, sempre com uma ação concreta e específica que o leitor pode fazer hoje — não um resumo do artigo. "Escolha a integração de maior volume da sua stack e pergunte ao time técnico se ela usa X" é uma ação; "em resumo, X é importante" não é.

## O que faz um artigo soar como o acervo do projeto, não como um resumo genérico

- **A pergunta que a informação habilita.** Depois de explicar um mecanismo técnico, o artigo quase sempre termina a seção com a pergunta exata que o leitor agora pode fazer a um fornecedor, um dev ou uma agência — em itálico, entre aspas, como fala direta. Isso transforma conhecimento passivo em ferramenta de conversa.
- **Nomear o sintoma antes da causa.** Em vez de "a paginação por offset degrada com o volume", o texto abre com "exportar 500 contatos é instantâneo, exportar 500 mil trava" — o sintoma reconhecível vem primeiro, a explicação técnica depois.
- **Um alerta de limite ou custo escondido**, normalmente perto do fim, antes do fechamento — o que a técnica NÃO resolve, ou o preço que se paga por ela. Um artigo que só lista vantagens de uma abordagem soa como material de venda, não como conteúdo editorial independente.
- **Comparar com um caso real de escala quando existir um bom** (uma empresa conhecida do setor do projeto) — mas só quando a comparação ilumina algo específico do mecanismo, não como enfeite de autoridade.

## Frontmatter específico de artigo

```yaml
titulo: 'Título como H1/<title>, geralmente com dois-pontos separando gancho e especificidade'
tipo: artigo
site: <slug da marca>
slug: slug-descritivo-do-tema
status: draft
modificado: 'YYYY-MM-DDTHH:MM:SS'
description: 'Resumo de 2-3 frases que funciona como meta description'
autor: <marca.autor_nome>
autor_cargo: <marca.autor_cargo>
autor_url: <marca.autor_url>
autor_perfil_social: <marca.autor_perfil_social>
focus_keyword: expressão foco de SEO, geralmente o nome do tema central
```

**A keyword decide a nota de SEO.** Escolha na pauta: 2 a 4 palavras, o começo do tema do título, presente no slug e no 1º parágrafo, e que caiba 1–2,5% do texto sem soar repetida (num artigo de 1.800 palavras, ~20 usos da expressão inteira). Keyword de 5+ palavras ou que não aparece no texto derruba a nota e nenhuma edição compensa. Critérios completos: `seo-e-geo/references/nota-rank-math.md`, se o projeto usa plugin de SEO com nota.

Quando o artigo está expandindo um post já publicado (ver "Atualizar em vez de duplicar" no SKILL.md principal), inclua também `id`, `slug` e `url` exatamente como estão no post existente.
