# Elementos estilizados padrão

Guia de marcação e de estilo para componentes editoriais ricos dentro do contêiner de texto do site (aqui `.ed-prose`; o prefixo de classe `ed-` é o padrão deste texto e pode ser trocado por `canais.prefixo_css`). A **marcação** abaixo vale em qualquer projeto; os **valores visuais** (cores, fonte) vêm do `marca.json` do projeto: onde aparece `primária`, `secundária`, `fundo` ou `texto`, use `cores.primaria`, `cores.secundaria`, `cores.fundo` e `cores.texto`, e a fonte de `fontes.texto`. Sem `marca.json`, a paleta neutra padrão é primária `#2563EB`, secundária `#0F172A`, fundo `#FFFFFF`, texto `#111827`. O estilo é carregado pelo tema ou por um plugin do projeto; se o seu projeto não tiver um, entregue o CSS mínimo equivalente.

---

## 1. Tabelas comparativas e analíticas (`table`)

Toda tabela inserida em um artigo deve ficar dentro de um contêiner acessível de rolagem (`.ed-table-scroll`), para rolar na horizontal no celular sem quebrar o layout da página.

### Regras de marcação

* Markdown padrão de tabela com cabeçalho (`| Coluna 1 | Coluna 2 |`) e linha divisória (`| :--- | :--- |`).
* Todo artigo deve conter **pelo menos 1 tabela comparativa** estruturada.

### Estilo sugerido

* **Cabeçalho (`th`):** fundo na secundária (escura), texto branco, peso 600, borda inferior de destaque na primária (`2px`).
* **Células (`td`):** espaçamento interno `14px 18px`, fonte do texto, borda inferior sutil.
* **Zebra:** linhas pares com fundo levemente diferente do fundo; **hover** com tom claro da primária.
* **Contêiner:** borda arredondada (`12px`), sombra leve e foco por teclado acessível.

---

## 2. Tooltips editoriais de termos técnicos (`.ed-tip`)

Explicam termos em outro idioma, siglas ou jargões de negócio sem interromper a leitura. Método completo em [`tooltips.md`](tooltips.md).

### Regras de marcação

```html
<span class="ed-tip" tabindex="0" data-tip="Explicação concisa do termo técnico entre 60 e 170 caracteres.">termo</span>
```

* **Quantidade:** 4 a 8 por artigo; 2 a 4 por verbete ou notícia. Só na **primeira** ocorrência. Nunca em títulos, tabelas, links ou legendas.

### Estilo sugerido

* No texto: sublinhado pontilhado na primária, cursor `help`.
* Cartão flutuante: fundo escuro, borda esquerda de `3px` na primária, cantos de `10px`, texto claro de 14–15 px e sombra suave. Acessível por teclado (Tab + Enter/Espaço) e por toque.

---

## 3. Blocos de código e monospace (`pre`, `code`)

