# Notícia

Ancorada num fato datado e numa fonte externa específica — o oposto do artigo evergreen, que não depende de nenhum evento recente para continuar fazendo sentido. Se o texto vai ficar desatualizado ou sem sentido em seis meses porque descreve um anúncio, uma mudança de produto ou uma decisão regulatória específica, é notícia, não artigo.

**Nota de maturidade deste formato**: diferente de artigo e verbete, notícia raramente tem um documento de linha editorial formal; o padrão abaixo foi reconstruído a partir da prática de produção e da leitura de exemplos reais. Trate como o padrão vigente, mas espere que ele evolua mais que os outros dois formatos. Os números (tamanho, tags, teto de mídia) são o padrão da skill: o projeto pode ajustá-los em `editorial.formatos`.

**Exemplos de referência**: as notícias já publicadas do projeto (`editorial.exemplos_de_referencia`): leia 2 ou 3 antes de escrever, porque o formato varia um pouco entre "Narrativa evolutiva" (a maioria) e "Notícia de produto" (mais raro).

## Tamanho

**600–800 palavras de texto puro** (padrão; ajuste em `editorial.formatos`). Bem mais curto que artigo e na mesma faixa do verbete: notícia informa rápido sobre um fato, com espaço para o que muda na operação do leitor. Abaixo de 600, falta contexto ou a lista acionável; acima de 800, o texto virou artigo.

## Mídia interna

Até **um visual** ligado ao fato central (infográfico, gráfico, mapa, print oficial) e até **um embed** da fonte oficial (vídeo, podcast ou post). Entra logo após a primeira lista. Notícia de evolução (abaixo) ganha mais até **dois visuais dentro do bloco "O que mudou"**. Escolha do formato, prints, embeds e teto: [`midia-interna.md`](midia-interna.md).

## Bloco obrigatório em notícia de evolução

Quando o fato é uma **nova versão ou evolução** de software, modelo de IA, plataforma, API, recurso ou produto (5.1 → 5.2, v2, "novo modelo", "atualização do recurso X"), a notícia traz o H2 **"O que mudou em relação a [versão anterior]"**, logo depois de "O que foi anunciado":

- **Lista curta do que melhorou ou mudou**, sempre com o número da fonte e a comparação explícita com a versão anterior: velocidade, preço, limites, contexto, benchmarks, recursos que entraram ou saíram, o que piorou. Mude itens da lista do anúncio para cá em vez de repeti-los, para caber nas 800 palavras.
- **Gráfico comparativo da evolução** (versão anterior × nova, barras agrupadas por métrica, escala a partir de zero), feito só com os números publicados pela fonte. Benchmark é declaração do fornecedor: a legenda diz isso.
- **Print oficial do benchmark** quando a empresa publica tabela ou gráfico na página do anúncio: captura própria da página pública, recorte fiel, crédito "Reprodução: NOME, DD/MM/AAAA" (regras de print em [`midia-interna.md`](midia-interna.md) §4).
- Se a fonte não comparar com a versão anterior, o bloco diz isso numa frase e mostra só o que mudou de recurso, sem inventar a comparação.
- No `meta.json`, `"evolucao": {"anterior": "nome da versão anterior", "nova": "nome da nova"}`; o validador exige o H2 e libera os dois visuais extras.

## O esqueleto — formato "Narrativa evolutiva" (o mais comum)

