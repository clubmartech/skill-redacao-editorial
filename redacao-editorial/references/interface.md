# Interface — redacao-editorial

**Quando entra:** Escrever, pesquisar e preparar artigo, verbete ou notícia no formato editorial do acervo, com fontes verificadas, autoria, HTML limpo, revisão e atualização sem duplicatas. Usa produção local pelo Codex CLI com pesquisa web ao vivo quando autorizada, preservando briefing e evidências antes do envio ao CMS. Use para "cria conteúdo", "redige artigo", "pesquisa atualizada", "conteúdo via Codex CLI" ou "expande esse post". NÃO use para peça visual, copy de anúncio (`copywriting`) nem auditoria de texto pronto (agente revisor).

**Recebe:** formato, público, assunto, fontes, finalidade, executor autorizado e restrições de produção

**Entrega:** texto editorial e arquivos locais, metadados, evidências de consulta e manifesto com revisão e pendências

**Fronteira:** Aplica o método transferível. Pode usar Codex CLI com busca web ao vivo quando autorizado. Fonte consultada, produção local, revisão, envio ao CMS e publicação são etapas distintas. Contexto específico vem das referências; uma peça de canal usa a skill de produção do canal, quando houver. Preserva decisões e não amplia a autorização.

## Componentes de contexto

Os caminhos abaixo são relativos à pasta desta skill (as skills da suíte ficam lado a lado na pasta de skills); se a skill citada não estiver instalada, siga sem ela. Abra somente o componente necessário ao pedido. A instrução atual do usuário e as permissões do ambiente prevalecem sobre estes contratos.

- **Contrato comum** — `../roteador-de-skills/references/interfaces/contrato.md`. Para preservar objetivo, autorização, fontes e passagem de trabalho.
- **Interlocutor** — `../roteador-de-skills/references/interfaces/interlocutor.md`. Ao conversar com o usuário ou distinguir interlocutor de autor da peça.
- **Negócio** — `../roteador-de-skills/references/interfaces/negocio.md`. Quando produto, público, promessa, números ou decisão da empresa importarem.
- **Escrita e linguagem** — `../roteador-de-skills/references/interfaces/linguagem.md`. Quando houver texto destinado a um público ou pessoa que assina.
- **Crenças e princípios documentados** — `../roteador-de-skills/references/interfaces/crencas.md`. Quando uma afirmação representar opinião, convicção, posicionamento ou limite.
- **Narrativa** — `../roteador-de-skills/references/interfaces/narrativa.md`. Quando houver progressão de argumento, história, ensino ou oferta.
- **Formatos e documentos** — `../roteador-de-skills/references/interfaces/formatos.md`. Ao escolher o artefato, o canal e o executor de documento ou peça.
- **Evidência de mercado e decisão** — `../roteador-de-skills/references/interfaces/mercado.md`. Quando conteúdo, planejamento, análise ou sistema depender de mercado, comportamento, oferta ou delegação de tarefas; dispensar pesquisa em tarefa simples.

## Relações

- **Se for necessário obter trechos e fontes do acervo, com limite de cobertura → acervo-do-curso** (`propria:acervo-do-curso`). Entregue: texto editorial fiel às fontes e ao formato; decisões, fontes, restrições e pendências preservadas. Localização: `../acervo-do-curso/SKILL.md`.
- **Se for preciso decidir a camada de busca afetada → seo-e-geo** (`propria:seo-e-geo`). Entregue: texto editorial fiel às fontes e ao formato; decisões, fontes, restrições e pendências preservadas. Localização: `../seo-e-geo/SKILL.md`.
- **Se for necessário obter capa validada e, quando autorizado, associação ao conteúdo conferida → imagens-de-destaque** (`propria:imagens-de-destaque`). Entregue: texto editorial fiel às fontes e ao formato; decisões, fontes, restrições e pendências preservadas. Localização: `../imagens-de-destaque/SKILL.md`.
- **Depois de revisar e validar o pacote local, quando o envio ao CMS por SSH ou MCP estiver autorizado → site-wordpress** (`propria:site-wordpress`). Entregue: arquivos, IDs e slugs, metadados, fontes, resultado da revisão, status autorizado e pendências; conferir gravação e renderização. Localização: `../site-wordpress/SKILL.md`.

## Passagem e verificação

Passe objetivo, fatos com fonte, decisões já tomadas, artefatos, restrições e pendências. Reutilize o briefing; pergunte somente o que ainda muda materialmente a execução. Encaminhamento não é autorização para delegar a outro agente, publicar, enviar, gastar ou alterar outro sistema.

Conferir voz, formato, fidelidade às fontes, clareza e destino; rascunho e publicação são estados diferentes.

A skill seguinte preserva a distinção entre fato, hipótese, exemplo e proposta. Memória pessoal, voz assinada e fatos do negócio permanecem nas respectivas fontes.
