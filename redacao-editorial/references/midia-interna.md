# Mídia interna — que visual cada informação pede

Vale para notícia, artigo e verbete. A capa (imagem de destaque) fica em `imagens-de-destaque`; aqui é o que vai **dentro** do texto. Cada mídia responde a uma dúvida concreta da seção onde entra. Se ninguém sentiria falta dela, ela não entra: decoração não é mídia interna.

## 1. Quantas cabem

| Formato | Visuais (imagem, infográfico, gráfico, mapa, print, ilustração) | Embeds (vídeo, podcast, post oficial) |
|---|---|---|
| **Notícia** (600–800 palavras) | **até 1**, ligado ao fato central; notícia de evolução (nova versão) soma **até 2** no bloco "O que mudou": gráfico da evolução e print oficial do benchmark | até 1, só da fonte oficial do fato |
| **Verbete** | até 1, na seção "Ilustrações e Visualizações" | até 1, quando a fonte oficial explica o termo |
| **Artigo** | teto = piso(palavras ÷ 700), com 700 palavras entre inserções | até 1 por artigo |

Teto não é meta. Uma notícia sem número, interface nem sequência pode sair sem visual. Tabela HTML não conta no teto: quando o leitor precisa consultar ou copiar valores, prefira tabela a imagem.

## 2. Escolha pelo tipo de informação

Primeiro a pergunta que o leitor faz; depois o formato.

| A seção mostra… | Formato | Quem executa |
|---|---|---|
| passos em ordem, mecanismo, "como funciona" | fluxo; com decisão, fluxograma; com responsáveis, swimlanes | `infograficos` → `references/diagramas.md` |
| duas opções, antes e depois, o que muda | comparação lado a lado | `infograficos` → arquétipo comparação |
| datas, prazos, calendário de implantação | linha do tempo com datas da fonte | `infograficos` → fluxo datado |
| hierarquia, dependência, camadas | árvore ou camadas | `infograficos` → `references/arquetipos.md` |
| nova versão de software ou modelo: o que melhorou | barras agrupadas versão anterior × nova por métrica (benchmark, velocidade, preço), só com números da fonte; mais o print oficial da tabela ou gráfico de benchmark, se houver | `infograficos` · §4 |
| um número que sustenta a notícia | número em destaque com unidade, período e fonte; não vira gráfico | `infograficos` |
| categorias comparadas (receita por canal, nota por modelo) | barras horizontais ordenadas, escala a partir de zero | `infograficos` → `references/graficos.md` · `dataviz` |
| evolução no tempo (série mensal, trimestral) | linha; poucos pontos, colunas | idem |
| parte de um todo (até 5 partes que somam 100%) | barra empilhada 100%; donut só com 2 ou 3 partes | idem |
| variação que explica um total (receita caiu por quê) | cascata (waterfall) | idem |
| etapas com perda (funil de conversão) | funil com valores absolutos e taxa entre etapas | idem |
| relação entre duas medidas | dispersão com rótulo nos pontos citados | idem |
| distribuição (muitos valores) | histograma ou caixa | idem |
| países, regiões, disponibilidade por mercado | mapa: disponível × indisponível × sem informação; taxa, não contagem, quando a população distorcer | `infograficos` → `graficos.md` (seção mapas) |
| interface, recurso ou tela anunciada | print oficial: imagem do anúncio, documentação ou captura da página pública | §4 |
| a cobertura da imprensa é parte do fato | print de manchete no modo notícia extraída | `infograficos` → "Captura editorial de notícia" |
| demonstração em vídeo, keynote, tutorial oficial | embed do vídeo oficial | §5 |
| entrevista, episódio que é a fonte | embed do podcast oficial, com minutagem citada no texto | §5 |
| anúncio feito numa rede social | embed da publicação oficial | §5 |
| conceito abstrato sem estrutura nem dado (verbete conceitual, abertura de artigo) | ilustração gerada complementar | §3 |

Uma peça, uma pergunta. Precisou de duas relações (sequência e comparação), são dois visuais, e o teto da tabela 1 decide se cabem.

## 2.1 Mapa de países (disponibilidade por mercado)

- **Fonte:** a lista oficial país a país (central de ajuda, página de disponibilidade, documentação). Notícia ou anúncio que nomeia só parte dos países não basta: sem lista completa, o mapa não sai. Confira se a contagem da lista bate com o número da notícia e diga no visual o que a lista mede (ex.: sede do anunciante, e não onde o anúncio aparece).
- **Base:** Natural Earth 50m (domínio público), projeção Robinson (padrão; a Equal Earth achata a Europa), sem Antártida; país pequeno demais para aparecer ganha um ponto. Use um módulo local que case cada país pelo nome (campo ADMIN primeiro; nunca pelo campo de soberania, que puxa territórios) e desenhe o SVG a partir dos códigos; guarde a base cartográfica na pasta de ativos (`ATIVOS_DIR`).
- **Legenda:** disponível × fora da lista (× sem informação, se a fonte tiver esse estado); rodapé com a fonte, a data da consulta e "base cartográfica Natural Earth".
- Acrescente a página da lista ao campo de fontes da peça.