1. **Parágrafo de abertura sem H2** — gancho contextual sobre o fato, não um lide jornalístico clássico de "quem, o quê, quando, onde". Situa o leitor no que aconteceu antes de nomear a fonte.
2. **H2 "O que foi anunciado" / "O que muda exatamente"** — bullets com o fato central, sempre citando a fonte por nome dentro do texto: "Segundo [nome da fonte, linkado]:". Em nova versão de software ou modelo, segue-se o bloco "O que mudou em relação a…" (seção acima).
3. **H2 explicando por que isso importa para o público do projeto** (`publico.principal`: quem opera uma clínica, uma loja, um time de marketing…) — a ponte entre o fato de mercado/tecnologia e a aplicação prática. Esta seção faz, num parágrafo, o trabalho que um artigo faria no corpo inteiro.
4. **H2 com lista acionável** ("O que observar na sua operação", "O que fazer antes da data") — bullets com o início de cada item em `<strong>`.
5. **H2 opcional de contextualização** — quando o fato usa um termo ou conceito que o leitor pode não conhecer ("O que 'modelo aberto' significa na prática"), explicado rapidamente antes de voltar ao fato.
6. **H2 final fixo: "E agora?"** (ou variante "O que isso significa") — fechamento com leitura de consequência e tom de acompanhamento, não uma conclusão fechada — a notícia está aberta porque o fato ainda está se desdobrando.
7. **Sem bloco de referências no corpo, quando o tema monta o bloco sozinho.** Se o tema do site gera o fecho de referências a partir do campo de fontes (`link-sources`, abaixo), nunca escreva no corpo um fecho do tipo "Consulte as referências na íntegra nos links" nem uma lista de fontes no fim: aparece duplicado. Se o seu tema não gera o bloco, a lista de referências no fim do texto é o lugar delas. O texto termina em "E agora?". Fonte citada no meio do texto ("Segundo [fonte, linkada]:") continua valendo.
8. **2-3 links internos** para artigos ou verbetes relacionados do próprio site, inseridos no meio do texto.

## Convenções específicas de notícia

- **Sempre citar a fonte por nome, linkada, logo no início** — nunca atribuir um fato a "especialistas dizem" ou fonte não identificada. Confirme a URL da fonte responde antes de citar (não invente URL); se a fonte bloqueia acesso automatizado mas existe, confirme via um caminho alternativo (RSS, cache) antes de linkar.
- **Ao atualizar uma notícia antiga já indexada**: nunca reescreva o fato e a data original. Adicione um bloco novo tipo "Atualização de [mês/ano]" explicando o que mudou, preservando o texto original — o texto antigo pode já estar citado ou indexado em algum lugar, e reescrevê-lo quebra essa referência.
- **Nota de atualização em notícia recente:** parágrafo no topo, começando com `<strong>Atualização (DD/MM/AAAA):</strong>`, a mais nova primeiro. **Uma nota por dia por post.** Se surgir fato novo no mesmo dia, funda com a nota existente num parágrafo só, ligando os fatos ("contudo", "ainda segundo"), em vez de criar "Atualização (DD/MM, tarde)". **Seja sucinto:** 60 a 95 palavras, só o fato novo, a fonte linkada e o que ainda falta confirmar. Detalhe de bastidor, lista de nomes e contexto que já está no corpo ficam de fora.
- **Zero travessão como muleta de pontuação** e aspas sempre como entidade HTML correta (`&#8220;` / `&#8221;`), não aspas retas coladas no texto.

## Temas delicados e personalidades

Polêmica não é motivo para omitir o fato. Escândalo, acusação, investigação, vida pessoal que virou assunto público, renúncia sob pressão: a notícia conta o que aconteceu, com a mesma régua de fonte das outras pautas. O cuidado está em **como** cada afirmação entra, não em deixá-la de fora.

- **Fato público e confirmado entra como fato.** Admissão da própria pessoa (carta, e-mail publicado pela empresa, entrevista), comunicado oficial, documento regulatório ou decisão judicial: diga o que foi dito, atribuído à fonte. Ex.: "Em comunicado publicado pela empresa, o presidente admitiu ter errado na decisão."
- **O que só a imprensa afirma entra atribuído ou com "supostamente".** "Segundo reportagens do [veículo, linkado]…", "a pessoa, que seria ligada à empresa rival…", "supostamente". Sempre o veículo nomeado e linkado no campo de fontes; nunca "rumores apontam".
- **Causa só com fonte.** Se a empresa não declarou o motivo, o texto diz isso e pode apresentar o encadeamento público dos fatos ("a renúncia veio quatro dias depois de…", "reportagens associam a saída a…"). Não transforme sequência em causa com voz própria.
- **Limites que continuam valendo:** nada de detalhe íntimo além do que a própria pessoa ou a fonte tornou público; terceiros sem papel público (família, a outra pessoa envolvida) sem nome e sem foto, salvo se o nome já for o centro do fato em fonte oficial; nenhum juízo moral ou adjetivo ("escandaloso", "vergonhoso"); acusação não comprovada nunca vira afirmação.
- **Confirmar antes, não travar.** Pauta assim segue o fluxo normal, mas o ângulo é confirmado com o responsável editorial (`operacao.aprovacao`) antes de publicar (rotina diária de `noticias-automacao`, "Dúvida → pergunte"). Na confirmação, mostre quais fatos entram como confirmados e quais entram atribuídos à imprensa. Respeite a lei de imprensa, difamação e privacidade do país do projeto (`mercado.paises`): o que é fato público e confirmado em um lugar pode exigir cautela adicional em outro.
- **Foto de personalidade pode ilustrar a matéria** (quem saiu, quem assumiu), pelas regras de `midia-interna.md` §4.1: foto real de fonte oficial, com crédito, nunca imagem gerada da pessoa.

