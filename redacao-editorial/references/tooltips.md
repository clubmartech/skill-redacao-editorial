# Tooltips — explicar o termo técnico sem interromper o texto

O público do projeto (`publico.principal`) nem sempre domina o jargão de vendas, dados,
contabilidade, direito ou estatística. Quando um termo assim aparece no meio do raciocínio, o
tooltip explica o termo sem tirar o leitor do parágrafo. Padrão opcional do site.

## Marcação

```html
<span class="ed-tip" tabindex="0" data-tip="Explicação curta do termo.">termo</span>
```

O estilo vem do tema ou de um plugin do projeto (prefixo de classe em `canais.prefixo_css`; `ed-` é o padrão deste texto), que só carrega o CSS nas
páginas cujo conteúdo tem `ed-tip`. Sem esse estilo, o tooltip não aparece: entregue o CSS junto ou use o recurso de dica nativo do seu tema. No computador, a explicação aparece com o mouse em cima; no
celular, o toque mostra a explicação no rodapé da tela. Não há CSS para escrever no post.

## O que marcar

- Jargão em inglês ou de especialidade (rotting, shelfware, holdout, upmarket), sigla técnica (DSO, CPQ, PTF, MRC),
  termo de economia, contabilidade, direito ou estatística (reconhecimento de receita, base legal,
  intervalo de confiança).
- 4 a 8 por artigo, 2 a 4 por verbete ou notícia. Só a **primeira** ocorrência, em `<p>` ou `<li>`.
- Nunca em título, link, legenda, tabela, `alt`, nem no termo-tema do próprio texto. Se a frase
  já explica o termo, não marque.

## A explicação (`data-tip`)

- 60 a 170 caracteres, uma ou duas frases, mesma voz do texto. Sem número, sem nome de empresa que
  não esteja no texto, sem opinião, sem aspas duplas e sem `<` `>`.
- Definição geral e correta. Se o texto define o termo a partir de uma fonte, a explicação segue a
  fonte. Se o termo é afirmação sem fonte no acervo, não marque: o tooltip não é lugar de alegação.

## Gravar sem perder a marcação

`tabindex` e `data-tip` só sobrevivem se quem grava tiver `unfiltered_html`. Pelo MCP, autenticado
como administrador, passa. Por wp-cli, defina o usuário administrador (`--user=<id do admin>`, ou `wp_set_current_user` num
`eval-file`) e passe o conteúdo por `wp_slash()` antes de `wp_update_post()`; sem
isso, o kses remove os atributos e o `wp_unslash` come barras do texto.
