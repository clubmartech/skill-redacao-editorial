# Sinais de texto genérico ou gerado sem revisão

Checklist próprio desta skill. Serve em dois momentos: **ao escrever** (evitar o padrão na primeira versão) e **ao
revisar** (apontar o trecho, citar o grupo e propor a correção; não reescrever o texto inteiro).

## Princípios

- **Sinal não prova autoria.** Um padrão isolado não condena o texto, e um texto limpo não garante nada. Detector
  automático erra; leitor humano também. A lista aponta trechos, não pessoas.
- **O problema real é a frase portátil**: a que serviria em qualquer empresa. A correção é um fato, uma fonte, um
  caso ou o corte. Trocar sinônimo não resolve. Nunca invente o fato para ficar específico: sem dado, marque
  `[NECESSITA FONTE]` ou corte.
- **Não escreva para parecer humano.** Erro de propósito, gíria forçada e informalidade artificial são piores que o
  padrão que tentam esconder.

## Grupo A — Vazamentos (bloqueiam a publicação)

| Sinal | Exemplo | Correção |
| --- | --- | --- |
| Frase de chat colada | "Claro! Aqui está o artigo:", "Espero que ajude" | apagar |
| Limite de conhecimento ou aviso de fonte | "Até a minha última atualização…", "não há informações disponíveis" | buscar a informação ou cortar a frase |
| Placeholder não preenchido | "[Nome]", "[inserir link]", `{{variavel}}`, "Lorem ipsum" | preencher com dado real; sem dado, o texto não está pronto |
| Corte abrupto | texto, lista ou tabela que termina no meio | conferir o fim do arquivo |
| Rastro de ferramenta | `utm_source=chatgpt.com`, marcadores de citação colados, link de conversa compartilhada | trocar pela URL da fonte primária, sem parâmetro de origem |
| Markdown dentro de HTML | `**negrito**`, `## Título`, `[texto](url)` num corpo que deveria ser HTML do editor | converter para o HTML do formato |

## Grupo B — Conteúdo vazio

- **Importância declarada em vez de mostrada**: "marcou um momento decisivo", "papel fundamental", "tendência crescente". Mostre o fato que sustenta ou corte.
- **Atribuição vaga**: "especialistas apontam", "estudos mostram", "muitos defendem". Nomeie a fonte ou marque `[NECESSITA FONTE]`.
- **Fato pequeno ligado a um movimento grande** sem relação demonstrada.
- **Comentário final no gerúndio**: "…, destacando o compromisso com a qualidade". Troque pelo fato que ele insinua ou corte.
- **Conexão vaga**: "associado a", "ligado a", "em conexão com" onde cabe a relação concreta ("era diretora de…").
- **Bloco "apesar dos desafios"** sem dado: abertura positiva, lista de desafios genéricos, fecho otimista.
- **Prova de relevância por lista de veículos** ou por presença nas redes, em vez do que a coisa fez.
- **Subtítulos de molde** copiados de enciclopédia ("Histórico e Evolução", "Impacto e Legado") sem conteúdo próprio.

## Grupo C — Frases-molde e vocabulário

- **Vocabulário repetido em excesso** (palavras de efeito que reaparecem a cada parágrafo). A lista de palavras muda a cada geração de modelos; leia a palavra em contexto, e só conte quando se acumula.
- **Verbo de ligação evitado**: "serve como", "funciona como", "constitui" no lugar de "é" e "tem".
- **Paralelismo negativo**: "não é só X, é Y" contra um erro que ninguém defendeu.
- **Trios forçados**: três adjetivos, três substantivos, três cláusulas para dar ritmo.
- **Sinônimo pomposo** no lugar da palavra simples, e **ciclo de sinônimos** só para variar o nome de uma coisa.
- **Abertura que define a categoria genérica** antes de falar do assunto.
- **Metadiscurso**: anunciar o que vai dizer ("vale destacar que", "é importante notar").

## Grupo D — Formatação

Formatação sozinha não prova nada; o que pesa é o acúmulo.

- Caixa-alta em cada palavra dos subtítulos (use só na primeira palavra e nomes próprios, salvo regra do projeto).
- Negrito espalhado em meio de frase ou em quase todo parágrafo.
- Listas em série no molde "rótulo: texto" onde dois parágrafos leriam melhor.
- Hierarquia de títulos errada: mais de um H1, H1 no corpo, salto de H2 para H4.
- Emoji em título ou item de lista, em texto de marca que não os usa.
- Travessão como muleta no lugar de vírgula ou dois-pontos, em sequência. Um travessão isolado não é sinal.
- **Fecho-resumo**: parágrafo final que repete o texto ("em suma", "em conclusão"). Termine no último fato ou na próxima ação concreta.

## Falsos positivos e o que também aparece em texto humano

- Uma ocorrência isolada de palavra "de IA" num texto bem escrito não é sinal.
- Aspas curvas e apóstrofo curvo: o editor converte sozinho.
- Texto humano também tem: repetição de termo técnico (é preferível a sinônimo que confunde), frases longas, opinião, imprecisão e erro de digitação. Não "corrija" isso para parecer polido.
- Terminologia fixa de um verbete ou de uma norma não é ciclo de sinônimos ao contrário: repetir o termo exato é o certo.

## Como usar

**Ao escrever**: releia o rascunho procurando os grupos A a D; troque cada frase portátil por fato, fonte ou caso.

**Ao revisar** (revisor editorial, se instalado):
1. Marque o sinal citando grupo, trecho e padrão. Ex.: "Grupo B, atribuição vaga: 'estudos mostram que…' sem nome. Correção: nomear a fonte ou marcar `[NECESSITA FONTE]`."
2. Ordem de gravidade: grupo A primeiro (bloqueia), depois B (conteúdo), depois C e D (estilo).
3. Não reescreva o texto inteiro; aponte e proponha a correção.
4. Não afirme autoria. A decisão de publicar é humana.

Caso típico: artigo com atribuição vaga, bloco "apesar dos desafios" e fecho-resumo. A revisão não troca palavra: pede as fontes dos estudos, corta o bloco sem dado e encerra no último fato da seção.

## Nota de prontidão antes de entregar

Depois de corrigir, dê de 1 a 10 em cada dimensão. Abaixo de 35/50, o texto volta para revisão antes de ir ao revisor ou ao humano. A nota é de quem escreveu, não um veredito de autoria.

| Dimensão | Pergunta | Derrubam a nota |
| --- | --- | --- |
| Direto | o texto afirma ou anuncia? | importância declarada, gerúndio final, metadiscurso |
| Ritmo | as frases variam ou batem no mesmo compasso? | trios, listas em série, travessões |
| Confiança | respeita a inteligência de quem lê? | bloco "apesar dos desafios", fecho-resumo |
| Autenticidade | soa como gente do setor contando o que viu? | vocabulário repetido, sinônimo pomposo, frase de chat |
| Densidade | tem frase que dá para cortar sem perder nada? | prova de relevância por lista, frase portátil |

Regras absolutas de estilo (cortar todo advérbio, proibir toda voz passiva) não valem: a voz de uma marca pode usar "extremamente" ou "depende" de propósito.
