# Critério anti-slop: esforço, dono e ganho para quem lê

Vale para toda peça de conteúdo e copy: artigo, verbete, notícia, aula, e-mail, newsletter, post, roteiro, página de vendas e anúncio. Complementa o catálogo de [`sinais-de-texto-ia.md`](sinais-de-texto-ia.md), que trata do **estilo**; este documento trata do **custo e da responsabilidade**. Um texto pode passar limpo pelo catálogo e continuar sendo slop.

## 1. Definição

**Slop é quando quem produz coloca menos esforço numa peça do que pede a quem lê para entendê-la.** Usar IA não torna, por si só, uma peça slop. Slop aparece quando alguém repassa o que foi gerado sem assumir a qualidade nem a experiência de quem vai ler. Gosto pessoal não é critério de slop; falta de dono é.

O custo de gerar caiu perto de zero; o custo de ler, revisar e decidir continua o mesmo e se multiplica por cada pessoa que recebe. No marketing, quem paga essa conta é o cliente, que não pediu para ler nada.

## 2. Seis critérios de produção

| # | Critério | Como aplicar na peça |
|---|---|---|
| 1 | **Pronto é o que muda para quem lê** | O critério de pronto é o que a peça muda para quem recebe (dúvida resolvida, decisão apoiada, ação). Volume publicado não é critério de qualidade nem de pronto. |
| 2 | **Entender antes de gerar** | Antes do rascunho: público, problema e o que já foi publicado sobre o tema (duplicidade). Sem isso, não gerar. |
| 3 | **Algo que só a marca poderia escrever** | Toda peça leva pelo menos um elemento que só a marca poderia ter: dado próprio, caso real, posição assumida, exemplo do acervo. |
| 4 | **Com IA tem de sair melhor, não só mais barato** | A versão com IA precisa sair melhor que a sem IA, além de mais barata. Se só ficou mais rápida, revisar antes de entregar. |
| 5 | **Erro repetido se corrige no sistema** | Erro que volta vira checagem: regra no validador, item de checklist, ajuste no template ou no briefing. Corrigir peça por peça o mesmo erro é sinal de sistema quebrado. |
| 6 | **Contexto conferido** | O slop se acumula: briefing, base de conhecimento, notas de CRM e documentos usados como contexto por agentes são lidos e copiados pelo próximo texto. Material que entra como contexto foi conferido por alguém, com data. |

## 3. Teste antes de entregar

Três perguntas, em toda peça, antes de passar para revisão humana:

1. **Tem dono?** Uma pessoa (ou a marca, com quem responde por ela) assume a peça se um leitor questionar. Peça que ninguém quer assinar não sai.
2. **Tem algo próprio?** Trocar o nome da marca pelo de um concorrente quebra alguma frase. Se não quebra, a peça é portátil: falta o elemento do critério 3.
3. **Quem lê sai com mais do que gastou?** O tempo que a peça pede é compatível com o que ela entrega. Se não, cortar antes de aumentar.

Falhou em uma: a peça volta ao redator com o motivo. Não se corrige trocando palavras: corrige-se com fato, fonte, caso ou corte.

**Conta da assimetria** (peças recorrentes e de grande alcance: newsletter, disparo para a base, série de posts): tempo de decisão investido na peça × (tempo de leitura × número de pessoas que recebem). Quando a segunda conta é muito maior e a peça não traz algo próprio, reduzir volume ou frequência antes de produzir mais.

## 4. Revisão na medida do risco

**Texto e imagem gerados por IA passam por revisão humana antes de publicar.** O risco define a **profundidade** da revisão, nunca a dispensa em peça pública.

| Faixa | O que entra | Revisão |
|---|---|---|
| **Completa** | anúncio, página de vendas, preço, promessa, oferta, dado de cliente, depoimento, peça que fala em nome de alguém, notícia sobre tema polêmico | leitura integral por humano + checagem de cada fato na fonte + validador quando houver |
| **Padrão** | artigo, verbete, notícia, e-mail, newsletter, post de rede | leitura integral por humano + validador + revisor editorial quando houver |
| **Por critério de descarte** | variações de criativo em teste A/B | regra escrita antes do teste: o que sai do ar, quando e por qual métrica; cada variação passa pelo menos pelo teste da §3 |
| **Interna, com dono** | rascunho, exploração, briefing de trabalho que não sai do time | sem revisão formal, mas com dono nomeado; vira contexto de agente só depois de conferido (critério 6) |

Fluxo automático que publica sem leitura humana prévia só existe por decisão registrada do responsável (`operacao.aprovacao`) e precisa de amostragem posterior registrada; este documento não cria nem autoriza fluxo novo desse tipo.

## 5. Métrica

Medir o que a peça mudou, não o que saiu da produção: leitura útil, resposta, clique qualificado, lead, oportunidade, venda, retenção. Meta de volume (peças por dia, artigos por mês) não entra como critério de pronto nem como argumento para pular revisão. Quando volume for meta de operação, registrar ao lado o indicador de resultado que ele deveria mover.

## 6. Declarar o uso de IA

Internamente, toda peça diz se teve agente na produção e em quê (pesquisa, rascunho, imagem, revisão), no briefing, no handoff ou no `meta.json`. Isso orienta onde a revisão olha primeiro. A declaração pública ao leitor segue as regras da marca, de cada plataforma e da lei do mercado (`mercado.paises`).

## Fontes

Critério próprio desta skill, elaborado para marketing e conteúdo: definição de slop como assimetria de esforço, valores, premissas de acúmulo, revisão por risco, dono e melhoria do sistema. Não define indicador nem quanto revisar.