## 3. Ilustração gerada (complementar)

- Só quando nenhum formato estrutural da tabela explica melhor. Nunca para mostrar fato, dado, produto real ou resultado.
- Sem pessoa real, sem logo inventado, sem texto na imagem, sem simular print, gráfico ou interface de produto.
- Estilo da marca: use o estilo visual definido para o projeto (`marca.json`, skill `identidade-de-marca`); a capa segue `imagens-de-destaque`. Rosto de pessoa só pelas regras de `acervo-de-midia` e com autorização.
- Legenda diz o que a imagem representa ("Ilustração: …"). Alt descreve a cena.
- GIF animado: siga a regra do projeto para animações (`operacao.regras_do_projeto`).

## 4. Prints e capturas

- **De onde:** página oficial do anúncio, documentação, imagem distribuída pela empresa no comunicado, ou captura própria da página pública aberta no navegador. Página atrás de login ou paywall não se captura.
- **Fidelidade:** recorte real, proporção preservada, nada reescrito ou reconstruído por IA. Dados pessoais e e-mails visíveis vão borrados.
- **Uso:** trecho que serve ao argumento, não a página inteira (citação com fonte, dentro do direito de citação da lei de direitos autorais do seu país; ex.: art. 46, III da Lei 9.610/1998 no Brasil, fair use nos EUA, exceção de citação na UE). Imagem distribuída pela empresa à imprensa pode entrar inteira.
- **Crédito na legenda:** "Reprodução: NOME, DD/MM/AAAA", com a data da captura. A URL de origem fica no `link-sources` ou na ficha da peça.
- Manchete de outro veículo segue integralmente o modo notícia extraída de `infograficos` (sem a marca do projeto na peça).

## 4.1 Foto de personalidade

Notícia sobre uma pessoa pública (executivo que sai ou assume, fundador, autoridade) pode usar a **foto real** dela no corpo, inclusive lado a lado (quem saiu × quem assumiu).

- **De onde:** foto oficial distribuída pela própria empresa ou instituição (sala de imprensa, página de liderança, kit de imprensa) ou acervo com licença livre para reuso (Wikimedia Commons, com autor e licença conferidos). Foto de agência ou de outro veículo, não.
- **Como:** sem edição além de recorte e redimensionamento; nada de gerar, retocar ou montar a pessoa por IA (imagem gerada de pessoa real segue proibida sem autorização, §3).
- **Crédito na legenda:** "Foto: NOME DA FONTE" (e licença, quando for Commons) mais o cargo e a data do fato; alt com nome e cargo.
- **Conta no teto:** vale como o visual da notícia; a linha do tempo ou o gráfico pode ficar como segundo só se o formato permitir.
- Terceiros sem papel público não aparecem em foto.

## 5. Vídeo, podcast e posts (embed)

- Sempre o player oficial (bloco `wp:embed` com a URL do YouTube, Vimeo, Spotify, Apple Podcasts ou da rede social). Nunca baixar e hospedar de novo, nem recortar áudio ou vídeo de terceiros.
- O texto diz por que assistir ou ouvir e em qual minuto: o embed não substitui o que a notícia precisa contar.
- Se o conteúdo sair do ar, o texto continua de pé. Confira o link com resposta 200 antes de publicar.
- Vídeo próprio da marca (resumo animado, corte de aula) é outra entrega: `producao-de-video`, com autorização própria.

## 6. Regras de todo visual

- Só números, datas e nomes que estão no texto ou na fonte citada; exemplo calculado ou hipotético aparece marcado como tal.
- Rodapé com fonte e data no próprio visual; legenda curta (o que mostra e de onde vem); alt que carrega o dado principal, não "imagem de gráfico".
- WebP, 1.600 px de largura, altura justa ao conteúdo; identidade vigente (paleta, fontes e logo do `marca.json`), exceto print e notícia extraída.
- Inserção: notícia logo após a primeira lista do fato; verbete na seção "Ilustrações e Visualizações"; artigo na seção cuja dúvida o visual resolve. Sempre bloco `wp:image` nativo, nunca `<figure>` dentro de bloco HTML, com a marcação exata de [`elementos-estilizados.md` §8](elementos-estilizados.md#8-marcação-dos-blocos-do-gutenberg-o-que-o-editor-aceita): sem `width`, `height` ou `loading` no `<img>` e legenda com `class="wp-element-caption"`.
- Conferir no navegador, na largura do artigo, antes de publicar: legível, sem sobreposição, sem número diferente do texto.
