# Contexto do projeto — redação editorial

Camada de configuração desta skill. O `SKILL.md` descreve o método para qualquer acervo editorial; aqui fica o que é do seu projeto.
Preencha no `CONTEXTO-DO-PROJETO.md` (ou em `CONTEXTO_PROJETO`); o que faltar, o agente pergunta na hora da tarefa e oferece gravar.

## Campos usados

| Campo | Para que serve | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `marca.nome` | assinatura, nome em `site:` e exemplos de voz | Empresa Exemplo | sim |
| `marca.tom_de_voz` | voz do texto escrito | direto, próximo, sem gíria | sim |
| `marca.palavras_evitar` | termos vetados (alimentam `termos_proibidos` do validador) | "revolucionário", "garantido" | não |
| `marca.config_visual` | `marca.json` para imagens internas e estilo dos elementos | `marca.json` | não |
| `marca.autor_nome` / `marca.autor_cargo` | autoria fixa dos conteúdos | Ana Exemplo, Diretora clínica | sim |
| `marca.autor_url` / `marca.autor_perfil_social` | página de autor e perfil profissional | https://exemplo.com/autor/ana | recomendado |
| `mercado.idioma` / `mercado.paises` | variante do português, ortografia, formatos de número e data, lei aplicável | pt-PT; Portugal | sim |
| `publico.principal` / `publico.nivel` | para quem se escreve e quanto jargão cabe | donos de clínica; intermediário | sim |
| `canais.cms` / `canais.cms_conector` | onde o conteúdo é criado e como | WordPress com conector MCP; Ghost; Webflow | sim, para enviar |
| `canais.prefixo_css` | prefixo das classes de elementos estilizados | `ed` | não |
| `operacao.aprovacao` | quem confirma o status (rascunho × publicado) | o editor responsável | sim |
| `operacao.regras_do_projeto` | guardrails de publicação | arquivo de regras | não |
| `operacao.repositorio_ativos` | onde ficam rascunhos, evidências e imagens | `ativos/conteudo/` | não |
| `editorial.formatos` | tamanho e estrutura por formato, se diferirem do padrão | notícia 400–600; artigo 1.200–1.800 | não |
| `editorial.tipos_de_conteudo` | tipo no CMS e URL pública de artigo, verbete e notícia | artigo `/blog/slug/`; verbete `/glossario/slug/`; notícia `/noticias/slug/` | sim, para enviar |
| `editorial.categorias` | categorias permitidas para notícia e artigo | lista de termos existentes | recomendado |
| `editorial.exemplos_de_referencia` | 1 artigo, 1 verbete e 2 a 3 notícias do projeto para ler inteiros | URLs ou arquivos | recomendado |
| `editorial.validador_config` | caminho do JSON de regras do validador (ou `VALIDADOR_CONFIG`) | `validador-editorial.json` | não |

Campos novos, criados para esta skill: `marca.autor_nome`, `marca.autor_cargo`, `marca.autor_url`, `marca.autor_perfil_social`,
`canais.prefixo_css`, `editorial.formatos`, `editorial.tipos_de_conteudo`, `editorial.categorias`, `editorial.exemplos_de_referencia`,
`editorial.validador_config`.

## Sem o campo

- Sem autor: pergunte; nunca invente nome nem deixe o campo genérico sem avisar. Se o projeto assina como marca, use `marca.nome` como autor.
- Sem `marca.tom_de_voz`: pergunte uma vez (direto e próximo, técnico e sóbrio, institucional...) e ofereça gravar; use o tom da seção abaixo só como ponto de partida.
- Sem `editorial.tipos_de_conteudo` ou `canais.cms`: entregue o pacote local (texto, metadados, fontes); o envio espera o destino.
- Sem `operacao.aprovacao`: todo envio vai como rascunho.
- Sem `editorial.exemplos_de_referencia`: use as estruturas dos arquivos de formato e peça ao usuário um texto publicado que ele considere o padrão.
- Sem `mercado.idioma`: escreva em português neutro e pergunte a variante.

## Os formatos

Antes de escrever, decida o formato; cada um tem regras muito diferentes de tamanho e estrutura (padrões, ajustáveis em `editorial.formatos`):

| Formato | Quando usar | Tamanho | Referência |
|---|---|---|---|
| **Artigo** | conteúdo evergreen, aprofundado, que ensina um conceito ou processo | 1.600–2.100 palavras de texto puro | `artigo-blog.md` |
| **Verbete** | definição de um termo técnico ou de mercado, curta e estruturada | 600–900 palavras | `verbete-glossario.md` |
| **Notícia** | fato datado, ancorado numa fonte externa, relevância curta | 600–800 palavras | `noticia.md` |

