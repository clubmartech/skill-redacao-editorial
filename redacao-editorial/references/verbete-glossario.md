# Verbete de glossário

Define um termo técnico ou de mercado de forma curta e padronizada. Diferente do artigo de blog, o verbete **não tem liberdade de estrutura** — segue um esqueleto fixo de 10 seções, sempre na mesma ordem, sempre separadas pelo mesmo separador visual. É o formato mais mecânico dos três, e a rigidez é proposital: um leitor que já conhece um verbete do glossário sabe exatamente onde encontrar cada tipo de informação em qualquer outro.

**Exemplo de referência**: o verbete mais completo já publicado pelo projeto (`editorial.exemplos_de_referencia`). Cuidado com o bug real descrito em "Bug a não repetir" abaixo, que aparece quando links internos são inseridos sem revisão.

## Tamanho

**600–900 palavras de texto puro.** É deliberadamente mais curto que um artigo — o verbete existe para resolver "o que significa X" rápido, não para argumentar ou ensinar um processo inteiro. Se o rascunho está passando de 900 palavras, provavelmente alguma seção (geralmente "Exemplos Práticos" ou "Notas Adicionais") está fazendo o trabalho de um artigo de blog, e o termo merece um artigo próprio linkado a partir do verbete, não um verbete inchado.

## O esqueleto fixo — 10 seções H2, sempre nesta ordem

Cada seção é um `<h2 class="wp-block-heading">`, e não leva separador `<hr>` entre as seções: cada H2 já traz a própria linha, e o site descarta qualquer divisória colada a um título (ver `elementos-estilizados.md`, seção 6).

1. **"O que é [Termo]?"** — definição direta em 1-2 parágrafos. Primeira menção do termo em `<strong>`. Pode ter um segundo parágrafo contextualizando onde o termo aparece (que área, que ferramenta).
2. **"Exemplos Práticos de [Termo]"** — geralmente com sub-H3 quando o termo se aplica a mais de um contexto (ex: "Em finanças:" / "Em saúde:"), listas numeradas `<ol>` com item em `<strong>` seguido de explicação curta.
3. **"Sinônimos e Antônimos Relevantes"** — sub-H3 "Sinônimos:" e "Antônimos:", cada um com lista `<ul>` simples, sem explicação longa por item.
4. **"Contexto e Áreas de Aplicação"** — lista numerada das áreas/disciplinas onde o termo é usado, cada item com a área em `<strong>` e uma frase de aplicação.
5. **"Referências e Termos Relacionados"** — lista de termos próximos ou opostos, cada um em `<strong>` com uma frase de definição/diferença.
6. **"Notas Adicionais"** — observações que não cabem nas seções anteriores: benefícios, desafios, riscos, impacto — geralmente 3 itens.
7. **"Ilustrações e Visualizações"** — quase sempre uma tabela comparativa (`<figure class="wp-block-table">`) contrapondo o termo a seu antônimo ou a uma alternativa próxima, com um sub-H3 nomeando a comparação. Pode receber também um visual (fluxo do cálculo, diagrama do mecanismo ou ilustração 3D), conforme [`midia-interna.md`](midia-interna.md).
8. **"Classificação Gramatical"** — lista curta: Classe (substantivo, adjetivo, etc) e Gênero.
9. **"Pronúncia"** — como se pronuncia no idioma do projeto (`mercado.idioma`) e, se o termo for estrangeiro, no idioma de origem com notação fonética.
10. **"Etimologia"** — de onde vem a expressão, 1-2 itens.

Não pule seções mesmo quando a informação for escassa — para um termo sem etimologia notável, uma frase simples ("Termo técnico formado por composição, sem origem etimológica notável fora do próprio jargão") ainda preenche a seção e mantém a estrutura previsível entre verbetes.

## Bug a não repetir

Um verbete publicado pode ter, na seção "O que é", links markdown aninhados do tipo `[[marketing](url-a)](url-b)` — o resultado de um link interno sendo inserido por cima de outro sem revisar o texto final. Isso quebra a renderização e não deve ser copiado como padrão de linkagem, mesmo que apareça num verbete já publicado. Ao adicionar link interno num verbete, sempre confira depois com `grep -cP '\[.*\]\(.*\['` que não sobrou um link aninhado (ver checagem completa no SKILL.md principal).

## Frontmatter específico de verbete

```yaml
titulo: Termo Exato Como Título
tipo: glossario
site: <slug da marca>
slug: slug-do-termo
status: draft
modificado: 'YYYY-MM-DDTHH:MM:SS'
description: 'Costuma repetir a primeira frase da seção "O que é", cortada em ~155 caracteres'
autor: <marca.autor_nome>
autor_cargo: <marca.autor_cargo>
autor_url: <marca.autor_url>
autor_perfil_social: <marca.autor_perfil_social>
focus_keyword: Termo Exato
```

**Título = só a palavra-chave** (ex.: "RAG", "Janela de Contexto"), sem subtítulo, dois-pontos, número ou promessa; vale também para o título SEO (`meta_title`). O gancho e os dados vão na meta description e no corpo.

O tipo de conteúdo do verbete no CMS e a URL pública (`editorial.tipos_de_conteudo`; ex.: um tipo personalizado `glossario` com URL `/glossario/slug/`) costumam ser diferentes dos do artigo comum: confirme ao publicar.