* **Inline:** crases simples `` `comando` ``. **Bloco:** cercas triplas com a linguagem (ex.: ```` ```bash ````).
* Estilo sugerido: inline como pílula em tom claro da primária; bloco como cartão escuro com borda esquerda de `4px` na primária, cantos de `12px`, rolagem horizontal independente e proteção de quebra de linha.

---

## 4. Citações e caixas de destaque (`blockquote`)

Para conclusões-chave, hipóteses analíticas, citações de mercado e a caixa de nuance (ver [`nuance.md`](nuance.md)).

```markdown
> Conclusão ou recomendação crítica que sintetiza o aprendizado da seção.
```

Estilo sugerido: fundo suave, borda esquerda de `4px` na primária, cantos arredondados à direita, texto em itálico.

---

## 5. Listas (`ul`, `ol`, `li`)

Marcadores na primária; números em tom escuro da primária com peso 600; espaçamento de `0.65rem` entre itens e altura de linha `1.7`.

---

## 6. Divisórias horizontais (`hr`)

Só para separar blocos de conteúdo dentro de uma mesma seção. Todo título H2 e H3 já traz a própria linha ou espaço, então a divisória **não** entra: em sequência com outra divisória, logo antes ou depois de um título H2 ou H3, nem no começo ou no fim do conteúdo (o tema deve descartar esses casos automaticamente; se não descartar, não escreva). Na escrita, não insira `<hr />` entre seções nem entre passos com título.

Estilo sugerido: gradiente suave sem linha dura (`transparent → primária → transparent`, `1px`, margem `3rem 0`, opacidade `0.6`).

---

## 7. Seção de referências e fontes primárias (`.ed-editorial-references`)

Quando o tema gera o bloco de referências no rodapé a partir do campo de fontes do conteúdo (`link-sources`, repeater do CMS), o texto não repete a lista. Estilo sugerido: cartão com borda neutra e acento lateral de `4px` na primária, fundo claro, cantos de `12px`, título institucional ("Consulte as referências na íntegra nos links:") e grade responsiva de links.

---

## 8. Marcação dos blocos do Gutenberg (o que o editor aceita)

O corpo gravado no WordPress é feito de blocos nativos. O editor só aceita um bloco quando o HTML gravado é **idêntico** ao que a função `save()` daquele bloco gera a partir dos atributos do comentário ([fonte: `packages/block-library/src/<bloco>/save.js` no repositório do Gutenberg](https://github.com/WordPress/gutenberg/tree/trunk/packages/block-library/src)). Qualquer diferença vira "Este bloco contém conteúdo inesperado ou inválido". O site mostra normal, mas quem abrir o post no editor vê o aviso, e um "Tentar restaurar" mal feito pode apagar conteúdo. Uma varredura de um acervo grande já achou o defeito na grande maioria dos posts escritos à mão, por isso vale conferir sempre.

Classes e atributos de exibição (classes de imagem e de tabela do tema, `tabindex`, `role`, `aria-label` da tabela, `loading`) são acrescentados **na renderização** pelo tema ou por um plugin do projeto (filtro `render_block`). Nunca grave no conteúdo o HTML que o site renderiza.

| Bloco | Grave assim | Erro que já apareceu |
| --- | --- | --- |
| `core/image` | `<!-- wp:image {"id":N,"sizeSlug":"full","linkDestination":"none"} -->` + `<figure class="wp-block-image size-full"><img src="…" alt="…" class="wp-image-N"/><figcaption class="wp-element-caption">…</figcaption></figure>` | `width`, `height` ou `loading` no `<img>`; legenda sem `wp-element-caption`. Tamanho só por atributo `width`/`height` no comentário, e aí a figura ganha `is-resized` e o `<img>` um `style` |
| `core/table` | `<figure class="wp-block-table"><table class="has-fixed-layout"><thead><tr><th>…` (`scope` só se estiver nos atributos da célula) | `tabindex`, `role` ou `aria-label` gravados na figura |
| `core/heading` | nível diferente de 2 exige `{"level":3}` no comentário; `<h3 class="wp-block-heading">` | `<h3>` sem `level` (o editor espera `<h2>`); título sem classe; parágrafo dentro do bloco do título |
| `core/list` | `<!-- wp:list {"ordered":true} -->` para `<ol>`; cada item é um bloco `<!-- wp:list-item --><li>…</li><!-- /wp:list-item -->` | `<ol>` sem `ordered`; `<li>` sem o comentário do item |
| `core/quote` | `<blockquote class="wp-block-quote">` com cada parágrafo como bloco `<!-- wp:paragraph -->` dentro | `<p>` solto dentro da citação |
| `core/code` | `<pre class="wp-block-code"><code>…</code></pre>`, com `[` como `&#91;` (o `]` fica literal) | `class="language-…"` no `<code>` |
| `core/separator` | `<!-- wp:separator --><hr class="wp-block-separator has-alpha-channel-opacity"/><!-- /wp:separator -->` | comentário de abertura duplicado ou sem fechamento |
| `core/group`, `core/button` | só pelo editor ou por `wp.blocks.serialize()` (o `style` é serializado num formato próprio: `padding-top`, `has-custom-font-size`) | estilo escrito à mão |

Como garantir:

- **Gerar, não escrever à mão.** Para bloco com atributos, monte a marcação pelo `wp.blocks.serialize(wp.blocks.createBlock(nome, atributos, internos))` numa aba do wp-admin, ou copie de um post salvo pelo editor. Em scripts de rodada automática, use uma função única que grave a imagem no formato da tabela.
- **Conferir antes de dar por pronto:** numa aba do editor, `wp.blocks.parse(conteúdo)` e checar que todo bloco, inclusive os internos, tem `isValid: true`. O `validar_conteudo.py` acusa os padrões da tabela.
- **Corrigir bloco inválido:** recriar com os mesmos atributos (`createBlock`) quando o texto não muda; quando o HTML está fora da estrutura (citação, lista, título, pré-formatado), converter o `originalContent` com `wp.blocks.rawHandler`. Só grave se o texto e as mídias continuarem idênticos ao original, e guarde o conteúdo bruto antes. Em bloco contêiner (lista, grupo, citação) compare o bloco inteiro com os internos, não só o `originalContent`, que vem sem eles. Ao remontar o documento com `wp.blockSerializationDefaultParser`, trecho sem nome de bloco (espaço entre blocos, comentário HTML solto) volta como texto puro: `serializeRawBlock` nele grava `<!-- wp:undefined /-->`, que a guarda de texto não pega. Depois de gravar, procure `wp:undefined` e `core/missing` além do `isValid`.