Se não estiver claro qual dos três o pedido pede, pergunte: notícia publicada como artigo evergreen (ou o contrário) sai no tamanho errado e sem os elementos que o leitor e o buscador esperam. Projetos podem ter formatos próprios (página de explicação de um conceito, ficha de produto, estudo de caso): registre-os em `editorial.formatos` com tamanho, estrutura e campos do CMS.

## O que os formatos têm em comum

### Frontmatter YAML sempre no topo

Todo arquivo começa com frontmatter entre duas linhas `---`, nunca comentários de exportação do editor visual. Campos comuns:

```yaml
titulo: 'Título como aparece no H1/<title> da página'
tipo: artigo   # ou: glossario | noticia
site: <slug da marca>
slug: slug-do-post
status: draft   # ou publish: pergunte ao usuário antes de assumir
modificado: 'YYYY-MM-DDTHH:MM:SS'
description: 'Resumo de 1-3 frases, vira meta description e excerpt'
autor: <marca.autor_nome>
autor_cargo: <marca.autor_cargo>
autor_url: <marca.autor_url>
autor_perfil_social: <marca.autor_perfil_social>
focus_keyword: termo ou expressão foco de SEO
```

**Autoria:** todo conteúdo é assinado pela pessoa (ou marca) definida em `marca.autor_*`. Não invente outro autor nem deixe o campo genérico, a menos que o usuário peça explicitamente outra assinatura.

O campo `id` só existe quando o post já foi publicado e você está expandindo ou atualizando um existente: preserve `id`, `slug` e `url` originais. Para post novo, omita `id` até a publicação devolver um.

**Campo `modificado`:** use a data real em que o texto foi escrito. Data histórica de marco (ex.: "essa técnica surgiu em 2015") só se o usuário pedir explicitamente e souber que isso muda a posição do post na listagem cronológica.

### Corpo em HTML do editor limpo, nunca Markdown puro

O corpo é HTML compatível com o editor do CMS. Exemplo de WordPress (Gutenberg), que é o caso mais comum; em outro CMS, use o equivalente:

- `<h2 class="wp-block-heading">`, `<h3 class="wp-block-heading">`; nunca `<h1>` no corpo (o título vem de campo separado).
- `<p class="wp-block-paragraph">`; `<ul class="wp-block-list">` / `<ol class="wp-block-list">`.
- Tabela comparativa: `<figure class="wp-block-table ed-table-scroll"><table class="has-fixed-layout"><thead><tr><th scope="col">...</th></tr></thead><tbody>...</tbody></table></figure>`. Reutilize o contêiner existente; não aninhe wrappers; colunas com cabeçalho. O componente do tema cuida da rolagem; não crie CSS de tabela por artigo. Atributos de acessibilidade da renderização (`tabindex`, `role`, `aria-label`) são acrescentados pelo tema, não gravados no conteúdo (ver `elementos-estilizados.md` §8).
- Separador (só em verbete): `<hr class="wp-block-separator has-alpha-channel-opacity"/>`.

Cada bloco é separado por uma linha em branco dupla no arquivo `.md` (convenção que ajuda a ler o arquivo).

**Conferência no site:** confirme tabelas com rolagem sem alargar a página e hierarquia de títulos, listas e imagens em desktop e celular. Imagens internas aplicam `infograficos`, o script base, a fonte e o logo do `marca.json` e o teto de densidade. Confira a navegação do tema antes de acrescentar outro sumário equivalente.

### O tom de voz do texto escrito

Ponto de partida (substitua pelo `marca.tom_de_voz`): direto e claro, tratando o leitor por "você" (ou o tratamento da sua variante do português), sem gíria, sem emoji. Adapte a fala de aulas, vídeos e entrevistas para a escrita: preserve o raciocínio e a naturalidade, revise bordões, repetições e vícios de linguagem. Assinatura institucional não exige linguagem burocrática. O padrão de texto escrito é:

