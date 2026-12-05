# Nuance — a caixa que enfraquece a própria alegação

Todo texto que compara ferramenta, cita número de fornecedor ou promete ganho tem o mesmo ponto
de falha: a alegação forte fica sozinha na página. O leitor não tem como saber quem mediu, com
que régua, e o que ficou de fora. Ele confia ou não confia — e nenhuma das duas é aprender.

A **Nuance** conserta isso com um movimento só: a alegação forte é feita, e **imediatamente
abaixo dela**, no mesmo lugar, vem o que a enfraquece.

Não é seção de limitações no fim do artigo. No fim ninguém lê, e quem lê já decidiu.

---

## Quando é obrigatória

| Situação | Exemplo |
| --- | --- |
| **Número que saiu do fornecedor** | "193x mais rápido", "reduz o CAC em 40%" |
| **Benchmark feito por quem vende** | eval próprio, gabarito próprio, amostra própria |
| **Comparação entre duas ferramentas** | qualquer tabela "A × B" |
| **Promessa de ganho** | "economiza X horas por semana" |
| **Número próprio da marca** | dado de cliente, de tráfego, de conversão |

A última linha não é simetria de fachada. É o que dá direito às outras quatro.

## Quando não

Fato verificável sem intermediário (o preço está na página de preços), definição de conceito,
passo a passo de ferramenta. Nuance em toda frase vira ruído, e ruído treina o leitor a pular a
caixa justamente quando ela importa.

---

## O que entra

Quatro perguntas. A que tiver resposta, entra; a que não tiver, fica de fora.

1. **Quem mediu?** Fornecedor, terceiro independente, ou a própria marca.
2. **Contra qual régua?** Qual foi o gabarito, e quem o escolheu.
3. **O que não foi testado?** O recorte que ficou fora e que mudaria a conclusão.
4. **O que enviesa a favor?** O detalhe do desenho que favorece quem publicou.

## O que não entra

- **Disclaimer genérico.** "Resultados podem variar" não informa nada e ainda dá ares de
  responsabilidade. Se não há nuance concreta, não há caixa.
- **Elogio disfarçado.** "A única limitação é que é tão rápido que assusta" é publicidade com
  fantasia de honestidade, e o leitor percebe.
- **Recuo da alegação.** A caixa qualifica, não desdiz. Se o texto precisa desdizer, a alegação
  estava errada e o lugar de consertar é o parágrafo, não a caixa.

---

## Separe as duas pilhas

Antes da caixa vem uma escolha de estrutura, e ela vale para o artigo inteiro: **o que o leitor
consegue verificar sozinho** fica separado **do que é alegação de quem vende**.

> O preço está publicado: você confere em um clique. O ganho de produtividade saiu de um estudo
> pago pelo fornecedor: você não confere de jeito nenhum.

Duas listas, nomeadas, antes de qualquer tabela comparativa. É o movimento mais barato do texto
e o que mais muda a cabeça do leitor, porque ensina um critério que ele leva para o próximo
artigo, mesmo quando o artigo não é seu.

---

## A marcação

Gutenberg nativo, sem CSS novo:

```html
<!-- wp:quote -->
<blockquote class="wp-block-quote"><!-- wp:paragraph -->
<p>O número de 193x saiu de um benchmark criado pela própria empresa, com o gabarito escolhido
por ela. Eles avisam isso. Não foi reproduzido por ninguém de fora.</p>
<!-- /wp:paragraph --></blockquote>
<!-- /wp:quote -->
```

- **Sem rótulo.** A caixa não leva a palavra "Nuance" nem outro título: o estilo de citação já a
  separa do texto, e a primeira frase diz o que ela qualifica. Evite também o rótulo `<strong>Nuance.</strong>` em conteúdo já publicado.
- Um parágrafo. Passou de um, ou virou seção, ou a alegação é frágil demais para ficar no texto.
- Vem **logo depois** do parágrafo ou da tabela que ela qualifica. Nunca no fim da seção.
- "Nuance" também não abre título de seção ("Nuance operacional: …"): escreva só a afirmação.

---

## O tom, que é o de sempre

A Nuance é escrita na mesma voz do resto: direta, sem gíria, sem emoji, tratando o leitor por
"você". Ela **nomeia o erro comum** — que aqui é acreditar no número sem perguntar quem mediu —
e é exatamente por isso que ela pertence ao texto editorial e não é enfeite importado.

Contexto antes de ferramenta. A Nuance é o contexto que quase todo texto sobre ferramenta omite.

---

## De onde veio

Do post de lançamento da TypeSafe AI (setembro de 2026), que abre cada alegação forte com uma caixa
"Nuance" dizendo onde ela é fraca, e separa explicitamente "o que você pode verificar facilmente"
das "alegações mais ousadas". O formato foi adaptado; o conteúdo não tem relação com o original.
O rótulo do original foi abandonado (ver "A marcação").