## Frontmatter específico de notícia

Notícia tem campos de frontmatter que não existem em artigo nem verbete, usados para organizar a fila de produção antes da publicação:

```yaml
titulo: 'Título factual, geralmente citando o nome da empresa/produto/lei envolvida'
tipo: noticia
site: <slug da marca>
slug: slug-do-fato
status: draft
tema: 'Categoria temática — ex: "SEO técnico e orgânico", "IA aplicada ao marketing"'
formato: 'Narrativa evolutiva'   # ou "Notícia de produto"
ligacao_com_oferta: 'unidade, produto ou serviço do projeto a que o tema se relaciona, se aplicável'   # ex.: módulo de um curso, linha de produto
palavra_chave_principal: 'expressão foco de SEO'
angulo_geografico: 'país ou região de origem do fato e onde ele repercute (ex.: Estados Unidos, com efeito global; Portugal; América Latina)'
meta_description: 'Resumo de 1-3 frases'
fontes: ['https://url-da-fonte-principal', 'https://outra-fonte-se-houver']
criado: 'YYYY-MM-DD'
autor: <marca.autor_nome>
autor_cargo: <marca.autor_cargo>
autor_url: <marca.autor_url>
autor_perfil_social: <marca.autor_perfil_social>
```

## Campos do CMS para notícia

O que sobrevive à publicação, além do conteúdo, são os campos próprios do tipo de conteúdo de notícia do seu CMS (`editorial.tipos_de_conteudo`). Não confie só no frontmatter local: grave estes campos explicitamente ao criar. O exemplo abaixo é de WordPress com tipo de conteúdo personalizado `noticias`, gravado por conector MCP ou wp-cli; no seu CMS, use os equivalentes (Ghost, Webflow, Shopify e outros têm campos e taxonomias próprios). Campos de SEO de plugin costumam ser recusados pela via genérica de criação: grave-os pela ferramenta de SEO do conector.

- **Categoria:** termo de taxonomia, **uma categoria principal por notícia**, escolhida entre os termos existentes (`editorial.categorias`). Exemplos de categorias de um site de marketing e tecnologia: mídia paga, SEO, inteligência artificial, segurança, dados, redes sociais, e-commerce, CRM, privacidade e compliance, design, estratégia; num site de saúde, de varejo ou de educação, a lista é outra. Categoria nova só com decisão do responsável editorial. O campo `tema` do frontmatter local continua valendo como rótulo editorial.
- **Tags:** de 6 a 10, **diferentes das categorias**: empresa, produto, recurso, modelo, sigla e conceito citados. Minúsculas, exceto marca, sigla e nome próprio; sem ano, sem tag genérica ("marketing", "tecnologia", "notícia"); reaproveite a grafia de tags já existentes.
- **Fontes (`link-sources`):** lista de objetos `{title_news, source_news}`, um por fonte citada (corresponde ao campo `fontes` do frontmatter local); também precisa ser montada e gravada manualmente ao publicar. **É o único lugar das referências** quando o tema monta o bloco sozinho: o link oficial do produto ou serviço vai primeiro, depois a fonte primária e as demais; todos com resposta 200. Nunca repita a lista no corpo (ver item 7 do esqueleto). Ao conferir uma notícia publicada, leia o corpo e confirme que não sobrou bloco de referências duplicado.

**Antes de subir:** rode o validador da skill (`scripts/validar_conteudo.py`, uso no SKILL.md, seção "Antes de publicar"). Notícia reprovada não sobe; item CONFERIR é resolvido com a fonte aberta.

Confirme o tipo de conteúdo correto antes de publicar: notícia, artigo e verbete costumam ser tipos diferentes no CMS, com campos e URLs próprios. Tipos personalizados podem não ter suporte nativo a autor ou a campos personalizados: confira.