- **Abre com uma analogia concreta do mundo físico** antes de qualquer definição técnica (cartão de fidelidade de cafeteria para explicar cookie, elevador para explicar idempotência, fichário de biblioteca para explicar índice invertido). A analogia vem antes da definição formal.
- **Nega com moderação para definir por contraste**, "não é X, é Y", só quando evita um erro comum de interpretação, nunca como muleta em toda frase.
- **Nomeia o erro comum e o corrige:** boa parte da autoridade vem de apontar um engano específico que o leitor provavelmente já cometeu.
- **Fecha com uma ação concreta**, não um resumo (ver "Próximos passos" em `artigo-blog.md`).
- **Não usa travessão em excesso** como muleta de pontuação: prefira frases curtas.

Ler um texto de referência inteiro antes de escrever ajuda mais que a lista de regras.

## Antes de escrever: checar duplicidade

Acervos grandes têm busca frouxa, que dá falso positivo e também falso negativo se você buscar só o termo técnico em outro idioma. **Nunca assuma que um tema está livre sem checar por múltiplos sinônimos.** Uma busca por "e-commerce" pode achar nada, e existirem artigos maduros que dizem "comércio online", "loja virtual" ou "vendas pela internet". Regra: para cada tema, busque ao menos (a) o termo técnico original, (b) a tradução no idioma do projeto e (c) um sinônimo comum do mercado, e avalie pelo **título** de cada resultado se ele trata do tema central ou só o menciona de passagem. Cobertura parcial (tema adjacente, ângulo diferente): decida com o usuário entre expandir o existente, escrever com ângulo claramente diferenciado ou pular. Não escreva artigo redundante só porque o slug estava livre.

## Antes de publicar: checagem de formatação

Dois bugs de formatação aparecem ao escrever HTML à mão. Rode estes greps antes de considerar o texto pronto:

```bash
grep -n '^>$' arquivo.md             # tag HTML quebrada em duas linhas
grep -cP '\[.*\]\(.*\[' arquivo.md   # link markdown aninhado ("[[termo](url)](url2)"): deve dar 0
```

Confira a contagem de palavras de texto puro (sem tag HTML), porque `wc -w` no arquivo bruto conta as tags e infla o número:

```bash
awk 'BEGIN{c=0} /^---$/{c++; next} c>=2' arquivo.md | sed 's/<[^>]*>//g' | wc -w
```

## Publicar no CMS (exemplo WordPress com conector MCP)

Use o conector indicado em `canais.cms_conector`. O roteiro vale para outros CMS com os comandos equivalentes:

1. **Confirme o slug livre** (contagem com o slug exato em qualquer status = 0).
2. **Rode um dry run primeiro**, sempre, principalmente em lote.
3. **Remova o H1 do corpo** antes de enviar como conteúdo; o título vai em campo separado.
4. **Confirme o `status`** com o usuário (`operacao.aprovacao`): rascunho × publicado é decisão dele; publicar é ação visível ao público.
5. **Depois de criar, aplique o SEO** (palavra-chave foco e meta description) pela ferramenta de SEO do conector.
6. **Para notícia**, grave também o campo de fontes e a categoria e as tags (taxonomias); ver `noticia.md`.

## Atualizar em vez de duplicar

Tema com artigo raso ou desatualizado: **expanda preservando `id`, `slug` e `url`**. Evita duplicata e canibalização de SEO. Um lote de artigos de ~500 palavras, publicado contra a norma de 1.600–2.100, deve ser corrigido expandindo o conteúdo no mesmo ID, não publicando um substituto. Confira o estado real do post no CMS antes de escrever: um export local pode estar atrás do que foi editado direto no painel.

## Produção pelo Codex CLI (opcional)

O método transferível está em [`producao-codex-cli.md`](producao-codex-cli.md): briefing e inventário, pesquisa web ao vivo com registro de URL e data, texto e metadados locais, revisão, validação, envio e releitura. Briefing e autorização passam junto com o lote; confira o modelo e as opções da CLI instalada antes de cada lote (nomes de modelo do aplicativo podem não funcionar na CLI) e não altere a configuração global para consertar uma tarefa. Em lotes de conteúdo estruturado (ex.: biblioteca de fichas com resumo, FAQ e referências), fixe antes o contrato local: faixa de palavras do resumo, número de perguntas da FAQ, número de referências por item, fontes primárias antes de nomes informais, e uma fonte editorial única (HTML limpo) da qual os blocos serializados são derivados. Imagens pausadas e envio de rascunho × publicação são estados diferentes.

## Protocolos e evidências

Registre aqui os protocolos de evidência e referências de mercado que o projeto adota (com data e fonte). Valores não se copiam para a skill; consulte a edição pertinente na origem.
